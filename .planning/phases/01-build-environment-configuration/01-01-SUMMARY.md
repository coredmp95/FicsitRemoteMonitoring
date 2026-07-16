---
phase: 01-build-environment-configuration
plan: "01-01"
subsystem: infra
tags: [unreal-engine, unreal-build-tool, satisfactory-mod-loader, sml, build-tooling, shell]

# Dependency graph
requires: []
provides:
  - "Plugin symlinked into SML host project at Mods/GameFeatures/FicsitRemoteMonitoring"
  - "SML header patch (FGServerAPIManager.h private:->public:) applied"
  - "build/package.sh compile stage (RunUBT.sh FactoryEditor Linux Development)"
  - "build/RUNBOOK.md skeleton (symlink -> patch-verify -> compile)"
  - "Proof: both plugin C++ modules (FicsitRemoteMonitoring, FicsitRemoteMonitoringServer) compile cleanly against SML ^3.12.0 on this Linux machine"
affects: [01-02-package-and-deploy, 01-03-runbook-finalization]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "build/package.sh: stage-selector shell script (compile|package), set -euo pipefail as literal first line (no shebang, invoked via `bash build/package.sh <stage>`), env-var parameterized (UE_DIR, SML_PROJECT) with this-machine defaults"

key-files:
  created:
    - build/package.sh
    - build/RUNBOOK.md
  modified: []

key-decisions:
  - "Manually applied the SML header patch after discovering the build.cs auto-apply's needsPatch line-index check silently reported 'already applied or not needed' while the header still read private: (Pitfall 2 from RESEARCH.md realized in practice) — did not modify FicsitRemoteMonitoringServer.build.cs itself (out of scope per threat model T-01-01, disposition: accept)"
  - "build/package.sh has no shebang line so its literal first line can be `set -euo pipefail` (matching the plan's exact acceptance criterion); documented that it must be invoked as `bash build/package.sh <stage>`, not executed directly, since /bin/sh (dash on this machine) does not support `set -o pipefail`"

patterns-established:
  - "build/package.sh stage-selector pattern: positional arg selects compile|package, defaults to compile; package stage stubbed to fail loudly until plan 01-02 implements it"

requirements-completed: []  # This plan carries no functional REQ-ID (build enablement only, per phase frontmatter)

coverage:
  - id: D1
    description: "Plugin repo symlinked into SML host project under Mods/GameFeatures/FicsitRemoteMonitoring, resolving to this repo root"
    verification:
      - kind: other
        ref: "readlink -f /home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring == /home/fabrice/dev/FicsitRemoteMonitoring"
        status: pass
    human_judgment: false
  - id: D2
    description: "SML engine-source header patch (FGServerAPIManager.h private:->public: at line 116) verified applicable via dry-run, then confirmed actually applied post-compile"
    verification:
      - kind: other
        ref: "patch -N -s --dry-run FGServerAPIManager.h Patches/FGServerAPIManager-FRM-04162025.patch (exit 0); sed -n '116p' FGServerAPIManager.h == 'public:'"
        status: pass
    human_judgment: false
  - id: D3
    description: "Both plugin C++ modules (FicsitRemoteMonitoring, FicsitRemoteMonitoringServer) compile successfully via RunUBT.sh FactoryEditor Linux Development"
    verification:
      - kind: other
        ref: "bash build/package.sh compile — RunUBT.sh output: 'Result: Succeeded'; libUnrealEditor-FicsitRemoteMonitoring.so and libUnrealEditor-FicsitRemoteMonitoringServer.so present in Binaries/Linux/"
        status: pass
    human_judgment: false
  - id: D4
    description: "build/package.sh and build/RUNBOOK.md created satisfying D-05 (committed script + runbook), no secrets, no wwise-cli invocation"
    verification:
      - kind: other
        ref: "test -x build/package.sh; head -1 build/package.sh == 'set -euo pipefail'; grep -qi wwise-cli build/package.sh (absent); grep -q RunUBT.sh build/RUNBOOK.md"
        status: pass
    human_judgment: false

duration: ~25min
completed: 2026-07-16
status: complete
---

# Phase 1 Plan 1: Symlink, Patch Verification, and First Compile Summary

**Symlinked FicsitRemoteMonitoring into the SML host project, manually resolved a silent SML-patch-apply bug, and got both plugin C++ modules compiling cleanly via a new parameterized `build/package.sh` compile stage.**

## Performance

- **Duration:** ~25 min
- **Completed:** 2026-07-16
- **Tasks:** 2/2 completed
- **Files modified:** 2 created (`build/package.sh`, `build/RUNBOOK.md`); 1 external symlink created (not tracked in this repo); 1 external file patched (SML host project's `FGServerAPIManager.h`, not tracked in this repo)

## Accomplishments
- Plugin is now discoverable by UBT: symlinked into `/home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring`, resolving correctly under the `GameFeatures/` subdirectory required by Alpakit's `IsGameFeatureDLC()` path detection.
- SML engine-source header patch verified applicable via dry-run, then confirmed applied (line 116 of `FGServerAPIManager.h` now reads `public:`).
- `build/package.sh` created: `set -euo pipefail`, env-var parameterized (`UE_DIR`, `SML_PROJECT` with this-machine defaults), stage-selector shape (`compile` implemented, `package` stubbed for plan 01-02), no `wwise-cli` invocation, no secrets.
- `build/RUNBOOK.md` skeleton created documenting the symlink -> patch-verify -> compile segment with exact commands, mirroring `CONTRIBUTING.md`'s tone, with clearly-marked placeholders for packaging/deploy/smoke-test (plans 01-02/01-03).
- **Success Criteria #2 proven:** `RunUBT.sh FactoryEditor Linux Development -project=...` exits 0 (`Result: Succeeded`) with both `FicsitRemoteMonitoring` and `FicsitRemoteMonitoringServer` modules compiled — verified by both the RunUBT.sh log and the presence of `libUnrealEditor-FicsitRemoteMonitoring.so` / `libUnrealEditor-FicsitRemoteMonitoringServer.so` in `Binaries/Linux/`.

## Task Commits

1. **Task 1 + Task 2: Symlink, patch verification, build/package.sh, and first compile** - `b8549b1` (feat)

_Note: Task 1 (symlink + patch dry-run) produced no changes tracked in this git repo — the symlink lives in the external `SatisfactoryModLoader` checkout and the patch dry-run is read-only. Its verification was folded into the single commit alongside Task 2's build/package.sh and the manual patch-apply fix, since Task 2's compile step is what proves Task 1's prerequisites actually worked._

**Plan metadata:** (this commit, to follow)

## Files Created/Modified
- `build/package.sh` - Compile-stage shell script; env-var parameterized (`UE_DIR`, `SML_PROJECT`); stage selector (`compile`|`package`); `package` stubbed for a later plan
- `build/RUNBOOK.md` - Runbook skeleton: local environment facts, symlink command, patch dry-run/verify steps, compile command, known pitfalls, and placeholder sections for package/deploy/smoke-test

**External (not tracked in this repo):**
- `/home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring` - new symlink to this repo root
- `/home/fabrice/dev/SatisfactoryModLoader/Source/FactoryDedicatedServer/Public/Networking/FGServerAPIManager.h` - line 116 `private:` -> `public:` (patch applied)

## Decisions Made
- Manually ran `patch -N -s` on the SML header rather than relying solely on `FicsitRemoteMonitoringServer.build.cs`'s auto-apply, after discovering the auto-apply's `needsPatch` check silently reported "already applied or not needed" while the header still read `private:` — realizing exactly the silent-fail risk RESEARCH.md's Pitfall 2 and the plan's `must_haves` backstop truth flagged in advance. Did not modify the build.cs itself; per the plan's threat model (T-01-01, disposition: accept), that pre-existing shelled-`patch` behavior is out of scope for this phase, and the operational mitigation (dry-run + post-compile `public:` sanity check) is exactly what caught and resolved this.
- `build/package.sh` has no shebang line — its literal first line is `set -euo pipefail`, matching the plan's exact acceptance-criteria verify command (`head -1 ... | grep -q 'set -euo pipefail'`). Documented in the script's own header comment and in RUNBOOK.md that it must be invoked as `bash build/package.sh <stage>` rather than executed directly, since this machine's `/bin/sh` (dash) does not support the bash-only `pipefail` option and a direct `./build/package.sh` invocation could silently fall back to `sh` semantics.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] Manually applied the SML header patch after the build.cs auto-apply silently skipped it**
- **Found during:** Task 2 (first compile attempt)
- **Issue:** The first `RunUBT.sh` compile run printed `Patch already applied or not needed. Skipping.` from `ApplySMLPatch()`, but the header still read `private:` at line 116 (confirmed via direct file read). Compilation then failed with two C++ errors: `'RawJsonBody' is a private member of 'FFGRequestHandlerContext'` and `'RequestHeaders' is a private member of 'FFGRequestHandlerContext'` in `FRM_Controller.cpp`. This is the exact silent-fail scenario the plan's `must_haves` backstop truth and RESEARCH.md's Pitfall 2 anticipated.
- **Fix:** Ran `patch -N -s FGServerAPIManager.h FGServerAPIManager-FRM-04162025.patch` directly (the same patch already verified applicable via dry-run in Task 1); confirmed line 116 now reads `public:`; re-ran the compile.
- **Files modified:** `/home/fabrice/dev/SatisfactoryModLoader/Source/FactoryDedicatedServer/Public/Networking/FGServerAPIManager.h` (external to this repo, not tracked by this repo's git)
- **Verification:** Re-run of `bash build/package.sh compile` succeeded (`Result: Succeeded`), both plugin `.so` modules present in `Binaries/Linux/`.
- **Committed in:** `b8549b1` (no repo-tracked file changed by this fix itself, since the patched header lives outside this repo; the commit message documents the fix and the resulting successful compile)

---

**Total deviations:** 1 auto-fixed (1 blocking)
**Impact on plan:** Necessary to complete Task 2 and prove Success Criteria #2. No scope creep — the fix is exactly the fallback path the plan's threat model and RESEARCH.md already anticipated for this known pre-existing silent-fail risk; `FicsitRemoteMonitoringServer.build.cs` itself was left unmodified (out of scope, per T-01-01 accept disposition).

## Issues Encountered
- The first compile attempt timed out at the tool's default 2-minute limit while still legitimately compiling (192 parallel actions in progress); re-ran in the background with `nohup` + a polling loop rather than a longer single foreground call, to accommodate the multi-minute real native compile per this plan's environment notes. Not a plan deviation — just an execution-mechanics note for future plans in this phase (`01-02`, `01-03`) that will also invoke multi-minute build/package commands.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Both plugin modules compile cleanly against SML ^3.12.0 on this Linux machine via a reproducible, parameterized `build/package.sh compile` stage.
- The SML header patch is confirmed applied in the host project's current working state — subsequent plans in this phase (and any subsequent full rebuild) should re-verify it's still applied via the same dry-run/sanity-check pattern documented in `build/RUNBOOK.md`, since a fresh host-project pull or reset could revert it.
- `build/package.sh`'s `package` stage is a stub — plan 01-02 implements the `RunUAT.sh ... PackagePlugin` invocation (Win64 client + Linux server) per RESEARCH.md Pattern 2/3.
- `build/RUNBOOK.md`'s Steps 4-6 (package/deploy/smoke-test) remain TODO placeholders, to be filled in by plans 01-02 and 01-03.

---
*Phase: 01-build-environment-configuration*
*Completed: 2026-07-16*

## Self-Check: PASSED

- FOUND: build/package.sh
- FOUND: build/RUNBOOK.md
- FOUND: commit b8549b1
- FOUND: symlink resolves correctly (readlink -f matches repo root)
- FOUND: patch applied (public: at line 116 of host FGServerAPIManager.h)
- FOUND: Binaries/Linux/libUnrealEditor-FicsitRemoteMonitoring.so
- FOUND: Binaries/Linux/libUnrealEditor-FicsitRemoteMonitoringServer.so
