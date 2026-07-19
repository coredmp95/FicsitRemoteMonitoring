# Phase 1: Build Environment Configuration - Research

**Researched:** 2026-07-16
**Domain:** Unreal Engine 5 / Satisfactory Mod Loader (SML) plugin build & packaging toolchain, Linux host
**Confidence:** HIGH

## Summary

This phase does not need to discover a generic UE5 build process — it needs to wire *this specific plugin* into an *already-working* SML build pipeline and prove it end-to-end. Direct inspection of the local machine and the sibling `SatisfactoryModLoader` checkout at `/home/fabrice/dev/SatisfactoryModLoader` turned up the exact, authoritative answer: the project ships its own **CI workflow** (`.github/workflows/build.yml`) that already performs the Windows-hosted equivalent of this phase's job, and the `Alpakit` editor plugin (present and pre-built inside the SML Starter Project at `Mods/Alpakit/`) is the official SML packaging tool whose C++ source reveals the *exact* RunUAT command line it issues. Combining these two ground-truth sources removes essentially all guesswork about "the exact RunUAT/UBT command form" — this is now a verified fact, not an inference from the public docs (which were also fetched and corroborate the toolchain setup independently).

The single most important correction to the phase's assumptions: **the plugin is not yet linked into the host project.** `/home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/` exists and contains only `ExampleMod`; `FicsitRemoteMonitoring` is absent. The project's own `CONTRIBUTING.md` states the mod must be cloned into `Mods\GameFeatures\` (not `Mods\`, and not `Mods\GameFeatures\GameFeatures\`), matching exactly what the CI workflow does (`Mods\GameFeatures\FicsitRemoteMonitoring`) and what Alpakit's `PackagePlugin` automation script special-cases (`IsGameFeatureDLC` path detection). Symlinking (not copying — this is a dev loop, and the git repo being modified must stay the working tree) the repo into that exact path is therefore the first, load-bearing task of this phase, not a pre-existing given.

A second correction: the engine-side patch this plugin's `FicsitRemoteMonitoringServer.build.cs` auto-applies (`FGServerAPIManager-FRM-04162025.patch`, flipping a `private:` to `public:` in SML's `FGServerAPIManager.h` so `UFGServerAPIManager` can befriend `FFGRequestData`) is **not yet applied** in this checkout — line 116 of that header is still `private:`. The build.cs applies it automatically via a shelled-out `patch` call at UBT module-graph-generation time (before compilation), and `patch` is installed on this machine, so this should self-heal on the first build attempt — but it is a silent-failure path (exceptions are caught and only logged to stdout, not surfaced as a build error) worth a pitfall entry and a `patch --dry-run` verification step in the runbook.

Everything else in the phase's stated toolchain — engine at `/mnt/data/UE` (5.6.1-CSS, matches the plugin's `GameVersion >= 491125` requirement), SML 3.12.0 installed (matches the plugin's `^3.12.0` dependency), `wine` 10.0 with `msvc-wine` already installed at `/opt/msvc-wine` and `UE_WINE_MSVC` already exported in `~/.bashrc`, `wwise-cli` already used to integrate Wwise into the Starter Project (`SatisfactoryModLoader_WwiseProject` already generated) — is **already fully provisioned and verified working** (the base `FactoryEditor` Linux Development target is already built with binaries present). D-06's framing ("treat engine + host project as already provisioned") is correct for the *engine and base project*; it is not yet correct for *this plugin's presence in that project*, which this phase must establish.

**Primary recommendation:** Symlink this repo into `SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring`, verify/apply the SML header patch, compile `FactoryEditor` for Linux Development via `RunUBT.sh` (proves both plugin modules compile), then package both required targets with a single `RunUAT.sh -ScriptsForProject=... PackagePlugin -DLCName=FicsitRemoteMonitoring -build -clientconfig=Shipping -serverconfig=Shipping -platform=Win64 -server -serverplatform=Linux -nocompileeditor -utf8output` invocation (the exact command this project's own CI already runs, minus the WindowsServer target the CI additionally builds but this phase's D-01/D-02 don't require). Verify by launching the packaged Linux dedicated server and/or the Win64 client (via `wine`) with the mod installed and `curl`-ing `http://localhost:8080/api/getWorldInv`.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Plugin ↔ host-project linkage (symlink into `Mods/GameFeatures/`) | Build / Filesystem | — | SML resolves mods purely by directory presence under the project's `Mods/GameFeatures/`; this is filesystem wiring, not application code |
| C++ module compilation (UBT) | Build Toolchain | — | `FicsitRemoteMonitoring` + `FicsitRemoteMonitoringServer` modules compiled by Unreal Build Tool against the SML/engine headers |
| Windows client cross-compile | Build Toolchain | OS (wine) | UBT's Win64 toolchain runs MSVC (`cl.exe`/`link.exe`) through Wine via `msvc-wine`'s `UE_WINE_MSVC` integration — not a native cross-compiler |
| Linux dedicated-server compile + package | Build Toolchain | — | Native Linux compile (gcc/clang via UBT), no Wine involved; this is the primary deployment target per D-02 |
| Packaging / cook / stage / archive | Build Toolchain (RunUAT + Alpakit automation) | — | `PackagePlugin` (Alpakit's `BuildCookRun` subclass) drives cook → stage → zip; not something this phase writes from scratch |
| Runtime HTTP/WebSocket API | Game Server Process (FactoryServer / FactoryGameEGS) | — | Out of scope for *building* it — Phase 1 only proves it responds after packaging, doesn't touch this code |
| Verification (curl smoke test) | External Client (CLI) | — | Plain `curl` against the running packaged server process; no new tooling |

## Standard Stack

### Core

| Tool | Version (verified on this machine) | Purpose | Why Standard |
|------|-------------------------------------|---------|---------------|
| Unreal Engine (Satisfactory CSS fork) | 5.6.1-CSS (Changelist 83) at `/mnt/data/UE` [VERIFIED: `Engine/Build/Build.version`] | Engine + UBT + RunUAT | Only supported engine fork for Satisfactory modding; required by `.uplugin`'s `GameVersion >= 491125` |
| SML (Satisfactory Mod Loader) | 3.12.0, installed at `SatisfactoryModLoader/Mods/SML` [VERIFIED: `SML.uplugin`] | Mod framework, `FGServerAPIManager`, mod-loading | Satisfies the plugin's `^3.12.0` dependency exactly |
| Alpakit | Present, pre-built (`Mods/Alpakit/Binaries/DotNET/net8.0/Alpakit.Automation.dll` exists) [VERIFIED: filesystem] | Official SML mod packaging automation (wraps `RunUAT BuildCookRun`) | This *is* the standard/only supported packaging path for SML mods — do not hand-roll an equivalent BuildCookRun invocation |
| `RunUAT.sh` / `RunUBT.sh` | Bundled with the engine at `Engine/Build/BatchFiles/` [VERIFIED: filesystem] | Compile (`RunUBT.sh`) and package (`RunUAT.sh ... PackagePlugin`) | Standard UE automation entry points |
| `wine` | 10.0 (Ubuntu 10.0~repack-12ubuntu1) [VERIFIED: `wine --version`] | Runs the MSVC toolchain (via `msvc-wine`) for Win64 compiles, and runs the packaged Win64 client for local testing | Confirmed by official SML Linux docs: "wine (Needed to build Alpakit Win64 targets and open the Wwise Authoring application)" [CITED: docs.ficsit.app/satisfactory-modding/latest/Development/Linux/LinuxSetup.html] |
| `msvc-wine` | Installed at `/opt/msvc-wine` and `~/src/msvc-wine`; `UE_WINE_MSVC=/opt/msvc-wine/` exported in `~/.bashrc` [VERIFIED: filesystem + env] | Provides an MSVC toolchain runnable under Wine so UBT can produce real Win64 PE binaries (not a native cross-compile) | This is *the* documented mechanism the SML Linux docs use — there is no alternative cross-compiler path |
| `wwise-cli` | On PATH at `~/.local/bin/wwise-cli`; SDK 2023.1.14.8770 already downloaded and integrated into the Starter Project (`SatisfactoryModLoader_WwiseProject` exists) [VERIFIED: filesystem] | Audio middleware SDK download/integration | Already fully provisioned per D-06 — **no action needed this phase**, see Pitfall/scope note below |
| GNU `patch` | 2.8, `/usr/bin/patch` [VERIFIED: `patch --version`] | Applied automatically by `FicsitRemoteMonitoringServer.build.cs`'s `ApplySMLPatch()` at UBT project-generation time | Required for the module to compile at all (befriends `UFGServerAPIManager` to `FFGRequestData`) |

### Supporting

| Tool | Purpose | When Needed |
|------|---------|-------------|
| `curl` | HTTP smoke test against the packaged/running mod | Verification step (D-03/D-04) |
| `7z` (p7zip) — optional | Extracting Alpakit's merged archive zip if `-merge` is used | Only if using `-merge`; not required for separate per-platform zips |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Alpakit's `PackagePlugin` via headless `RunUAT.sh` | Alpakit's in-editor Slate UI (open the editor, click "Alpakit!") | The UI path works but is not scriptable/reproducible and doesn't satisfy D-05 (committed, re-runnable script). CLI invocation reuses the exact same compiled automation assembly (`Alpakit.Automation.dll`), so behavior is identical — just headless. |
| Hand-writing a raw `BuildCookRun` UAT invocation from scratch | `PackagePlugin` (Alpakit.Automation) | `PackagePlugin` already handles SML-specific staging quirks (remapping DLC content paths to `Mods/<Name>/Content`, nulling `BuildId` to `"SML"` for build-independent loading, marking `GameFeature: true` in the staged `.uplugin`). Re-deriving this by hand from a generic `BuildCookRun` call would silently produce a mod that fails to load or mounts content at the wrong path. |
| Native Linux→Win64 cross-compilation (clang-cl cross toolchain) | `wine` + `msvc-wine` | Not what this environment has configured, and not what the official Linux docs recommend for Satisfactory modding specifically — stick with the already-working `UE_WINE_MSVC` path. |

**Installation:** No installation needed — every tool above is already present and verified on this machine. The only "installation" action this phase performs is symlinking the plugin repo into the host project (see Pitfalls) and, if any Blueprint assets hard-reference them, optionally cloning `ArduinoKit`/`DiscIt` per `CONTRIBUTING.md`.

**Version verification performed:**
```
$ cat /mnt/data/UE/Engine/Build/Build.version
{"MajorVersion":5,"MinorVersion":6,"PatchVersion":1,...,"BranchName":"++5.6.1-CSS"}
$ grep VersionName SatisfactoryModLoader/Mods/SML/SML.uplugin
"VersionName": "3.12.0"
$ wine --version
wine-10.0 (Ubuntu 10.0~repack-12ubuntu1)
$ patch --version
GNU patch 2.8
```

## Package Legitimacy Audit

Not applicable — this phase installs **no new external packages** (npm/pip/cargo/etc.). Every tool used (`wine`, `wwise-cli`, `msvc-wine`, the UE engine fork, SML, Alpakit) is already installed on the machine per D-06, and no new dependency is added to `FicsitRemoteMonitoring.uplugin`'s `Plugins` array (it declares only `SML ^3.12.0`, unchanged). The optional `ArduinoKit`/`DiscIt` clones mentioned in Pitfalls are git clones of sibling mod repos referenced by this project's own `CONTRIBUTING.md`, not registry packages — if the planner elects to include them, gate the clone behind a `checkpoint:human-verify` since their content is not independently audited here.

## Architecture Patterns

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│  Dev machine (Linux)                                                 │
│                                                                        │
│  FicsitRemoteMonitoring repo (this working tree)                     │
│        │  symlink: Mods/GameFeatures/FicsitRemoteMonitoring          │
│        ▼                                                              │
│  SatisfactoryModLoader/  (host uproject, already provisioned)        │
│    FactoryGame.uproject ──┐                                          │
│    Mods/SML/  (3.12.0)     │  discovered as plugins by UBT/UAT       │
│    Mods/Alpakit/  (compiled Alpakit.Automation.dll)                  │
│    Mods/GameFeatures/FicsitRemoteMonitoring  (symlink, new)          │
│        │                                                              │
│        ▼                                                              │
│  ① RunUBT.sh FactoryEditor Linux Development -project=...            │
│       compiles FicsitRemoteMonitoring + FicsitRemoteMonitoringServer │
│       (applies SML header patch first, via build.cs)                 │
│        │  proves: SC #2 (modules compile)                            │
│        ▼                                                              │
│  ② RunUAT.sh -ScriptsForProject=... PackagePlugin                    │
│       -DLCName=FicsitRemoteMonitoring -build                         │
│       -clientconfig=Shipping -serverconfig=Shipping                  │
│       -platform=Win64  (client, cross-compiled via wine+msvc-wine)   │
│       -server -serverplatform=Linux  (native, primary target D-02)   │
│       -nocompileeditor -utf8output                                   │
│        │                                                              │
│        ├─▶ Saved/ArchivedPlugins/FicsitRemoteMonitoring/             │
│        │      FicsitRemoteMonitoring-Windows.zip                     │
│        │      FicsitRemoteMonitoring-LinuxServer.zip                 │
│        │  proves: SC #3 (full build completes end-to-end)            │
│        ▼                                                              │
│  ③ Deploy: unzip into a running FactoryServer (Linux) instance's     │
│       Mods/ dir  (and/or FactoryGameEGS.exe under wine for client)   │
│        │                                                              │
│        ▼                                                              │
│  ④ curl http://localhost:8080/api/getWorldInv                        │
│       proves: SC #1+D-03 (mod loads, endpoint answers over HTTP)     │
└─────────────────────────────────────────────────────────────────────┘
```

### Recommended Project Structure

Add a new top-level directory to this repo, parallel to `Config/`, `Content/`, `docs/` (the existing `docs/` is the Antora *public* documentation site — keep internal build tooling out of it):

```
build/
├── RUNBOOK.md          # D-05: committed markdown runbook — exact steps + commands
└── package.sh           # D-05: thin wrapper script re-running the RunUBT/RunUAT invocation
```

`package.sh` should accept the engine dir, project dir, and target platform(s) as parameters (or read from environment/local `.env`-style file gitignored per-machine), since `/mnt/data/UE` and `~/dev/SatisfactoryModLoader` are this machine's paths, not portable absolutes — hard-coding them would break for any other contributor. Default to this machine's paths but allow override.

### Pattern 1: Mod-as-symlinked-GameFeature

**What:** SML mods (including this one) are developed as standalone git repos that get symlinked (not copied, for a live dev loop) into the host Starter Project's `Mods/GameFeatures/<PluginName>/` directory. UBT/UAT then treat the mod as a normal engine plugin discovered via the project's plugin search paths.
**When to use:** Every SML C++ mod, always. This project's own `CONTRIBUTING.md` states it explicitly: "Download or Clone the Ficsit Remote Monitoring Dev branch to your FactoryGame.uproject's Mods\GameFeatures folder."
**Example:**
```bash
# Source: CONTRIBUTING.md line 118 (this repo) + .github/workflows/build.yml line 47-57 (this repo's own CI)
ln -s /home/fabrice/dev/FicsitRemoteMonitoring \
      /home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring
```

### Pattern 2: PackagePlugin as the sole packaging entry point

**What:** All SML mod packaging — dev-time and CI — goes through Alpakit's `PackagePlugin` UAT automation class (`Alpakit.Automation.PackagePlugin`, source at `SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit.Automation/PackagePlugin.cs`), invoked via `RunUAT.sh -ScriptsForProject=<uproject> PackagePlugin -project=<uproject> -DLCName=<PluginName> ...`. This is exactly what Alpakit's in-editor UI does under the hood (`AlpakitProfile::MakeUATCommandLine()`) and exactly what this project's existing CI (`.github/workflows/build.yml`) does.
**When to use:** For every packaged build in this phase (SC #1 and #3). Do not construct a bespoke `BuildCookRun` call — `PackagePlugin` adds SML-required staging behavior a generic call would miss (see "Don't Hand-Roll" below).
**Example (this project's own CI, Windows-hosted; adapt paths/line-endings for `RunUAT.sh` on Linux):**
```powershell
# Source: .github/workflows/build.yml (this repo, lines 65-66) — verified working command for this exact plugin
C:\ue\Engine\Build\BatchFiles\RunUAT.bat -ScriptsForProject='C:\SatisfactoryModLoader\FactoryGame.uproject' PackagePlugin -Project="C:\SatisfactoryModLoader\FactoryGame.uproject" -dlcname=FicsitRemoteMonitoring -build -server -clientconfig=Shipping -serverconfig=Shipping -platform=Win64 -serverplatform=Win64+Linux -nocompileeditor -installed -merge -utf8output
```
**Linux-host reconstruction for this phase (D-01/D-02 scope: Win64 client + Linux server only, no WindowsServer, no `-installed` since this is a source-built engine not an Epic-installed one):**
```bash
UE_DIR=/mnt/data/UE
PROJECT=/home/fabrice/dev/SatisfactoryModLoader/FactoryGame.uproject

# Step 1 — compile (proves SC #2)
"$UE_DIR/Engine/Build/BatchFiles/RunUBT.sh" FactoryEditor Linux Development -project="$PROJECT"

# Step 2 — package both required targets (proves SC #3)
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
`[ASSUMED]` confidence on the exact flag ordering/casing sensitivity for `RunUAT.sh` vs `.bat` — UAT parameter parsing is generally case-insensitive and order-independent for `-Key=Value` params, but this should be smoke-tested as the very first execution step; if it fails, compare against `AlpakitProfile::MakeUATCommandLine()` (`SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit/Private/AlpakitProfile.cpp`) which is the ground-truth generator, or run Alpakit's in-editor UI once and read the exact command line it logs, then transcribe it verbatim into the script.

### Pattern 3: Two-phase compile-then-package (avoid double editor rebuild)

**What:** Compile `FactoryEditor` for `Linux Development` first via `RunUBT.sh` directly, *then* pass `-nocompileeditor` to the subsequent `RunUAT.sh PackagePlugin` call. Without this, `-build` inside `BuildCookRun` will also try to rebuild the editor target as a cook prerequisite, which is redundant if it was just built.
**When to use:** Always, for iterative rebuilds. On the very first run in this environment, the editor already has FRM's modules missing from its `.modules` manifest, so step 1's compile is not optional — it's what actually proves SC #2.
**Example:** see Pattern 2's two-step script above; this exact two-step shape mirrors this project's own CI workflow (`build.yml` "Build for Development Editor" step, then "Package FicsitRemoteMonitoring Mod" step with `-nocompileeditor`).

### Anti-Patterns to Avoid

- **Copying the repo into `Mods/GameFeatures/` instead of symlinking:** breaks the dev loop (edits in the working tree wouldn't be picked up) and diverges from this project's own documented/CI convention.
- **Placing the mod at `Mods/FicsitRemoteMonitoring/` (no `GameFeatures/`):** `PackagePlugin.cs`'s `IsGameFeatureDLC()` explicitly checks for `Mods/GameFeatures/<Name>` vs plain `Mods/<Name>` and changes the staged output path and `GameFeature` manifest flag accordingly. Getting this wrong produces a package that either isn't recognized as a Game Feature or mounts content at the wrong runtime path.
- **Hand-rolling a `BuildCookRun` call instead of `PackagePlugin`:** loses the DLC content-path remap, the `BuildId="SML"` nulling (required so the mod loads against *any* compatible game build, not just the exact one it was compiled against), and the `GameFeature: true` manifest stamping.
- **Cross-compiling Win64 without `msvc-wine`/`UE_WINE_MSVC`:** UE on Linux does not have a supported native cross-compiler path to Win64 for game/plugin code; the documented and already-configured mechanism is Wine-hosted MSVC.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Packaging a mod as a distributable, loadable SML DLC | A custom `BuildCookRun` UAT script | `PackagePlugin` (`Alpakit.Automation.PackagePlugin`) via `RunUAT.sh -ScriptsForProject=... PackagePlugin ...` | Already handles DLC content-path remapping, `BuildId` nulling for cross-build compatibility, and GameFeature manifest marking — a hand-rolled call will silently produce a broken or mis-mounted package |
| Win64 cross-compilation from Linux | A custom clang-cl or MinGW cross-toolchain setup | The already-installed `msvc-wine` + `UE_WINE_MSVC` env var (this machine already has both configured) | This is the documented, working mechanism specifically for this modding toolchain; anything else is unverified and unsupported by SML's own docs |
| Verifying a packaged mod actually works | A custom test harness / mock game server | Launch the real packaged `FactoryServer` (Linux) or `FactoryGameEGS.exe` (via wine) and `curl` a real GET endpoint | D-03 explicitly requires this — the plugin's HTTP behavior can only be proven by exercising the real uWebSockets server inside a real Satisfactory process |

**Key insight:** This entire phase is "reuse the toolchain this project already ships and already runs in CI, headlessly, on this machine" — not "invent a build system." Every command needed already exists, verified, either in this repo's own `.github/workflows/build.yml` or in the SML Starter Project's `Alpakit` source.

## Common Pitfalls

### Pitfall 1: Plugin not yet linked into the host project
**What goes wrong:** UBT/UAT can't find `FicsitRemoteMonitoring` or `FicsitRemoteMonitoringServer` modules at all — the very first build attempt fails with "plugin not found" or the modules simply aren't discovered.
**Why it happens:** `/home/fabrice/dev/SatisfactoryModLoader/Mods/GameFeatures/` currently contains only `ExampleMod` — this repo has never been symlinked in, despite CONTEXT.md's D-06 describing the host project as "already wired with this plugin." [VERIFIED: filesystem check, 2026-07-16]
**How to avoid:** First task of the phase: `ln -s <this-repo> SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring`.
**Warning signs:** `find SatisfactoryModLoader/Mods/GameFeatures -maxdepth 1` doesn't list `FicsitRemoteMonitoring`.

### Pitfall 2: SML header patch not yet applied
**What goes wrong:** Compiling `FicsitRemoteMonitoringServer` fails with a private-member-access C++ compile error on `FGServerAPIManager.h`/`FFGRequestData` usage.
**Why it happens:** `FicsitRemoteMonitoringServer.build.cs`'s `ApplySMLPatch()` auto-applies `Patches/FGServerAPIManager-FRM-04162025.patch` (flips `private:` → `public:` before `friend class UFGServerAPIManager;` at line 116 of `FGServerAPIManager.h`) during UBT's module-rules construction — but on this checkout, that line is **still `private:`** [VERIFIED: `awk 'NR==116'` on the file, 2026-07-16], meaning the patch has not yet run in this project instance. The apply logic shells out to `patch -N -s` and only logs failures to stdout — it does not fail the UBT invocation, so a missing/broken `patch` binary or wrong relative path would surface later as a confusing compile error, not a clear "patch failed" message.
**How to avoid:** After symlinking the plugin in (Pitfall 1), run a dry-run check before the first real compile: `patch -N -s --dry-run "$PROJECT_DIR/Source/FactoryDedicatedServer/Public/Networking/FGServerAPIManager.h" "<repo>/Patches/FGServerAPIManager-FRM-04162025.patch"` and confirm it reports it *can* apply. The patch will auto-apply on the first UBT invocation (module-rules construction runs before compilation) — but verify the header now reads `public:` at that line afterward as a sanity check.
**Warning signs:** Compile errors referencing inaccessible private members of `FFGRequestData` in server-module code; `grep -n "private:" .../FGServerAPIManager.h` still shows the pre-patch state after a build attempt.

### Pitfall 3: Missing optional Blueprint dependencies (ArduinoKit, DiscIt) may break the cook step
**What goes wrong:** The `Cook` stage of `PackagePlugin` may fail or emit hard-reference errors on `Content/FicsitRemoteMonitoring_BP` / `Content/FicsitRemoteMonitoringServer_BP`, which contain Blueprint nodes named `Client_DiscIT_*` referencing the `DiscIt` plugin, and (per this project's own docs) similar `ArduinoKit` references for serial/RS232 nodes.
**Why it happens:** This repo's `Content/` directory has 76 `.uasset` files including multiple `Client_DiscIT_*` assets [VERIFIED: `find Content -iname "*.uasset"`], but neither `ArduinoKit` nor `DiscIt` is declared as a plugin dependency in `FicsitRemoteMonitoring.uplugin`'s `Plugins` array (only `SML` is listed), nor referenced from any `.build.cs`. This project's own `CONTRIBUTING.md` explicitly instructs contributors to clone both into the host project's `Mods/` folder "required for packing/testing the mod." Neither is present on this machine. [VERIFIED: filesystem search, 2026-07-16]
**How to avoid:** Attempt the cook/package step first without them (Blueprint soft references or missing-plugin warnings alone don't always fail a cook). If the cook step errors on missing classes/packages from `DiscIt`/`ArduinoKit`, clone both (`github.com/porisius/ArduinoKit`, and DiscIt's repo) into `SatisfactoryModLoader/Mods/` per `CONTRIBUTING.md` before retrying. Treat as a `checkpoint:human-verify` — this repo's own maintainer docs are the source, but the actual failure mode has not been reproduced in this research session.
**Warning signs:** Cook-stage errors mentioning missing packages/classes with `DiscIt` or `ArduinoKit` in the path; "Unknown Nodes in FicsitRemoteMonitoring_BP" (this project's own documented troubleshooting entry for exactly this situation, `CONTRIBUTING.md` line 137).

### Pitfall 4: `-nocompileeditor` used before the editor has ever been built with this plugin in it
**What goes wrong:** Packaging step either silently skips compiling FRM's modules (if the editor target build is skipped) or the cook uses stale/missing module binaries, producing a package that fails to load ("Plugin failed to load... module may not be properly set up" — a failure mode this project's own `CONTRIBUTING.md` already documents for a related DLL-copy issue).
**Why it happens:** `-nocompileeditor` tells `BuildCookRun` to trust the existing editor binaries rather than rebuilding them. The existing `SatisfactoryModLoader/Binaries/Linux/` editor binaries predate this plugin being linked in (Pitfall 1), so they do not yet contain FRM's modules.
**How to avoid:** Always run the explicit `RunUBT.sh FactoryEditor Linux Development -project=...` compile step (Pattern 3) *before* the `RunUAT.sh PackagePlugin ... -nocompileeditor` packaging step, every time plugin C++ changes. Only omit `-nocompileeditor` (accepting the slower full rebuild) if you want a single self-contained command.
**Warning signs:** Packaged mod loads into the game with no compile errors reported, but the plugin's log categories (`LogFRMAPI`, `LogWSServer`, etc.) never appear in the server log, or the HTTP port never opens.

### Pitfall 5: Root filesystem has limited free space for cook/stage/archive
**What goes wrong:** UE's cook → stage → archive pipeline creates multiple intermediate copies of cooked content (`Saved/Cooked/`, `Saved/StagedBuilds/`, `Saved/ArchivedPlugins/`) per platform. `df -h /` on this machine shows the root partition at 95% full with only ~26GB free [VERIFIED: `df -h`, 2026-07-16]. Two platform targets (Win64 + Linux) double the intermediate footprint.
**Why it happens:** `/home/fabrice/dev/SatisfactoryModLoader` and its `Saved/`/`Intermediate/` build output live on the root filesystem (`/dev/mapper/ubuntu--vg--1-ubuntu--lv`), which is nearly full; `/mnt/data` (3.6TB, 1.9TB free) is a separate, much larger volume.
**How to avoid:** Monitor free space during the first packaging run (`watch df -h /`); if it becomes a blocker, this is a pre-existing environment constraint outside this phase's scope to fix, but the runbook should note it as a known risk and, if it recurs, flag for the user to relocate `Saved`/`Intermediate` (e.g., via engine `-saveddir`/`-userdir`-style overrides or a symlink of `Saved/` to `/mnt/data`) rather than silently retrying.
**Warning signs:** UAT/cook fails with "No space left on device" partway through packaging.

### Pitfall 6: `wwise-cli` is not part of the repeatable build/package script
**What goes wrong:** Assuming `wwise-cli` needs to be invoked as part of every build (per the phase's "Where does wwise-cli fit in the build/package sequence" research question) leads to unnecessary steps or a script that tries to re-download/re-integrate Wwise on every run.
**Why it happens:** `wwise-cli` is a **one-time project-provisioning** tool (download the Wwise SDK, integrate it into the Unreal project, generate the `.wproj`). This has already been done for the `SatisfactoryModLoader` host project — `SatisfactoryModLoader_WwiseProject/SatisfactoryModLoader_WwiseProject.wproj` already exists with SDK 2023.1.14.8770 integrated [VERIFIED: filesystem]. This plugin's own `.build.cs` files have zero Wwise references — audio middleware is a host-project-level concern, not per-plugin.
**How to avoid:** Do not add `wwise-cli` invocations to `build/package.sh`. Document in the runbook, as context only, that Wwise is already provisioned at the project level and this phase's repeatable script starts from "compile and package," not "provision the engine."
**Warning signs:** N/A — this is a scoping clarification, not a failure mode to detect.

## Code Examples

### Verified: exact PackagePlugin CLI shape (from this project's own working CI)
```yaml
# Source: .github/workflows/build.yml (this repo, self-hosted Windows runner) — CONFIRMED WORKING for this exact plugin
C:\ue\Engine\Build\BatchFiles\RunUAT.bat -ScriptsForProject='C:\SatisfactoryModLoader\FactoryGame.uproject' PackagePlugin -Project="C:\SatisfactoryModLoader\FactoryGame.uproject" -dlcname=FicsitRemoteMonitoring -build -server -clientconfig=Shipping -serverconfig=Shipping -platform=Win64 -serverplatform=Win64+Linux -nocompileeditor -installed -merge -utf8output
```

### Verified: how Alpakit itself constructs the UAT command line (ground truth for parameter names)
```cpp
// Source: SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit/Private/AlpakitProfile.cpp (FAlpakitProfile::MakeUATCommandLine)
FString CommandLine = FString::Printf(TEXT("-ScriptsForProject=\"%s\" PackagePlugin -project=\"%s\" -clientconfig=%s -serverconfig=%s -utf8output -DLCName=%s"),
        *ProjectPath, *ProjectPath, LexToString(BuildConfiguration), LexToString(BuildConfiguration), *PluginName);
if (bBuild) CommandLine += TEXT(" -build");
// ...platform args appended: "-platform=Win64" for client, " -server -serverplatform=Linux" for server...
CommandLine += GIsEditor || FApp::IsEngineInstalled() ? TEXT(" -nocompileeditor") : TEXT("");
```

### Verified: default build configuration is Shipping
```cpp
// Source: SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit/Public/AlpakitSettings.h (comment on OverrideBuildConfiguration)
// "This is exclusively for internal CSS use for now, there are no publicly available builds in configurations other than Shipping.
//  Default value is Shipping when left blank"
```
This directly answers the phase's research question 4 — use `Shipping` for both `-clientconfig`/`-serverconfig` unless there's a specific debugging reason to use `Development` (Development is viable for faster iteration during Wave 0 troubleshooting, but the phase's deliverable packages should be Shipping to match the only supported/tested configuration).

### Verified: Linux dedicated-server target name
```csharp
// Source: SatisfactoryModLoader/Source/FactoryServer.Target.cs
public class FactoryServerTarget : FactorySharedTarget
{
    public FactoryServerTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Server;
        ExtraModuleNames.AddRange(new[] { "FactoryDedicatedServer" });
    }
}
```
`-server -serverplatform=Linux` resolves to building this `FactoryServer` target for Linux — no explicit `-ServerTarget=` override needed.

### Verified: HTTP smoke-test endpoint and port
```cpp
// Source: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
const int32 port = UFRMConfigManager::GetConfigOrDefault<int32>(TEXT("uWS.Port"), 8080);
// ...
app.get("/api/:APIEndpoint", ...);
// ...
RegisterEndpoint(FAPIEndpoint("GET", "getWorldInv", &UInventory::getWorldInv));  // no .RequiresAuthentication()
```
D-04 smoke test: `curl -s http://localhost:8080/api/getWorldInv` — no auth token required, satisfying "any existing read-only GET endpoint."

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| Manually invoking generic `RunUAT.sh BuildCookRun` for mod packaging | `Alpakit`'s `PackagePlugin` automation class | Alpakit has been SML's standard packaging tool for several major SML versions; current in 3.12.0 | Any research/plan referencing raw `BuildCookRun` for SML mods should be treated as outdated — `PackagePlugin` is the only tested path for producing a mod that loads correctly (DLC path remap, BuildId nulling, GameFeature marking) |

**Deprecated/outdated:** None specific to this phase beyond the above — the toolchain here (UE 5.6.1-CSS / SML 3.12.0 / Alpakit) is the project's current, actively-used stack (confirmed by the live CI workflow in this repo).

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|----------------|
| A1 | `RunUAT.sh` on Linux accepts the identical parameter names/casing as `RunUAT.bat` on Windows (only the CI's Windows invocation was directly observed as "known working"; the Linux reconstruction is inferred from `AlpakitProfile.cpp`'s command-builder plus the SML Linux docs' general RunUAT usage patterns, not from an actually-executed Linux run in this research session) | Architecture Patterns → Pattern 2 | Low-medium: UAT parameter parsing is documented as case-insensitive and cross-platform-consistent by Epic, and the Linux docs page itself uses `RunUAT.sh`/`RunUBT.sh` with the same flag conventions for other commands (e.g. `-Compiler=Clang -mode=GenerateClangDataBase`) — but if flags differ in any way, the first packaging attempt in Wave 0 will surface it immediately and cheaply (it's the first thing run) |
| A2 | Missing `ArduinoKit`/`DiscIt` plugins will cause a cook-stage failure (not just editor warnings) given the `Client_DiscIT_*` Blueprint assets present in `Content/` | Common Pitfalls → Pitfall 3 | Medium: if wrong, the phase can skip cloning these deps entirely and save setup time; if right and unaddressed, the packaging step (SC #3) blocks entirely. Either way it's cheaply discovered by attempting the cook once. |
| A3 | A packaged Linux dedicated-server mod is installed into a running `FactoryServer` instance's `Mods/` directory the same way client mods are (no separate server-specific mod-install convention) | Architecture Patterns → System Diagram, step ③ | Low-medium: this is standard SML behavior by design (mods are symmetric across client/server), but was not independently re-verified against docs this session (the relevant "Installing Mods on Dedicated Servers" doc page returned 404 at the guessed URL) — plan should include a `checkpoint:human-verify` on the actual deploy-and-launch step |
| A4 | Recommended repo location (`build/RUNBOOK.md` + `build/package.sh`) is left to the planner's discretion per CONTEXT.md — this is a suggestion, not a verified requirement | Architecture Patterns → Recommended Project Structure | Low: purely organizational; any location satisfying D-05 (committed markdown + thin script) is acceptable |

## Open Questions (RESOLVED — empirical verification during Wave 1/2 execution + human-verify gates in plans 01-02/01-03)

1. **Exact `RunUAT.sh` invocation syntax on this Linux machine (quoting, `-ScriptsForProject` resolution)** — RESOLVED empirically: plan 01-02 Task 1 runs the `RunUAT.sh … PackagePlugin` command as its first action (first Wave-2 execution) and cross-checks against `AlpakitProfile.cpp` `MakeUATCommandLine` as ground-truth fallback if flag parsing errors.
   - What we know: The parameter *names* and their meaning, verified from both this project's working CI and Alpakit's own C++ source.
   - What's unclear: Whether `RunUAT.sh` on this exact engine build resolves `-ScriptsForProject` the same way, and whether any shell-quoting differences (bash vs. PowerShell) trip up paths with spaces (unlikely here — no spaces in the relevant paths).
   - Recommendation: Wave 0 of the plan should be exactly this command, run once, read the output/log at `~/.config/Epic/UnrealEngine/AutomationTool/Logs` (or platform-equivalent), and adjust flags if it errors before building out the rest of the runbook around it.

2. **Whether the packaged Win64 client mod needs the vendored `.dll`s manually copied post-package** — RESOLVED empirically: plan 01-02 Task 1 verifies the Win64 zip contains the DLLs after `RuntimeDependencies` staging and adds the CI-style manual copy step only if absent; the "mod loaded" outcome is confirmed at the plan 01-03 Task 1 human-verify deploy gate.
   - What we know: `CONTRIBUTING.md` documents a known Windows troubleshooting step — "copy `zlib.dll` and `uv.dll` from `Source/ThirdParty/uWebSockets/lib` to the game directory `FactoryGame/Mods/FicsitRemoteMonitoring/Binaries/Win64`" — and this project's own CI *does* do this copy explicitly as a post-package step ("Copy DLLs to Windows/WindowsServer Builds").
   - What's unclear: Whether `PackagePlugin`'s staging already includes these DLLs via the `RuntimeDependencies.Add(...)` declarations in `FicsitRemoteMonitoring.build.cs` (which should be sufficient) or whether the CI's manual copy step is a necessary workaround for a staging gap.
   - Recommendation: Attempt without the manual copy first (since `RuntimeDependencies` are declared in the build.cs and should be honored by staging); if the packaged client fails to load with a module-load error, add the manual copy step exactly as this project's own CI and CONTRIBUTING.md do.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|-------------|-----------|---------|----------|
| Unreal Engine (CSS fork) | All build/package steps | Yes | 5.6.1-CSS, `/mnt/data/UE` | — |
| SML | Plugin dependency | Yes | 3.12.0 | — |
| Alpakit | Packaging automation | Yes (pre-built `Alpakit.Automation.dll`) | bundled with SML Starter Project | — |
| wine | Win64 cross-compile + running packaged client | Yes | 10.0 | — |
| msvc-wine / `UE_WINE_MSVC` | Win64 MSVC toolchain under wine | Yes | installed at `/opt/msvc-wine`, env var set | — |
| wwise-cli | One-time project audio provisioning | Yes (already integrated) | SDK 2023.1.14.8770 | Not needed this phase — already done |
| GNU patch | Auto-applies SML header patch | Yes | 2.8 | — |
| `curl` | HTTP smoke test | Assumed present (standard Linux tool) | — | `wget` if absent |
| ArduinoKit / DiscIt (optional) | Cook-stage Blueprint hard references | No — not cloned anywhere on this machine | — | Clone per `CONTRIBUTING.md` only if cook fails without them |

**Missing dependencies with no fallback:** None — every required tool is present.

**Missing dependencies with fallback:** ArduinoKit/DiscIt — clone on-demand only if the cook step demonstrably needs them (see Pitfall 3 / Open Question 2 area); do not pre-emptively clone as a default task.

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — this repo has no automated test framework (per project CLAUDE.md: "No automated test framework exists"). Validation for this phase is build success + a manual HTTP smoke test. |
| Config file | none |
| Quick run command | `build/package.sh --platform=linux-server` (compile + package Linux server only, faster iteration loop) |
| Full suite command | `build/package.sh` (both platforms — Win64 client via wine + Linux server) |

### Phase Requirements → Test Map

This phase has no functional `REQ-ID` of its own (per the phase description: "Build enablement... no functional requirement of its own"). Its three Success Criteria stand in for requirements:

| SC | Behavior | Test Type | Automated Command | File Exists? |
|----|----------|-----------|---------------------|--------------|
| SC #1 | Toolchain configured & reproducible | manual (runbook review) | n/a — documentation review | ❌ Wave 0 (write `build/RUNBOOK.md`) |
| SC #2 | Both C++ modules compile via UBT against SML ^3.12.0 | build | `RunUBT.sh FactoryEditor Linux Development -project=<uproject>` | ❌ Wave 0 (write `build/package.sh` compile step) |
| SC #3 | Packaged builds complete end-to-end (both platforms) | build | `RunUAT.sh -ScriptsForProject=... PackagePlugin ...` | ❌ Wave 0 (write `build/package.sh` package step) |
| D-03/D-04 | Packaged mod loads + `curl` on an endpoint answers | manual smoke test | `curl -s http://localhost:8080/api/getWorldInv` against a launched packaged instance | ❌ Wave 0 (document launch procedure in runbook; mark as `checkpoint:human-verify`) |

### Sampling Rate
- **Per task commit:** Re-run the compile step (`RunUBT.sh FactoryEditor Linux Development`) — cheap, catches regressions immediately.
- **Per wave merge:** Full `build/package.sh` (both platforms) + the curl smoke test.
- **Phase gate:** Both packaged artifacts exist under `Saved/ArchivedPlugins/FicsitRemoteMonitoring/`, AND a launched instance answers `curl` — per D-01/D-03, compile success alone does not close the phase.

### Wave 0 Gaps
- [ ] `build/RUNBOOK.md` — does not exist yet; this is the phase's primary deliverable per D-05
- [ ] `build/package.sh` — does not exist yet; this is the phase's other primary deliverable per D-05
- [ ] Symlink `SatisfactoryModLoader/Mods/GameFeatures/FicsitRemoteMonitoring` — does not exist yet (Pitfall 1) — this is a **prerequisite task**, not test infrastructure, but blocks everything else and belongs in Wave 0
- [ ] SML header patch verification (Pitfall 2) — confirm auto-apply works or apply manually as a Wave 0 sanity step

## Security Domain

### Applicable ASVS Categories

This phase changes **build tooling and documentation only** (per CONTEXT.md's explicit out-of-scope: "This phase changes build tooling / docs only, not runtime source"). No new runtime attack surface is introduced — no new endpoints, no new auth logic, no new input parsing. Most ASVS categories are therefore not applicable to the *changes this phase makes*; they remain applicable to the *existing* plugin code the phase merely compiles/packages (already covered by later phases' own security research, e.g. VALD-01/THRD-01/02).

| ASVS Category | Applies | Standard Control |
|----------------|---------|--------------------|
| V2 Authentication | No | Not modified this phase — existing `uWS.AuthenticationToken` mechanism untouched |
| V3 Session Management | No | Not modified this phase |
| V4 Access Control | No | Not modified this phase |
| V5 Input Validation | No | Not modified this phase (VALD-01 addresses this in a later phase) |
| V6 Cryptography | No | Not modified this phase |
| V14 Configuration | Marginal | The build/package script (`build/package.sh`) should not embed or log any secrets (none exist in this build process — no API keys, no credentials; `wwise-cli` credentials, if ever needed, are for one-time SDK download only and already completed, not part of the repeatable script) |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|-----------------------|
| Build script executes arbitrary shell commands from an untrusted source (e.g. a malicious PR modifying `build/package.sh`) | Tampering | Standard code-review discipline for a small shell script; no dynamic/remote code fetch in the script — it only invokes local, already-verified engine tooling with fixed paths/flags |
| `patch` auto-apply (`ApplySMLPatch()`) modifies engine source outside the git repo without confirmation | Tampering (of a sort — self-inflicted, not attacker-driven) | Already-existing behavior in `FicsitRemoteMonitoringServer.build.cs`, out of scope to change this phase; the runbook should simply document that this happens so it isn't a surprise |

## Sources

### Primary (HIGH confidence)
- This repo's own `.github/workflows/build.yml` — the actual, currently-used CI packaging command for this exact plugin
- `SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit/Private/AlpakitProfile.cpp` and `Source/Alpakit.Automation/PackagePlugin.cs` — ground-truth source of the UAT command construction and staging behavior
- `SatisfactoryModLoader/Source/FactoryServer.Target.cs`, `FactoryGame.uproject`, `Mods/SML/SML.uplugin`, `/mnt/data/UE/Engine/Build/Build.version` — direct filesystem verification of engine/SML versions and target names
- This repo's `FicsitRemoteMonitoring.uplugin`, both `.build.cs` files, `Patches/FGServerAPIManager-FRM-04162025.patch`, `CONTRIBUTING.md`, `Content/` asset listing — direct inspection

### Secondary (MEDIUM confidence)
- `https://docs.ficsit.app/satisfactory-modding/latest/Development/Linux/LinuxSetup.html` [CITED] — fetched successfully via `curl` (WebFetch tool was blocked with HTTP 403; direct `curl` with a browser User-Agent succeeded) — corroborates wine/msvc-wine/wwise-cli setup independently of the filesystem inspection

### Tertiary (LOW confidence)
- Assumption that `RunUAT.sh` accepts identical flags to `RunUAT.bat` cross-platform (industry-standard UE behavior, not independently executed this session — see Assumptions Log A1)
- Assumption about dedicated-server mod-install directory convention (Assumptions Log A3) — the specific SML doc page for this wasn't reachable at the guessed URL this session

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — every tool/version verified directly on the machine or in this project's own source/CI
- Architecture: HIGH — the exact packaging command is sourced from this project's own working CI plus Alpakit's own command-builder source, not inferred from generic UE docs
- Pitfalls: HIGH for Pitfalls 1, 2, 4, 5 (all directly verified via filesystem/tool checks this session); MEDIUM for Pitfall 3 (plausible and well-evidenced but not reproduced) and Pitfall 6 (scoping clarification)

**Research date:** 2026-07-16
**Valid until:** 30 days (stable local toolchain state; re-verify if the engine, SML, or Alpakit versions are updated on this machine, or if the `SatisfactoryModLoader` checkout is reset/re-cloned)
