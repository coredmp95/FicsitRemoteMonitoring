# Phase 1: Build Environment Configuration - Pattern Map

**Mapped:** 2026-07-16
**Files analyzed:** 2 (new build-tooling artifacts; no application source files are created/modified this phase)
**Analogs found:** 2 / 2

## Scope Note

This phase produces **build tooling, not application code**. There are no controllers/services/components to classify. The two deliverables (per CONTEXT.md D-05) are:

1. `build/RUNBOOK.md` — committed markdown runbook (steps + exact commands)
2. `build/package.sh` — thin shell script wrapping the repeatable RunUBT/RunUAT invocation

Both are new files with no prior version in the repo, so "role/data-flow classification" in the usual application-code sense doesn't apply. Instead, each is mapped to the closest **existing artifact that encodes the same working procedure**, and the planner should treat those artifacts as ground truth to transcribe from — not as looser "style" analogs.

## File Classification

| New File | Role | Data Flow | Closest Analog | Match Quality |
|----------|------|-----------|-----------------|----------------|
| `build/package.sh` | build/package script (shell wrapper around RunUBT.sh + RunUAT.sh) | batch (compile → package, no runtime I/O) | `.github/workflows/build.yml` (CI job steps) | exact — same command sequence, different host (Linux shell vs. Windows CI YAML) |
| `build/RUNBOOK.md` | documentation / runbook | n/a (docs) | `CONTRIBUTING.md` ("Your First Code Contribution" + Troubleshooting sections) | role-match — same audience/purpose (setup + build instructions), needs expansion into exact commands |

Secondary/reference analogs consulted for command ground-truth (not files to copy structure from, but sources for exact flags):
- `Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs` and `Source/FicsitRemoteMonitoringServer/FicsitRemoteMonitoringServer.build.cs` — confirm the two module names (`FicsitRemoteMonitoring`, `FicsitRemoteMonitoringServer`) and C++20 module rules the build must satisfy; also `FicsitRemoteMonitoringServer.build.cs`'s `ApplySMLPatch()` step (referenced in RUNBOOK's pitfall section).

---

## Pattern Assignments

### `build/package.sh` (build/package script)

**Analog:** `.github/workflows/build.yml` (this repo's own working CI — Windows-hosted, self-hosted runner)

**Why this is the strongest analog:** It is the only *proven-working* invocation of the exact packaging command for this exact plugin. The planner should treat it as the command-shape source of truth, adapted for a Linux shell instead of PowerShell/YAML steps, per D-01/D-02 scope (Win64 client + Linux server only — omit the CI's extra `WindowsServer` target and DLL-copy/release/archive steps, which belong to CI distribution, not this phase's local dev-loop script).

**Reference: symlink-into-host-project step** (`CONTRIBUTING.md`, "Your First Code Contribution" section):
```
Download or Clone the Ficsit Remote Monitoring Dev branch to your FactoryGame.uproject's Mods\GameFeatures folder
```
Linux dev-loop equivalent (symlink, not copy — see RESEARCH.md Pattern 1):
```bash
ln -s /home/fabrice/dev/FicsitRemoteMonitoring \
      /home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring
```

**Core pattern — compile step** (analog: `.github/workflows/build.yml`, "Build for Development Editor" step):
```powershell
C:\ue\Engine\\Build\\BatchFiles\\Build.bat FactoryEditor Win64 Development -project="C:\\SatisfactoryModLoader\\FactoryGame.uproject"
```
Linux/`RunUBT.sh` reconstruction (RESEARCH.md Pattern 2/3, verified against Alpakit's own command-builder):
```bash
UE_DIR=/mnt/data/UE
PROJECT=/home/fabrice/dev/SatisfactoryModLoader/FactoryGame.uproject

"$UE_DIR/Engine/Build/BatchFiles/RunUBT.sh" FactoryEditor Linux Development -project="$PROJECT"
```

**Core pattern — package step** (analog: `.github/workflows/build.yml`, "Package FicsitRemoteMonitoring Mod" step — the exact, CI-verified command):
```powershell
C:\ue\Engine\Build\BatchFiles\RunUAT.bat -ScriptsForProject='C:\\SatisfactoryModLoader\\FactoryGame.uproject' PackagePlugin -Project="C:\\SatisfactoryModLoader\\FactoryGame.uproject" -dlcname=FicsitRemoteMonitoring -build -server -clientconfig=Shipping -serverconfig=Shipping -platform=Win64 -serverplatform=Win64+Linux -nocompileeditor -installed -merge -utf8output
```
Linux reconstruction, scoped to D-01/D-02 (Win64 client + Linux server only, no WindowsServer, no `-installed` since this is a source-built engine not an Epic-installed one):
```bash
"$UE_DIR/Engine/Build/BatchFiles/RunUAT.sh" \
  -ScriptsForProject="$PROJECT" \
  PackagePlugin \
  -project="$PROJECT" \
  -DLCName=FicsitRemoteMonitoring \
  -build \
  -clientconfig=Shipping -serverconfig=Shipping \
  -platform=Win64 \
  -server -serverplatform=Linux \
  -nocompileeditor \
  -utf8output
```

**Cross-check source for flag names** (ground truth if the reconstructed Linux command errors on flag parsing): `SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit/Private/AlpakitProfile.cpp`, `FAlpakitProfile::MakeUATCommandLine()`:
```cpp
FString CommandLine = FString::Printf(TEXT("-ScriptsForProject=\"%s\" PackagePlugin -project=\"%s\" -clientconfig=%s -serverconfig=%s -utf8output -DLCName=%s"),
        *ProjectPath, *ProjectPath, LexToString(BuildConfiguration), LexToString(BuildConfiguration), *PluginName);
if (bBuild) CommandLine += TEXT(" -build");
// platform args appended: "-platform=Win64" for client, " -server -serverplatform=Linux" for server
CommandLine += GIsEditor || FApp::IsEngineInstalled() ? TEXT(" -nocompileeditor") : TEXT("");
```

**Error handling / defensive pattern for the script:** The CI workflow has no error-recovery logic of its own (relies on GitHub Actions step failure propagation: a non-zero exit from `RunUBT.sh`/`RunUAT.sh` should abort the script). `build/package.sh` should mirror this with `set -euo pipefail` at the top (standard defensive shell scripting; no direct in-repo shell-script analog exists elsewhere in this repo to copy from, since this is the first committed `.sh` file in the tooling area — verified no other top-level shell scripts exist outside `Source/ThirdParty/uWebSockets/`'s vendored build scripts, which are third-party and not a style reference).

**Parameterization requirement (per RESEARCH.md "Recommended Project Structure"):** Unlike the CI's hardcoded Windows paths, `package.sh` must accept engine dir / project dir / platform selection as parameters or environment variables (this machine's `/mnt/data/UE` and `~/dev/SatisfactoryModLoader` are local, not portable). No existing analog for an env-var-driven wrapper exists in-repo; treat as new but keep it minimal — default to this machine's paths, allow override via env vars (e.g. `UE_DIR`, `SML_PROJECT`), matching the variable names already used in RESEARCH.md's reconstructed commands (`UE_DIR`, `PROJECT`).

---

### `build/RUNBOOK.md` (documentation)

**Analog:** `CONTRIBUTING.md` (sections: "Your First Code Contribution", "Troubleshooting")

**Structure to mirror** (`CONTRIBUTING.md` — headers-with-command-blocks style, no ceremony):
```markdown
### Your First Code Contribution
...
- Setup the modding environment as described above.
- Download or Clone the Ficsit Remote Monitoring Dev branch to your FactoryGame.uproject's Mods\GameFeatures folder
...
## Troubleshooting

### Plugin failed to load. There may be an operating system error or the module may not be properly set up.

After your build, Copy `zlib.dll` and `uv.dll` from `Source/ThirdParty/uWebSockets/lib` to the game directory `FactoryGame/Mods/FicsitRemoteMonitoring/Binaries/Win64`.
```

**What RUNBOOK.md should contain, mapped to canonical_refs / RESEARCH.md sections:**
- Engine path, host project path (facts from CONTEXT.md `<canonical_refs>` "Local environment facts")
- Symlink step (from `CONTRIBUTING.md` instruction, transcribed as an exact `ln -s` command)
- SML header patch verification step (RESEARCH.md Pitfall 2 — `patch -N -s --dry-run` sanity check)
- Compile command (`RunUBT.sh FactoryEditor Linux Development`)
- Package command (`RunUAT.sh ... PackagePlugin ...`, D-01/D-02-scoped)
- Deploy step (unzip packaged artifact into a running server's `Mods/` dir — RESEARCH.md System Diagram step ③)
- Verification step: `curl -s http://localhost:8080/api/getWorldInv` (RESEARCH.md "Verified: HTTP smoke-test endpoint and port")
- Known pitfalls carried over verbatim from RESEARCH.md's "Common Pitfalls" section (plugin-not-linked, patch-not-applied, missing ArduinoKit/DiscIt, `-nocompileeditor` staleness, disk space) — these are the same kind of "Troubleshooting" entries `CONTRIBUTING.md` already has, just phase-specific ones the runbook should add rather than duplicate.

**Existing Troubleshooting entry to cross-reference, not duplicate** (`CONTRIBUTING.md`, DLL-copy workaround — RESEARCH.md Open Question 2 flags this as possibly unnecessary if `RuntimeDependencies` in `.build.cs` already stage the DLLs; RUNBOOK.md should note "try without first, fall back to this CONTRIBUTING.md step if load fails" rather than re-deriving it):
```
Copy `zlib.dll` and `uv.dll` from `Source/ThirdParty/uWebSockets/lib` to the game directory `FactoryGame/Mods/FicsitRemoteMonitoring/Binaries/Win64`.
```

---

## Shared Patterns

### Verified command source (single source of truth)
**Source:** `.github/workflows/build.yml` lines 47-66 (symlink-equivalent steps through PackagePlugin invocation)
**Apply to:** Both `build/package.sh` (as the literal command to run) and `build/RUNBOOK.md` (as the documented/explained version of the same command)

### Module names the build must satisfy
**Source:** `Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs`, `Source/FicsitRemoteMonitoringServer/FicsitRemoteMonitoringServer.build.cs`
**Apply to:** RUNBOOK.md's compile-verification section — both modules must appear as successfully built in RunUBT.sh output; C++20 standard already declared in build.cs, no action needed from this phase's tooling.

### No-secrets-in-script constraint
**Source:** RESEARCH.md Security Domain (V14 Configuration note) — no API keys/credentials involved in this build process
**Apply to:** `build/package.sh` — do not embed or log any secrets; script only invokes local fixed-path engine tooling.

## No Analog Found

None — both deliverables have a directly usable in-repo analog (CI workflow for the script's command sequence, CONTRIBUTING.md for the runbook's structure/tone). Command-shape uncertainty for Linux (`RunUAT.sh` vs `.bat` flag parity) is not a "no analog" case — it is RESEARCH.md Assumption A1, to be resolved empirically on first execution, with `AlpakitProfile.cpp`'s `MakeUATCommandLine()` as the fallback ground-truth source if flags need adjusting.

## Metadata

**Analog search scope:** repo root (`.github/workflows/`, `CONTRIBUTING.md`), `Source/FicsitRemoteMonitoring*/`, sibling checkout `SatisfactoryModLoader/Mods/Alpakit/Source/` (read-only reference, not part of this repo)
**Files scanned:** `.github/workflows/build.yml`, `CONTRIBUTING.md`, both `.build.cs` files, `FicsitRemoteMonitoring.uplugin`, `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (endpoint registration reference for smoke-test command)
**Pattern extraction date:** 2026-07-16
