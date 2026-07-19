---
phase: 4
slug: request-validation-hardening
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-07-17
---

# Phase 4 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — project has no automated test framework (per `.claude/CLAUDE.md`: favor null-safety/defensive checks over test coverage). Verification is compile-time + manual WS probe. |
| **Config file** | none — Wave 0 adds a WS validation probe script |
| **Quick run command** | `bash build/package.sh compile` |
| **Full suite command** | WS validation probe battery (new `build/tools/ws-validation-probe.mjs`) + `node build/tools/ws-stress-harness.mjs --clients 25 --duration 60` (SC#3 regression), run against a live deployed server per `build/RUNBOOK.md` |
| **Estimated runtime** | compile ~minutes; probe battery ~seconds against a running server |

---

## Sampling Rate

- **After every task commit:** Run `bash build/package.sh compile` (catches build breaks in the new validator — e.g. a typo'd `EJson::` value)
- **After every plan wave:** Deploy to the live dedicated server (`build/RUNBOOK.md` Steps 3–6), then run the malformed-payload probe battery
- **Before `/gsd-verify-work`:** Full probe battery green + a clean `ws-stress-harness.mjs` re-run (SC#3 regression check)
- **Max feedback latency:** compile-loop ~minutes; full behavior loop bounded by one deploy cycle

---

## Per-Task Verification Map

> Task IDs are assigned by the planner. Rows below map each phase success criterion (VALD-01) to its verification; `validate-phase` refines these to task granularity.

| Ref | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|-----|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| SC#1a | VALD-01 | Malformed-JSON DoS/Tampering | Subscribing to an unregistered endpoint name returns a descriptive `{"error": ...}` frame instead of silent `EndpointSubscribers.Add` | manual WS probe | `node build/tools/ws-validation-probe.mjs` (unknown-name case) | ❌ W0 | ⬜ pending |
| SC#1b | VALD-01 | Registry-name confusion DoS | Subscribing to a real POST-only name (e.g. `setSwitches`) is rejected at subscribe time; no push frame for it ever arrives | manual WS probe | `node build/tools/ws-validation-probe.mjs` (GET-only case) | ❌ W0 | ⬜ pending |
| SC#2 | VALD-01 | Malformed-JSON DoS/Tampering | Missing/wrong-typed `action`, missing/wrong-typed `endpoints`, and non-string entries are each rejected with a descriptive error before any mutation; partial-success (D-03) keeps valid names | manual WS probe | `node build/tools/ws-validation-probe.mjs` (malformed battery) | ❌ W0 | ⬜ pending |
| SC#3 | VALD-01 | Regression guard | A well-formed subscribe/unsubscribe to a real GET endpoint succeeds exactly as before; churn harness still exits `0` with `Remaining connections: 0` | manual WS probe + existing harness | `node build/tools/ws-stress-harness.mjs --clients 25 --duration 60` | ✅ exists | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `build/tools/ws-validation-probe.mjs` — new malformed-payload WS probe (Node built-in `WebSocket`, zero new dependency, consistent with Phase 2's `ws-stress-harness.mjs` precedent) implementing the SC#1/SC#2 test-map rows
- [ ] No test-framework install — project convention is manual/compile-time verification (per CLAUDE.md); do NOT introduce pytest/gtest as part of this phase

*Existing `build/tools/ws-stress-harness.mjs` (Phase 2) is reused for the SC#3 regression check — no new script needed there.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| All Phase 4 behaviors | VALD-01 | No automated test framework exists in this project (documented convention); WS message handling has no unit-test harness. Verification is compile-time + live WS probe against a deployed dedicated server. | Compile (`bash build/package.sh compile`); deploy per `build/RUNBOOK.md`; run `ws-validation-probe.mjs` battery + `ws-stress-harness.mjs` regression run against the local dev dedicated server. |

*All Phase 4 behaviors are verified manually — see the probe battery above.*

---

## Validation Sign-Off

- [ ] Every task has a compile check or WS-probe verification (or a Wave 0 dependency on the probe script)
- [ ] Sampling continuity: no 3 consecutive tasks without a compile/probe verify
- [ ] Wave 0 covers the MISSING probe script
- [ ] No watch-mode flags
- [ ] Feedback latency bounded by one compile / one deploy cycle
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
