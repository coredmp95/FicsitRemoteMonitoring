---
phase: 04-request-validation-hardening
plan: 01
subsystem: testing
tags: [websocket, nodejs, validation-probe, uWebSockets]

# Dependency graph
requires:
  - phase: 02-thread-safe-websocket-request-handling
    provides: "ws-stress-harness.mjs conventions (Node built-in WebSocket/fetch, no new dependency) this probe mirrors"
provides:
  - "build/tools/ws-validation-probe.mjs — Wave-0 malformed-payload WS probe encoding every VALD-01 verification case"
  - "Concrete acceptance target for Plan 02's C++ validator (ValidateWSSubscriptionEnvelope)"
  - "The instrument Plan 03's live-verification checkpoint will run against a deployed server"
affects: [04-02-validation-hardening, 04-03-live-verification]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Wave-0 failing-test-first probe pattern: a throwaway Node script encodes behavioral acceptance criteria BEFORE the C++ implementation exists, mirroring Phase 2's ws-stress-harness.mjs conventions (DEFAULTS object, printUsage(), switch-based parseArgs, Node built-in WebSocket/fetch, explicit exit-code contract)."

key-files:
  created: [build/tools/ws-validation-probe.mjs]
  modified: []

key-decisions:
  - "Each probe case opens its own fresh WebSocket connection (rather than sharing one socket across cases) to keep frame collection windows isolated and avoid cross-case timing interference from the push-data loop."
  - "collectFrames() never rejects on timeout — an empty frame list within the window is itself a meaningful, assertable result (\"no error frame arrived\"), matching the malformed-case failure mode the probe needs to detect."
  - "The unparseable-JSON case explicitly re-sends a well-formed unsubscribe frame after the raw '{not json' payload to prove the socket is genuinely still usable (not just un-closed-yet), directly verifying D-02's 'keep the connection open' requirement."
  - "Mixed valid/invalid case (D-03) asserts the error frame does NOT mention the valid entry (getWorldInv) in addition to asserting the invalid entry's push data does NOT flow — pinning down the 'list only the invalid ones' partial-success contract precisely."

patterns-established:
  - "Wave-0 probe script convention: DEFAULTS object + printUsage() + switch-based parseArgs(argv) + Node built-in WebSocket/fetch + explicit numeric exit-code contract documented in both the header comment and printUsage() output — matches ws-stress-harness.mjs exactly for consistency across the project's manual-verification tooling."

requirements-completed: [VALD-01]

coverage:
  - id: D1
    description: "Wave-0 WS validation probe script exists, is dependency-free, and syntax-checks clean"
    requirement: VALD-01
    verification:
      - kind: other
        ref: "node --check build/tools/ws-validation-probe.mjs"
        status: pass
      - kind: other
        ref: "node build/tools/ws-validation-probe.mjs --help"
        status: pass
    human_judgment: false
  - id: D2
    description: "Probe encodes all eight VALD-01 verification cases (unknown endpoint, GET-only rejection, missing/unknown action, wrong-typed endpoints, mixed valid/invalid partial success, unparseable JSON, well-formed regression) against a live deployed server"
    requirement: VALD-01
    verification: []
    human_judgment: true
    rationale: "This plan only authors the probe script (Wave 0, no server-side validator exists yet). Full behavioral execution against a live dedicated server happens in Plan 03 after Plan 02 implements ValidateWSSubscriptionEnvelope — cannot be automatically verified until then."

duration: 5min
completed: 2026-07-17
status: complete
---

# Phase 4 Plan 1: Wave-0 WS Validation Probe Summary

**Zero-dependency Node WS probe (`build/tools/ws-validation-probe.mjs`) encoding all eight VALD-01 malformed/well-formed payload cases, mirroring Phase 2's `ws-stress-harness.mjs` conventions**

## Performance

- **Duration:** 5 min
- **Started:** 2026-07-17T19:05:04Z
- **Completed:** 2026-07-17T19:07:46Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Created `build/tools/ws-validation-probe.mjs` implementing every VALD-01 test-map row from `04-VALIDATION.md`: unknown endpoint name, real POST-only name (`setSwitches`) GET-only rejection, missing action, unknown action, wrong-typed `endpoints` field, mixed valid/invalid array (D-03 partial success), unparseable JSON (D-02 connection-stays-open), and the well-formed regression case
- Followed `ws-stress-harness.mjs`'s exact structural conventions: shebang, header comment, `DEFAULTS` object, `printUsage()`, switch-based `parseArgs(argv)`, Node built-in `WebSocket`/`fetch` only — zero new dependency
- Implemented the exit-code contract: `0` = all cases as expected, `1` = a validation case regressed, `2` = connection/protocol error
- `--help` prints usage and exits `0` without opening a connection; `node --check` passes clean

## Task Commits

1. **Task 1: Author the Wave-0 WS validation probe** - `87483ad` (feat)

_No plan metadata commit yet — pending final state-update commit per execute-plan workflow._

## Files Created/Modified
- `build/tools/ws-validation-probe.mjs` - New throwaway probe script; 8 case functions (`caseUnknownEndpoint`, `caseGetOnlyRejection`, `caseMissingAction`, `caseUnknownAction`, `caseWrongTypedEndpoints`, `caseMixedValidInvalid`, `caseUnparseableJson`, `caseWellFormedRegression`) plus shared `openSocket`/`collectFrames`/`runCase` helpers and a `main()` that runs the battery sequentially and aggregates PASS/FAIL results to a stderr summary

## Decisions Made
- Each case opens a fresh WebSocket connection rather than reusing one socket across cases, to keep each case's frame-collection window isolated from other cases' push-data timing
- `collectFrames()` resolves (never rejects) on its timeout window — an empty frame list is itself a valid, assertable "no error frame arrived" result, which is exactly the failure mode several malformed cases need to detect
- The unparseable-JSON case sends a second, well-formed frame after the raw `{not json` payload to prove the socket is genuinely still open and usable (not just "hasn't closed yet"), directly verifying D-02
- The mixed valid/invalid case asserts the error frame does NOT mention the valid entry name, in addition to asserting the invalid entry's push data doesn't flow — this pins down D-03's "list only the invalid ones" wording precisely rather than just checking *an* error frame exists

## Deviations from Plan

None - plan executed exactly as written. All acceptance criteria (syntax check, `--help` usage, per-case name greps, no `package.json`, `WebSocket` present with `require('ws')`/`from 'ws'` absent) verified directly.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- `build/tools/ws-validation-probe.mjs` exists and is ready to serve as the acceptance target for Plan 02's `ValidateWSSubscriptionEnvelope` C++ implementation
- Full behavioral execution (running the probe against a live deployed dedicated server) is deferred to Plan 03's live-verification checkpoint, per the plan's own scope — no server-side validator exists yet at this point in the phase
- No blockers for Plan 02 to proceed

---
*Phase: 04-request-validation-hardening*
*Completed: 2026-07-17*

## Self-Check: PASSED

- FOUND: build/tools/ws-validation-probe.mjs
- FOUND: 87483ad (Task 1 commit)
