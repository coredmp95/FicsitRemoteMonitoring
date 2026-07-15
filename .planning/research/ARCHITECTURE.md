# Architecture Research: WebSocket Thread Marshaling

**Domain:** UE5 C++ plugin — uWebSockets I/O thread → game thread marshaling (Satisfactory Mod Loader)
**Researched:** 2026-07-15
**Confidence:** MEDIUM (current-behavior analysis is HIGH — read directly from source; external pattern guidance is MEDIUM — cross-checked community/official-adjacent sources, no single canonical Epic doc covers this exact scenario)

## Current State (grounded in source, not research — HIGH confidence)

Read directly: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`, `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`.

Three threads currently exist and all touch the same uWS socket objects / shared containers without synchronization:

1. **Game Thread** — owns `AFicsitRemoteMonitoring`, runs `CallEndpoint`/`HandleEndpoint`, and (for `RequiresGameThread()` endpoints) is where `FEndpointFunction`s actually execute via a blocking `AsyncTask(GameThread, ...)` + busy-wait spin on `FThreadSafeBool` (`CallEndpoint`, lines ~925-939). This existing pattern is the plugin's **only current precedent** for game-thread marshaling.
2. **uWS event-loop thread** — spawned once via `WebServer = Async(EAsyncExecution::Thread, [this]{ ... app.run(); })`. Owns the single `uWS::App` and its `Loop`. `wsBehavior.open/close/message`, the `app.post("/*")` `onData` handler, and (transitively) `OnMessageReceived` → `ProcessClientRequest` all execute **on this thread**, and directly mutate `ConnectedClients` (TSet) and `EndpointSubscribers` (TMap) — the race flagged in `CONCERNS.md`.
3. **Push-loop thread** — a *third*, separate raw thread (`StartWebSocketPushDataLoop`, `Async(EAsyncExecution::Thread, ...)`), sleeping `PushCycle` (default 5s) then calling `PushUpdatedData()`, which reads `EndpointSubscribers` and calls `Client->send(...)` directly on **this** thread — neither the game thread nor the uWS loop thread.

This third thread is significant: uWebSockets' own threading contract (see Sources) states a socket created on one thread must never be touched from another — not even read-only iteration/send. `PushUpdatedData`'s direct `Client->send()` call is therefore an **independent violation of the same class of bug** the milestone is fixing for `onData/onOpen/onClose`, just on the outbound path. It shares the same root cause (`EndpointSubscribers`/`ConnectedClients` touched off the owning thread) and should be considered alongside the inbound fix even though PROJECT.md's Active scope names only `onData/onOpen/onClose`.

## Standard Architecture: Target Thread Model

```text
┌─────────────────────────┐        ┌──────────────────────────────────────────┐
│   uWS Event-Loop Thread  │        │              Game Thread                   │
│  (single Async(Thread)   │        │  (AFicsitRemoteMonitoring owns all state) │
│   running app.run())     │        │                                            │
│                          │        │  ConnectedClients (TSet)                  │
│  wsBehavior.open   ──────┼───────►│  EndpointSubscribers (TMap)               │
│  wsBehavior.close  ──────┼───────►│  bHasRunningPushDataLoop                  │
│  wsBehavior.message──────┼───────►│                                            │
│  app.post onData   ──────┼───────►│  ProcessClientRequest (game-thread only)  │
│                          │        │  OnClientDisconnected (game-thread only)  │
│  ◄── Loop::defer() ──────┼────────┤  PushUpdatedData (builds JSON here,       │
│      (outbound sends)    │        │   then defers actual send back)           │
└─────────────────────────┘        └──────────────────────────────────────────┘
        ▲ owns uWS::App/Loop                    ▲ owns shared containers
        │ only thread allowed to                │ only thread allowed to
        │ touch ws* pointers directly           │ mutate TMap/TSet
```

Two thread boundaries exist, not one:

- **Inbound:** uWS loop thread → game thread (`AsyncTask(GameThread, ...)`) — this is the milestone's named scope.
- **Outbound:** game thread (or push-pacing thread) → uWS loop thread (`Loop::defer(...)`) — needed to fully close the same hole for `PushUpdatedData`; flagged as a related decision for roadmap scoping, not assumed to be in-scope by default.

## Component Responsibilities

| Component | Responsibility | Thread it runs on (target) |
|-----------|----------------|------------------------------|
| `wsBehavior.open/close/message`, `app.post("/*")` `onData` lambdas | Copy payload out of uWS's transient buffers, enqueue one `AsyncTask(GameThread, ...)`, return immediately | uWS loop thread (entry only — body is a copy + enqueue, nothing else) |
| `OnMessageReceived` / `ProcessClientRequest` / `OnClientDisconnected` | Parse JSON, mutate `EndpointSubscribers`/`ConnectedClients`, start/stop push loop | Game thread only (post-fix) |
| `PushUpdatedData` | Iterate `EndpointSubscribers`, call endpoint functions, build JSON | Game thread (already mostly true today — per-endpoint `RequiresGameThread()` dispatch already round-trips here) |
| Outbound send step (new) | Take the built JSON + a snapshot of subscribed `ws*` pointers, hand off via `Loop::defer()` | Uses `Loop::defer()` to run the actual `Client->send()` back on the uWS loop thread |
| `StartWebSocketPushDataLoop`'s raw thread | Sleep-pace only (5s interval); no longer touches sockets/state directly | Its own thread (pacing only) — see push-loop options below |
| `FWebSocketUserData` (`ClientID`/`ClientName`) | Per-connection identity, currently declared but `ClientID` is never assigned anywhere in the reviewed code | uWS loop thread (write in `open`), read-only elsewhere |

## Architectural Patterns

### Pattern 1: Marshal at the callback entry point, not inside `ProcessClientRequest`

**What:** Every uWS callback (`open`, `close`, `message`, POST `onData`) should do the absolute minimum on the WS thread — copy the payload into an owned value type, then immediately `AsyncTask(ENamedThreads::GameThread, ...)` and return. `ProcessClientRequest`, `OnClientDisconnected`, and all `EndpointSubscribers`/`ConnectedClients` mutation should be *deleted from the WS thread's call path entirely* and only ever invoked from inside the AsyncTask lambda.

**When to use:** Always, for this fix. Placing the boundary deeper (e.g., inside `ProcessClientRequest`, doing JSON parsing first then hopping) still leaves a window where WS-thread code touches `EndpointSubscribers.Contains(...)` or similar before the hop — easy to reintroduce the exact race being fixed with a future edit. Marshal-at-entry makes "WS thread never touches shared containers" a checkable invariant (one grep for `AsyncTask` at the top of each lambda), not something that has to be re-verified deep in call chains.

**Trade-off:** JSON parsing (`FJsonSerializer::Deserialize`) moves from the WS thread to the game thread. For subscribe/unsubscribe control messages (small payloads, infrequent), this is negligible load on the game thread and is the safer default. It also matches the codebase's existing idiom in `CallEndpoint`, which already does all endpoint logic on the game thread when `RequiresGameThread()` is set.

**Example (shape, not exact code):**
```cpp
wsBehavior.message = [this](uWS::WebSocket<false, true, FWebSocketUserData>* ws,
                             std::string_view message, uWS::OpCode opCode) {
    // WS thread: copy only. No parsing, no map access, no ProcessClientRequest call here.
    FString MessageCopy = FString(message.data()).Left(message.size());

    AsyncTask(ENamedThreads::GameThread, [WeakThis = TWeakObjectPtr<AFicsitRemoteMonitoring>(this),
                                           ws, MessageCopy = MoveTemp(MessageCopy)]() {
        AFicsitRemoteMonitoring* Self = WeakThis.Get();
        if (!Self) return;                              // subsystem torn down mid-flight
        if (!Self->ConnectedClients.Contains(ws)) return; // stale/late event for a closed connection

        TSharedPtr<FJsonObject> JsonRequest;
        TSharedRef<TJsonReader<>> Reader = TJsonReaderFactory<>::Create(MessageCopy);
        if (FJsonSerializer::Deserialize(Reader, JsonRequest) && JsonRequest.IsValid()) {
            Self->ProcessClientRequest(ws, JsonRequest);   // now guaranteed game-thread
        }
    });
};
```

### Pattern 2: Treat `ConnectedClients` membership as the liveness check — never dereference `ws` to check validity

**What:** Do not call any method on `ws` (`getUserData()`, `send()`, etc.) to test whether a connection is still valid. uWS may recycle a closed socket's memory address for a brand-new connection; a dangling `ws*` captured before a disconnect is not detectably "dead" by looking at its contents. The only safe liveness check is `ConnectedClients.Contains(ws)` / `EndpointSubscribers[...].Contains(ws)`, evaluated **on the game thread**, since that's the sole thread now allowed to mutate those containers.

**When to use:** At the top of every game-thread lambda that received a `ws*` from a marshaled WS-thread event, before doing anything else with it.

**Why this specific hazard matters here:** uWS's own threading contract guarantees callbacks for a *single connection* are serialized on the loop thread (open → message(s) → close, never overlapping for that connection). Because `AsyncTask(GameThread, ...)` calls from a single producer thread are processed by the Task Graph's named-thread queue in the order they were enqueued (empirically reliable behavior of the engine's single-producer/single-named-thread case, though not something Epic documents as a hard contract — see Sources), the game thread will process `A`'s `message` task before `A`'s `close` task. That ordering protects against processing a message *after* its connection's close has already been handled. It does **not** protect against a different failure mode: if the game thread's queue is backed up, uWS could already have freed and reused connection `A`'s memory for a brand-new connection `C` (its `open` fires and gets enqueued) before the game thread has drained `A`'s `close` task. The queue still drains in order — `A`-close before `C`-open — so `ConnectedClients` never has a stale entry live at the wrong time, but this is a real invariant the fix depends on and is worth an explicit assertion or test rather than assuming.

### Pattern 3: Fire-and-forget for control-plane events, not the blocking busy-wait CallEndpoint already uses

**What:** `CallEndpoint`'s existing `RequiresGameThread()` path blocks the *calling* thread with a spin-wait on `FThreadSafeBool` because it must return an HTTP response body synchronously on that same call stack. Subscribe/unsubscribe processing has no such constraint — the WS protocol doesn't require a synchronous ack — so the new marshaling should be a plain, non-blocking `AsyncTask(GameThread, [...]{...})` with nothing waited on. Do not copy the busy-wait pattern here.

**When to use:** Any WS-thread callback that doesn't need to produce an immediate response on that same callback's stack (which is all of `open`/`close`/`message` in this plugin — WS pushes are async by nature).

**Why it matters:** uWS is single-threaded per loop — a blocking wait on the WS thread stalls *every* connection on that loop, not just the one being processed. `CallEndpoint`'s busy-wait is tolerable today because it's already scoped to `RequiresGameThread()` HTTP endpoints called from `HandleApiRequest`'s per-request WS-thread lambda (already an existing latency cost documented in `CONCERNS.md`'s performance section), but it should not become the template for the new subscribe/unsubscribe path, which is higher-frequency and has no need to block.

### Pattern 4: `Loop::defer()` for the outbound path (scoping decision, not strictly named by the milestone)

**What:** The uWS project's own maintainers state: *"the only function in the whole library which is thread-safe and can be used from any thread is `Loop::defer`"* — everything else, including `ws->send()`, requires being called from the thread that owns the `App`/`Loop`. `PushUpdatedData`'s current `Client->send()` calls happen on the push-loop thread (a third thread), which is unsafe under uWS's own contract independent of the `EndpointSubscribers` TMap race.

**When to use:** If this milestone's phase scope is extended to also fix outbound sends (recommended, since it's the same root cause), capture the `uWS::Loop*` once at server-start time (from inside the `Async(EAsyncExecution::Thread, ...)` lambda that constructs `app`), store it as a member, and wrap the actual `Client->send(...)` calls in `WSLoop->defer([...]{ ... })` when called from the game thread or push-pacing thread.

**Trade-off if descoped:** If the roadmap keeps this milestone strictly to `onData/onOpen/onClose` per PROJECT.md's Active list, `PushUpdatedData`'s direct `send()` remains an unresolved instance of the same defect class. Document this explicitly as a known residual risk rather than letting it look "fixed" once `EndpointSubscribers`/`ConnectedClients` are synchronized — synchronizing the map does not make the off-loop-thread `send()` call itself safe.

## Data Flow (thread-boundary-annotated)

### Inbound: Subscribe/Unsubscribe

```
Client sends WS text frame
   │ [uWS loop thread]
   ▼
wsBehavior.message lambda
   │  copy std::string_view → FString (MUST copy: string_view aliases
   │  a uWS-owned buffer invalidated once the callback returns)
   ▼
AsyncTask(ENamedThreads::GameThread, [WeakThis, ws, MessageCopy]{...})
   │ ═══════════════ THREAD BOUNDARY ═══════════════
   ▼ [game thread, next task-graph drain — bounded by ~1 frame]
Validate WeakThis.Get() != nullptr
Validate ConnectedClients.Contains(ws)
Parse JSON (FJsonSerializer::Deserialize)
ProcessClientRequest(ws, JsonRequest)
   → mutates EndpointSubscribers / triggers StartWebSocketPushDataLoop()
```

### Inbound: Connect / Disconnect

```
uWS loop thread: wsBehavior.open(ws)
   → copy nothing (no payload) → AsyncTask(GameThread, [WeakThis, ws]{
         Self->ConnectedClients.Add(ws); })

uWS loop thread: wsBehavior.close(ws, code, message)
   → copy `code` (POD, safe to capture by value) — do NOT capture `message`
     (a std::string_view) without copying it to std::string/FString first
   → AsyncTask(GameThread, [WeakThis, ws, code]{
         Self->ConnectedClients.Remove(ws);
         Self->OnClientDisconnected(ws, code, ...); })   // removes ws from EndpointSubscribers
```

### Outbound: Push loop (scoping decision — see Pattern 4)

```
Push-pacing thread: sleep(PushCycle) → AsyncTask(GameThread, [this]{ PushUpdatedData(); })
   │ [game thread]
   ▼
Iterate EndpointSubscribers (safe: only mutated on game thread now)
Call endpoint FunctionPtr, build JSON string per endpoint
   │ ═══════════════ THREAD BOUNDARY (if Pattern 4 adopted) ═══════════════
   ▼
WSLoop->defer([Clients = snapshot, Json]{
    for (ws : Clients) if (still valid) ws->send(Json, TEXT); })  // uWS loop thread
```

## Push-Loop Timing Options

The milestone's stated fix targets `onData/onOpen/onClose` and calls out `bHasRunningPushDataLoop` as one of the three races to eliminate — it does not require replacing the push loop's threading model outright. Two viable options, ordered by diff size:

**Option A — Minimal diff (recommended for this milestone):** Keep `StartWebSocketPushDataLoop`'s raw background thread purely as a 5-second pacer. Its only job becomes `AsyncTask(GameThread, [this]{ PushUpdatedData(); })` each cycle; all `EndpointSubscribers` reads and (if Pattern 4 adopted) `Loop::defer()`-wrapped sends happen inside that game-thread call. `bHasRunningPushDataLoop`'s start/stop reads still cross the pacer-thread/game-thread boundary, so it should remain an `FThreadSafeBool` (cheap, already a small, well-understood primitive) rather than requiring a full redesign.

**Option B — Replace the raw thread with `FTSTicker`:** Register a ticker (`FTSTicker::GetCoreTicker().AddTicker(...)`, interval = `PushCycle`) directly on the game thread, eliminating the third OS thread entirely. `FTSTicker` guarantees "never fires more often than the interval" but tolerates skew, which is acceptable for a 5-second monitoring cadence. This is architecturally cleaner (one fewer thread, `bHasRunningPushDataLoop` becomes single-threaded and can be a plain `bool`) but is a larger, more visible behavior change (loop timing semantics shift slightly) than the milestone's stated scope implies. Recommend flagging as a fast-follow, not bundling into this milestone unless the roadmap explicitly wants to retire the raw thread now.

## Anti-Patterns

### Anti-Pattern 1: Capturing `std::string_view` across the `AsyncTask` boundary

**What people do:** Capture uWS's `message` parameter (a `std::string_view`) by value in the `AsyncTask` lambda, assuming "by value" means it's safe.

**Why it's wrong:** A `string_view` doesn't own its data — it aliases a buffer uWS owns and reuses/frees once the callback returns. By the time the game-thread lambda runs (at least one frame later), the underlying bytes are undefined.

**Do this instead:** Convert to an owned `FString` (or `std::string`) *before* constructing the `AsyncTask` lambda, on the WS thread, synchronously within the callback — matching the existing `FString MessageContent = FString(message.data()).Left(message.size());` line already present in `OnMessageReceived` today (this exact conversion needs to move earlier, to the callback lambda itself, ahead of the AsyncTask hop, rather than happening inside `OnMessageReceived` after the hop).

### Anti-Pattern 2: Capturing raw `this` / raw `ws` and dereferencing without a liveness check

**What people do:** `AsyncTask(GameThread, [this, ws]{ this->EndpointSubscribers[...].Add(ws); })` with no guard.

**Why it's wrong:** `this` (the `AFicsitRemoteMonitoring` subsystem) can be torn down (`EndPlay`/level transition) between enqueue and execution; `ws` can reference a closed-and-recycled connection (see Pattern 2). Both are silent-corruption or crash risks that won't show up in casual testing — only under connect/disconnect churn or shutdown timing, exactly the conditions in the original bug reports.

**Do this instead:** `TWeakObjectPtr<AFicsitRemoteMonitoring>` for `this`; `ConnectedClients.Contains(ws)` before touching `ws`-keyed state.

### Anti-Pattern 3: Reusing `CallEndpoint`'s blocking busy-wait for non-blocking events

**What people do:** Copy the `FThreadSafeBool` + spin-wait pattern from `CallEndpoint` because it's the only existing precedent in the codebase for "wait for game thread."

**Why it's wrong:** It stalls the single uWS loop thread for every connection on the server, not just the one being processed, and there's no requirement to wait — WS subscribe/unsubscribe has no synchronous response contract.

**Do this instead:** Plain fire-and-forget `AsyncTask(GameThread, ...)` (Pattern 3).

### Anti-Pattern 4: Assuming synchronizing `EndpointSubscribers`/`ConnectedClients` also fixes `PushUpdatedData`'s outbound sends

**What people do:** Treat "all shared TMap/TSet access is now game-thread-only" as the complete fix.

**Why it's wrong:** `PushUpdatedData` calling `Client->send()` from the push-pacing thread is a *separate* uWS threading-contract violation (touching a socket from a thread that doesn't own its `Loop`), independent of whether the surrounding map access is synchronized.

**Do this instead:** Explicitly decide whether this milestone also wraps outbound sends in `Loop::defer()` (Pattern 4), and if not, document it as a known residual gap rather than an accidental oversight.

## Integration Points

| Boundary | Communication | Notes |
|----------|---------------|-------|
| uWS loop thread → Game thread | `AsyncTask(ENamedThreads::GameThread, ...)`, fire-and-forget | Existing codebase precedent for the *blocking* variant is `CallEndpoint`; new inbound-event marshaling should be non-blocking (Pattern 3) |
| Game thread → uWS loop thread | `uWS::Loop::defer(...)` | Only thread-safe uWS API callable from any thread; needed for outbound `send()` if Pattern 4 is adopted |
| Push-pacing thread → Game thread | `AsyncTask(ENamedThreads::GameThread, ...)`, fire-and-forget, on a 5s cadence | Alternative: retire this thread via `FTSTicker` (Option B) |
| `FWebSocketUserData::ClientID` | Currently declared, never assigned | If the roadmap later wants ABA-hazard hardening beyond this milestone (see below), assign a monotonically increasing ID in `wsBehavior.open` and consider keying `EndpointSubscribers`/`ConnectedClients` by ID instead of raw `ws*` — out of scope for this milestone per PROJECT.md's minimal-blast-radius approach, but worth recording as a follow-up |

## Suggested Build Order (roadmap input)

1. **Wrap all four WS-thread entry points** (`open`, `close`, `message`, POST `onData`) with copy-then-`AsyncTask(GameThread, ...)`, no behavior change yet beyond moving execution context. This establishes the boundary shape and must land first — later phases delete inline mutation code that currently runs synchronously inside these lambdas.
2. **Move all `ConnectedClients`/`EndpointSubscribers`/`ProcessClientRequest`/`OnClientDisconnected` logic to assume game-thread-only execution.** Add `check(IsInGameThread())` at the top of each as a defense-in-depth assertion (also self-documents the new invariant for future contributors). Depends on (1).
3. **Resolve `bHasRunningPushDataLoop`'s cross-thread race** by deciding between Option A (keep raw pacer thread, single `AsyncTask` hop per cycle) or Option B (`FTSTicker`, retire the thread). Can proceed in parallel with (2) since it touches a different code path, but both land in the same milestone since they share the same root state.
4. **Decide and execute the outbound-send scoping question** (Pattern 4 / Anti-Pattern 4) — either implement `Loop::defer()`-wrapped sends now, or explicitly record it as an out-of-scope residual risk in PROJECT.md. This should not be silently skipped.
5. *(Optional, likely out of scope for this milestone)* Assign and start using `FWebSocketUserData::ClientID`, migrating `EndpointSubscribers`/`ConnectedClients` from `ws*`-keyed to ID-keyed containers, to remove the pointer-recycling class of hazard at its root rather than mitigating it via the `Contains()` liveness check in Pattern 2.

## Sources

- [Common threading issues · uNetworking/uWebSockets · Discussion #1200](https://github.com/uNetworking/uWebSockets/discussions/1200) — MEDIUM confidence (maintainer/official-adjacent GitHub discussion, cross-checked against discussion #1050 below; describes the exact "socket from thread 1 can't be used on thread 2, `Loop::defer` is the only thread-safe entry point" contract this research relies on)
- [Subscription and Publish in a multi-threaded ws server · uNetworking/uWebSockets · Discussion #1050](https://github.com/uNetworking/uWebSockets/discussions/1050) — MEDIUM confidence (corroborates the `Loop::defer()` pattern for cross-thread publish/send)
- [Creating UObjects From Async Threads — voithos.io](https://voithos.io/articles/creating-uobjects-from-async-threads/) — LOW-MEDIUM confidence (community blog, but consistent with widely-repeated `TWeakObjectPtr` capture guidance across multiple independent sources)
- [AsyncTask Ruins Data Passed Into as Capture — Epic Developer Community Forums](https://forums.unrealengine.com/t/asynctask-ruins-data-passed-into-as-capture/521480) — LOW-MEDIUM confidence (official Epic forums, community-answered, corroborates capture/lifetime pitfalls)
- [FTSTicker::Tick — Unreal Engine 5.6/5.7/5.8 Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/Containers/FTSTicker/Tick) — HIGH confidence (official Epic API docs)
- [FOnlineAsyncTaskManager — Unreal Engine 5.7 Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/OnlineSubsystem/FOnlineAsyncTaskManager) — HIGH confidence for API shape (official docs); used here only as the source of the transferable "IO thread produces, game thread consumes" idiom, not as a literal pattern to replicate (judged over-engineered for this plugin's event volume)
- Direct source reading of `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` and `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (this repository, 2026-07-15) — HIGH confidence, this is the ground truth for "current state" claims in this document

---
*Architecture research for: UE5 plugin WebSocket thread-marshaling fix*
*Researched: 2026-07-15*
