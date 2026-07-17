---
phase: 04-request-validation-hardening
plan: 02
subsystem: api
tags: [websocket, uWebSockets, json-validation, unreal-json]

# Dependency graph
requires:
  - phase: 04-01
    provides: "build/tools/ws-validation-probe.mjs — Wave-0 malformed-payload probe encoding every VALD-01 case this validator must satisfy"
provides:
  - "AFicsitRemoteMonitoring::ValidateWSSubscriptionEnvelope — strict, synchronous, GET-only WS subscribe/unsubscribe envelope validator"
  - "ProcessClientRequest wired to the validator, sending a direct {\"error\":...} frame on any invalid input while keeping the connection open"
  - "OnMessageReceived's JSON-parse-failure path now gives client feedback instead of a silent server-side-only log"
affects: [04-03-live-verification]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Synchronous loop-thread envelope validation before the game-thread AsyncTask hop — validation and its ws->send() error frame never need Loop::defer()/TWeakObjectPtr; only the actual EndpointSubscribers mutation crosses to the game thread, unchanged from Phase 2."
    - "GET-only registry matching for WS subscriptions (APIName == Name && Method == \"GET\") — closes a latent defect where a POST-only name could be silently subscribed and then error on every push tick forever."
    - "D-03 partial-success batching: per-entry type/registry problems are collected into ONE combined {\"error\":...} frame (capped at 20 entries + \"...and N more\"), while every surviving valid name still feeds the unchanged mutation loop."

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
    - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp

key-decisions:
  - "Non-string endpoints[] entries are treated as per-entry partial failures (D-03 batching), not a whole-request reject — resolves RESEARCH.md's Open Question/Assumption A1 per the research recommendation."
  - "Duplicate valid names within a single batch are deduplicated via AddUnique into OutValidNames, keeping subscribe idempotent without touching EndpointSubscribers from the validator."
  - "Reported-problems list capped at 20 entries with an '...and N more' suffix as a DoS backstop (T-04-03) against a maliciously large all-invalid endpoints array."
  - "No new send-helper method was added; the ws->send({\"error\":...}) construction is inlined identically at both call sites (OnMessageReceived's parse-failure branch and ProcessClientRequest's validation-failure branch) per the plan's exact two-file artifact scope."

patterns-established:
  - "New private validator methods that only need already-parsed JSON + the immutable APIEndpoints registry belong on the uWS loop thread, synchronous, with a direct ws->send() for any error frame — no thread-hop machinery required."

requirements-completed: [VALD-01]

coverage:
  - id: D1
    description: "ValidateWSSubscriptionEnvelope strictly validates action (subscribe/unsubscribe) and endpoints (string or array of strings) using TryGetStringField/TryGetArrayField + EJson::String checks, matches names against APIEndpoints requiring Method==GET, and compiles cleanly"
    requirement: VALD-01
    verification:
      - kind: other
        ref: "bash build/package.sh compile"
        status: pass
      - kind: other
        ref: "grep ValidateWSSubscriptionEnvelope/TryGetStringField/TryGetArrayField/EJson::String/ContainsByPredicate/Method == TEXT(\"GET\") in FicsitRemoteMonitoring.h/.cpp"
        status: pass
    human_judgment: false
  - id: D2
    description: "ProcessClientRequest sends a direct {\"error\":...} frame (via GenerateError, not AddErrorJson) on any invalid WS request, keeps the connection open (no ws->close introduced), and forwards only validated GET names to the unchanged game-thread mutation loop; OnMessageReceived sends a parse-failure error frame"
    requirement: VALD-01
    verification:
      - kind: other
        ref: "bash build/package.sh compile"
        status: pass
      - kind: other
        ref: "grep for ws->send(...uWS::OpCode::TEXT) at both call sites; grep confirms no ws->close( introduced in the 591-689 region"
        status: pass
    human_judgment: false
  - id: D3
    description: "Live-server behavioral proof of SC#1 (unknown/POST-only endpoint rejection), SC#2 (malformed action/endpoints rejection), SC#3 (no regression for valid clients) and D-03 partial success, run against a deployed server via build/tools/ws-validation-probe.mjs"
    requirement: VALD-01
    verification: []
    human_judgment: true
    rationale: "This plan only implements and compile-verifies the validator (no automated test framework exists per CLAUDE.md). Full behavioral execution against a live dedicated server is explicitly deferred to Plan 03's live-verification checkpoint, per the plan's own <verification> section."

duration: 12min
completed: 2026-07-17
status: complete
---

# Phase 4 Plan 2: WS Request Validation Hardening Summary

**New `ValidateWSSubscriptionEnvelope` method enforces strict action/endpoints typing and GET-only registry matching on the WebSocket subscribe path, replacing silent coercion with descriptive `{"error": ...}` frames while keeping connections open and preserving the unchanged game-thread mutation body**

## Performance

- **Duration:** 12 min
- **Started:** 2026-07-17T19:07:46Z
- **Completed:** 2026-07-17T19:19:30Z
- **Tasks:** 2
- **Files modified:** 2

## Accomplishments
- Added `AFicsitRemoteMonitoring::ValidateWSSubscriptionEnvelope`, a private, synchronous, loop-thread-only validator: strict `TryGetStringField`/`TryGetArrayField` + `EJson::String` extraction (never the silently-coercing `GetStringField`/`AsString`), GET-only registry matching via `ContainsByPredicate`, and D-03 partial-success problem collection capped at 20 entries
- Wired the validator into `ProcessClientRequest` ahead of the existing `AsyncTask(GameThread, ...)` hop; any non-empty error message is sent as a direct, synchronous `ws->send({"error": ...}, uWS::OpCode::TEXT)` frame (built via `GenerateError` + `JsonObjectToString`, not `AddErrorJson`) with the connection always kept open — only surviving `ValidNames` reach the byte-for-byte-unchanged subscribe/unsubscribe mutation loop
- `OnMessageReceived`'s JSON-deserialize-failure branch now also sends a descriptive error frame instead of only logging server-side, closing the last silent-drop gap (D-02)
- Both tasks verified clean via `bash build/package.sh compile` (no automated test framework exists for this project)

## Task Commits

1. **Task 1: Implement the ValidateWSSubscriptionEnvelope validator** - `93e87cd` (feat)
2. **Task 2: Wire the validator into ProcessClientRequest and add parse-failure feedback** - `0f4f1ce` (feat)

## Files Created/Modified
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` - Declared the new private `ValidateWSSubscriptionEnvelope` method, co-located with `AddErrorJson`
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` - Defined `ValidateWSSubscriptionEnvelope`; rewrote `ProcessClientRequest`'s extraction/dispatch prefix to call it and send error frames; added the parse-failure error frame to `OnMessageReceived`

## Decisions Made
- Non-string `endpoints[]` entries are per-entry partial failures reported alongside unknown-name problems in one combined error frame, not a whole-request reject (resolves RESEARCH.md Assumption A1 per its own recommendation)
- `OutValidNames` uses `AddUnique` to make a batch with a repeated valid name idempotent without the validator ever touching `EndpointSubscribers` (that stays exclusively game-thread-owned, per Pitfall 4)
- Capped the reported-problems list at 20 entries + "...and N more" as a defense-in-depth backstop against a maliciously large all-invalid `endpoints` array (T-04-03), on top of uWS's existing 16KB receive-buffer bound
- No separate error-frame-building helper method was introduced; the `GenerateError`/`JsonObjectToString`/`FTCHARToUTF8`/`ws->send()` sequence is inlined identically at both call sites, keeping the change scoped to exactly the two files/functions the plan names

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Fixed a UHT parse error from an accidental early comment terminator in the header doc comment**
- **Found during:** Task 1 (first `bash build/package.sh compile` run)
- **Issue:** The initial `/** ... */` Doxygen-style comment for the new method declaration contained the literal substring `TryGet*/EJson::String`, whose `*/` prematurely closed the block comment mid-sentence, cascading into ~20 UHT/compiler errors (`no type named 'String' in 'EJson'`, `unexpected character <U+2014>`, GENERATED_BODY macro corruption, etc.)
- **Fix:** Reworded the comment to avoid any `*/` substring (`TryGet-family plus explicit EJson::String checks`) and replaced em-dashes with `--` for consistency
- **Files modified:** Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
- **Verification:** Re-ran `bash build/package.sh compile` — succeeded with `Result: Succeeded`
- **Committed in:** 93e87cd (part of Task 1 commit — fixed before commit, not a separate commit)

---

**Total deviations:** 1 auto-fixed (1 bug — comment-syntax compile break, fixed before the task's commit)
**Impact on plan:** No scope creep; a pre-commit compile-verification catch, not a behavioral or architectural change.

## Issues Encountered
None beyond the auto-fixed comment-syntax issue above.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- `ValidateWSSubscriptionEnvelope` is implemented, wired into both WS entry points, and compiles cleanly against the full SML/UE5 toolchain
- HTTP's `CallEndpoint` and the existing game-thread subscriber-mutation body are untouched, per D-01/SC#3
- Behavioral verification (SC#1/SC#2/SC#3/D-03 against a live deployed server via `build/tools/ws-validation-probe.mjs`) is the explicit scope of Plan 03 — no blockers identified for that plan to proceed
- No `ws->close()` was introduced on any validation/parse-failure path; connections stay open per D-02

---
*Phase: 04-request-validation-hardening*
*Completed: 2026-07-17*

## Self-Check: PASSED
