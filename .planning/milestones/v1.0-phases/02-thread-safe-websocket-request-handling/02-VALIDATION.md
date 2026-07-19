---
phase: 2
slug: thread-safe-websocket-request-handling
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-07-17
---

# Phase 2 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.
> This project has **no automated unit-test framework** (documented constraint: favor
> null-safety/defensive checks + manual/compile-time verification). Validation here is
> **compile + live smoke + a throwaway WebSocket stress harness** (CONTEXT.md D-01).

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — no unit-test framework (project convention). Validation = compile check + live stress harness + endpoint smoke. |
| **Config file** | none |
| **Quick run command** | `bash build/package.sh compile` (both plugin modules build clean) |
| **Full suite command** | Deploy build, then run the WS stress harness (created this phase, e.g. `node build/ws-stress.js`) against the live dedicated server |
| **Estimated runtime** | compile ~60s; stress soak ~5–10 min |

---

## Sampling Rate

- **After every task commit:** `bash build/package.sh compile` — must build with no new warnings on the changed threading paths.
- **After every plan wave:** repackage → deploy to the dedicated server (`Mods/GameFeatures/FicsitRemoteMonitoring/`) → run the WS stress harness.
- **Before `/gsd-verify-work`:** stress harness green — sustained concurrent connect/subscribe/unsubscribe/disconnect with **no crash** and **no leak** (subscriber/client sets return to baseline after clients disconnect).
- **Max feedback latency:** ~60s (compile) between commits; full stress soak per wave.

---

## Per-Task Verification Map

*Populated by the planner per plan tasks (each task maps to THRD-01 or THRD-02, a compile check, and — where it changes runtime threading — a stress-harness observation). The stress harness itself is a Wave 0 deliverable (see below).*

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 2-01-01 | 01 | 0 | THRD-01/02 | — | Stress harness exists and drives concurrent WS churn | harness | `node build/ws-stress.js --help` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `build/ws-stress.js` (or equivalent) — throwaway WS stress harness: N concurrent clients looping connect → subscribe → unsubscribe → disconnect, with a subscriber-leak/crash pass criterion. Uses Node's built-in `WebSocket` (Node v24.15.0 on this box) — **no new npm dependency**.

*The harness is the validation instrument for SC #3; it must exist before the marshaling changes can be meaningfully soak-tested.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| No crash / no corrupted subscriber-client state under rapid concurrent churn (SC #3) | THRD-01, THRD-02 | Requires a running game process + real uWS I/O thread; no pure-CLI substitute | Deploy build, run the stress harness against the dedicated server for ≥5 min, confirm server stays up and subscriber/client counts return to baseline after disconnects; watch `LogWSServer`/`LogHttpServer` for no errors. |
| Inbound mutations occur on the game thread only | THRD-01 | Thread-of-execution is not unit-testable here | `check(IsInGameThread())` assertions/logs at each mutation site, observed live under harness load. |

---

## Validation Sign-Off

- [ ] Every task has a compile check and/or a stress-harness observation
- [ ] Sampling continuity: no 3 consecutive tasks without a verification hook
- [ ] Wave 0 delivers the stress harness before marshaling changes are soak-tested
- [ ] No watch-mode flags
- [ ] Feedback latency < 60s (compile)
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
