---
phase: 1
slug: build-environment-configuration
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: validated
nyquist_compliant: true
wave_0_complete: true
created: 2026-07-16
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

This is a build-tooling phase. The project has **no automated unit-test framework** (per project CLAUDE.md and RESEARCH.md Validation Architecture). Verification is therefore **build exit codes** (`RunUBT.sh` / `RunUAT.sh PackagePlugin` returning 0) plus a **live `curl` smoke test** against a running Satisfactory instance. Build exit codes ARE the automated signal here; the two irreducibly-manual items (deploy into a running game process, curl the live endpoint) are explicitly recorded below.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | manual + build verification (no automated test framework — project convention) |
| **Config file** | none |
| **Quick run command** | `build/package.sh --platform=linux-server` (compile-only / Linux server, faster loop) — underlying: `RunUBT.sh FactoryEditor Linux Development -project=<uproject>` |
| **Full suite command** | `build/package.sh` (compile + package both platforms) — underlying: `RunUBT.sh FactoryEditor Linux Development …` then `RunUAT.sh -ScriptsForProject=… PackagePlugin -DLCName=FicsitRemoteMonitoring …` |
| **Estimated runtime** | compile ~minutes; full two-platform package ~tens of minutes (cook/stage/archive) |

---

## Sampling Rate

- **After every task commit:** Run the plan task's `<automated>` verify command (grep/exit-code checks) — cheap, immediate.
- **After every plan wave:** Wave 1 → compile exits 0; Wave 2 → `build/package.sh` produces both zips; Wave 3 → live curl smoke test.
- **Before `/gsd-verify-work`:** Both packaged artifacts exist under `Saved/ArchivedPlugins/FicsitRemoteMonitoring/` AND the launched instance answers `curl` (D-01/D-03 — compile success alone does not close the phase).
- **Max feedback latency:** compile-stage seconds-to-minutes per task; full package on wave merges.

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 01-01-01 | 01-01 | 1 | Build enablement (SC #2 prereq; D-06) | T-01-01 | Silent-fail SML patch de-risked before compile (dry-run + post-compile `public:` check) | build/exit-code | `test "$(readlink -f …/Mods/GameFeatures/FicsitRemoteMonitoring)" = "…/FicsitRemoteMonitoring" && patch -N -s --dry-run …/FGServerAPIManager.h …/FGServerAPIManager-FRM-04162025.patch` | ✅ existing | ⬜ pending |
| 01-01-02 | 01-01 | 1 | Build enablement (SC #2; D-06) | T-01-02 | `set -euo pipefail`; no secrets; no `wwise-cli` in script | build/exit-code | `test -x build/package.sh && head -1 build/package.sh \| grep -q 'set -euo pipefail' && ! grep -qi 'wwise-cli' build/package.sh && grep -q 'RunUBT.sh' build/RUNBOOK.md && echo OK` (plus `RunUBT.sh FactoryEditor Linux Development` exits 0) | ✅ existing | ⬜ pending |
| 01-02-01 | 01-02 | 2 | Build enablement (SC #3; D-01/D-02) | T-02-02 | Scoped to Win64 client + Linux server; no `-installed`/`Win64+Linux`/`-merge` | build/exit-code | `grep -q 'PackagePlugin' build/package.sh && grep -q 'serverplatform=Linux' build/package.sh && ! grep -q 'Win64+Linux' build/package.sh && ! grep -q '\-installed' build/package.sh && ls …/Saved/ArchivedPlugins/FicsitRemoteMonitoring/*.zip >/dev/null 2>&1 && echo OK` (plus package stage exits 0) | ✅ existing | ⬜ pending |
| 01-02-02 | 01-02 | 2 | Build enablement (cook fallback; D-01) | T-02-01 | Unaudited ArduinoKit/DiscIt clone gated behind blocking human-verify | manual (checkpoint:human-verify) | MANUAL — gated fallback; only acted on if Task 01-02-01 cook errors on missing DiscIt/ArduinoKit packages | N/A | ⬜ pending |
| 01-03-01 | 01-03 | 3 | D-03/D-04 (mod loads + endpoint answers) | T-03-01 / T-03-02 | Localhost read-only GET; first-party artifact deployed into running server | manual (checkpoint:human-verify) | MANUAL — deploy packaged zip into a running Satisfactory instance, then `curl -sf http://localhost:8080/api/getWorldInv` returns HTTP 200 + JSON | N/A | ⬜ pending |
| 01-03-02 | 01-03 | 3 | D-05 / SC #1 (reproducible runbook) | — | Runbook documents patch silent-fail + DLL-copy caveats | build/exit-code (content grep) | `grep -q 'Mods/GameFeatures/FicsitRemoteMonitoring' build/RUNBOOK.md && grep -q 'RunUBT.sh' build/RUNBOOK.md && grep -q 'PackagePlugin' build/RUNBOOK.md && grep -q 'curl -sf http://localhost:8080/api/getWorldInv' build/RUNBOOK.md && grep -qi 'package.sh' build/RUNBOOK.md && echo OK` | ✅ existing | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

*Every task has either an `<automated>` command (build exit codes / content greps) or is an explicitly-recorded manual verification (rows 01-02-02, 01-03-01). No task is unverified.*

---

## Wave 0 Requirements

Existing infrastructure covers all phase requirements — no test scaffolding to create.

The "automated" signal for this phase is the engine's own build tooling (`RunUBT.sh` / `RunUAT.sh PackagePlugin` exit codes) plus content greps on the produced `build/package.sh` and `build/RUNBOOK.md`. No test framework, config file, fixtures, or stub files need to be authored. The prerequisite artifacts (symlink, `build/package.sh`, `build/RUNBOOK.md`) are produced by the Wave 1–3 tasks themselves, not by a separate Wave 0 scaffolding step.

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Packaged mod loads into a running Satisfactory instance and an existing GET endpoint answers over HTTP | D-03 / D-04 | Requires a **real running Satisfactory game process** — the plugin's uWebSockets HTTP server only opens inside a live `BeginPlay()`; there is no pure-CLI substitute for "the mod loaded and the port opened" (RESEARCH.md Don't Hand-Roll; Assumption A3) | 1. Unzip the Linux server package from `…/Saved/ArchivedPlugins/FicsitRemoteMonitoring/` into a running dedicated-server install's `FactoryGame/Mods/` (Windows client under wine is an acceptable alternative). 2. Launch and load a world so `BeginPlay()` starts the server on `:8080` (`uWS.Port`). 3. Confirm the server log shows `LogFRMAPI`/`LogWSServer`/`LogHttpServer` with no plugin load error (if a Win64 module-load error, apply the CONTRIBUTING.md `zlib.dll`/`uv.dll` copy into `Binaries/Win64` and relaunch). 4. Run `curl -sf http://localhost:8080/api/getWorldInv` and confirm HTTP 200 + JSON body. Report status + JSON snippet + whether the DLL-copy fallback was needed. |
| Gated ArduinoKit/DiscIt clone (cook fallback) | D-01 (SC #3 cook) | Cloning **unaudited third-party mod repos** into the host project needs explicit human approval; only triggered if the cook actually fails on their missing Blueprint hard-refs (RESEARCH.md Pitfall 3, Assumption A2) | Only if Task 01-02-01's cook errors on missing packages/classes referencing `DiscIt` or `ArduinoKit` (or "Unknown Nodes in FicsitRemoteMonitoring_BP"): approve cloning `github.com/porisius/ArduinoKit` (and DiscIt) into `…/Mods/` per CONTRIBUTING.md, then re-run the package stage and confirm both zips are produced. If the cook succeeded, mark approved with "cook succeeded, no clone needed" and take no action. |

---

## Validation Sign-Off

- [x] All tasks have `<automated>` verify or an explicit manual/Wave-0 entry
- [x] Sampling continuity: no 3 consecutive tasks without automated verify (the two manual rows are non-adjacent and each explicitly recorded)
- [x] Wave 0 covers all MISSING references (none — existing build tooling is the infrastructure)
- [x] No watch-mode flags
- [x] Feedback latency acceptable (compile-stage exit code per task; full package on wave merges)
- [x] `nyquist_compliant: true` set in frontmatter — legitimate here: build exit codes ARE the automated signal, and the two irreducibly-manual items (live deploy + curl; gated unaudited clone) are explicitly recorded above

**Approval:** approved 2026-07-16
