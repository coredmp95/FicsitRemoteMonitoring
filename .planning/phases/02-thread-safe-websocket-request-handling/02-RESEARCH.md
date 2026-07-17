# Phase 2: Thread-Safe WebSocket Request Handling - Research

**Researched:** 2026-07-17
**Domain:** Cross-thread synchronization for a vendored uWebSockets (uWS) server embedded in an Unreal Engine 5 mod subsystem
**Confidence:** MEDIUM (architecture pattern HIGH — derived directly from vendored source; ordering guarantees MEDIUM — corroborated by web sources but not exhaustively proven against libusockets internals)

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Phase Boundary:** Make all concurrent WebSocket client activity (connect, subscribe, unsubscribe, disconnect, push updates) thread-safe: every mutation of the server's shared state happens on the game thread, and every outbound send is issued on the uWS loop thread — closing both the inbound and outbound halves of the uWebSockets thread-ownership violation. The approach is locked by the ROADMAP success criteria: marshal inbound uWS callbacks (`onOpen`/`onMessage`/`onClose`) to the game thread via `AsyncTask`, and wrap outbound `Client->send()` in `PushUpdatedData` with `Loop::defer()`. This phase fixes the existing bug; it does not add features or redesign the WebSocket protocol.

- **D-01 (Stability verification):** Prove stability with a **throwaway WS stress harness** — a script (node/python) that opens N concurrent clients looping connect → subscribe → unsubscribe → disconnect against the **live dedicated server's** uWS endpoint. Pass criterion: a sustained run (target ~5–10 min) with no crash and no leak of `EndpointSubscribers`/`ConnectedClients` entries (subscriber/client counts return to baseline after clients disconnect). The harness is a verification artifact, not a committed permanent test. Reuse the Phase 1 deploy targets.
- **D-02 (Observable client behavior after marshaling):** **Async handling is acceptable.** A one-frame delay and possible reordering between concurrently-arriving requests is acceptable — correctness of shared state is prioritized over byte-identical timing/ordering. Do not add an "optimistic ack before marshaling" path.
- **D-03 (Use-after-free rigor):** **Maximum defense.** Track `ws` validity (e.g. a live-`ws` registry / generation guard) and verify validity before dereferencing `ws` in every marshaled task and every send; drop stale references cleanly. A use-after-free is a server crash, which directly violates the project's core value.
- **D-04 (Marshaling scope):** **Strict SC scope + shutdown safety.** Marshal only `EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop`, and wrap the outbound sends. Include shutdown/`EndPlay` race safety as part of implementing the marshaling correctly. Do **not** extend to the `onData`→`CallEndpoint` **HTTP** request-dispatch path (already partly game-thread-marshaled at `FicsitRemoteMonitoring.cpp:927`) or a broader server-wide thread-safety audit.

### Claude's Discretion

- The concrete `ws`-validity mechanism (registry vs generation counter vs SML/uWS-provided handle), the exact `AsyncTask` named-thread and lambda-capture strategy, and the harness language/shape are implementation details for research/planning to choose, consistent with D-01..D-04.

### Deferred Ideas (OUT OF SCOPE)

- **Broader thread-safety hardening** of the `onData`→`CallEndpoint` HTTP request-dispatch path and a server-wide concurrency audit — intentionally out of Phase 2 scope (D-04). Candidate for a future phase if profiling/incidents warrant it.
- The `:7777` game Server-API `Frm` `bad_function` follow-up — unrelated to threading, not a Phase 2 item.
- **Per-variable `FCriticalSection` locks** as the threading fix — explicitly rejected project-wide (`REQUIREMENTS.md` Out of Scope table): root-cause `AsyncTask` marshaling was chosen instead; locks would patch symptoms, not the cause. Do not reintroduce locks anywhere in this phase's design.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| THRD-01 | Inbound WebSocket callbacks (`open`/`message`/`close`) are marshaled to the game thread via `AsyncTask`, eliminating unsynchronized-access races on `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop` | See "Architecture Patterns" (Pattern 1: Inbound Marshal), "Common Pitfalls" (ABA / pointer reuse, AsyncTask ordering), "Code Examples" |
| THRD-02 | Outbound WebSocket sends in `PushUpdatedData` are wrapped in `Loop::defer()`, closing the outbound half of the same thread-ownership violation | See "Architecture Patterns" (Pattern 2: Outbound Defer, Pattern 3: Loop-Thread-Owned Liveness Set), "Common Pitfalls" (captured Loop* must be the running loop's own instance) |
</phase_requirements>

## Summary

The bug this phase fixes is precisely documented in `.planning/codebase/CONCERNS.md` ("Threading Issues (Critical)") and confirmed by direct source inspection: three uWS behavior lambdas (`open` ~238, `close` ~227, `message`→`ProcessClientRequest` ~483–557) run on the **uWS I/O loop thread** and directly mutate `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop` — the same state also touched from the **game thread** (`BeginPlay`/`StopWebSocketServer`/`EndPlay`) and read/iterated from a **third, separate push-pacing thread** (`PushUpdatedData`, called from the `Async(EAsyncExecution::Thread, ...)` loop started in `StartWebSocketPushDataLoop`). `PushUpdatedData` additionally calls `Client->send()` directly from that third thread — a second thread-ownership violation, since uWS sockets may only be operated on from the loop thread that owns them.

Two independent facts from the vendored uWS source (`Source/ThirdParty/uWebSockets/WebSocketContext.h:254-281`, `Loop.h:169-178`) shape the correct design: (1) uWS **guarantees** a `WebSocket*` — and its per-socket user data — stays valid from `open` until the moment its own `close` callback runs (the `closeHandler` fires *before* `webSocketData->~WebSocketData()` is destructed); (2) `Loop::defer()` is the **only** uWS API safe to call from any thread, and it must be called on the specific `uWS::Loop*` instance that owns the running loop (obtained once, inside the loop thread, via `uWS::Loop::get()` — calling `Loop::get()` from a *different* thread returns a *different*, unrelated thread-local loop).

These facts motivate a **two-registry split**: (a) a game-thread-owned registry (`ConnectedClients`, `EndpointSubscribers`, `bHasRunningPushDataLoop`) mutated exclusively inside `AsyncTask(ENamedThreads::GameThread, ...)` lambdas fed by the inbound callbacks — this satisfies THRD-01; and (b) all outbound `send()` calls executed only inside `Loop::defer()` callbacks that run back on the captured loop thread — this satisfies THRD-02. Because a raw `ws*` must never be dereferenced outside the thread that currently owns it, D-03's "maximum defense" is implemented by **reusing the already-existing `FWebSocketUserData::ClientID` field as a per-connection generation tag**, minted once in `open` (loop thread, ws provably valid) and carried by value (never by pointer indirection) through every `AsyncTask`/`Loop::defer` lambda, checked against the authoritative game-thread map before any mutation or send is allowed to proceed.

**Primary recommendation:** Marshal all three inbound uWS behavior lambdas to the game thread via `AsyncTask`, capturing `TWeakObjectPtr<AFicsitRemoteMonitoring>` (not raw `this`) plus `(ws, ClientID)` by value; wrap `PushUpdatedData`'s sends in `Loop::defer()` using a `uWS::Loop*` captured once at server-start time on the loop thread; verify with a Node.js built-in-`WebSocket` (no npm install needed) stress harness against the live dedicated server per D-01.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Shared state ownership (`EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop`) | Game Thread (UE actor/subsystem tier) | — | These are `AFicsitRemoteMonitoring` member fields read by `PushUpdatedData` and mutated by connection lifecycle events; UE's single-threaded gameplay invariant makes the game thread the only safe owner without introducing locks (locks are explicitly rejected project-wide). |
| Inbound connection lifecycle (open/message/close) | uWS I/O Loop Thread (event source) → marshaled to Game Thread (mutation) | — | uWS delivers these events on its own loop thread; the *event* originates there, but the *mutation* of shared state must be marshaled off it. |
| Outbound push sends | uWS I/O Loop Thread (socket ownership) | Push-Pacing Thread (data gathering/pacing only) | uWS sockets are single-thread-affine; only the loop thread may call `send()`/`close()` on a `uWS::WebSocket*`. The pacing thread's job is timing + orchestration, not socket I/O. |
| Stress/load verification harness | External process (Node.js, off-plugin) | — | D-01 explicitly scopes this as a throwaway external client, not in-engine code — it belongs outside the Tier map entirely (a test client, not a server tier). |

## Standard Stack

### Core

No new external dependencies are introduced to the C++ plugin — this phase is a pure concurrency-correctness fix using primitives already vendored/available in the codebase.

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| uWebSockets (vendored) | already in `Source/ThirdParty/uWebSockets/` (headers only, no version file found — treat as pinned to what's vendored) | `uWS::Loop::defer()` for outbound cross-thread sends | Already the project's WebSocket implementation; `defer()` is uWS's own documented mechanism for this exact problem — no alternative library needed. [VERIFIED: vendored uWebSockets source, `Loop.h:169-178`] |
| Unreal Engine `Async/AsyncTask.h` | UE5 (bundled with engine, no separate install) | `AsyncTask(ENamedThreads::GameThread, ...)` for inbound marshaling | Already the project's chosen cross-thread mechanism (used at `FicsitRemoteMonitoring.cpp:192` and `:927`); consistent with the project's explicit rejection of `FCriticalSection` locks. [VERIFIED: existing codebase usage] |

### Supporting

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Node.js built-in global `WebSocket` (undici-based client) | Node **v24.15.0** confirmed installed on this dev machine [VERIFIED: `node --version` + `node -e "console.log(typeof WebSocket)"` → `function`] | D-01 stress harness — connect/subscribe/unsubscribe/disconnect loop against the live dedicated server | Preferred over the `ws` npm package: **zero `npm install` required**, avoids adding any dependency (even a throwaway devDependency) to satisfy the project's "no new external dependencies" spirit as closely as possible for a verification-only artifact. Node 21+ ships a spec-compliant global `WebSocket`; confirmed present and callable on this machine's Node 24. |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Node built-in `WebSocket` for the harness | npm `ws` package (`ws@8.21.1`, 211M weekly downloads, official `websockets/ws` GitHub org) | `ws` gives finer control (custom headers, per-message deflate options, binary framing helpers) but requires `npm install` for a throwaway script; package-legitimacy check flagged it `SUS` on a naive "published 3 days ago" heuristic (a routine patch release of a 10+-year-old, extremely well-established package — see Package Legitimacy Audit below). Not needed: FRM's WS `open` handler performs no auth/header check, so the built-in client's simpler API is sufficient. |
| Hand-rolled `EndpointSubscribers`/`ConnectedClients` tracking (current design, being fixed) | uWS native pub/sub (`ws->subscribe(topic)`, `app.publish(topic, msg, opCode)`, `TopicTree.h`) | uWS ships a built-in, loop-managed subscriber-set mechanism that would eliminate manual `TMap`/`TSet` tracking entirely and automatically drops closed sockets from topics (`WebSocketContext.h:262-270`, "Make sure to unsubscribe from any pub/sub node at exit"). **Not adopted this phase**: the ROADMAP/REQUIREMENTS/CONTEXT explicitly lock the fix to "marshal via `AsyncTask`" + "wrap sends in `Loop::defer()`" using the *existing* data structures — switching to native pub/sub would be a protocol/architecture redesign, which D-04 explicitly excludes ("does not add features or redesign the WebSocket protocol"). Worth flagging as a candidate for a future phase if `EndpointSubscribers` bookkeeping proves to be a recurring source of bugs. Also note: `app.publish()` itself is **not** documented as cross-thread-safe independent of `defer()` — calling it from another thread would need the same `Loop::defer()` wrapper, so it would not eliminate the core marshaling work anyway. |

**Installation:** None required for the C++ plugin (no new build dependency). For the throwaway harness:
```bash
# No install needed — Node 24's built-in WebSocket is used directly:
node build/tools/ws-stress-harness.mjs
```

**Version verification:** N/A for the plugin (no new packages). Node.js version confirmed via `node --version` → `v24.15.0` on this dev machine [VERIFIED: local shell].

## Package Legitimacy Audit

> Required whenever a phase installs external packages. This phase's **primary recommendation avoids installing any package** (Node's built-in `WebSocket` is used for the harness). The table below documents the alternative that was considered and rejected, for completeness/audit trail — it is NOT part of the planned implementation.

| Package | Registry | Age | Downloads | Source Repo | Verdict | Disposition |
|---------|----------|-----|-----------|-------------|---------|-------------|
| `ws` | npm | latest version (8.21.1) published 3 days before this research date; package itself is 10+ years old | 211,088,859/week | github.com/websockets/ws | `SUS` (heuristic: "too-new" triggered by recency of the *latest patch release*, not the package's actual age) | **REMOVED from plan** — not needed; Node's built-in `WebSocket` global satisfies the harness requirement with zero install. |

**Packages removed due to `[SLOP]` verdict:** none.
**Packages flagged as suspicious `[SUS]`:** `ws` — flagged only by the automated "too-new" heuristic checking latest-publish recency; manual review confirms it is an extremely well-established, actively-maintained package (211M weekly downloads, official `websockets` GitHub org, no postinstall script). Not used in the recommended design; if the planner later decides `ws` is needed after all (e.g. built-in `WebSocket` proves insufficient for some harness requirement), gate its install behind a `checkpoint:human-verify` task per protocol.

*No packages are recommended for installation into the C++ plugin itself in this phase.*

## Architecture Patterns

### System Architecture Diagram

```
                         ┌─────────────────────────────────────────────┐
                         │              GAME THREAD                     │
                         │  (sole owner/mutator of shared state)        │
                         │                                               │
                         │  EndpointSubscribers : TMap<Endpoint,         │
                         │                          TSet<ws*>>           │
                         │  ConnectedClients     : TSet<ws*>             │
                         │  ClientGenerations     : TMap<ws*, int32>     │
                         │  bHasRunningPushDataLoop : bool                │
                         └───────────────┬───────────────────────────────┘
                                         │ AsyncTask(GameThread, ...)
                                         │ captures TWeakObjectPtr<this>
                                         │ + (ws, ClientID) by value
                        ┌────────────────┴─────────────────┐
                        │                                    │
             (A) INBOUND MARSHAL                  (C) DATA-GATHER HOP (existing)
                        │                                    │
        ┌───────────────▼───────────────┐        ┌──────────▼──────────────┐
        │      uWS I/O LOOP THREAD        │        │  PUSH-PACING THREAD      │
        │  (single-threaded, owns all     │        │  (Async(Thread) loop,    │
        │   uWS sockets)                  │        │   sleeps PushCycle sec)  │
        │                                  │        │                          │
        │  wsBehavior.open  → mint         │        │  PushUpdatedData():      │
        │    ClientID, AsyncTask(GT)       │        │   1. hop to GameThread   │
        │  wsBehavior.message → parse,     │        │      to snapshot         │
        │    AsyncTask(GT) w/ subscribe    │        │      {Endpoint, ws,      │
        │    /unsubscribe payload          │        │       ClientID, JSON}    │
        │  wsBehavior.close → AsyncTask(GT)│        │   2. for each snapshot   │
        │    w/ removal                    │        │      entry: AppLoop->    │
        │                                  │        │      defer([ws,ClientID, │
        │  ◄── Loop::defer(cb) ────────────┼────────┼──────payload]{ ... })    │
        │      (cb runs HERE, on this      │        │                          │
        │       thread, at next wakeup)    │        └──────────────────────────┘
        │                                  │
        │  (B) OUTBOUND DEFER:             │
        │  inside deferred cb: re-check    │
        │  ws still in loop-thread-local   │
        │  "open sockets" bookkeeping      │
        │  before calling ws->send()       │
        └──────────────────────────────────┘
```

A reader tracing the primary "push an update to a subscribed client" path: **push-pacing thread times out → hops to game thread to read `EndpointSubscribers` + build JSON (existing `CallEndpoint`/`HandleEndpoint` machinery) → snapshots `(ws, ClientID)` pairs while still on the game thread → calls `Loop::defer()` per client → uWS loop thread executes the deferred lambda → validates → calls `ws->send()`.** The "connect a new client" path: **uWS loop thread's `open` callback fires → mints `ClientID` into `ws->getUserData()` → `AsyncTask(GameThread)` enqueues the registration → game thread adds to `ConnectedClients`/`ClientGenerations`.**

### Recommended Project Structure

No new directories — all changes are localized to the two existing files:
```
Source/FicsitRemoteMonitoring/
├── Public/FicsitRemoteMonitoring.h      # add ClientGenerations map (or fold into a struct);
│                                         # reuse existing FWebSocketUserData::ClientID field
├── Private/FicsitRemoteMonitoring.cpp   # rework wsBehavior.open/close/message lambdas,
│                                         # StartWebSocketServer (capture uWS::Loop*),
│                                         # PushUpdatedData (snapshot + defer)
build/
└── tools/                               # NEW (if not present) — throwaway D-01 harness lives here,
    └── ws-stress-harness.mjs            # not part of the plugin build, verification-only
```

### Pattern 1: Inbound Marshal (satisfies THRD-01)

**What:** Every uWS behavior lambda that currently mutates `EndpointSubscribers`, `ConnectedClients`, or `bHasRunningPushDataLoop` directly is rewritten to (a) do the minimum safe work synchronously on the loop thread — reading `ws->getUserData()` and parsing the incoming message, both of which are safe *only* within the callback's own stack frame per uWS's open→close validity guarantee — then (b) capture the extracted plain values (not `ws` for later dereference beyond identity comparison) into an `AsyncTask(ENamedThreads::GameThread, ...)` lambda that performs the actual `TMap`/`TSet` mutation.

**When to use:** Any of the three named shared structures need to change as a result of a WS lifecycle event (open/message/close).

**Example (illustrative pattern, not final code — pointer used only as an opaque identity key, generation-checked before use):**
```cpp
// Source: derived from vendored uWebSockets guarantee (WebSocketContext.h:254-281:
// "closeHandler fires before webSocketData->~WebSocketData()") + existing codebase
// AsyncTask(GameThread) idiom (FicsitRemoteMonitoring.cpp:192, :927)

wsBehavior.open = [this](uWS::WebSocket<false, true, FWebSocketUserData>* ws)
{
    // Safe here: ws is guaranteed valid inside its own open callback.
    const int32 NewClientID = NextClientIDCounter++;      // loop-thread-only counter, no lock needed
    ws->getUserData()->ClientID = NewClientID;

    TWeakObjectPtr<AFicsitRemoteMonitoring> WeakThis(this);
    AsyncTask(ENamedThreads::GameThread, [WeakThis, ws, NewClientID]()
    {
        AFicsitRemoteMonitoring* Self = WeakThis.Get();
        if (!Self || Self->bShouldStop) return;   // shutdown/teardown race guard (D-04)

        Self->ConnectedClients.Add(ws);
        Self->ClientGenerations.Add(ws, NewClientID);  // ws used only as an opaque map key here
    });
};
```

### Pattern 2: Outbound Defer (satisfies THRD-02)

**What:** `PushUpdatedData` must never call `Client->send()` directly. Instead, capture the `uWS::Loop*` for the running loop **once**, at the moment the loop thread itself is executing (inside `StartWebSocketServer`'s `Async(EAsyncExecution::Thread, [this]{ ... })` lambda, before or after `app.run()` starts — call `uWS::Loop::get()` from *inside that thread*), store it as a member (e.g. `uWS::Loop* CapturedLoop`), and use `CapturedLoop->defer(...)` from the push-pacing thread.

**When to use:** Any code path outside the loop thread that needs to call `send()`/`close()`/other socket-owning uWS methods on a `uWS::WebSocket*`.

**Critical pitfall:** `uWS::Loop::get()` is **thread-local** — calling it from the push-pacing thread (instead of using a captured pointer obtained on the loop thread) silently returns a *different*, unrelated loop object, and `defer()` on it would never run the callback on the socket-owning thread. [VERIFIED: vendored uWebSockets source, `Loop.h:103-125` — `getLazyLoop()` is `static thread_local`]

```cpp
// Source: derived from vendored uWebSockets Loop.h:111-125 ("Lazily initializes a
// per-thread loop") + Loop.h:169-178 (defer() signature/semantics)

// Captured once, on the loop thread, during StartWebSocketServer:
WebServer = Async(EAsyncExecution::Thread, [this]() {
    auto app = uWS::App();
    CapturedLoop = uWS::Loop::get();   // MUST be called from this thread
    // ... register wsBehavior, app.listen(...), app.run() ...
});

// Later, from the push-pacing thread (PushUpdatedData), per client:
if (CapturedLoop)
{
    CapturedLoop->defer([ws, CapturedClientID, PayloadCopy]() {
        // Now executing ON the loop thread. Re-validate before touching ws.
        if (/* ws still present in loop-thread-local "open sockets" bookkeeping
               AND its userdata ClientID still matches CapturedClientID */)
        {
            ws->send(PayloadCopy.c_str(), uWS::OpCode::TEXT);
        }
    });
}
```

### Pattern 3: Loop-Thread-Owned Liveness Set (D-03 "maximum defense" for the send path)

**What:** Because a deferred send callback executes on the loop thread but may run *after* the corresponding client has already disconnected (and uWS may reuse the freed connection's memory for a brand-new client — the classic ABA hazard), the deferred callback must not dereference `ws` on trust alone. Maintain a second, **loop-thread-only** bookkeeping set (touched exclusively from `open`/`close` and from inside `defer()` callbacks — never from the game thread, never needing a lock since it's single-thread-confined) that tracks which `ws*` pointers currently correspond to an open connection **and** their current `ClientID`. The deferred send lambda checks this set before calling `ws->send()`.

**When to use:** Every `Loop::defer()`-based send, to close the residual "close-then-reuse-then-stale-defer-fires" race that the open→close validity guarantee alone does not cover (that guarantee only protects dereferences made *before* close; a deferred callback can easily be scheduled before close and execute after it).

**Rationale for reusing `FWebSocketUserData::ClientID` as the generation tag:** it already exists in the codebase (`FicsitRemoteMonitoring.h:20-24`), requires no new struct field, is written exactly once per connection (in `open`, on the loop thread, when `ws` is provably fresh/valid), and is cheap to compare by value everywhere it's captured — no pointer chasing needed to validate identity.

### Anti-Patterns to Avoid

- **Calling `uWS::Loop::get()` from any thread other than the one running `app.run()`:** returns an unrelated thread-local loop; `defer()` on it will not reach the socket-owning thread. Capture the loop pointer once, at the source.
- **Dereferencing `ws` (calling any method on it, including `getUserData()`) from the game thread or the push-pacing thread:** only the loop thread may safely touch the object pointed to by `ws*`; everywhere else, `ws*` must be treated as an opaque, non-dereferenceable key.
- **Reintroducing `FCriticalSection`/locks around `EndpointSubscribers`/`ConnectedClients`:** explicitly rejected by the project (`REQUIREMENTS.md` Out of Scope table) — the chosen fix is ownership-confinement (marshal to a single thread), not mutual exclusion.
- **Assuming `AsyncTask(GameThread)` submissions from the same producer thread execute in strict FIFO order without defense:** empirically reliable but not formally documented for this codebase (see `STATE.md` Phase 2 blocker) — always re-validate against the authoritative `ClientGenerations` map inside the marshaled lambda rather than assuming submission order alone guarantees correctness.
- **Treating the HTTP POST `res->onData(...)` handler (`FicsitRemoteMonitoring.cpp:319`) as in-scope:** it shares the word "onData" with THRD-01's phrasing but is a *different* code path (`app.post("/*", ...)` → `CallEndpoint`), explicitly excluded by D-04. Only the **WebSocket** `message` behavior lambda (~234) is in scope.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Cross-thread mutual exclusion for `EndpointSubscribers`/`ConnectedClients`/`bHasRunningPushDataLoop` | A new `FCriticalSection`-protected wrapper type | `AsyncTask(ENamedThreads::GameThread, ...)` ownership confinement | Explicitly rejected approach project-wide; also the codebase already has this exact pattern in two places to imitate (`FicsitRemoteMonitoring.cpp:192`, `:927`). |
| Cross-thread WebSocket sends | A hand-rolled thread-safe outbound message queue drained by the loop thread via polling | `uWS::Loop::defer()` | uWS ships this exact primitive for this exact problem; it is documented as the *only* thread-safe entry point in the library. [CITED: uWebSockets GitHub discussions/READMORE guidance corroborating the vendored `Loop.h` source] |
| Per-client message broadcast/subscription bookkeeping (if this were greenfield) | N/A — out of scope this phase | uWS native pub/sub (`subscribe`/`publish`, `TopicTree.h`) | Noted as a "Don't Hand-Roll" candidate for a *future* phase, not this one — D-04 forbids protocol redesign here. Listed for the planner's awareness only. |

**Key insight:** every piece of this fix is already present somewhere in the codebase or the vendored library — this phase applies existing, proven primitives (`AsyncTask`, `Loop::defer`, `FWebSocketUserData::ClientID`) consistently to the three named structures and the one outbound send site, rather than inventing new synchronization machinery.

## Common Pitfalls

### Pitfall 1: ABA / pointer-reuse across the close→reopen boundary
**What goes wrong:** A `uWS::WebSocket*` freed after `close()` can be reused by uWS for a brand-new connection. A stale marshaled task or deferred send holding the old pointer value can silently operate on — or corrupt state belonging to — the *new* client.
**Why it happens:** `ws*` is a raw pointer into a pooled allocation; uWS's only lifetime guarantee is "valid from open to its own close," which does not protect against a *later* task racing a *subsequent* reuse of that same address.
**How to avoid:** Never trust `ws*` alone as an identity key across an async boundary. Always pair it with the `ClientID` generation tag minted in `open`, and validate the pair against the authoritative registry (game-thread `ClientGenerations` for mutations; loop-thread-local liveness set for sends) before acting.
**Warning signs:** Corrupted/unexpected entries in `EndpointSubscribers`, a client receiving another client's push data, or a crash inside `send()`/`getUserData()` under the D-01 stress harness's rapid connect/disconnect churn.

### Pitfall 2: `AsyncTask(GameThread)` ordering is not formally guaranteed
**What goes wrong:** Code that assumes marshaled tasks execute in the exact order the loop thread submitted them (e.g., "open's Add always runs before a later message's mutation for the same client") may be wrong under load.
**Why it happens:** This is a pre-existing project blocker, not new research: `.planning/STATE.md` already records: *"uWS per-connection callback ordering guarantee under AsyncTask is empirically reliable but not formally documented — verify during Phase 2 planning, or add a defensive `ConnectedClients.Contains(ws)` re-check rather than assuming FIFO ordering holds under load."*
**How to avoid:** Design every marshaled lambda to be self-validating (check `ClientGenerations`/`ConnectedClients` membership + generation match) rather than relying on submission order for correctness. This is the same generation-tag mechanism D-03 already requires, so no extra work — just don't skip the check because "it should already be in order."
**Warning signs:** Intermittent failures only under concurrent rapid connect/disconnect, not under single-client manual testing — exactly what the D-01 harness is designed to surface.

### Pitfall 3: `PushUpdatedData`'s own `EndpointSubscribers` iteration is itself a shared-state read off the game thread
**What goes wrong:** Even after inbound mutations are marshaled to the game thread, `PushUpdatedData` (running on the push-pacing thread) directly iterating `EndpointSubscribers`/reading `Elem.Value` is a concurrent *read* against the game thread's *writes* — a data race, just on the read side instead of the write side.
**Why it happens:** THRD-01/THRD-02's success criteria describe the *mutation* and *send* halves explicitly, but the *read* that drives `PushUpdatedData`'s client list is a third access pattern that isn't named as its own bullet — easy to overlook.
**How to avoid:** The snapshot of `{Endpoint, ws, ClientID}` tuples that `PushUpdatedData` needs before it can call `Loop::defer()` must itself be taken **on the game thread** (e.g., inside the same `AsyncTask(GameThread)` hop that `HandleEndpoint`/`CallEndpoint` already performs for `bRequireGameThread` endpoints — extend that existing hop to also copy out the subscriber list, rather than reading `EndpointSubscribers` from the push-pacing thread before or after that hop).
**Warning signs:** Heap corruption or crashes in `PushUpdatedData`'s `for (auto& Elem : EndpointSubscribers)` loop specifically during concurrent subscribe/unsubscribe activity, even after the three named structures are "fixed" on the write side.

### Pitfall 4: Shutdown/`EndPlay` race — `WebServer.Reset()` does not join the loop thread
**What goes wrong:** `StopWebSocketServer()` (`FicsitRemoteMonitoring.cpp:129-156`) sets `bShouldStop = true`, calls `WebServer.Reset()` (which drops the `TFuture` handle but does **not** block until the `Async(EAsyncExecution::Thread, ...)` lambda's `app.run()` actually returns), then synchronously iterates `ConnectedClients` calling `ConnectedClient->close()` **from the game thread** — itself a cross-thread call into uWS socket-owning code, the same category of violation as the outbound `send()` bug this phase fixes, just not named in the SC bullets.
**Why it happens:** `TFuture::Reset()` is a handle-drop, not a join; the loop thread may still be alive and processing `Loop::defer()`-queued callbacks (including in-flight `PushUpdatedData` sends) after `StopWebSocketServer` returns on the game thread.
**How to avoid:** At minimum, every marshaled `AsyncTask(GameThread)` lambda and every `Loop::defer()` callback must check `bShouldStop`/`WeakThis.IsValid()` before acting (already required by D-04's shutdown-safety clause). Flag the `ConnectedClient->close()` loop in `StopWebSocketServer` as an **open question** for the planner (see below) — D-04's strict-scope language centers on the 3 named structures + `PushUpdatedData` sends, but "shutdown/EndPlay race safety" is explicitly called in-scope, and this call site is the same bug class.
**Warning signs:** Crash-on-shutdown or crash-on-map-transition specifically (not during steady-state operation) — worth a dedicated harness pass that stops/restarts the server while clients are connected, if time allows within D-01's scope.

### Pitfall 5: Confusing the WebSocket `message` callback with the HTTP `onData` callback
**What goes wrong:** THRD-01's requirement text says "`onData`/`onOpen`/`onClose`," but the actual WebSocket behavior struct in this codebase names its handlers `open`/`message`/`close` (`wsBehavior.open`, `wsBehavior.message`, `wsBehavior.close`); a **separate**, unrelated `res->onData(...)` handler exists for the HTTP POST body (`FicsitRemoteMonitoring.cpp:319`), which routes to `CallEndpoint` and is explicitly out of scope (D-04).
**Why it happens:** Naming overlap between uWS's HTTP response streaming API (`onData`) and the generic phrasing used in the requirement.
**How to avoid:** Confirm the plan's task list references `wsBehavior.open`/`wsBehavior.message`/`wsBehavior.close` (lines ~227-242, ~483-557) and explicitly excludes the `app.post("/*", ...)` → `res->onData(...)` → `CallEndpoint` path (line ~314-360).

## Code Examples

Verified patterns derived from the vendored source shipped in this repository:

### uWS's open→close validity guarantee (governs where `ws->getUserData()` may safely be read)
```cpp
// Source: Source/ThirdParty/uWebSockets/WebSocketContext.h:254-281 (vendored, read directly)
us_socket_context_on_close(SSL, getSocketContext(), [](auto *s, int code, void *reason) {
    WebSocketData *webSocketData = (WebSocketData *) (us_socket_ext(SSL, s));
    if (!webSocketData->isShuttingDown) {
        // ... subscription cleanup ...
        if (webSocketContextData->closeHandler) {
            // Our wsBehavior.close lambda runs HERE — ws and its userdata are
            // still valid at this exact point.
            webSocketContextData->closeHandler((WebSocket<SSL, isServer, USERDATA> *) s, 1006, {(char *) reason, (size_t) code});
        }
    }
    // Userdata is destructed AFTER the close handler returns — never before.
    webSocketData->~WebSocketData();
    return s;
});
```

### `Loop::defer()` signature and thread-safety contract
```cpp
// Source: Source/ThirdParty/uWebSockets/Loop.h:169-178 (vendored, read directly)
/* Defer this callback on Loop's thread of execution */
void defer(MoveOnlyFunction<void()> &&cb) {
    LoopData *loopData = (LoopData *) us_loop_ext((us_loop_t *) this);
    loopData->deferMutex.lock();
    loopData->deferQueues[loopData->currentDeferQueue].emplace_back(std::move(cb));
    loopData->deferMutex.unlock();
    us_wakeup_loop((us_loop_t *) this);   // wakes the loop thread to drain the queue
}
```
Note the internal `deferMutex` — `defer()` itself is safe to call concurrently from multiple threads; it is the *only* such method on `Loop`.

### `uWS::Loop::get()` is thread-local — must be captured on the loop thread
```cpp
// Source: Source/ThirdParty/uWebSockets/Loop.h:103-125 (vendored, read directly)
static LoopCleaner &getLazyLoop() {
    static thread_local LoopCleaner lazyLoop;   // <-- thread_local: a DIFFERENT
    return lazyLoop;                             //     instance per calling thread
}
static Loop *get(void *existingNativeLoop = nullptr) {
    if (!getLazyLoop().loop) { /* create for THIS thread */ }
    return getLazyLoop().loop;
}
```

### Existing project idiom for game-thread marshaling with a blocking wait (for contrast — do NOT copy the blocking-wait part per D-02)
```cpp
// Source: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:924-939 (existing code, read directly)
if ((EndpointInfo.bRequireGameThread || IsGarbageCollecting()) && !IsInGameThread()) {
    FThreadSafeBool bAllocationComplete = false;
    AsyncTask(ENamedThreads::GameThread, [&EndpointInfo, WorldContext, RequestData, &JsonArray, &bAllocationComplete, &ErrorCode, &bSuccess]() {
        // ... mutation ...
        bAllocationComplete = true;
    });
    while (!bAllocationComplete) {           // <-- busy-wait/spin: acceptable here because
        FPlatformProcess::Sleep(0.0001f);    //     the CALLING thread needs the RESULT synchronously.
    }
}
```
**Why not to reuse the spin-wait for THRD-01/THRD-02:** D-02 explicitly accepts async, non-blocking handling for inbound WS events — a one-frame delay is fine, and the uWS loop thread must **not** block waiting on the game thread (that would stall all other clients' I/O on this single-threaded loop). Use fire-and-forget `AsyncTask` (no spin-wait) for the inbound marshal; the existing spin-wait pattern is specific to `CallEndpoint`'s synchronous request/response contract and does not apply here.

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| Direct mutation of `EndpointSubscribers`/`ConnectedClients`/`bHasRunningPushDataLoop` from the uWS loop thread (current codebase state) | `AsyncTask(GameThread)`-marshaled mutation, game-thread-owned registries | This phase | Eliminates the documented "Critical" threading race in `.planning/codebase/CONCERNS.md`; no behavior change to the API surface, only internal synchronization. |
| Direct `Client->send()` from the push-pacing thread | `Loop::defer()`-wrapped sends executed on the loop thread | This phase | Closes the second (outbound) half of the same uWS thread-ownership violation; push timing becomes eventually-consistent (deferred by up to one loop wakeup) rather than immediate, which D-02 accepts. |

**Deprecated/outdated:** N/A — no external API or library version changes; this is an internal synchronization fix only.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | `AsyncTask(ENamedThreads::GameThread, ...)` submissions from a single producer thread (the uWS loop thread) preserve FIFO execution order on the game thread | Common Pitfalls #2 | If false, the generation-tag re-validation (already mandated by D-03) is the actual safety net, not FIFO ordering — so the design is defensive either way, but planner should not additionally rely on ordering for anything not covered by the generation check. This is already flagged as an existing project blocker in `STATE.md`, not a new risk introduced here. |
| A2 | The WS `open` behavior lambda's `open` event fires strictly before any `message` event for the same connection (standard WebSocket/uWS lifecycle assumption, not independently verified against libusockets internals this session) | Architecture Patterns (Pattern 1), Code Examples | If violated, a `message` event could arrive for a `ws*` whose `ClientID` was never minted; defensive code should treat "no `ClientGenerations` entry yet" as a valid (ignorable/queue-once) state rather than assuming it can't happen. |
| A3 | `PushUpdatedData`'s per-endpoint JSON generation already game-thread-hops for all endpoints that matter for push (via `EndpointInfo.bRequireGameThread` in `CallEndpoint`) — not independently verified that *every* pushed endpoint sets this flag | Common Pitfalls #3 | If some pushed endpoints do NOT require the game thread, the subscriber-list snapshot still needs its own explicit game-thread hop regardless — Pitfall 3's guidance to "extend the existing hop" would need to become "add a hop" for those endpoints. Planner should verify actual `bRequireGameThread` flags on subscribable endpoints before assuming the hop is already universal. |
| A4 | uWS's close-then-possible-pointer-reuse behavior (freed connection memory reused for a new connection) is a real hazard on the vendored version in this repo, not just a theoretical uWS-in-general concern | Common Pitfalls #1, Pattern 3 | Low risk either way: the generation-tag defense costs little to implement and is required by D-03 regardless of whether reuse is provably possible on this exact vendored version — treating it as possible is the conservative/correct default. |

**If this table is empty:** N/A — see entries above; all are LOW-to-MEDIUM risk and the recommended design is defensive against each even if the underlying assumption turns out to be overly cautious.

## Open Questions

1. **Does `StopWebSocketServer`'s `ConnectedClient->close()` loop (called from the game thread) also need `Loop::defer()` wrapping?**
   - What we know: It's the same category of thread-ownership violation as the outbound `send()` bug (calling a uWS socket method from off the loop thread), and D-04 explicitly includes "shutdown/EndPlay race safety" as in-scope.
   - What's unclear: Whether the SC's strict wording ("outbound sends in `PushUpdatedData`") is meant to cover this separate call site, or whether it's acceptable to defer this specific fix given `StopWebSocketServer` also sets `bShouldStop`/closes the listener first (reducing but not eliminating the actual risk window).
   - Recommendation: Planner should decide explicitly (and document the decision) rather than silently leaving it as pre-existing behavior; the fix (wrap the `close()` loop in `Loop::defer()` too, guarded by the same `bShouldStop` check) is small and consistent with the rest of the phase's pattern.

2. **Exact behavior of `bShouldStop`/`WebServer.Reset()` relative to in-flight `Loop::defer()` callbacks during shutdown**
   - What we know: `WebServer.Reset()` drops the `TFuture` handle without joining; `app.run()` on the loop thread keeps running until uWS itself decides to stop (listener closed + sockets closed).
   - What's unclear: Whether a `Loop::defer()` callback queued just before shutdown is guaranteed to either run-to-completion or never-run (vs. running against a torn-down `AFicsitRemoteMonitoring`) — not verified against libusockets' internal event-loop teardown sequence this session.
   - Recommendation: Every deferred callback should independently check `WeakThis.IsValid() && !bShouldStop`-equivalent state (for the loop-thread-local liveness set, this can just be "is this `ws*` still in our loop-thread-local open set") before touching anything — treat shutdown as just another case of "the client generation is stale," which the existing defense already handles.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Node.js | D-01 stress harness | ✓ | v24.15.0 [VERIFIED: `node --version`] | — |
| Node.js global `WebSocket` client | D-01 stress harness | ✓ | Built into Node 24, confirmed callable [VERIFIED: `node -e "console.log(typeof WebSocket)"` → `function`] | npm `ws@8.21.1` package (flagged `SUS` by legitimacy heuristic on recency alone; not needed) |
| Python 3 | Alternative harness language (not used — Node preferred) | ✓ | 3.14.4 [VERIFIED: `python3 --version`] | pip3 **not** installed on this machine [VERIFIED: `which pip3` → not found] — if a Python harness were chosen instead, `pip install websockets` would first require installing pip; Node avoids this entirely |
| Live dedicated Satisfactory server (deployed FRM build) | D-01 stress harness target; the harness runs against the live server, not a mock | Depends on Phase 1 deploy state at execution time — not verified this session (research phase, not execution) | — | Re-run `build/RUNBOOK.md` Steps 3-6 (compile → package → deploy → start server with `uWS.Autostart=1`) before running the harness |

**Missing dependencies with no fallback:** none — the recommended harness approach (Node built-in `WebSocket`) has zero missing dependencies on this machine.

**Missing dependencies with fallback:** pip3 (only relevant if a Python-based harness is chosen instead of the recommended Node approach).

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — project has no automated test framework (per `.claude/CLAUDE.md`: "No automated test framework exists — new code should favor null-safety and defensive checks over relying on test coverage to catch regressions") |
| Config file | none — see Wave 0 |
| Quick run command | `bash build/package.sh compile` (compile-time verification only — catches syntax/type errors, not runtime races) |
| Full suite command | `node build/tools/ws-stress-harness.mjs` run against a live deployed server (D-01's manual verification artifact) |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| THRD-01 | Inbound callbacks mutate shared state only via game-thread-marshaled `AsyncTask` | manual/stress | `node build/tools/ws-stress-harness.mjs` — sustained concurrent connect/subscribe/unsubscribe/disconnect run, checked for crash + subscriber/client count returning to baseline | ❌ Wave 0 (harness does not exist yet) |
| THRD-01 | No crash under rapid concurrent connect/disconnect churn | manual/stress | same harness run, plus manual review that no `wsBehavior` lambda touches the 3 named structures outside an `AsyncTask(GameThread, ...)` block (code inspection, not automatable without a static analyzer this project doesn't have) | ❌ Wave 0 |
| THRD-02 | Outbound sends in `PushUpdatedData` wrapped in `Loop::defer()` instead of direct `send()` | manual/code inspection + stress | code inspection (no direct `Client->send()` call sites outside a `defer()` callback) + harness run confirming clients keep receiving push data correctly during churn | ❌ Wave 0 |

### Sampling Rate
- **Per task commit:** `bash build/package.sh compile` (fast — catches build breaks; does not exercise runtime threading)
- **Per wave merge:** deploy to the live dedicated server (`build/RUNBOOK.md` Steps 3-6) + a short (~1 min) harness smoke run
- **Phase gate:** full D-01 sustained harness run (~5-10 min target) green, plus manual `/frm` command sanity check per `RUNBOOK.md` Step 6, before `/gsd-verify-work`

### Wave 0 Gaps
- [ ] `build/tools/ws-stress-harness.mjs` — does not exist yet; implements D-01's connect→subscribe→unsubscribe→disconnect loop using Node's built-in `WebSocket`, with a pass criterion of "server logs/`/frm` debug output show `ConnectedClients`/`EndpointSubscribers` counts return to baseline after all harness clients disconnect, and no crash occurs during the run." (No existing debug endpoint was located this session that reports these counts live — planner should check for one, e.g. via `/frm debug` commands referenced in `LogFRMDebug`, or add a minimal one if none exists and it's cheap; otherwise rely on server log line counts and process-alive checks as the pass signal.)
- [ ] No pytest/jest/gtest-equivalent framework install needed — project convention is manual/compile-time verification (per CLAUDE.md); do not introduce a test framework as part of this phase.

*(This is a genuine gap: no existing test infrastructure covers WebSocket threading behavior — `.planning/codebase/CONCERNS.md`'s "Test Coverage Gaps" section explicitly lists "No WebSocket Unit Tests" as a known, pre-existing gap.)*

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | No | This phase touches WebSocket connection-lifecycle bookkeeping only; the existing `IsAuthorizedRequest`/`x-frm-authorization` header check applies to HTTP requests and is unmodified/out of scope here (WS `open` in this codebase performs no auth check today, and this phase does not add one — that would be a feature change, out of D-04's scope). |
| V3 Session Management | No | No session/token logic touched. |
| V4 Access Control | No | No authorization logic touched. |
| V5 Input Validation | Partially — pre-existing, not modified | `ProcessClientRequest`'s JSON field parsing (`Action`, `endpoints`) is unchanged by this phase; `VALD-01` (JSON payload validation) is a separate, already-complete requirement (Phase 3/VALD-01 per `REQUIREMENTS.md` traceability) covering the HTTP path, not the WS `message` path — worth flagging to the planner as a **residual gap** (WS subscribe/unsubscribe messages are not validated the same way HTTP bodies are) but out of THRD-01/THRD-02's scope to fix. |
| V6 Cryptography | No | No crypto touched. Note: `CONCERNS.md` separately flags `GenerateAuthToken`'s RNG strength as a pre-existing concern, explicitly listed in `REQUIREMENTS.md` Out of Scope ("Auth token cryptographic RNG hardening — Not selected for this milestone"). |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Use-after-free via stale `ws*` dereferenced from a marshaled task or deferred send | Denial of Service (crash) | Generation-tag validation before every dereference (this phase's core design — Pattern 3, D-03) |
| Rapid connect/disconnect churn exhausting or corrupting shared state (`EndpointSubscribers` growth without cleanup, e.g. the pre-existing "No cleanup of dead client pointers" issue noted in `CONCERNS.md`) | Denial of Service (resource exhaustion / crash) | D-01's stress harness pass criterion (subscriber/client counts return to baseline after disconnect) directly targets this; correct `close`-path marshaling (Pattern 1) removes stale entries reliably |
| Unvalidated WS `message` payloads (malformed JSON, oversized `endpoints` arrays) causing a crash inside the marshaled game-thread task | Denial of Service | Existing `FJsonSerializer::Deserialize` failure path already logs and drops malformed messages (`OnMessageReceived`, `FicsitRemoteMonitoring.cpp:483-499`) before reaching `ProcessClientRequest`; this phase does not need to add new validation, only preserve this existing check when restructuring the marshal (do not move mutation logic ahead of the parse/validate step) |

## Sources

### Primary (HIGH confidence)
- Vendored uWebSockets source, read directly this session: `Source/ThirdParty/uWebSockets/Loop.h`, `WebSocket.h`, `WebSocketContext.h` — `Loop::defer()` semantics, thread-local `Loop::get()`, open→close validity guarantee, close-handler-before-userdata-destruction ordering. [VERIFIED: local file reads]
- Existing project source, read directly this session: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (full file), `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (full file) — exact current bug sites, existing `AsyncTask` idiom, `FWebSocketUserData::ClientID` field. [VERIFIED: local file reads]
- `.planning/codebase/CONCERNS.md`, `.planning/STATE.md`, `.planning/REQUIREMENTS.md`, `.planning/phases/02-thread-safe-websocket-request-handling/02-CONTEXT.md` — locked decisions, pre-existing documented bug analysis, AsyncTask-ordering blocker. [VERIFIED: local file reads]
- Local environment probes: `node --version`, `node -e "typeof WebSocket"`, `python3 --version`, `which pip3`, `npm view ws ...`. [VERIFIED: local shell]

### Secondary (MEDIUM confidence)
- [uNetworking/uWebSockets Discussion #1050 — "Subscription and Publish in a multi-threaded ws server"](https://github.com/uNetworking/uWebSockets/discussions/1050) — corroborates `Loop::defer()` as the sole cross-thread-safe API. [CITED]
- [uNetworking/uWebSockets Discussion #1200 — "Common threading issues"](https://github.com/uNetworking/uWebSockets/discussions/1200) — corroborates single-thread affinity of sockets. [CITED]
- [uNetworking/uWebSockets Discussion #1147 — "Send data to client without a request (unsolicited)"](https://github.com/uNetworking/uWebSockets/discussions/1147) — corroborates the userdata-holds-a-pointer-back pattern and warns against external `std::map<ws*, ...>` shadow tables. [CITED]
- [uNetworking/uWebSockets Discussion #1852 — "How do you send a message to a specific client?"](https://github.com/uNetworking/uWebSockets/discussions/1852) — corroborates open-to-close validity window. [CITED]
- Epic Developer Community Forums — "Does a UObject captured in lambda by value get retained?" — corroborates `TWeakObjectPtr` capture pattern for `AsyncTask(GameThread)` lambdas over raw `UObject*`/`AActor*`. [CITED]

### Tertiary (LOW confidence)
- General web results on Node.js WebSocket load-testing patterns (Artillery.io, websocket-bench, generic `Promise.all`-based scripts) — used only to confirm the harness approach is a standard/common pattern, not for any load-bearing technical claim; the specific recommendation (Node's built-in `WebSocket`, zero-install) was independently verified locally rather than sourced from these results. [WebSearch only, informational]

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — no new dependencies; existing project primitives (`AsyncTask`, vendored `Loop::defer`) directly inspected in source.
- Architecture: HIGH for the core pattern (derived from directly-read vendored source guarantees), MEDIUM for edge-case ordering guarantees (AsyncTask FIFO, libusockets internal free timing) not independently provable from headers alone this session.
- Pitfalls: HIGH — cross-referenced against the project's own pre-existing `.planning/codebase/CONCERNS.md` analysis and `STATE.md` blocker, not just external sources.

**Research date:** 2026-07-17
**Valid until:** No expiry driver identified (no external library upgrades pending, vendored uWS is static in-repo) — re-verify only if the vendored `Source/ThirdParty/uWebSockets/` tree is updated, or if Node.js's built-in `WebSocket` API changes before the harness is actually run.
