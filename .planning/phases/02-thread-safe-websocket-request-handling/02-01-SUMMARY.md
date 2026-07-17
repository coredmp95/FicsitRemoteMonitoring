---
phase: 02-thread-safe-websocket-request-handling
plan: 01
subsystem: testing
tags: [nodejs, websocket, uwebsockets, stress-testing, verification-harness]

# Dependency graph
requires:
  - phase: 01-build-environment-configuration
    provides: build/RUNBOOK.md compile/package/deploy pipeline and live dedicated-server deploy target used to run the harness
provides:
  - "build/tools/ws-stress-harness.mjs — zero-dependency Node WS stress/churn harness (D-01 verification instrument)"
  - "build/RUNBOOK.md WebSocket stress harness section documenting run command + pass criterion"
affects: [02-02-inbound-marshal, 02-03-outbound-defer]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Throwaway verification harness convention: build/tools/*.mjs, zero npm dependencies (Node built-in WebSocket + fetch), manual invocation, not wired into build/package.sh"

key-files:
  created:
    - build/tools/ws-stress-harness.mjs
  modified:
    - build/RUNBOOK.md

key-decisions:
  - "Used Node's built-in global WebSocket + fetch (Node v24.15.0) instead of npm ws package — RESEARCH.md's Package Legitimacy Audit rejected ws for this throwaway use, and the built-in API meets every requirement with zero install."
  - "Pass criterion reads ConnectedClients/EndpointSubscribers baseline from the server's existing LogHttpServer connection-count log lines (no new debug endpoint added) — matches CONTEXT.md D-01 and VALIDATION.md's Manual-Only Verifications table."
  - "Exit code semantics: 0 = clean run + 200 probe; 1 = liveness probe failure (crash/hang signal); 2 = unexpected socket error pattern — gives the harness unambiguous automated pass/fail signaling for future wave-merge smoke runs."

patterns-established:
  - "Verification-only Node scripts live under build/tools/, are self-contained single files, use only Node built-ins, and are documented in build/RUNBOOK.md rather than wired into build/package.sh."

requirements-completed: []  # Plan's frontmatter listed THRD-01/THRD-02, but this plan only builds the D-01 verification harness — the actual marshal/defer fixes land in 02-02 (THRD-01) and 02-03 (THRD-02). Not marked complete here; see Deviations.

coverage:
  - id: D1
    description: "build/tools/ws-stress-harness.mjs exists, prints usage via --help (exit 0), and adds zero new dependencies (no ws import, no package.json/node_modules under build/tools/)"
    requirement: "THRD-01"
    verification:
      - kind: other
        ref: "node build/tools/ws-stress-harness.mjs --help (manual shell run, exit 0 confirmed)"
        status: pass
      - kind: other
        ref: "grep -Eq \"require('ws')|from 'ws'\" build/tools/ws-stress-harness.mjs — no match; ls build/tools/ has no package.json/node_modules"
        status: pass
    human_judgment: false
  - id: D2
    description: "Harness drives concurrent connect->subscribe->unsubscribe->disconnect churn against the live dedicated server's uWS endpoint and performs an HTTP liveness probe that turns a crash/hang into a non-zero exit"
    requirement: "THRD-02"
    verification:
      - kind: manual_procedural
        ref: "node build/tools/ws-stress-harness.mjs --host 127.0.0.1 --port 8091 --clients 3 --duration 5 --hold-ms 100 against the live SatisfactoryDedicatedServer (:8091): 99 churn cycles, 0 unexpected closes/errors, liveness probe HTTP 200, exit 0"
        status: pass
    human_judgment: true
    rationale: "Full D-01 sustained soak run (~5-10 min, --clients 25) against a live deployed build with concurrent marshaling code (Plans 02/03) still requires a human to run and interpret per VALIDATION.md's Manual-Only Verifications table; this plan's short smoke run only proves the harness itself works correctly, not the eventual thread-safety fix."
  - id: D3
    description: "build/RUNBOOK.md documents the harness run command, prerequisites, and an unambiguous no-crash + no-leak (baseline) pass criterion, referencing the existing LogHttpServer connection-count log lines"
    verification:
      - kind: other
        ref: "grep -q 'ws-stress-harness.mjs' build/RUNBOOK.md; grep -qi 'baseline' build/RUNBOOK.md; grep -qi 'LogHttpServer' build/RUNBOOK.md"
        status: pass
    human_judgment: false

duration: 25min
completed: 2026-07-17
status: complete
---

# Phase 2 Plan 1: WebSocket Stress Harness Summary

**Zero-dependency Node.js WS stress/churn harness (build/tools/ws-stress-harness.mjs) using Node v24's built-in global WebSocket and fetch, smoke-tested against the live dedicated server with 99 clean churn cycles and confirmed no connection-count leak.**

## Performance

- **Duration:** 25 min
- **Started:** 2026-07-17T07:53:00Z (approx.)
- **Completed:** 2026-07-17T07:54:19Z
- **Tasks:** 2
- **Files modified:** 2 (1 created, 1 modified)

## Accomplishments
- Built `build/tools/ws-stress-harness.mjs`: an ESM Node script that drives N concurrent virtual WebSocket clients through a connect → subscribe → unsubscribe → disconnect churn loop against FRM's uWS endpoint, using the exact `{"action":"subscribe","endpoints":[...]}` message shape `ProcessClientRequest` expects.
- Harness performs an HTTP liveness probe (`fetch`) after the churn run and exits non-zero (1 = probe failure/crash-hang signal, 2 = unexpected socket error pattern) so a server crash under load becomes an automated failure signal — 0 only on a fully clean run.
- Smoke-tested against the live dedicated server on `:8091`: `--clients 3 --duration 5` produced 99 full churn cycles (99 opens, 99 clean closes, 0 unexpected closes/errors, 0 connect errors), liveness probe returned HTTP 200, harness exited 0.
- Confirmed via the server's own log (`/mnt/data/satisfactory-server/server-run.log`) that `LogHttpServer` repeatedly logs `Remaining connections: 0` after each churn cycle during the smoke run — direct evidence of no `ConnectedClients` leak, which is the D-01 no-leak half of the pass criterion.
- Documented the harness in `build/RUNBOOK.md` under a new "WebSocket stress harness (Phase 2 verification)" section: prerequisite (deploy + `uWS.Autostart=1`), run command/flags, and the two-part pass criterion (no crash + no leak/baseline), explicitly pointing at the existing `LogHttpServer` connection-count log lines rather than a new endpoint.

## Task Commits

Each task was committed atomically:

1. **Task 1: Write the concurrent WS stress harness (build/tools/ws-stress-harness.mjs)** - `00bd9e1` (feat)
2. **Task 2: Document harness usage and pass criterion in RUNBOOK.md** - `d01bf03` (docs)

**Plan metadata:** (this commit, docs: complete plan)

## Files Created/Modified
- `build/tools/ws-stress-harness.mjs` - New throwaway ESM Node script; CLI flags (`--host`, `--port`, `--clients`, `--duration`, `--endpoint`, `--probe-path`, `--hold-ms`, `--help`); concurrent client churn loop; HTTP liveness probe; counters + exit-code contract.
- `build/RUNBOOK.md` - Added "WebSocket stress harness (Phase 2 verification)" section documenting prerequisite, run command, and pass criterion.

## Decisions Made
- **Node built-in `WebSocket`/`fetch` over npm `ws`:** RESEARCH.md's Package Legitimacy Audit flagged `ws` as `SUS` only on a naive "too-new" recency heuristic (a routine patch release of a 10+-year-old, 211M-weekly-download package) and explicitly recommended the zero-install built-in path instead — followed exactly as researched, no install performed.
- **Exit code granularity (0/1/2):** Distinguishing "liveness probe failed" (1, the primary D-01 crash/hang signal) from "unexpected socket error pattern but server still answered" (2) gives future wave-merge smoke runs (per VALIDATION.md sampling rate) a finer-grained automated signal than a single pass/fail bit, without adding scope beyond what the plan's `<action>` specified.
- **Pass criterion reads existing log lines, not a new endpoint:** Followed RESEARCH.md's Wave 0 Gaps note directly — no live endpoint exposes `ConnectedClients`/`EndpointSubscribers` counts, and adding one would be a protocol change out of D-04's scope, so the RUNBOOK documents reading the existing `Remaining connections: %d` / `Connections: %d` `LogHttpServer` lines instead.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Did not mark THRD-01/THRD-02 complete in REQUIREMENTS.md despite plan frontmatter listing them**
- **Found during:** Post-execution state-update step (requirements.mark-complete)
- **Issue:** This plan's frontmatter declares `requirements: [THRD-01, THRD-02]`, and the standard state-update step ran `requirements mark-complete THRD-01 THRD-02`, which checked both boxes and set their traceability status to "Complete." That is factually wrong: this plan only builds the D-01 verification harness (a test instrument) — it makes zero changes to `Source/FicsitRemoteMonitoring/*`. The actual inbound-marshal fix satisfying THRD-01 is `02-02-PLAN.md` (`requirements: [THRD-01]`) and the actual outbound-defer fix satisfying THRD-02 is `02-03-PLAN.md` (`requirements: [THRD-02]`) — both still unexecuted at the time this plan completed.
- **Fix:** Reverted `.planning/REQUIREMENTS.md`'s THRD-01/THRD-02 checkboxes and traceability table rows back to unchecked/"Pending" immediately after the automated mark-complete step ran, before the final metadata commit. Set this SUMMARY's `requirements-completed: []` instead of `[THRD-01, THRD-02]`.
- **Files modified:** `.planning/REQUIREMENTS.md`
- **Verification:** `git diff .planning/REQUIREMENTS.md` shows no net change vs. the pre-plan state; THRD-01/THRD-02 remain `[ ]`/"Pending" for Plans 02-02 and 02-03 to legitimately complete.
- **Committed in:** final metadata commit for this plan (REQUIREMENTS.md left unchanged from its pre-plan state, so no separate correction commit was needed)

---

**Total deviations:** 1 auto-fixed (1 bug — incorrect premature requirement completion, self-corrected before the final commit)
**Impact on plan:** No scope creep; this is a correction to a plan-frontmatter/tooling mismatch (the harness plan and the two implementation plans all declare overlapping requirement IDs), not new work. Both tasks' acceptance criteria (grep checks for `WebSocket`, absence of `ws` import, `subscribe`/`endpoints`/`fetch` presence, no `package.json`/`node_modules` under `build/tools/`, RUNBOOK grep checks for `ws-stress-harness.mjs` and `baseline`) all passed without modification. The additional live smoke-test run against the dedicated server (`:8091`) and the log-line confirmation were performed as part of verifying Task 1's `<done>` criterion ("turns a server crash/hang into a non-zero exit") beyond the plan's minimum automated `<verify>` block, since a live server happened to be running and deployed on this machine — this is standard verification-before-completion practice, not a deviation from what was built.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required. The harness requires no new dependencies and no configuration beyond an already-deployed FRM build with `uWS.Autostart=1` (covered by Phase 1's RUNBOOK).

## Next Phase Readiness
- The D-01 verification instrument now exists and is proven to work end-to-end against the live dedicated server (99/99 clean churn cycles, HTTP 200 liveness probe, confirmed no connection-count leak via server logs) — Plans 02 (inbound marshal) and 03 (outbound defer) can each run this harness independently to soak-test their marshaling changes as required by the plan's objective.
- No blockers. The short smoke run in this plan (3 clients / 5s) only validates the harness itself against the current (pre-fix) code; the full ~5–10 min sustained soak run against the marshaled implementation is deferred to the phase-gate verification called out in `02-VALIDATION.md`'s Sampling Rate section, after Plans 02/03 land.
- `build/RUNBOOK.md`'s new section gives downstream plans (and `/gsd-verify-work`) a reproducible run command and an unambiguous pass criterion without needing to re-derive it from CONTEXT.md/RESEARCH.md.

---
*Phase: 02-thread-safe-websocket-request-handling*
*Completed: 2026-07-17*

## Self-Check: PASSED

- FOUND: build/tools/ws-stress-harness.mjs
- FOUND: build/RUNBOOK.md WebSocket stress harness section (grep 'ws-stress-harness')
- FOUND: commit 00bd9e1 (Task 1)
- FOUND: commit d01bf03 (Task 2)
