# Phase 2: Thread-Safe WebSocket Request Handling - Pattern Map

**Mapped:** 2026-07-17
**Files analyzed:** 3 (2 modified, 1 new)
**Analogs found:** 3 / 3 (all analogs are in-file — this is a localized concurrency fix, not new-module work)

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|--------------------|------|-----------|-----------------|----------------|
| `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (wsBehavior.open/message/close, PushUpdatedData, StartWebSocketServer, StopWebSocketServer) | controller/service (event-driven WS lifecycle + outbound push) | event-driven | Same file: existing `AsyncTask(GameThread)` marshal at line 927 (`CallEndpoint`); existing `Async(EAsyncExecution::Thread, ...)` loop-thread capture at line 201 (`StartWebSocketServer`) | exact (in-file precedent) |
| `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (add `ClientGenerations`/liveness registry, `CapturedLoop` member) | model/config (member-field declarations) | — | Same file: existing `EndpointSubscribers`/`ConnectedClients` `TMap`/`TSet` declarations (lines 171-173), `FWebSocketUserData` struct (lines 20-24) | exact (in-file precedent) |
| `build/tools/ws-stress-harness.mjs` (new) | test/utility (verification harness, not shipped code) | streaming (WebSocket connect/subscribe/unsubscribe/disconnect loop) | `build/package.sh` (closest sibling script — bash, but establishes the project's "single self-contained script in `build/`" convention); no existing JS/Node harness in repo | role-match (no direct analog; follow RESEARCH.md's Node built-in `WebSocket` code shape instead) |

## Pattern Assignments

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — inbound marshal (wsBehavior.open / .message / .close)

**Analog (in-file):** existing `AsyncTask(ENamedThreads::GameThread, ...)` idiom at `FicsitRemoteMonitoring.cpp:927` (inside `CallEndpoint`) and the outer nested pattern at `:186-196` (`StartWebSocketServer`'s retry-delay path, showing `AsyncTask(AnyBackgroundThreadNormalTask, ...)` → `AsyncTask(GameThread, ...)` chaining).

**Current unsafe code to replace** (lines 227-242):
```cpp
wsBehavior.close = [this](uWS::WebSocket<false, true, FWebSocketUserData>* ws, int code, std::string_view message) {
    ConnectedClients.Remove(ws);
    UE_LOG(LogHttpServer, Log, TEXT("Client Disconnected. Remaining connections: %d"), ConnectedClients.Num());
    OnClientDisconnected(ws, code, message);  // Ensure this signature matches
};

wsBehavior.message = [this](uWS::WebSocket<false, true, FWebSocketUserData>* ws, std::string_view message, uWS::OpCode opCode) {
    OnMessageReceived(ws, message, opCode);  // Make sure this signature matches
};

wsBehavior.open = [this](uWS::WebSocket<false, true, FWebSocketUserData>* ws)
{
    ConnectedClients.Add(ws);
    UE_LOG(LogHttpServer, Log, TEXT("Client Disconnected. Connections: %d"), ConnectedClients.Num());
};
```
All three lambdas mutate `ConnectedClients`/`EndpointSubscribers` directly on the uWS loop thread — this is exactly THRD-01's target.

**Fire-and-forget marshal pattern to copy** (structure, not the blocking-wait part) — `FicsitRemoteMonitoring.cpp:924-939`:
```cpp
if ((EndpointInfo.bRequireGameThread || IsGarbageCollecting()) && !IsInGameThread()) {
    FThreadSafeBool bAllocationComplete = false;
    AsyncTask(ENamedThreads::GameThread, [&EndpointInfo, WorldContext, RequestData, &JsonArray, &bAllocationComplete, &ErrorCode, &bSuccess]() {
        if (EndpointInfo.FunctionPtr)
        {
            (EndpointInfo.FunctionPtr)(WorldContext, RequestData, JsonArray);
            ErrorCode = 200;
            bSuccess = true;
        }
        bAllocationComplete = true;
    });
    while (!bAllocationComplete) {
        FPlatformProcess::Sleep(0.0001f);
    }
}
```
Reuse the `AsyncTask(ENamedThreads::GameThread, [...]{...})` call shape only — per D-02, **do not** copy the `FThreadSafeBool`/spin-wait; the WS inbound path must be fire-and-forget (no blocking on the loop thread).

**Weak-pointer capture precedent** — chained `AsyncTask` at `FicsitRemoteMonitoring.cpp:186-196`:
```cpp
AsyncTask(ENamedThreads::AnyBackgroundThreadNormalTask, [this]()
{
    FPlatformProcess::Sleep(3.0f);
    AsyncTask(ENamedThreads::GameThread, [this]()
    {
        StartWebSocketServer(true);
    });
});
```
Note: this existing precedent captures raw `this` (no `TWeakObjectPtr`) — RESEARCH.md's Pattern 1 upgrades this to `TWeakObjectPtr<AFicsitRemoteMonitoring>` for the new WS marshal lambdas since a subsystem teardown race is explicitly in scope (D-04 shutdown safety); follow RESEARCH.md's version, not this older raw-`this` idiom, for the new code.

**Target shape (from RESEARCH.md Pattern 1, to be finalized during planning):**
```cpp
wsBehavior.open = [this](uWS::WebSocket<false, true, FWebSocketUserData>* ws)
{
    const int32 NewClientID = NextClientIDCounter++;      // loop-thread-only counter
    ws->getUserData()->ClientID = NewClientID;

    TWeakObjectPtr<AFicsitRemoteMonitoring> WeakThis(this);
    AsyncTask(ENamedThreads::GameThread, [WeakThis, ws, NewClientID]()
    {
        AFicsitRemoteMonitoring* Self = WeakThis.Get();
        if (!Self || Self->bShouldStop) return;   // shutdown/teardown race guard (D-04)

        Self->ConnectedClients.Add(ws);
        Self->ClientGenerations.Add(ws, NewClientID);  // ws used only as opaque map key
    });
};
```
Apply the equivalent shape to `wsBehavior.close` (remove from `ConnectedClients`/`EndpointSubscribers`/`ClientGenerations`, guarded by `bShouldStop`) and to `ProcessClientRequest`'s subscribe/unsubscribe mutations at lines 516-553 (each `EndpointSubscribers[...].Add/Remove(ws)` call must move inside an `AsyncTask(GameThread, ...)` block, validated against `ClientGenerations`).

---

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — outbound defer (`PushUpdatedData`)

**Analog (in-file):** `StartWebSocketServer`'s loop-thread capture at line 201 — the only place in the file that currently runs code *on* the uWS loop thread and could call `uWS::Loop::get()` correctly.

**Current unsafe send** (lines 559-586, violation at line 582-583):
```cpp
void AFicsitRemoteMonitoring::PushUpdatedData() {
    for (auto& Elem : EndpointSubscribers) {
        FString Endpoint = Elem.Key;
        if (Elem.Value.Num() == 0) { continue; }
        bool bSuccess = false;
        int32 ErrorCode = 404;
        FRequestData RequestData = FRequestData();
        RequestData.bIsAuthorized = true;
        FString Json;
        this->HandleEndpoint(Endpoint, RequestData, bSuccess, ErrorCode, Json, EInterfaceType::Socket);
        FTCHARToUTF8 Converted(*Json);
        const char* UWSOutput = Converted.Get();
        // Broadcast updated data to all clients subscribed to this endpoint
        for (uWS::WebSocket<false, true, FWebSocketUserData>* Client : Elem.Value) {
            Client->send(UWSOutput, uWS::OpCode::TEXT);   // <-- runs on push-pacing thread, THRD-02 violation
        }
    }
}
```
This runs on the `Async(EAsyncExecution::Thread, ...)` push-pacing thread started in `StartWebSocketPushDataLoop` (lines 102-120) — a third thread distinct from both the game thread and the uWS loop thread. Note also (Pitfall 3 in RESEARCH.md): the `for (auto& Elem : EndpointSubscribers)` iteration itself is an unmarshaled *read* of game-thread-owned state and must be snapshotted via a game-thread hop before the send loop runs.

**Loop-thread capture point to add** — extend `StartWebSocketServer`'s existing loop-thread lambda (line 201-203):
```cpp
WebServer = Async(EAsyncExecution::Thread, [this]() {
    try {
        auto app = uWS::App();
        auto World = GetWorld();
        // ADD: CapturedLoop = uWS::Loop::get();   // MUST be called from this thread
        ...
```

**Target shape (from RESEARCH.md Pattern 2/3):**
```cpp
if (CapturedLoop)
{
    CapturedLoop->defer([ws, CapturedClientID, PayloadCopy]() {
        // Now executing ON the loop thread. Re-validate before touching ws.
        if (/* ws still present in loop-thread-local liveness set AND ClientID matches */)
        {
            ws->send(PayloadCopy.c_str(), uWS::OpCode::TEXT);
        }
    });
}
```

---

### `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` — new member declarations

**Analog (in-file):** existing `EndpointSubscribers`/`ConnectedClients` declarations (lines 171-173) and `FWebSocketUserData` struct (lines 20-24).

**Existing pattern to extend:**
```cpp
struct FWebSocketUserData {
    // Add any fields here you want to track for each WebSocket client
    int32 ClientID{};
    FString ClientName{};
};
...
TMap<FString, TSet<uWS::WebSocket<false, true, FWebSocketUserData>*>> EndpointSubscribers{};
TSet<uWS::WebSocket<false, true, FWebSocketUserData>*> ConnectedClients{};
```
`ClientID` already exists on `FWebSocketUserData` and is reused (per D-03/RESEARCH.md) as the generation tag — no new struct field needed. Add alongside the existing two collections, following the same in-class declaration style (private section, lines 114-124, or public section 168-173 depending on which callers need access):
```cpp
// New, following existing TMap/TSet member style:
TMap<uWS::WebSocket<false, true, FWebSocketUserData>*, int32> ClientGenerations{};
int32 NextClientIDCounter{};
uWS::Loop* CapturedLoop{ nullptr };
```
Also declared near `bHasRunningPushDataLoop` (line 119): no structural change needed there, just ensure all three writes to it (currently at `:104`, `:108`, `:118`) move inside the same `AsyncTask(GameThread, ...)` marshal discipline being applied to `ConnectedClients`/`EndpointSubscribers`.

---

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — shutdown race (`StopWebSocketServer`, in-scope per D-04)

**Current code** (lines 129-156):
```cpp
void AFicsitRemoteMonitoring::StopWebSocketServer()
{
    bShouldStop = true;
    if (WebServer.IsValid()) { WebServer.Reset(); }
    if (SocketListener)
    {
        UE_LOGFMT(LogHttpServer, Log, "Stopping uWS listener");
        us_listen_socket_close(0, SocketListener);
        SocketListener = nullptr;
        UE_LOG(LogHttpServer, Log, TEXT("Closing all %d connections"), ConnectedClients.Num());
        for (const auto ConnectedClient : ConnectedClients)
        {
            ConnectedClient->close();   // <-- called from game thread, same violation class as PushUpdatedData's send()
        }
        ConnectedClients.Empty();
    }
    EndpointSubscribers.Empty();
}
```
Per RESEARCH.md Open Question #1 / Pitfall #4: this `ConnectedClient->close()` loop is the same bug class as the outbound `send()` fix and should be wrapped in `CapturedLoop->defer(...)` (guarded by `bShouldStop`) using the same pattern as `PushUpdatedData`'s send. Flag as a planner decision point — D-04 names it as in-scope ("shutdown/EndPlay race safety") without prescribing the exact fix.

---

### `build/tools/ws-stress-harness.mjs` (new file — verification artifact, not shipped code)

**No direct in-repo analog** (no existing Node/JS harness). Follow RESEARCH.md's "Code Examples"/"Standard Stack" guidance directly:
- Use Node's built-in global `WebSocket` (Node v24, zero `npm install`) — do not add `ws` as a dependency.
- Shape: open N concurrent clients, each looping connect → subscribe → unsubscribe → disconnect against the live dedicated server's uWS endpoint (default port 8080, per `uWS.Port` config key).
- Pass criterion (D-01): sustained ~5-10 min run, no crash, `ConnectedClients`/`EndpointSubscribers` counts return to baseline after disconnect (verify via `/frm debug` output or server logs — no existing endpoint exposes these counts live; check for one during planning per RESEARCH.md Wave 0 gap).
- Placement precedent: sibling to `build/package.sh` and `build/RUNBOOK.md` — keep the harness in `build/` (subfolder `build/tools/` per RESEARCH.md's recommended structure) so it's discoverable alongside the existing compile/package/deploy pipeline, but do not wire it into `package.sh` (it's a manual verification step run separately, per D-01 "throwaway... not a committed permanent test").

## Shared Patterns

### Game-thread marshaling (cross-cutting: applies to all three wsBehavior lambdas + `ProcessClientRequest`'s subscribe/unsubscribe mutations)
**Source:** `FicsitRemoteMonitoring.cpp:924-939` (call shape only, drop the spin-wait per D-02), `FicsitRemoteMonitoring.cpp:186-196` (weak-capture precedent, upgrade raw `this` to `TWeakObjectPtr`)
**Apply to:** `wsBehavior.open`, `wsBehavior.close`, `wsBehavior.message`/`ProcessClientRequest`'s `EndpointSubscribers[...].Add/Remove` calls (lines 516-553)
```cpp
AsyncTask(ENamedThreads::GameThread, [WeakThis, ws, ClientID, /* other by-value captures */]()
{
    AFicsitRemoteMonitoring* Self = WeakThis.Get();
    if (!Self || Self->bShouldStop) return;
    // mutation here, re-validated against Self->ClientGenerations
});
```

### Outbound loop-thread defer (cross-cutting: applies to `PushUpdatedData`'s send and `StopWebSocketServer`'s close loop)
**Source:** RESEARCH.md Pattern 2/3, anchored at the loop-thread capture point in `StartWebSocketServer` (line 201)
**Apply to:** `PushUpdatedData` (line 582-583), `StopWebSocketServer` (line 149)
```cpp
CapturedLoop->defer([ws, CapturedClientID, /* payload */]() {
    if (/* still valid in loop-thread-local liveness set + ClientID match */) {
        ws->send(...);  // or ws->close();
    }
});
```

### Generation-tag validation (D-03 "maximum defense", cross-cutting: every marshaled task and every deferred send)
**Source:** RESEARCH.md Pattern 3 — reuse existing `FWebSocketUserData::ClientID` field (`FicsitRemoteMonitoring.h:22`), never trust `ws*` alone as identity across an async boundary.

## No Analog Found

| File | Role | Data Flow | Reason |
|------|------|-----------|--------|
| `build/tools/ws-stress-harness.mjs` | test/utility | streaming | No existing JS/Node script in repo; follow RESEARCH.md's Node built-in-`WebSocket` code shape directly rather than an in-repo analog. |

## Metadata

**Analog search scope:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (full file, targeted reads at lines 100-250, 470-600, 895-940), `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (full file), `build/` (directory listing)
**Files scanned:** 3 (2 existing modified, `build/` directory for harness placement precedent)
**Pattern extraction date:** 2026-07-17
