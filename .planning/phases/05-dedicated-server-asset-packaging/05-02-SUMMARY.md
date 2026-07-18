---
phase: 05-dedicated-server-asset-packaging
plan: 02
subsystem: api
tags: [uwebsockets, http-server, fallback-page, dedicated-server]

# Dependency graph
requires:
  - phase: 05-dedicated-server-asset-packaging (05-01)
    provides: build/RUNBOOK.md structure (this plan appends a new smoke-test subsection to Step 6)
provides:
  - UFRM_RequestLibrary::SendFallbackPage — shared inline-HTML 503 response emitter
  - Page-vs-sub-resource discriminator wired at both web-UI-missing-file failure sites
  - build/RUNBOOK.md PKG-02 fallback-page curl smoke battery
affects: [future packaging/release documentation work, any future work touching FicsitRemoteMonitoring.cpp's /* or HandleGetRequest handlers]

# Tech tracking
tech-stack:
  added: []
  patterns: ["Inline FString::Printf HTML response body (no file read) for error/fallback pages, mirroring the existing SendErrorJson/SendErrorMessage response-writing convention"]

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Public/FRM_Request.h
    - Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp
    - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
    - build/RUNBOOK.md

key-decisions:
  - "DocsURL is a file-scope static const FString in FicsitRemoteMonitoring.cpp (not a new IPluginManager lookup) — matches FicsitRemoteMonitoring.uplugin's DocsURL field, avoids a new dependency for one string (per 05-RESEARCH.md Open Q2)"
  - "Page-vs-sub-resource discriminator is FPaths::GetExtension(...).ToLower() == empty/html/htm, applied identically at both call sites, reusing already-computed RelativePath/Extension variables rather than adding new parameters"
  - "Did not touch the /Icons/* handler or add path-traversal sanitization — both out of scope per 05-RESEARCH.md Pitfall 4 (pre-existing, accepted risk) and D-03 carve-outs"

patterns-established:
  - "Inline compile-time HTML string (FString::Printf) for fallback/error pages instead of reading a file, since the file being missing is itself the failure condition"

requirements-completed: [PKG-02]

coverage:
  - id: D1
    description: "UFRM_RequestLibrary::SendFallbackPage declared in FRM_Request.h and implemented in FRM_Request.cpp: emits 503 Service Unavailable, Content-Type text/html, AddResponseHeaders(res, false), body contains a DocsURL anchor and an /api/ still-live note"
    requirement: "PKG-02"
    verification:
      - kind: other
        ref: "grep -q 'SendFallbackPage' Source/FicsitRemoteMonitoring/Public/FRM_Request.h (match); grep -n 'writeStatus(\"503\\|text/html\\|AddResponseHeaders(res, false)\\|/api/\\|%s' Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp (all present); bash build/package.sh compile (Result: Succeeded)"
        status: pass
    human_judgment: false
  - id: D2
    description: "Both failure sites in FicsitRemoteMonitoring.cpp (the /* catch-all else branch and HandleGetRequest's !FileLoaded branch) route page-shaped requests (empty/.html/.htm extension) to SendFallbackPage, while all other extensions keep their unchanged existing behavior (HandleApiRequest JSON 404 / 500 SendErrorMessage); the /Icons/* handler is untouched"
    requirement: "PKG-02"
    verification:
      - kind: other
        ref: "grep -c 'SendFallbackPage' Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp returns 2; git diff Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp shows no lines touched inside the /Icons/* app.get block; bash build/package.sh compile (Result: Succeeded)"
        status: pass
    human_judgment: false
  - id: D3
    description: "build/RUNBOOK.md documents a restorable PKG-02 curl smoke battery (rename www/ aside -> curl 5-case battery -> restore www/) covering /index.html 503 + body check, missing sub-resource 404 JSON, /Icons/* 404, /api/* JSON, and restored /index.html 200"
    requirement: "PKG-02"
    verification:
      - kind: other
        ref: "grep -q '503' build/RUNBOOK.md && grep -q '_next/static/nonexistent' build/RUNBOOK.md && grep -q 'nonexistentEndpoint' build/RUNBOOK.md => OK; grep -c 'Icon release workflow (PKG-01)' build/RUNBOOK.md returns 1 (no PKG-01 duplication)"
        status: pass
    human_judgment: false
  - id: D4
    description: "End-to-end proof on a real deployed dedicated server: renaming www/ aside and running the RUNBOOK PKG-02 battery actually produces a 503 branded page for /index.html while sub-resource/Icons/api paths keep their documented behavior, and restoring www/ returns 200"
    verification: []
    human_judgment: true
    rationale: "Requires an actual packaged build deployed to the dedicated server with the uWS listener running (per 05-01-SUMMARY.md, the full package+deploy+curl cycle was out of scope for that plan too, and remains an open manual check per this plan's own <verification> section's 'Per-wave (manual...)' line). This plan proved compile-time correctness and source-level discriminator logic; the live-server curl battery is documented but not executed here."

# Metrics
duration: 3min
completed: 2026-07-18
status: complete
---

# Phase 5 Plan 2: Branded Fallback Page for Missing Web UI Files Summary

**Added `UFRM_RequestLibrary::SendFallbackPage` — an inline-HTML 503 emitter wired into both web-UI-missing-file failure sites in `FicsitRemoteMonitoring.cpp`, leaving sub-resource, `/Icons/*`, and `/api/*` responses on their unchanged 404/JSON behavior**

## Performance

- **Duration:** 3 min (source edits + two compile cycles + doc addition, no packaging/deploy cycle)
- **Started:** 2026-07-18T16:59:00Z
- **Completed:** 2026-07-18T17:02:15Z
- **Tasks:** 3
- **Files modified:** 4

## Accomplishments
- Added `UFRM_RequestLibrary::SendFallbackPage(res, DocsURL)` — a shared emitter that writes a 503, sets `Content-Type: text/html`, calls `AddResponseHeaders(res, false)`, and ends with an inline `FString::Printf` HTML body carrying a DocsURL anchor and an "/api/ still live" note
- Wired a file-scope `DocsURL` constant (matching `FicsitRemoteMonitoring.uplugin`'s value) and both call sites: the `/*` catch-all's else branch (page-shaped extensionless/`.html`/`.htm` requests) and `HandleGetRequest`'s `!FileLoaded` branch (reusing the already-computed `Extension` variable)
- Confirmed via `git diff` that the `/Icons/*` handler was not touched, and that non-page extensions (`.js`/`.css`/`.avif`/`.woff2`/`.png`) still fall through to the pre-existing `HandleApiRequest`/`SendErrorMessage` paths
- Documented a restorable PKG-02 curl smoke battery in `build/RUNBOOK.md`'s Step 6, covering all five carve-out edges (503 + body check, missing-sub-resource 404 JSON, `/Icons/*` 404, `/api/*` JSON, restored 200)
- Both compile cycles (`bash build/package.sh compile`) succeeded

## Task Commits

Each task was committed atomically:

1. **Task 1: Add the SendFallbackPage emitter (declaration + inline-HTML 503 body)** - `1100c51` (feat)
2. **Task 2: Wire the DocsURL constant and both fallback call sites** - `e532b0b` (feat)
3. **Task 3: Add the PKG-02 fallback smoke sequence to RUNBOOK** - `74569df` (docs)

**Plan metadata:** commit to follow (docs: complete plan)

## Files Created/Modified
- `Source/FicsitRemoteMonitoring/Public/FRM_Request.h` - Declared `SendFallbackPage` beside `SendErrorJson`/`SendErrorMessage`
- `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp` - Implemented `SendFallbackPage`: inline HTML, 503, text/html, `AddResponseHeaders(res, false)`
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` - Added file-scope `DocsURL` constant; wired the `/*` catch-all else branch and `HandleGetRequest`'s `!FileLoaded` branch to route page-shaped requests through `SendFallbackPage`
- `build/RUNBOOK.md` - Added "PKG-02 fallback-page smoke test" subsection under Step 6

## Decisions Made
- `DocsURL` is a file-scope `static const FString` in `FicsitRemoteMonitoring.cpp` (readable from both the `/*` lambda by capture and the `HandleGetRequest` member function directly), rather than a new `IPluginManager` lookup — avoids a new dependency for one hardcoded string, per 05-RESEARCH.md Open Q2
- Reused the already-computed `RelativePath` (site 1) and `Extension` (site 2) variables for the page-vs-sub-resource discriminator instead of adding new parameters or recomputing — keeps the diff minimal and avoids introducing a second source of truth for extension parsing
- Did not add path-traversal sanitization to either site (05-RESEARCH.md Pitfall 4 / threat register T-05B-01 — pre-existing, accepted, out of scope) and did not modify the `/Icons/*` handler at all

## Deviations from Plan

None - plan executed exactly as written. All three tasks completed with the exact acceptance criteria specified: `SendFallbackPage` declared/implemented with the mandated response-writing order, exactly two call sites wired with the extension discriminator, the `/Icons/*` handler untouched, and the RUNBOOK subsection covering all five carve-out cases without duplicating PKG-01 content.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Both PKG-01 (icon bundling, 05-01) and PKG-02 (fallback page, this plan) are now source-complete and compile-clean.
- The full end-to-end proof for both — a real packaged build deployed to the dedicated server, `unzip -l` confirming icons in the zip, and the RUNBOOK PKG-02 curl battery run against a live server with `www/` renamed away — remains an open manual verification step, consistent with 05-01-SUMMARY.md's note that this requires a full UE5 package+deploy cycle outside either plan's scope.
- Phase 05 (dedicated-server-asset-packaging) has no further plans; both requirements (PKG-01, PKG-02) have their source-level and compile-time verification complete, with the manual live-server smoke test as the remaining phase-closing check.

---
*Phase: 05-dedicated-server-asset-packaging*
*Completed: 2026-07-18*

## Self-Check: PASSED

All modified files verified present on disk (Source/FicsitRemoteMonitoring/Public/FRM_Request.h, Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp, Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp, build/RUNBOOK.md, this SUMMARY.md). All three task commits (1100c51, e532b0b, 74569df) verified present in git log.
