---
phase: 04-request-validation-hardening
plan: 03
subsystem: testing
tags: [websocket, validation, uWebSockets, dedicated-server, node-probe, smoke-test]

requires:
  - phase: 04-request-validation-hardening
    provides: "ws-validation-probe.mjs (Plan 01) and ValidateWSSubscriptionEnvelope (Plan 02)"
provides:
  - "Live confirmation that VALD-01 request-envelope validation works end-to-end against a deployed dedicated server"
  - "SC#3 regression proof: valid clients unaffected under 25-client connection churn"
affects: [dedicated-server-asset-packaging, verification]

tech-stack:
  added: []
  patterns:
    - "Live WS probe verification against a deployed GameFeatures build (no automated test framework)"

key-files:
  created:
    - ".planning/phases/04-request-validation-hardening/04-03-SUMMARY.md"
  modified: []

key-decisions:
  - "Verified against the colocated dev server on uWS.Port 8091 (8080 is the colocated wine game client)"
  - "The probe default --timeout-ms 3000 is too tight for the getWorldInv push cadence; --timeout-ms 8000 reliably catches a push tick (probe-timing, not a code regression)"

patterns-established:
  - "Deploy loop: package.sh package -> unzip LinuxServer.zip under Mods/GameFeatures/ -> restart FactoryServer.sh -> confirm 'Discovered 3 world modules' + endpoint count"

requirements-completed: [VALD-01]

coverage:
  - id: D1
    description: "Malformed WS requests (unknown endpoint, POST-only endpoint, missing/unknown action, wrong-typed endpoints, non-string entry, unparseable JSON) each return a descriptive {\"error\": ...} frame with the connection kept open — verified live"
    requirement: "VALD-01"
    verification:
      - kind: e2e
        ref: "node build/tools/ws-validation-probe.mjs --host 127.0.0.1 --port 8091 --timeout-ms 8000 (8/8 PASS, exit 0)"
        status: pass
    human_judgment: false
  - id: D2
    description: "Partial success (D-03): a mixed valid/invalid batch reports only the invalid entry AND still delivers getWorldInv push data"
    requirement: "VALD-01"
    verification:
      - kind: e2e
        ref: "ws-validation-probe.mjs case mixed-valid-invalid-partial-success (PASS)"
        status: pass
    human_judgment: false
  - id: D3
    description: "SC#3 no regression for valid clients: well-formed subscribe succeeds unchanged and 25-client churn leaves 0 leaked connections"
    requirement: "VALD-01"
    verification:
      - kind: e2e
        ref: "node build/tools/ws-stress-harness.mjs --host 127.0.0.1 --port 8091 --clients 25 --duration 60 (exit 0, 4955/4955 clean closes, HTTP 200)"
        status: pass
    human_judgment: false

duration: ~10min
completed: 2026-07-17
status: complete
---

# Phase 4: Request Validation Hardening — Plan 03 (Live Verification) Summary

**VALD-01 verified live on the deployed dedicated server: 8/8 malformed-payload probe cases pass (descriptive `{"error"}` frames, connection stays open, D-03 partial success), and the SC#3 churn harness leaves zero leaked connections.**

## Performance

- **Duration:** ~10 min (deploy + restart + verification)
- **Started:** 2026-07-17T19:25Z
- **Completed:** 2026-07-17T19:35Z
- **Tasks:** 1 (human-verify checkpoint)
- **Files modified:** 0 (verification-only)

## Accomplishments
- Packaged the Plan 02 build (`BUILD SUCCESSFUL`, ~3m21s), deployed `FicsitRemoteMonitoring-LinuxServer.zip` under `Mods/GameFeatures/FicsitRemoteMonitoring/`, and restarted the dedicated server.
- Server came up healthy: **Discovered 3 world modules** (SML + ArduinoKit + FRM), **93 API endpoints** registered, game feature **Active**, uWS API answering **HTTP 200 on port 8091**.
- `ws-validation-probe.mjs` → **8/8 PASS** (unknown endpoint, GET-only `setSwitches` rejection, missing/unknown action, wrong-typed `endpoints`, non-string entry / D-03 partial success, unparseable JSON, well-formed regression).
- `ws-stress-harness.mjs --clients 25 --duration 60` → **exit 0**, 4955/4955 sockets closed cleanly, 0 unexpected closes, 0 errors, liveness probe HTTP 200 (SC#3).

## Task Commits

Verification-only checkpoint — no source commits for this plan. Verified artifacts were committed under Plans 01 (`87483ad`) and 02 (`93e87cd`, `0f4f1ce`).

## Files Created/Modified
- `.planning/phases/04-request-validation-hardening/04-03-SUMMARY.md` — this verification record.

## Decisions Made
- Ran verification against `uWS.Port 8091` (the colocated dev server's configured port; 8080 is the wine game client).
- Confirmed the flagged planner assumptions (A1): a non-string `endpoints` entry is a per-entry partial failure (invalid entry reported, valid names still subscribed), and an empty/absent `endpoints` is a no-op — both hold against real server behavior.

## Deviations from Plan
None — the checkpoint's verification steps were executed as written.

## Issues Encountered
- **Transient bind warning:** on restart the server logged `Port 8091 unavailable: Bind failed` because the prior instance's socket had not fully released; it retried and bound successfully (confirmed by HTTP 200 and `ss` showing the new PID on 8091). No action needed.
- **Probe timeout tuning:** the well-formed-regression case failed once at the default `--timeout-ms 3000` (missed the push tick) and passed at `--timeout-ms 8000`. This is a probe-timing artifact, not a validator regression — the partial-success case received `getWorldInv` push data through the same validated path.

## User Setup Required
None.

## Next Phase Readiness
- Phase 4 (VALD-01) is complete and live-verified. The dedicated server is running the validation-hardened build.
- **Note for Phase 5:** REQUIREMENTS.md traceability still maps PKG-01/PKG-02 to Phase 4; they were intentionally scoped out here and belong with Phase 5 (Dedicated-Server Asset Packaging) — re-map before/at Phase 5 planning.

---
*Phase: 04-request-validation-hardening*
*Completed: 2026-07-17*
