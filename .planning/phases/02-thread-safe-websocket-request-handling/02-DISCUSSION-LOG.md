# Phase 2: Thread-Safe WebSocket Request Handling - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-07-17
**Phase:** 2-thread-safe-websocket-request-handling
**Areas discussed:** Stability proof, Observable client behavior, Use-after-free rigor, Marshaling scope

---

## Stability proof (SC #3)

| Option | Description | Selected |
|--------|-------------|----------|
| Throwaway WS stress harness | Script hammering :8080 (N concurrent clients looping connect/subscribe/disconnect) against the live dedicated server, with a pass criterion (sustained run, no crash, no subscriber leak) | ✓ |
| Manual multi-client soak | Open several WS clients by hand, repeat subscribe/disconnect, watch logs | |
| Code review + thread-id logs | `IsInGameThread()` asserts/logs at mutation points + static review, no harness | |

**User's choice:** Throwaway WS stress harness (recommended)
**Notes:** Reuses the Phase 1 live deploy targets; reproducible and reliability-first. Harness is a verification artifact, not a committed permanent test (no test framework in project).

---

## Observable client behavior

| Option | Description | Selected |
|--------|-------------|----------|
| Async delay accepted | Processing/ack happens after the game-thread hop; one-frame delay and possible reordering tolerated | ✓ |
| Identical/immediate behavior required | Client must see the same timing/order as today (optimistic ack before marshaling) | |

**User's choice:** Async delay accepted (recommended)
**Notes:** Correctness of shared state prioritized over byte-identical timing. No optimistic-ack path.

---

## Use-after-free rigor

| Option | Description | Selected |
|--------|-------------|----------|
| Maximum defense | Track ws validity (live-ws registry / generation guard) + check before every dereference in marshaled tasks and sends; drop stale refs | ✓ |
| Minimal | Rely on uWS callback ordering (close removes ws before next tasks) | |

**User's choice:** Maximum defense (recommended)
**Notes:** A use-after-free = server crash, contrary to the project's core value.

---

## Marshaling scope

| Option | Description | Selected |
|--------|-------------|----------|
| Strict SC scope + shutdown | 3 named structures + outbound sends, including EndPlay/shutdown race safety | ✓ |
| Extend to request dispatch | Also harden onData→CallEndpoint and a broader thread-safety sweep | |

**User's choice:** Strict SC scope + shutdown (recommended)
**Notes:** Respects the roadmap boundary; broader hardening deferred to a future phase.

---

## Claude's Discretion

- Concrete ws-validity mechanism (registry vs generation counter), AsyncTask named-thread/capture strategy, and stress-harness language/shape — left to research/planning within D-01..D-04.

## Deferred Ideas

- Broader thread-safety hardening of the request-dispatch path + server-wide audit — out of Phase 2 scope.
- The :7777 game Server-API `Frm` bad_function follow-up (in the debug KB) — unrelated to threading.
