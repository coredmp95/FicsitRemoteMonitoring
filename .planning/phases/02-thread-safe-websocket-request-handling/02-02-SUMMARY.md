---
phase: 02-thread-safe-websocket-request-handling
plan: 02
subsystem: infra
tags: [uWebSockets, AsyncTask, thread-safety, concurrency, unreal-engine, ue5]

# Dependency graph
requires:
  - phase: 02-thread-safe-websocket-request-handling
    provides: "02-01: ws-stress-harness.mjs verification tooling and Phase 2 CONTEXT/RESEARCH/PATTERNS docs"
provides:
  - "Game-thread-marshaled wsBehavior.open/close (THRD-01 inbound half, connection lifecycle)"
  - "Game-thread-marshaled ProcessClientRequest subscribe/unsubscribe (THRD-01 inbound half, message lifecycle)"
  - "ClientGenerations game-thread generation-tag registry + IsClientCurrent validity helper (D-03 max defense)"
  - "LoopLiveSockets/CapturedLoop members declared for Plan 03's outbound Loop::defer() work"
affects: [02-03-outbound-defer-and-shutdown]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Inbound marshal: mint/read plain values (ClientID) synchronously on the uWS loop thread, then AsyncTask(ENamedThreads::GameThread, [WeakThis, ws, ClientID, ...]) performs the actual TMap/TSet mutation — fire-and-forget, no spin-wait (D-02)."
    - "Generation-tag validation: every marshaled lambda calls IsClientCurrent(ws, ClientID) against the game-thread-owned ClientGenerations map before mutating registries — ws is treated as an opaque map key, never dereferenced off the loop thread (D-03)."
    - "TWeakObjectPtr<AFicsitRemoteMonitoring> capture (not raw this) + bShouldStop check in every new AsyncTask(GameThread) lambda — teardown-safe (D-04)."

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
    - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp

key-decisions:
  - "Retired OnClientDisconnected entirely (declaration + definition); its EndpointSubscribers cleanup loop was folded directly into wsBehavior.close's marshaled game-thread block so no loop-thread mutation of that registry remains anywhere."
  - "Unified the endpoints-array and endpoints-string subscribe/unsubscribe request forms into a single loop body inside the marshaled block, both now consistently checking EndpointSubscribers.Contains() before unsubscribe (Rule 1 auto-fix — the string-form previously used TMap::operator[] directly, which could spuriously create an empty EndpointSubscribers entry for an endpoint the client was never subscribed to)."
  - "bHasRunningPushDataLoop is now written only from two game-thread-owned sites: the true write happens synchronously inside StartWebSocketPushDataLoop (whose only caller is the marshaled subscribe branch), and the terminal false write is marshaled back to the game thread via a new AsyncTask(GameThread) + TWeakObjectPtr capture instead of writing directly from the push-pacing thread."

patterns-established:
  - "Inbound uWS callback marshal shape: loop thread does minimal safe extraction only (ws->getUserData() reads, JSON field pulls into plain FString/TArray<FString>), then a single AsyncTask(GameThread) lambda captures TWeakObjectPtr + extracted values by value and performs all mutation, self-validated via IsClientCurrent rather than trusting AsyncTask submission order."

requirements-completed: [THRD-01]

coverage:
  - id: D1
    description: "wsBehavior.open/close mutate ConnectedClients, ClientGenerations, and EndpointSubscribers only inside AsyncTask(GameThread) lambdas, guarded by TWeakObjectPtr + bShouldStop + generation-tag validation"
    requirement: "THRD-01"
    verification:
      - kind: other
        ref: "code inspection (grep for ConnectedClients.Add/Remove, ClientGenerations.Add/Remove — all occurrences are Self-> prefixed inside AsyncTask(GameThread) lambdas) + bash build/package.sh compile"
        status: pass
    human_judgment: true
    rationale: "Runtime thread-safety under concurrent connect/disconnect churn requires the live ws-stress-harness.mjs soak run (D-01), which is explicitly deferred to the end-of-phase human-verify checkpoint per this plan's execution instructions, not required within this plan."
  - id: D2
    description: "ProcessClientRequest subscribe/unsubscribe and the bHasRunningPushDataLoop true/false writes are marshaled to the game thread, re-validated via IsClientCurrent, with the OnMessageReceived malformed-JSON drop path and the app.post/res->onData HTTP path left untouched"
    requirement: "THRD-01"
    verification:
      - kind: other
        ref: "code inspection (grep for EndpointSubscribers[...].Add/Remove, StartWebSocketPushDataLoop(), bHasRunningPushDataLoop writes — all game-thread-owned) + git diff confirms no changes to app.post/res->onData + bash build/package.sh compile"
        status: pass
    human_judgment: true
    rationale: "Same as D1 — the live harness soak (subscribe/unsubscribe churn, push-data delivery correctness) is the end-of-phase verification step, out of this plan's scope per execution instructions."

duration: 15min
completed: 2026-07-17
status: complete
---

# Phase 02 Plan 02: Marshal Inbound WebSocket Callbacks to the Game Thread Summary

**Rewrote wsBehavior.open/close and ProcessClientRequest so every mutation of ConnectedClients, EndpointSubscribers, and bHasRunningPushDataLoop happens on the game thread via AsyncTask, defended by a ClientID generation-tag registry (ClientGenerations/IsClientCurrent) against stale-pointer use-after-free.**

## Performance

- **Duration:** ~15 min
- **Started:** 2026-07-17T08:01:52Z
- **Completed:** 2026-07-17T08:10:00Z
- **Tasks:** 3
- **Files modified:** 2

## Accomplishments
- Declared the game-thread-owned `ClientGenerations` map, loop-thread-only `NextClientIDCounter`/`LoopLiveSockets`/`CapturedLoop` bookkeeping, and the `IsClientCurrent(ws, ClientID)` validity helper — no new struct field on `FWebSocketUserData`, no `FCriticalSection` introduced.
- Rewrote `wsBehavior.open`: mints `ClientID` and records `LoopLiveSockets` synchronously on the loop thread (safe — ws provably fresh), then fire-and-forget marshals `ConnectedClients`/`ClientGenerations` registration to the game thread via `TWeakObjectPtr` + `bShouldStop`-guarded `AsyncTask(GameThread, ...)`. Also fixed the pre-existing copy-paste log bug ("Client Disconnected" logged on connect).
- Rewrote `wsBehavior.close`: last safe loop-thread touch removes `ws` from `LoopLiveSockets`, then a marshaled game-thread task — guarded by `IsClientCurrent` — removes `ws` from `ConnectedClients`, `ClientGenerations`, and every `EndpointSubscribers` entry. Retired `OnClientDisconnected` entirely; its cleanup loop is folded into this block.
- Restructured `ProcessClientRequest`: extracts `Action`, the endpoint-name list, and `(ws, ClientID)` on the loop thread only, then performs all subscribe/unsubscribe mutation and the `StartWebSocketPushDataLoop` trigger inside one `AsyncTask(GameThread, ...)` block, guarded by `IsClientCurrent` (dropping stale/not-yet-registered messages per Assumption A2 rather than erroring).
- Moved `bHasRunningPushDataLoop` discipline fully onto the game thread: the `true` write happens synchronously in `StartWebSocketPushDataLoop` (called only from the marshaled subscribe branch); the terminal `false` write is now marshaled back via `AsyncTask(GameThread)` with a `TWeakObjectPtr` capture instead of being written directly from the push-pacing thread.
- `bash build/package.sh compile` passes after every task (3/3 green); both plugin modules (`FicsitRemoteMonitoring`, `FicsitRemoteMonitoringServer`) build clean.

## Task Commits

Each task was committed atomically:

1. **Task 1: Declare registry + generation-guard members and the ws-validity helper (header)** - `f493524` (feat)
2. **Task 2: Marshal wsBehavior.open / wsBehavior.close (+ fold OnClientDisconnected) to the game thread with generation guard** - `3bb57eb` (feat)
3. **Task 3: Marshal ProcessClientRequest subscribe/unsubscribe and bHasRunningPushDataLoop writes to the game thread** - `7fb704f` (feat)

_No TDD tasks in this plan (C++ codebase has no automated test framework per CLAUDE.md)._

## Files Created/Modified
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` - Added `ClientGenerations`, `NextClientIDCounter`, `LoopLiveSockets`, `CapturedLoop` members and the `IsClientCurrent` helper declaration; removed the now-retired `OnClientDisconnected` declaration.
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` - Rewrote `wsBehavior.open`/`wsBehavior.close`, retired `OnClientDisconnected`, implemented `IsClientCurrent`, restructured `ProcessClientRequest`, and reworked `StartWebSocketPushDataLoop`'s flag-write ownership.

## Decisions Made
- Folded `OnClientDisconnected`'s subscription-cleanup loop directly into `wsBehavior.close`'s marshaled block and deleted the now-dead function (declaration + definition) rather than leaving an unused stub — keeps the "no loop-thread mutation of the three named structures" invariant grep-verifiable with zero leftover call sites.
- Unified the endpoints-array and endpoints-string subscribe/unsubscribe branches behind one loop body operating on a `TArray<FString>` extracted on the loop thread, both now checking `EndpointSubscribers.Contains()` before unsubscribe (see Deviations — Rule 1 auto-fix below).
- Kept the `Async(EAsyncExecution::Thread, [this]{ ... PushUpdatedData(); ... })` push-pacing loop body's existing raw-`this` capture unchanged (out of D-04's strict scope — that thread's `send()` call is Plan 03's job); only the new terminal-flag-write `AsyncTask(GameThread)` lambda added inside it uses `TWeakObjectPtr`.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Unified subscribe/unsubscribe branches, fixing a TMap::operator[] side effect**
- **Found during:** Task 3 (ProcessClientRequest restructuring)
- **Issue:** The original endpoints-string ("single endpoint") unsubscribe branch called `EndpointSubscribers[Endpoint].Remove(ws)` directly via `TMap::operator[]`, which default-constructs (and inserts) an empty `TSet` entry if `Endpoint` wasn't already a key — spuriously growing `EndpointSubscribers` on an unsubscribe-from-never-subscribed request. The endpoints-array branch already guarded this with `EndpointSubscribers.Contains(Endpoint)` first.
- **Fix:** Unified both request forms into one loop body (over a `TArray<FString>` of endpoint names) that consistently checks `Contains()` before both subscribe-entry-creation and unsubscribe-removal.
- **Files modified:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`
- **Verification:** Code inspection; `bash build/package.sh compile` exits 0; matches the plan's Task 3 requirement to cover "both the endpoints-array and endpoints-string branches" behind one marshaled block.
- **Committed in:** `7fb704f` (Task 3 commit)

---

**Total deviations:** 1 auto-fixed (1 Rule 1 bug fix)
**Impact on plan:** Necessary for correctness (avoids growing `EndpointSubscribers` with phantom empty entries under D-01's stress-harness churn scenario) and directly required by the plan's own restructuring instructions. No scope creep — same two files, same three named structures.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Plan 02-03 can now build on `LoopLiveSockets`/`CapturedLoop` (declared here, unused until then) to close the outbound half (THRD-02): wrapping `PushUpdatedData`'s `Client->send()` and `StopWebSocketServer`'s `ConnectedClient->close()` in `Loop::defer()`.
- The live D-01 stress-harness soak run (`node build/tools/ws-stress-harness.mjs`) against a deployed server has not been run as part of this plan — it is deferred to the end-of-phase human-verify checkpoint per this plan's execution scope. Both `## Known Stubs`-equivalent runtime verification items (D1/D2 above) are marked `human_judgment: true` for that reason.
- No blockers for Plan 03.

---
*Phase: 02-thread-safe-websocket-request-handling*
*Completed: 2026-07-17*

## Self-Check: PASSED

- FOUND: Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
- FOUND: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
- FOUND: .planning/phases/02-thread-safe-websocket-request-handling/02-02-SUMMARY.md
- FOUND: f493524 (Task 1 commit)
- FOUND: 3bb57eb (Task 2 commit)
- FOUND: 7fb704f (Task 3 commit)
