---
phase: 02-thread-safe-websocket-request-handling
plan: 03
subsystem: infra
tags: [uWebSockets, Loop::defer, thread-safety, concurrency, unreal-engine, ue5]

# Dependency graph
requires:
  - phase: 02-thread-safe-websocket-request-handling
    provides: "02-02: LoopLiveSockets/CapturedLoop members declared, ClientGenerations + IsClientCurrent generation-tag registry, game-thread-marshaled inbound callbacks (THRD-01)"
provides:
  - "CapturedLoop populated on the loop thread (StartWebSocketServer), reset to nullptr on teardown"
  - "PushUpdatedData reworked: game-thread snapshot + Loop::defer()-wrapped sends with liveness re-validation (THRD-02)"
  - "StopWebSocketServer's per-client close() deferred onto the loop thread (D-04 shutdown safety)"
affects: []

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Outbound loop-thread defer: CapturedLoop->defer([...]{...}) executes the lambda on the uWS loop thread; the only safe place to call ws->send()/ws->close()."
    - "Game-thread snapshot before defer: PushUpdatedData's EndpointSubscribers read + per-endpoint JSON build now happens inside an AsyncTask(GameThread) hop, synchronously awaited via FThreadSafeBool spin-wait (mirrors CallEndpoint's existing game-thread-hop shape) — not a violation of D-02 (that decision governs only the inbound WS callback path, not the push-pacing thread's own periodic cycle)."
    - "Deferred-callback liveness re-validation: every Loop::defer() lambda captures TWeakObjectPtr<AFicsitRemoteMonitoring> (never raw this) and checks Self->LoopLiveSockets.Find(ws) + generation-tag match before touching ws — defends against both subsystem teardown and ws pointer reuse (D-03)."

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp

key-decisions:
  - "PushUpdatedData's game-thread hop uses the same FThreadSafeBool spin-wait shape as the existing CallEndpoint game-thread hop (not the fire-and-forget AsyncTask shape used for inbound wsBehavior callbacks) — the push-pacing thread's entire purpose is this periodic wait, and it never blocks the uWS loop thread, so D-02's 'no blocking on the loop thread' constraint does not apply here."
  - "Every Loop::defer() callback captures TWeakObjectPtr<AFicsitRemoteMonitoring> (WeakThis) rather than raw this, even though CapturedLoop/LoopLiveSockets are private members reachable via this — a deferred callback can run after StopWebSocketServer/EndPlay/the destructor have already torn down the subsystem (WebServer.Reset() doesn't join the loop thread), so raw this would be a use-after-free window; TWeakObjectPtr::Get() returning null makes the callback a safe no-op instead."
  - "The UTF-8 JSON payload is copied into an owning std::string (via FTCHARToUTF8's Get()/Length(), not relying on null-termination) once per endpoint, then captured by value into each per-client defer() lambda — the original FTCHARToUTF8 stack buffer would otherwise be dangling by the time a deferred callback runs on the loop thread."
  - "StopWebSocketServer's close-loop snapshot re-validates each ConnectedClients entry against ClientGenerations before adding it to the close list (defensive; entries should already be consistent per Plan 02) rather than trusting ConnectedClients alone, matching the same generation-tag discipline used everywhere else in this phase."

patterns-established:
  - "Any future outbound uWS socket operation (send/close/etc.) added to this codebase should follow the same shape: snapshot needed data on the game thread as plain values, capture TWeakObjectPtr + those values by value into CapturedLoop->defer(...), and re-validate against LoopLiveSockets + ClientID before touching ws inside the deferred callback."

requirements-completed: [THRD-02]

coverage:
  - id: D1
    description: "PushUpdatedData never calls send() from the push-pacing thread; every outbound send runs inside a CapturedLoop->defer() callback on the uWS loop thread, and the subscriber list is snapshotted on the game thread (not read from the push-pacing thread)"
    requirement: "THRD-02"
    verification:
      - kind: other
        ref: "code inspection (grep -vE '^\\s*//' FicsitRemoteMonitoring.cpp | grep -c 'Client->send(' == 0; grep -c 'uWS::Loop::get()' == 1, sited inside StartWebSocketServer's loop-thread lambda) + bash build/package.sh compile exits 0"
        status: pass
    human_judgment: true
    rationale: "Runtime thread-safety under concurrent connect/disconnect/push churn requires the live ws-stress-harness.mjs soak run (D-01), which is the end-of-phase human-verify checkpoint, not required within this plan per its execution scope."
  - id: D2
    description: "A client disconnecting before a deferred send/close runs is handled: the deferred callback re-validates ws against LoopLiveSockets + ClientID before send()/close(), skipping the freed socket; StopWebSocketServer's close loop is deferred the same way (D-04)"
    requirement: "THRD-02"
    verification:
      - kind: other
        ref: "code inspection: every CapturedLoop->defer(...) body in PushUpdatedData and StopWebSocketServer calls Self->LoopLiveSockets.Find(ws) and compares the stored ClientID before dereferencing ws; no FCriticalSection/FScopeLock or ws->subscribe/app.publish introduced (grep clean) + bash build/package.sh compile exits 0"
        status: pass
    human_judgment: true
    rationale: "Same as D1 — the live harness soak (stop/restart under load, rapid disconnect churn during a pending push cycle) is the end-of-phase verification step, out of this plan's scope per execution instructions."

duration: 6min
completed: 2026-07-17
status: complete
---

# Phase 02 Plan 03: Defer Outbound WebSocket Sends and Shutdown Close onto the Loop Thread Summary

**Closed the outbound half of the uWS thread-ownership violation: PushUpdatedData now snapshots its subscriber list on the game thread and routes every send() through CapturedLoop->defer() with LoopLiveSockets liveness re-validation, and StopWebSocketServer's shutdown close() loop is deferred the same way.**

## Performance

- **Duration:** ~6 min
- **Started:** 2026-07-17T08:16:XXZ (first task commit at 08:17:25Z)
- **Completed:** 2026-07-17T08:22:02Z
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments
- `CapturedLoop = uWS::Loop::get()` is now captured exactly once, on the uWS loop thread, inside `StartWebSocketServer`'s `Async(EAsyncExecution::Thread, ...)` lambda — before `app.run()` starts — and reset to `nullptr` when that thread's try/catch block exits (normal return or exception), closing RESEARCH Open Question #2 (teardown safety for in-flight defers).
- `PushUpdatedData` no longer reads `EndpointSubscribers` or calls `send()` on the push-pacing thread. It now hops to the game thread (synchronously awaited, mirroring the existing `CallEndpoint` game-thread-hop shape) to build each endpoint's JSON and snapshot `{ws, ClientID}` recipient pairs re-validated against `ClientGenerations`, then defers each send onto `CapturedLoop`, where the callback re-checks `LoopLiveSockets` + the generation tag before calling `ws->send()`. The UTF-8 payload is copied into an owning `std::string` per endpoint rather than referencing the stack-scoped `FTCHARToUTF8` buffer.
- `StopWebSocketServer`'s `ConnectedClient->close()` loop (RESEARCH Open Question #1 / Pitfall 4, D-04 in-scope) is reworked the same way: snapshot `(ws, ClientID)` pairs on the game thread while `ConnectedClients`/`ClientGenerations` are still safe to read, then defer the actual `close()` calls onto `CapturedLoop`, guarded by the same `LoopLiveSockets` liveness check. Safe no-op if `CapturedLoop` is already null. `bShouldStop`, the listener close, and the `ConnectedClients.Empty()`/`EndpointSubscribers.Empty()` calls are unchanged.
- `bash build/package.sh compile` passes after every task (3/3 green).

## Task Commits

Each task was committed atomically:

1. **Task 1: Capture the uWS loop pointer on the loop thread in StartWebSocketServer** - `dd9a2d6` (feat)
2. **Task 2: Rework PushUpdatedData — snapshot on game thread, defer sends with liveness re-validation** - `f82ec90` (feat)
3. **Task 3: Defer StopWebSocketServer's per-client close() onto the loop thread (D-04 shutdown safety)** - `6a6e9a8` (feat)

_No TDD tasks in this plan (C++ codebase has no automated test framework per CLAUDE.md)._

## Files Created/Modified
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` - `StartWebSocketServer` now captures/clears `CapturedLoop`; `PushUpdatedData` fully reworked (game-thread snapshot + deferred sends); `StopWebSocketServer`'s close loop deferred onto the loop thread.

## Decisions Made
- Used a synchronous `FThreadSafeBool` spin-wait for `PushUpdatedData`'s game-thread hop (same shape as `CallEndpoint`'s existing hop) rather than a fire-and-forget `AsyncTask`, because the push-pacing thread's entire job is this periodic snapshot-then-send cycle and it never blocks the uWS loop thread — D-02's "no blocking on the loop thread" constraint applies to the inbound WS callback path, not this pacing thread.
- Captured `TWeakObjectPtr<AFicsitRemoteMonitoring>` (never raw `this`) in every new `Loop::defer()` lambda, even though the accessed members (`LoopLiveSockets`, `CapturedLoop`) are private fields of `this` — because `WebServer.Reset()` doesn't join the loop thread, a deferred callback can legitimately run after the subsystem has been destroyed; `WeakThis.Get()` returning null turns that into a safe no-op instead of a use-after-free.
- Re-validated `StopWebSocketServer`'s close-list entries against `ClientGenerations` (not just trusting raw `ConnectedClients` membership) before adding them to the deferred close list, for consistency with the generation-tag discipline used everywhere else in Phase 2, even though Plan 02's marshaling should already keep the two maps in sync.

## Deviations from Plan

None - plan executed exactly as written. All three tasks matched their `<action>` and `<acceptance_criteria>` blocks; no Rule 1-4 fixes were needed beyond what the plan already specified.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Both halves of the uWS thread-ownership violation (THRD-01 inbound marshal from Plan 02, THRD-02 outbound defer from this plan) are now implemented and compile clean.
- The live D-01 stress-harness soak run (`node build/tools/ws-stress-harness.mjs`) against a deployed server, plus a stop/restart-under-load pass exercising the new shutdown-defer path, has **not** been run as part of this plan — per the phase's execution scope, this is the end-of-phase human-verify checkpoint that follows plan execution, not a task inside any individual plan. Both `D1`/`D2` coverage entries above are marked `human_judgment: true` for that reason.
- No blockers. Phase 2 (`thread-safe-websocket-request-handling`) is code-complete pending the live stress soak checkpoint.

---
*Phase: 02-thread-safe-websocket-request-handling*
*Completed: 2026-07-17*

## Self-Check: PASSED

- FOUND: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
- FOUND: .planning/phases/02-thread-safe-websocket-request-handling/02-03-SUMMARY.md
- FOUND: dd9a2d6 (Task 1 commit)
- FOUND: f82ec90 (Task 2 commit)
- FOUND: 6a6e9a8 (Task 3 commit)
