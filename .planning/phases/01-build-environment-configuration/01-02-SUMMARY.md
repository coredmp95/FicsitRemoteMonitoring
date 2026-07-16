---
phase: 01-build-environment-configuration
plan: "01-02"
subsystem: infra
tags: [unreal-engine, unreal-automation-tool, alpakit, packageplugin, satisfactory-mod-loader, sml, build-tooling, shell]

# Dependency graph
requires:
  - phase: "01-01"
    provides: "Plugin symlinked into SML host project + build/package.sh compile stage + both plugin modules compiling cleanly"
provides:
  - "build/package.sh package stage (RunUAT.sh PackagePlugin, Win64 client + Linux server, Shipping/Shipping)"
  - "FicsitRemoteMonitoring-Windows.zip packaged artifact under Saved/ArchivedPlugins/FicsitRemoteMonitoring/"
  - "FicsitRemoteMonitoring-LinuxServer.zip packaged artifact under Saved/ArchivedPlugins/FicsitRemoteMonitoring/"
  - "ArduinoKit cloned into SatisfactoryModLoader/Mods/ArduinoKit (required companion dependency for the cook stage)"
  - "build/RUNBOOK.md Step 4 (package) documented with the actual resolved command and outcome"
affects: [01-03-runbook-finalization]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Package stage invokes RunUAT.sh PackagePlugin scoped to Win64 client + Linux server only (no WindowsServer, no -installed, no -merge), reusing the compile stage's UE_DIR/SML_PROJECT env vars"
    - "Newly-cloned dependency plugins (e.g. ArduinoKit) require re-running the compile stage before packaging with -nocompileeditor, since their C++ module has no built binary until compiled"

key-files:
  created: []
  modified:
    - build/package.sh
    - build/RUNBOOK.md

key-decisions:
  - "Cloned ONLY github.com/porisius/ArduinoKit into Mods/ArduinoKit (not Mods/GameFeatures/) per human approval at the checkpoint gate — explicitly did NOT clone DiscIt, since it never appeared in the cook failure and no URL was provided (CONTRIBUTING.md's blanket instruction to clone both was not followed literally; only what the empirical failure demonstrated was needed)"
  - "After cloning ArduinoKit, the cook failed a second time with a NEW error (module not found, not missing-package) because -nocompileeditor assumes an already-built editor; resolved by re-running the existing compile stage (Rule 3 blocking-issue auto-fix, not an architectural change) rather than modifying the package command's flags"
  - "Verified the Win64 zip's DLL staging empirically rather than assuming: RuntimeDependencies staging already includes uv.dll and zlib1.dll under Binaries/Win64, so no manual copy step was added to package.sh"

patterns-established: []

requirements-completed:
  - "Build enablement (prerequisite for THRD-01/02, PLYR-01/02/03, VALD-01, PKG-01/02 — no functional requirement of its own)"

coverage:
  - id: D1
    description: "build/package.sh package stage invokes RunUAT.sh PackagePlugin scoped to Win64 client + Linux server (no WindowsServer/-installed/-merge)"
    verification:
      - kind: other
        ref: "grep -q PackagePlugin build/package.sh; grep -q serverplatform=Linux build/package.sh; the actual invocation (package.sh lines 51-61) contains no -installed/-merge/-serverplatform=Win64+Linux flags (those strings only appear in an explanatory comment)"
        status: pass
    human_judgment: false
  - id: D2
    description: "PackagePlugin exits 0 and produces both a Linux server package zip and a Windows client package zip under Saved/ArchivedPlugins/FicsitRemoteMonitoring/"
    verification:
      - kind: other
        ref: "bash build/package.sh package -> AutomationTool exiting with ExitCode=0 (Success); ls Saved/ArchivedPlugins/FicsitRemoteMonitoring/*.zip shows FicsitRemoteMonitoring-Windows.zip and FicsitRemoteMonitoring-LinuxServer.zip"
        status: pass
    human_judgment: false
  - id: D3
    description: "Windows client zip contains the vendored zlib/uv DLLs under Binaries/Win64 (via automatic RuntimeDependencies staging, no manual copy step needed)"
    verification:
      - kind: other
        ref: "unzip -l FicsitRemoteMonitoring-Windows.zip | grep -i .dll -> Binaries/Win64/uv.dll, Binaries/Win64/zlib1.dll present, matching Source/ThirdParty/uWebSockets/lib/*.dll exactly"
        status: pass
    human_judgment: false
  - id: D4
    description: "ArduinoKit clone approved and applied through the human-verify checkpoint gate; DiscIt correctly NOT cloned since it did not appear in the cook failure"
    verification:
      - kind: manual_procedural
        ref: "Human approval message (this continuation's <user_response>) explicitly approved cloning only ArduinoKit into Mods/ArduinoKit; git clone succeeded and ArduinoKit.uplugin/Source/ArduinoKit/ArduinoKit.Build.cs are present at that path"
        status: pass
    human_judgment: false

duration: ~30min (this continuation session; Task 1's script authoring + first cook attempt happened in a prior session)
completed: 2026-07-16
status: complete
---

# Phase 1 Plan 2: Package Stage (Win64 Client + Linux Server) Summary

**Extended build/package.sh with a PackagePlugin package stage that now successfully produces both required platform zips, after cloning the ArduinoKit companion dependency (human-approved) and recompiling the editor to build its module before packaging.**

## Performance

- **Duration:** ~30 min (this continuation session, resuming after the human-verify checkpoint; Task 1's script authoring and first failed cook attempt were completed in a prior session, see commit 756276b)
- **Completed:** 2026-07-16
- **Tasks:** 2/2 completed (Task 1: package stage authored in prior session, its acceptance now fully met; Task 2: gated fallback resolved this session)
- **Files modified:** 2 (`build/package.sh` — prior session; `build/RUNBOOK.md` — this session)

## Accomplishments
- `build/package.sh` package stage (`RunUAT.sh ... PackagePlugin ... -platform=Win64 -server -serverplatform=Linux -nocompileeditor`) now produces both required artifacts end-to-end: `FicsitRemoteMonitoring-Windows.zip` and `FicsitRemoteMonitoring-LinuxServer.zip` under `Saved/ArchivedPlugins/FicsitRemoteMonitoring/`.
- Resolved the gated ArduinoKit fallback: cloned `github.com/porisius/ArduinoKit` into `SatisfactoryModLoader/Mods/ArduinoKit` (human-approved, DiscIt deliberately excluded since it never appeared in the failure).
- Discovered and auto-fixed a second-order blocking issue: after cloning ArduinoKit, the cook failed again (`Plugin 'ArduinoKit' failed to load because module 'ArduinoKit' could not be found`) because `-nocompileeditor` requires the editor to already be built with the new plugin present. Re-ran `bash build/package.sh compile` (existing infra from plan 01-01) to build ArduinoKit's module, then the package stage succeeded on retry.
- Verified the Win64 zip's DLL staging empirically: `Binaries/Win64/uv.dll` and `Binaries/Win64/zlib1.dll` are present via automatic `RuntimeDependencies` staging — no manual copy step was needed.
- **Success Criteria #3 proven:** both packaged platform artifacts (Windows client via wine/msvc-wine cross-compile, Linux dedicated-server native) build end-to-end from the reproducible `build/package.sh package` script. D-01/D-02 satisfied.
- `build/RUNBOOK.md` Step 4 updated from placeholder to a documented, reproducible package step including the ArduinoKit dependency and the recompile-before-package ordering requirement.

## Task Commits

Each task was committed atomically:

1. **Task 1: Append the package stage to build/package.sh and produce both platform zips** - `756276b` (feat) — prior session; script authored and RunUAT.sh flag parity confirmed, but cook failed on missing ArduinoKit, gating Task 2
2. **Task 2: Gated fallback — clone ArduinoKit (human-approved), resolve second-order build gap, produce both zips** - `aaf95f2` (docs) — this session; clone applied externally (not tracked in this repo), `build/RUNBOOK.md` updated to document the resolved outcome

**Plan metadata:** (this commit, to follow)

## Files Created/Modified
- `build/package.sh` - Package stage (unchanged this session; its acceptance criteria are now fully met since the underlying cook succeeds)
- `build/RUNBOOK.md` - Step 4 (package) filled in with the actual command, both artifact names, the DLL-staging verification result, and the ArduinoKit dependency/recompile-ordering note; Known Pitfalls updated to reflect confirmed (not hypothetical) behavior

**External (not tracked in this repo):**
- `/home/fabrice/dev/SatisfactoryModLoader/Mods/ArduinoKit` - new git clone of `github.com/porisius/ArduinoKit`, a required companion mod for this plugin's Blueprint serial/RS232 nodes to resolve during cook. This is a build-environment dependency of the host project, not a plugin code change — intentionally not committed to this repo.
- `/home/fabrice/dev/SatisfactoryModLoader/Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-Windows.zip` - packaged Windows client artifact
- `/home/fabrice/dev/SatisfactoryModLoader/Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip` - packaged Linux server artifact

## Decisions Made
- Cloned only `ArduinoKit`, not `DiscIt`, despite `CONTRIBUTING.md` instructing contributors to clone both. The actual cook failure log only referenced `/Script/ArduinoKit`; `DiscIt` never surfaced. Per the plan's own gate ("Do NOT pre-emptively clone these if the cook succeeded without them") and the human's explicit approval, only the demonstrated dependency was cloned. If a future cook run references DiscIt, it should be gated behind its own checkpoint at that time.
- Treated the post-clone "module could not be found" failure as a Rule 3 blocking-issue auto-fix (re-run the existing, already-defined compile stage) rather than a Rule 4 architectural question or a new checkpoint — it required no new tooling, no package-manager install, and no change to the package command itself; it was simply running an existing build step in the newly-required order (compile after adding a new plugin, before packaging with `-nocompileeditor`).
- Did not add a manual DLL-copy step to `build/package.sh` after confirming (via `unzip -l`) that `RuntimeDependencies` staging already includes both vendored DLLs in the Win64 zip — avoids unnecessary script complexity per the plan's "attempt without the manual copy first" guidance.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] Recompiled the editor to build ArduinoKit's module before re-packaging**
- **Found during:** Task 2 (fallback resolution, second package attempt after cloning ArduinoKit)
- **Issue:** After cloning ArduinoKit per the approved checkpoint, re-running `bash build/package.sh package` failed with a *different* error than the original gate: `LogPluginManager: Error: Plugin 'ArduinoKit' failed to load because module 'ArduinoKit' could not be found.` (`Cook failed`, `ExitCode=25`). This was not the DiscIt/ArduinoKit-missing-package scenario the resume instructions anticipated as requiring a new checkpoint — the correct plugin was present as source, but its C++ module had never been compiled, and the package stage's `-nocompileeditor` flag relies on a pre-built editor.
- **Fix:** Re-ran `bash build/package.sh compile` (the existing compile stage from plan 01-01, unmodified) — `RunUBT.sh FactoryEditor Linux Development` picked up ArduinoKit's new module (`Compile Module.ArduinoKit.cpp`, `Link libUnrealEditor-ArduinoKit.so`), `Result: Succeeded`. Re-ran `bash build/package.sh package`, which then completed with `BUILD SUCCESSFUL`, `ExitCode=0`.
- **Files modified:** None in this repo (only ran existing scripts against the external SML host project; the fix is procedural/ordering, not a code change)
- **Verification:** Both `FicsitRemoteMonitoring-Windows.zip` and `FicsitRemoteMonitoring-LinuxServer.zip` present under `Saved/ArchivedPlugins/FicsitRemoteMonitoring/`; Windows zip contains `Binaries/Win64/uv.dll` and `Binaries/Win64/zlib1.dll`.
- **Committed in:** `aaf95f2` (documented in `build/RUNBOOK.md`; the fix itself was a script re-invocation, no code change to commit beyond the doc update)

---

**Total deviations:** 1 auto-fixed (1 blocking)
**Impact on plan:** Necessary to complete Task 2 and prove Success Criteria #3. No scope creep — the fix reused existing tooling from plan 01-01 in the ordering the situation demanded; no new checkpoint, no new tooling, no architectural change.

## Issues Encountered
- The cook failure surfaced by Task 1 (missing ArduinoKit Blueprint references) was correctly anticipated by RESEARCH.md's Pitfall 3 and gated behind the plan's Task 2 checkpoint, as designed — resolved cleanly via human approval, no further issues with the gate mechanism itself.
- The second-order failure (ArduinoKit module not built) was NOT anticipated by the plan's Task 2 checkpoint text, which was scoped only to "missing packages/classes referencing DiscIt or ArduinoKit." It turned out to be a distinct, non-architectural blocking issue resolved via Rule 3 rather than requiring a second checkpoint — documented here for future plans in this phase that reference the package stage.

## User Setup Required
None - no external service configuration required. The ArduinoKit clone was a build-environment action performed by the executor per explicit human approval at the checkpoint gate, not an end-user setup step.

## Next Phase Readiness
- Both required packaged artifacts (Windows client, Linux server) now build end-to-end and reproducibly via `bash build/package.sh package`, satisfying Success Criteria #3 and D-01/D-02.
- `build/RUNBOOK.md` Steps 1-4 (symlink, patch verify, compile, package) are now fully documented with confirmed, reproducible commands and outcomes.
- Plan 01-03 (runbook finalization / deploy / smoke-test) can proceed: `Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip` and `FicsitRemoteMonitoring-Windows.zip` are the artifacts to deploy and smoke-test against a running `FactoryServer` instance.
- Any future full rebuild on this machine should re-verify ArduinoKit is still present at `SatisfactoryModLoader/Mods/ArduinoKit` and its module still compiles, since it's an external dependency not tracked by this repo's git and could be affected by a host-project reset.
- Disk space monitored throughout (df -h / stayed at 40-45GB free across both cook/package runs) — no blocker encountered this session, but the root partition remains at ~91% capacity per RESEARCH.md's ongoing concern.

---
*Phase: 01-build-environment-configuration*
*Completed: 2026-07-16*

## Self-Check: PASSED

- FOUND: build/package.sh
- FOUND: build/RUNBOOK.md
- FOUND: .planning/phases/01-build-environment-configuration/01-02-SUMMARY.md
- FOUND: commit 756276b
- FOUND: commit aaf95f2
- FOUND: /home/fabrice/dev/SatisfactoryModLoader/Mods/ArduinoKit/ArduinoKit.uplugin
- FOUND: /home/fabrice/dev/SatisfactoryModLoader/Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-Windows.zip
- FOUND: /home/fabrice/dev/SatisfactoryModLoader/Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip
