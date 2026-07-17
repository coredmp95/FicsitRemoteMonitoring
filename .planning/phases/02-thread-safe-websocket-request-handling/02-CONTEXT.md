# Phase 2: Thread-Safe WebSocket Request Handling - Context

**Gathered:** 2026-07-17
**Status:** Ready for planning

<domain>
## Phase Boundary

Make all concurrent WebSocket client activity (connect, subscribe, unsubscribe, disconnect, push updates) thread-safe: every mutation of the server's shared state happens on the game thread, and every outbound send is issued on the uWS loop thread — closing both the inbound and outbound halves of the uWebSockets thread-ownership violation.

The approach is locked by the ROADMAP success criteria: marshal inbound uWS callbacks (`onOpen`/`onMessage`/`onClose`) to the game thread via `AsyncTask`, and wrap outbound `Client->send()` in `PushUpdatedData` with `Loop::defer()`. This phase fixes the existing bug; it does not add features or redesign the WebSocket protocol.

</domain>

<decisions>
## Implementation Decisions

### Stability verification (SC #3 — "no crash / no corrupted state under load")
- **D-01:** Prove stability with a **throwaway WS stress harness** — a script (node/python) that opens N concurrent clients looping connect → subscribe → unsubscribe → disconnect against the **live dedicated server's** uWS endpoint. Pass criterion: a sustained run (target ~5–10 min) with no crash and no leak of `EndpointSubscribers`/`ConnectedClients` entries (subscriber/client counts return to baseline after clients disconnect). The harness is a verification artifact, not a committed permanent test (the project has no test framework — consistent with manual/compile-time verification). Reuse the Phase 1 deploy targets (see [[local-dev-test-deploy-targets]]).

### Observable client behavior after marshaling
- **D-02:** **Async handling is acceptable.** Once inbound callbacks are marshaled to the game thread, subscribe/connect/disconnect processing (and any acknowledgement) happens *after* the game-thread hop. A one-frame delay and possible reordering between concurrently-arriving requests is acceptable — correctness of shared state is prioritized over byte-identical timing/ordering. Do not add an "optimistic ack before marshaling" path.

### Use-after-free rigor
- **D-03:** **Maximum defense.** A client can disconnect (its `ws` freed by uWS) while a marshaled game-thread task or a deferred outbound send still holds that pointer. Track `ws` validity (e.g. a live-`ws` registry / generation guard) and verify validity before dereferencing `ws` in every marshaled task and every send; drop stale references cleanly. A use-after-free is a server crash, which directly violates the project's core value (reliability of the monitoring channel).

### Marshaling scope
- **D-04:** **Strict SC scope + shutdown safety.** Marshal only the three named shared structures — `EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop` — and wrap the outbound sends. Include shutdown/`EndPlay` race safety (guard against a marshaled game-thread task firing after the subsystem is torn down — e.g. honor `bShouldStop`/validity checks) as part of implementing the marshaling correctly, since a post-teardown task is the same bug class. Do **not** extend to the `onData`→`CallEndpoint` request-dispatch path (already partly game-thread-marshaled at `FicsitRemoteMonitoring.cpp:927`) or a broader server-wide thread-safety audit — that is out of scope (see Deferred).

### Claude's Discretion
- The concrete `ws`-validity mechanism (registry vs generation counter vs SML/uWS-provided handle), the exact `AsyncTask` named-thread and lambda-capture strategy, and the harness language/shape are implementation details for research/planning to choose, consistent with D-01..D-04.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements & locked approach
- `.planning/ROADMAP.md` §"Phase 2: Thread-Safe WebSocket Request Handling" — phase goal + the 3 success criteria that lock the AsyncTask/Loop::defer approach.
- `.planning/REQUIREMENTS.md` — **THRD-01**, **THRD-02**; and the Out-of-Scope row explicitly **rejecting per-variable `FCriticalSection` locks** in favor of AsyncTask marshaling (do not reintroduce locks as the fix).

### Code under change
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — uWS behavior callbacks `open` (~238), `close` (~227), `message`/subscribe handling (~234, ~500–553); `PushUpdatedData` (~559, `Client->send()` ~583); push-loop starter (`~104–118`); existing game-thread marshaling examples (~192, ~927).
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` — declarations of `EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop`, `FWebSocketUserData`, and the `WebServer` future.

### Build / verify loop
- `build/RUNBOOK.md` — compile → package → deploy → smoke-test pipeline (Phase 1 output); deploy target is `Mods/GameFeatures/FicsitRemoteMonitoring/`. The stress harness (D-01) runs against a deployed build.
- `.planning/codebase/CONCERNS.md`, `.planning/codebase/ARCHITECTURE.md` — threading model / concurrency notes.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- **Game-thread marshaling primitive already in use:** `AsyncTask(ENamedThreads::GameThread, [...]{...})` appears at `FicsitRemoteMonitoring.cpp:192` and `:927` — reuse this exact pattern for the inbound `open`/`message`/`close` callbacks.
- **Outbound defer primitive:** the `uWS::App`/loop captured inside `StartWebSocketServer` (Async thread, ~line 201) exposes `Loop::defer()` for issuing sends on the loop thread.

### Established Patterns
- The WebSocket server runs on `Async(EAsyncExecution::Thread, ...)` (line 201); the push loop runs on a *separate* `Async` thread (line 106). Game-thread marshaling is already the codebase's chosen cross-thread mechanism (no locks).

### Integration Points
- The uWS behavior lambdas capture `this` and mutate members **directly on the I/O thread** — these three lambdas are the inbound injection points for marshaling.
- `PushUpdatedData` iterates `EndpointSubscribers` on the pacing thread and calls `Client->send()` — the single outbound injection point for `Loop::defer()`.

</code_context>

<specifics>
## Specific Ideas

- Verification reuses the Phase 1 live deploy targets: the stress harness (D-01) targets the **dedicated server's** uWS; the client build is also available for cross-checking. Both currently run our locally-built FRM (see [[local-dev-test-deploy-targets]]).

</specifics>

<deferred>
## Deferred Ideas

- **Broader thread-safety hardening** of the `onData`→`CallEndpoint` request-dispatch path and a server-wide concurrency audit — intentionally out of Phase 2 scope (D-04). Candidate for a future phase if profiling/incidents warrant it.
- The `:7777` game Server-API `Frm` `bad_function` follow-up (tracked in `.planning/debug/knowledge-base.md`) is unrelated to threading — not a Phase 2 item.

</deferred>

---

*Phase: 2-thread-safe-websocket-request-handling*
*Context gathered: 2026-07-17*
