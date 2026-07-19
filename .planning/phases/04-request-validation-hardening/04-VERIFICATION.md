---
phase: 04-request-validation-hardening
verified: 2026-07-17T19:47:23Z
status: passed
score: 3/3 must-haves verified
behavior_unverified: 0
overrides_applied: 0
---

# Phase 4: Request Validation Hardening Verification Report

**Phase Goal:** Malformed or malicious JSON API requests are rejected with a clear error response before reaching endpoint handler logic, instead of risking undefined behavior.
**Verified:** 2026-07-17T19:47:23Z
**Status:** passed
**Re-verification:** No — initial verification

## Goal Achievement

### Observable Truths

| # | Truth (Success Criterion) | Status | Evidence |
|---|------|--------|----------|
| 1 | SC#1: A request naming an endpoint not present in the registry returns a descriptive error response instead of being dispatched to a handler. | VERIFIED | Source: `ValidateWSSubscriptionEnvelope` (`FicsitRemoteMonitoring.cpp:1269-1284`) matches names via `APIEndpoints.ContainsByPredicate(APIName==Name && Method=="GET")`, collecting unknown names as `Problems`. Live re-run of `node build/tools/ws-validation-probe.mjs --host 127.0.0.1 --port 8091 --timeout-ms 8000` against the currently-running dedicated server (this session, not just the SUMMARY's prior run) returned **8/8 PASS**, including `unknown-endpoint-name` (`"Unknown endpoint: definitelyNotARealEndpoint"`) and `get-only-rejection-setSwitches` (POST-only endpoint rejected at subscribe time, no push frame ever arrives). No mutation of `EndpointSubscribers` occurs for rejected names — the `AsyncTask` block only ever receives `ValidNames` (`ProcessClientRequest`, `FicsitRemoteMonitoring.cpp:649-663`). |
| 2 | SC#2: A request with missing required fields, or fields of the wrong type, is rejected before endpoint handler logic executes. | VERIFIED (with a noted implementation-path caveat — see Anti-Patterns) | Source: strict `TryGetStringField`/`TryGetArrayField` + `EJson::String` checks reject missing `action`, unknown `action`, missing/`null`/object `endpoints`, and non-string array entries (`FicsitRemoteMonitoring.cpp:1217-1301`). Live probe cases `missing-action`, `unknown-action`, `wrong-typed-endpoints`, and `mixed-valid-invalid-partial-success` all PASS. I additionally hand-probed `endpoints: {}` and `endpoints: null` live and confirmed the dedicated "must be a string or an array of strings" whole-request-reject message. In every case tested, dispatch never reaches endpoint-handler logic — `ProcessClientRequest` returns before the `AsyncTask` when `ValidNames.Num()==0` (`FicsitRemoteMonitoring.cpp:649`). |
| 3 | SC#3: Existing well-formed requests continue to succeed exactly as before — no regression for valid clients. | VERIFIED | `CallEndpoint` (HTTP path) has zero diff lines across the phase's commits (`git diff 93e87cd^..0f4f1ce -- FicsitRemoteMonitoring.cpp` shows no hunk touching `CallEndpoint`) — confirmed live: `curl http://127.0.0.1:8091/api/getWorldInv` → HTTP 200, `curl http://127.0.0.1:8091/api/definitelyNotARealEndpoint` → HTTP 404 `{"error":"No matching endpoint found."}` (untouched 404 behavior). The unchanged game-thread mutation body (`FicsitRemoteMonitoring.cpp:663-684`) is byte-identical in intent to pre-phase code. Live probe's `well-formed-regression` case PASSED (`subscribe getWorldInv` → push data, no error frame). I additionally re-ran the SC#3 stress harness live: `node build/tools/ws-stress-harness.mjs --host 127.0.0.1 --port 8091 --clients 10 --duration 10` → exit 0, 332/332 clean closes, 0 unexpected closes, 0 errors, liveness HTTP 200. |

**Score:** 3/3 truths verified (0 present, behavior-unverified)

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` | new private `ValidateWSSubscriptionEnvelope` declaration | VERIFIED | Line 242: `bool ValidateWSSubscriptionEnvelope(const TSharedPtr<FJsonObject>& JsonRequest, FString& OutAction, TArray<FString>& OutValidNames, FString& OutErrorMessage) const;` — matches the plan's exact signature. |
| `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` | new `ValidateWSSubscriptionEnvelope` definition; modified `ProcessClientRequest`/`OnMessageReceived` | VERIFIED | Definition at line 1215 (90-line body). `ProcessClientRequest` (line 618) calls it at line 634, sends the error frame at 636-647, and only forwards `ValidNames` to the unchanged `AsyncTask` (line 652). `OnMessageReceived` (line 591) sends a parse-failure error frame at 607-614. |
| `build/tools/ws-validation-probe.mjs` | Wave-0 probe encoding all 8 VALD-01 cases | VERIFIED, WIRED, and RE-EXECUTED THIS SESSION | 461-line script, zero new dependencies (Node built-in `WebSocket`/`fetch`), 8 case functions matching the SUMMARY's claims. Re-run live in this verification against the currently-deployed server: 8/8 PASS, exit 0. |

### Key Link Verification

| From | To | Via | Status | Details |
|------|-----|-----|--------|---------|
| `ProcessClientRequest` | `ValidateWSSubscriptionEnvelope` | synchronous call before `AsyncTask(GameThread)` hop | WIRED | Confirmed at `FicsitRemoteMonitoring.cpp:634`, before the `AsyncTask` at line 652. |
| `ValidateWSSubscriptionEnvelope` | `APIEndpoints` registry | `ContainsByPredicate(APIName==Name && Method=="GET")` | WIRED | Confirmed at line 1271-1274; live probe's `get-only-rejection-setSwitches` case confirms the GET-only constraint is enforced (POST-only `setSwitches` rejected). |
| Validation failure path | client | `GenerateError` + `JsonObjectToString` + direct `ws->send(..., uWS::OpCode::TEXT)` | WIRED | Confirmed at both call sites (`FicsitRemoteMonitoring.cpp:611-614` and `643-646`); no `ws->close(` was introduced anywhere in the 591-1310 region (grep confirms the only `close(` match is a comment). Live probe confirms sockets remain open and usable after an error frame (`unparseable-json` case re-sends a follow-up frame and gets a response). |
| `ValidNames` | game-thread `AsyncTask` mutation loop | only validated names forwarded | WIRED | Confirmed at line 652 capture list and the unchanged loop body 663-684; `CallEndpoint` (HTTP) has zero diff across the phase's commits, confirming D-01's "HTTP untouched" constraint held. |

### Behavioral Spot-Checks (live, this session — not from SUMMARY)

| Behavior | Command | Result | Status |
|----------|---------|--------|--------|
| Full VALD-01 probe battery | `node build/tools/ws-validation-probe.mjs --host 127.0.0.1 --port 8091 --timeout-ms 8000` | 8/8 PASS, exit 0 | PASS |
| `endpoints: true` (boolean) live hand-probe | ad hoc WS script | `{"error":"Unknown endpoint: true"}` — rejected via registry-miss path, not the "wrong type" path (see Anti-Patterns) | PASS (behaviorally — request still rejected before dispatch) |
| `endpoints: {}` (object) live hand-probe | ad hoc WS script | `{"error":"'endpoints' field is required and must be a string or an array of strings."}` | PASS |
| `endpoints: null` live hand-probe | ad hoc WS script | same "must be a string or an array of strings" message | PASS |
| `action: 5` (number) live hand-probe | ad hoc WS script | `{"error":"Invalid or missing 'action' field (got '5')..."}` | PASS |
| HTTP regression: unknown endpoint | `curl http://127.0.0.1:8091/api/definitelyNotARealEndpoint` | HTTP 404, `{"error":"No matching endpoint found."}` | PASS |
| HTTP regression: known endpoint | `curl http://127.0.0.1:8091/api/getWorldInv` | HTTP 200 | PASS |
| SC#3 stress harness (fresh, this session) | `node build/tools/ws-stress-harness.mjs --host 127.0.0.1 --port 8091 --clients 10 --duration 10` | exit 0, 332/332 clean closes, 0 errors, liveness HTTP 200 | PASS |

### Requirements Coverage

| Requirement | Source Plan | Description | Status | Evidence |
|-------------|-------------|-------------|--------|----------|
| VALD-01 | 04-01, 04-02, 04-03 | `ProcessClientRequest` validates JSON payload structure before dispatch | SATISFIED | REQUIREMENTS.md marks it `[x] Complete`; source + live probe evidence above confirms it end-to-end. |
| PKG-01 | (out of scope — Phase 5) | Icon asset bundling | Not applicable to this phase | REQUIREMENTS.md correctly maps to Phase 5, still `[ ] Pending` — consistent with 04-CONTEXT.md's explicit scoping decision. Not a gap. |
| PKG-02 | (out of scope — Phase 5) | Fallback error page for missing web UI files | Not applicable to this phase | Same as above — correctly deferred, not a gap. |

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| `FicsitRemoteMonitoring.cpp` | 1252-1255 | `TryGetStringField(TEXT("endpoints"), SingleEndpoint)` silently succeeds for a JSON **number** or **boolean** top-level `endpoints` value (confirmed against the vendored UE `Json` module: `FJsonValueNumber::TryGetString` / `FJsonValueBoolean::TryGetString` both unconditionally stringify and return `true` — this is a genuine UE API quirk, not a coding mistake). As a result, `endpoints: 5` or `endpoints: true` do NOT hit the intended "must be a string or an array of strings" whole-request-reject branch (line 1259); instead they fall through to the per-name registry-lookup path and get rejected as an "Unknown endpoint: 5"/"Unknown endpoint: true" instead. `endpoints: {}` and `endpoints: null` correctly hit the intended wrong-type branch (object/null types do not override `TryGetString`, confirmed against UE source). | ℹ️ Info | Does **not** break SC#2's observable contract — the request is still rejected via an `{"error": ...}` frame before any handler/mutation logic runs (I verified this live for both cases). It does, however, contradict the code's own doc-comment claim ("Uses TryGetStringField/TryGetArrayField ... never GetStringField/AsString, which silently default/coerce") and the plan's stated acceptance framing ("reject a wrong-typed endpoints field... e.g. number/object" implies a dedicated type-error message) for the number/boolean subcases specifically. Recommend a follow-up: add an explicit `EndpointsField->Type` check before falling into the single-string branch, so number/boolean values get the intended "wrong type" message rather than an accidental-but-still-correct "unknown endpoint" rejection. Not a blocker — flagging for awareness since the phase's SUMMARY.md/code-comments claim stricter coercion-avoidance than what the vendored UE Json API actually delivers for this one field. |

No `TBD`/`FIXME`/`XXX`/`TODO`/`HACK`/`PLACEHOLDER` markers found in any file modified by this phase.

### Human Verification Required

None. All success criteria were confirmed directly against a live, currently-running dedicated server in this verification session (not merely trusted from SUMMARY.md), including a fresh 8/8 probe run, 4 additional hand-crafted edge-case probes, HTTP regression checks, and a fresh stress-harness run.

### Gaps Summary

No gaps. All three phase success criteria are demonstrably true against the live deployed build:
- SC#1 (unknown endpoint → descriptive error, no dispatch): VERIFIED live.
- SC#2 (missing/wrong-typed fields → rejected before handler logic): VERIFIED live, with one documented implementation-path nuance (Anti-Patterns table) that does not affect the observable outcome.
- SC#3 (no regression for valid clients): VERIFIED live — HTTP path byte-identical (no diff), WS well-formed case succeeds, stress harness clean.

The only informational note is the `TryGetStringField` number/boolean coercion quirk documented above — it is a real deviation from the phase's stated "strict, non-coercing" design intent for one narrow subcase, but it does not cause any malformed request to reach endpoint-handler logic, so it does not block phase completion.

---

_Verified: 2026-07-17T19:47:23Z_
_Verifier: Claude (gsd-verifier)_
