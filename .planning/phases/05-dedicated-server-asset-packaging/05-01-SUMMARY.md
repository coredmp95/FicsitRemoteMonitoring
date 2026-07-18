---
phase: 05-dedicated-server-asset-packaging
plan: 01
subsystem: infra
tags: [packaging, alpakit, unreal-engine, documentation, build-pipeline]

# Dependency graph
requires:
  - phase: 01-build-environment-configuration
    provides: build/package.sh and the working Alpakit PackagePlugin pipeline this plan documents
provides:
  - Corrected packaging documentation naming Config/PluginSettings.ini (not Config/FilterPlugin.ini) as the real icon-bundling mechanism
  - Config/FilterPlugin.ini marked inert with an explanatory comment, preventing future maintainers from chasing a dead lever
  - build/RUNBOOK.md icon release workflow (generate on client -> copy into source Icons/ -> package -> verify via unzip -l against the real zip)
affects: [05-02-PLAN.md (PKG-02 fallback page), future packaging/release documentation work]

# Tech tracking
tech-stack:
  added: []
  patterns: ["Packaged-artifact verification (unzip -l against the real zip) instead of trusting which .ini file was edited"]

key-files:
  created: []
  modified:
    - Config/FilterPlugin.ini
    - .planning/REQUIREMENTS.md
    - .planning/ROADMAP.md
    - build/RUNBOOK.md

key-decisions:
  - "Did not edit Config/FilterPlugin.ini as a functional fix (per D-02) — it is a genuine no-op for build/package.sh's Alpakit PackagePlugin/BuildCookRun pipeline; adding entries there would have passed verification for the wrong reason"
  - "Config/PluginSettings.ini was verified, not edited — it already lists Icons and www under [StageSettings] +AdditionalNonUSFDirectories"
  - "Corrected PKG-01 requirement text and ROADMAP Success Criterion #1 to name PluginSettings.ini, removing the misleading FilterPlugin.ini claim"

patterns-established:
  - "Packaging-mechanism claims in docs must be verified against the real packaged artifact (unzip -l), not against which config file looks edited"

requirements-completed: [PKG-01]

coverage:
  - id: D1
    description: "Config/PluginSettings.ini confirmed to already bundle Icons and www via [StageSettings] +AdditionalNonUSFDirectories (verify-only, unchanged)"
    requirement: "PKG-01"
    verification:
      - kind: other
        ref: "grep -c '+AdditionalNonUSFDirectories=Icons' Config/PluginSettings.ini (returns 1); grep -c '+AdditionalNonUSFDirectories=www' Config/PluginSettings.ini (returns 1); git diff --stat Config/PluginSettings.ini (empty, file unchanged)"
        status: pass
    human_judgment: false
  - id: D2
    description: "Config/FilterPlugin.ini marked inert with an explanatory comment; no functional /Icons or /www entries added"
    requirement: "PKG-01"
    verification:
      - kind: other
        ref: "grep -v '^;' Config/FilterPlugin.ini | grep -Eq '^\\s*/(Icons|www)' (exits non-zero, confirming no functional entries)"
        status: pass
    human_judgment: false
  - id: D3
    description: "PKG-01 requirement text (REQUIREMENTS.md) and ROADMAP Phase 5 Success Criterion #1 corrected to name Config/PluginSettings.ini instead of Config/FilterPlugin.ini"
    requirement: "PKG-01"
    verification:
      - kind: other
        ref: "grep -A3 'PKG-01' .planning/REQUIREMENTS.md | grep -q 'PluginSettings' (matches); grep -n 'includes the icon assets via' .planning/ROADMAP.md now cites PluginSettings.ini"
        status: pass
    human_judgment: false
  - id: D4
    description: "build/RUNBOOK.md documents the icon release workflow (generate via /frm icon on client -> copy PNGs into source Icons/ -> package -> verify via unzip -l against the real LinuxServer.zip -> live /Icons/<Class>_C.png curl expecting 200)"
    requirement: "PKG-01"
    verification:
      - kind: manual_procedural
        ref: "build/RUNBOOK.md 'Icon release workflow (PKG-01)' section — requires an actual client-generated icon set and a real package build to fully exercise end-to-end; this plan only verified the documentation's presence and correct content, not a live packaging run"
        status: unknown
    human_judgment: true
    rationale: "Full end-to-end proof (icon generated on a real client, copied, packaged, and confirmed present in a real LinuxServer.zip via unzip -l) requires an actual UE5 packaging run and a running game client — outside this plan's verify-only/documentation scope. The per-wave manual verification step in 05-01-PLAN.md's <verification> section explicitly calls this out as a separate check."

# Metrics
duration: 1min
completed: 2026-07-18
status: complete
---

# Phase 5 Plan 1: Correct the Packaging Record Summary

**Corrected PKG-01 documentation to name `Config/PluginSettings.ini` (not the inert `Config/FilterPlugin.ini`) as the real icon-bundling mechanism, and documented the client-generate → copy → package → zip-verify release workflow in RUNBOOK.md**

## Performance

- **Duration:** 1 min (fast — documentation/config-comment changes only, no compile or package cycle)
- **Started:** 2026-07-18T16:54:00Z
- **Completed:** 2026-07-18T16:54:54Z
- **Tasks:** 3
- **Files modified:** 4

## Accomplishments
- Verified `Config/PluginSettings.ini` already bundles `Icons` and `www` via `[StageSettings] +AdditionalNonUSFDirectories` (no edit — file confirmed byte-for-byte unchanged)
- Marked `Config/FilterPlugin.ini` inert with an explanatory comment (no functional entries added), preventing future maintainers from adding dead-lever entries
- Corrected the PKG-01 requirement bullet in REQUIREMENTS.md and ROADMAP Phase 5 Success Criterion #1 to name `Config/PluginSettings.ini` instead of the inert `Config/FilterPlugin.ini`
- Added an "Icon release workflow (PKG-01)" section to `build/RUNBOOK.md` documenting the generate (`/frm icon` on a client) → copy PNGs into source `Icons/` → package → verify-via-`unzip -l` → live curl workflow

## Task Commits

Each task was committed atomically:

1. **Task 1: Verify the real bundling mechanism and mark FilterPlugin.ini inert** - `8ec629a` (docs)
2. **Task 2: Correct PKG-01 requirement text and ROADMAP Success Criterion #1 wording** - `0eb3d60` (docs)
3. **Task 3: Document the icon release workflow and packaged-zip verification in RUNBOOK** - `fd47116` (docs)

**Plan metadata:** commit to follow (docs: complete plan)

## Files Created/Modified
- `Config/FilterPlugin.ini` - Added explanatory inert-pipeline comment; no functional entries
- `.planning/REQUIREMENTS.md` - PKG-01 bullet now cites `Config/PluginSettings.ini` and the D-01 generate-then-copy workflow
- `.planning/ROADMAP.md` - Phase 5 Success Criterion #1 corrected to cite `Config/PluginSettings.ini`
- `build/RUNBOOK.md` - New "Icon release workflow (PKG-01)" section between Step 4 (Package) and Step 5 (Deploy)

## Decisions Made
- Did not edit `Config/FilterPlugin.ini` as a functional fix (per D-02 amendment) — confirmed via `05-RESEARCH.md` that Alpakit's `PackagePlugin` (extends `BuildCookRun`) never reads it; adding entries there would pass verification for the wrong reason and mislead future maintainers
- Left `Config/PluginSettings.ini` untouched — it already correctly lists `Icons` and `www`; this plan's task was verify-only
- Scoped the REQUIREMENTS.md/ROADMAP.md edits to single-line string swaps in the PKG-01 bullet and SC#1 sentence only — did not touch the Traceability table or other phases/criteria

## Deviations from Plan

None - plan executed exactly as written. All three tasks completed with the exact acceptance criteria specified (verify-only on PluginSettings.ini, inert comment on FilterPlugin.ini with no functional entries, scoped wording corrections, and the RUNBOOK section matching the existing numbered-step + fenced-command + "# expect ..." idiom).

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- PKG-01's documentation record is now honest and internally consistent: `Config/PluginSettings.ini` is named as the mechanism everywhere (REQUIREMENTS.md, ROADMAP.md, RUNBOOK.md), and `FilterPlugin.ini` carries a comment preventing future confusion.
- The per-wave manual verification called out in `05-01-PLAN.md`'s `<verification>` section — packaging a real build and running `unzip -l` against the actual `LinuxServer.zip` to confirm `Icons/` is present — has not been executed in this plan (it requires a full UE5 package cycle) and remains an open manual check before the phase is considered fully proven end-to-end.
- Plan 05-02 (PKG-02, the fallback error page) is independent of this plan's changes and can proceed without blockers.

---
*Phase: 05-dedicated-server-asset-packaging*
*Completed: 2026-07-18*

## Self-Check: PASSED

All created/modified files verified present on disk (Config/FilterPlugin.ini, .planning/REQUIREMENTS.md, .planning/ROADMAP.md, build/RUNBOOK.md, this SUMMARY.md). All task commits (8ec629a, 0eb3d60, fd47116) and the summary commit (3100e34) verified present in git log.
