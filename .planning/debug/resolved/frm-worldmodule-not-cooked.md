---
status: resolved
trigger: "FRM's GameWorldModule is not discovered by SML on the dedicated server, so no FRM subsystems spawn and the monitoring endpoint never activates. Locally-packaged FicsitRemoteMonitoring v1.5.2 LinuxServer build loads (pak mounts, SML logs version, no crash) but SML logs 'Discovered 2 world modules of class GameWorldModule' — only SML + ArduinoKit, NOT FRM. Investigate why FRM's GameWorldModule isn't cooked/staged/discovered for LinuxServer (Alpakit PackagePlugin cook/stage, .uplugin module/target config, or world-module content asset absent from cooked pak). Surfaced during GSD Phase 1 Wave 3 live smoke test."
created: 2026-07-17
updated: 2026-07-17
---

# Debug: FRM GameWorldModule not discovered on dedicated server

## Symptoms

- **Expected:** After deploying the locally-packaged FRM LinuxServer build to a stock dedicated server and loading a session, FRM's subsystems spawn — its uWS HTTP server opens on :8080 (`uWS.Autostart`) and/or its handler registers on the game API (:7777), the `/frm` chat command is available, and `getWorldInv` returns HTTP 200.
- **Actual:** The mod loads (pak mounts at `Mods/GameFeatures/FicsitRemoteMonitoring/`, SML logs `FicsitRemoteMonitoring: 1.5.2`, no crash) but NO FRM subsystem activates. `Registered API Endpoint = 0`. No listener on :8080/:8081. Game API :7777 returns `bad_function` for `Frm`/`frm`. In-game `/frm http start` → "Unknown command".
- **Error/signal:** Server log line `LogSatisfactoryModLoader: Discovered 2 world modules of class GameWorldModule` — only SML's (`RootGameWorldModule_SML`) and ArduinoKit's are discovered. FRM's GameWorldModule is absent, so SML never spawns `AFicsitRemoteMonitoring` / `AFicsitRemoteMonitoringServer` nor registers the `/frm` command.
- **Timeline:** First observed 2026-07-17 during Phase 1 (build-environment-configuration) Wave 3 live smoke test — the first time the locally-built package was run on a real dedicated server. Never worked in this pipeline (no prior live server run).
- **Reproduction:** (1) Server: `/mnt/data/satisfactory-server/SatisfactoryDedicatedServer` (SteamCMD app 1690800, 1.2.3.1/CL 495413). (2) Mods deployed to `FactoryGame/Mods/{SML,ArduinoKit,FicsitRemoteMonitoring}` from local `Saved/ArchivedPlugins/*/-LinuxServer.zip`. (3) Launch `./FactoryServer.sh -log -unattended`, create/load a session via the :7777 API. (4) `grep 'Discovered .* world modules' /mnt/data/satisfactory-server/server-run.log` → "2 world modules"; `grep -c 'Registered API Endpoint'` → 0.

## Key facts / leads

- **Comparison target (working):** the official FRM package installed on the user's game client at `/mnt/data/Games/Heroic/Satisfactory/FactoryGame/Mods/FicsitRemoteMonitoring` DOES activate its uWS (client started :8080 in the menu). Diff its cooked pak/content against ours to find the missing world-module asset.
- **Our cooked pak:** `FactoryGame/Mods/FicsitRemoteMonitoring/Content/Paks/LinuxServer/FicsitRemoteMonitoringFactoryGame-LinuxServer.pak` (utoc EntryCount=76).
- **uplugin:** `FicsitRemoteMonitoring.uplugin` — `CanContainContent: True`; modules `FicsitRemoteMonitoring` (Runtime, Default) and `FicsitRemoteMonitoringServer` (Runtime, Default, TargetAllowList Editor+Server).
- **Packaging entrypoint:** `build/package.sh` `package` stage → RunUAT.sh PackagePlugin (`-DLCName=FicsitRemoteMonitoring -platform=Win64 -server -serverplatform=Linux -nocompileeditor`).
- **`find` for `*GameWorldModule*`/`*RootModule*` in the repo source returned nothing** — the world module may be a content .uasset with a non-obvious name, or defined differently. Confirming where FRM's GameWorldModule is defined (C++ vs content asset) is a key early step.
- **Server logs:** `/mnt/data/satisfactory-server/server-run.log` (and `.prev`, `.prev2`).
- **Architecture (verified):** dedicated-server path = `FicsitRemoteMonitoringServer/FRM_Controller.cpp` `Handler_Frm` on :7777 (body `{"endpoint":"..."}`); client/host path = uWS :8080 gated by `uWS.Autostart` (default false, `FicsitRemoteMonitoring.cpp:88`). Both dead here because subsystems never spawn.

## Current Focus

- hypothesis (CONFIRMED): FRM's cooked pak is deployed to the WRONG server directory. The pak is cooked with baked-in mount point `Mods/GameFeatures/FicsitRemoteMonitoring/` (FRM is a GameFeatures mod), but the dedicated server deploys the .uplugin + pak to `Mods/FicsitRemoteMonitoring/`. The mount-point / plugin-content-root mismatch means `/FicsitRemoteMonitoring/InitGameWorld` never resolves, so the GameWorldModule BP is never loaded/discovered.
- reasoning_checkpoint:
    hypothesis: "Deploy path mismatch — pak baked mount point Mods/GameFeatures/FicsitRemoteMonitoring/ vs deployed .uplugin at Mods/FicsitRemoteMonitoring/ prevents InitGameWorld from resolving under the FicsitRemoteMonitoring plugin content root."
    confirming_evidence:
      - "InitGameWorld.uasset IS present in the cooked LinuxServer pak (utoc -List), 75 assets vs 76 Windows — only Server_StartWS UI widget differs. 'Not cooked' falsified."
      - "Server log line 219: FRM pak mounts with mount point 'Mods/GameFeatures/FicsitRemoteMonitoring/' but the .uplugin is deployed at Mods/FicsitRemoteMonitoring/ (line 201 registers plugin there)."
      - "Official WORKING FRM is deployed at Mods/GameFeatures/FicsitRemoteMonitoring/ (matching its pak mount point). Its pak mount point is identical to ours."
      - "ArduinoKit (works): pak mount point Mods/ArduinoKit/ == deploy dir Mods/ArduinoKit/ — matches, discovered."
    falsification_test: "Redeploy FRM to Mods/GameFeatures/FicsitRemoteMonitoring/ on the server, restart, LoadGame — if 'Discovered 3 world modules' and Registered API Endpoint > 0, hypothesis confirmed."
    fix_rationale: "Deploy FRM (uplugin + Content/Paks) to Mods/GameFeatures/FicsitRemoteMonitoring/ so the runtime plugin content root matches the pak's baked mount point, exactly like the official layout."
    blind_spots: "Whether the C++ module (Binaries) also needs to live under GameFeatures path, or whether module discovery is purely content-driven. Official layout keeps Binaries under the same GameFeatures dir, so mirror it fully."
- next_action: AWAITING HUMAN VERIFY — fix applied (redeployed to Mods/GameFeatures/, RUNBOOK Step 5/6 documented) and self-verified live (3 world modules, 93 endpoints, /frm command, uWS :8091 serving getModList/getWorldInv HTTP 200). Confirm resolved in your workflow, then archive.

## Evidence

- timestamp: 2026-07-17
  checked: Content/ tree in repo + cooked LinuxServer utoc (UnrealPak -List)
  found: FRM GameWorldModule is content asset Content/InitGameWorld.uasset, and it IS cooked into the LinuxServer pak (present in utoc, 3426 bytes, Oodle). LinuxServer=75 assets, Windows=76 (only Content/SessionSettings/UI/Server_StartWS.uasset — a UI widget — is Windows-only).
  implication: "Not cooked/staged" hypothesis FALSIFIED. The asset ships in the server pak. Problem is discovery, not cooking.

- timestamp: 2026-07-17
  checked: SML source WorldModuleManager.cpp + PluginModuleLoader.cpp
  found: SML discovers root modules via asset registry — FindBlueprintAssetsByTag(UGameWorldModule, "bRootModule"=True), then resolves owning plugin via FindPluginNameByObjectPath. Discovery is asset-registry/content-path driven, requires the module BP to be loadable under its owning plugin's content root.
  implication: If the content pak mounts at a path that doesn't match the plugin's registered content root, InitGameWorld won't resolve as a /FicsitRemoteMonitoring/ package and won't be discovered.

- timestamp: 2026-07-17
  checked: server-run.log mount lines + UnrealPak -List mount points (ours vs official) + server/host deploy layout
  found: FRM pak baked mount point = 'Mods/GameFeatures/FicsitRemoteMonitoring/' (both ours and official, identical). Official FRM deployed at Mods/GameFeatures/FicsitRemoteMonitoring/ (works). Our dedicated server deploys .uplugin+pak at Mods/FicsitRemoteMonitoring/ (no GameFeatures subdir). ArduinoKit pak mount point Mods/ArduinoKit/ == its deploy dir (works).
  implication: ROOT CAUSE — deploy path mismatch. FRM must be deployed under Mods/GameFeatures/FicsitRemoteMonitoring/ to match the pak's baked mount point, as the official mod does.

## Eliminated

- hypothesis: FRM's GameWorldModule content asset is not cooked/staged into the LinuxServer pak (or is target-excluded by PackagePlugin).
  evidence: UnrealPak -List of the cooked LinuxServer utoc shows Content/InitGameWorld.uasset present (offset 25536, size 3426, Oodle). Server LinuxServer pak has 75 assets vs 76 in Windows; the only delta is a UI widget (Server_StartWS.uasset), not the world module.
  timestamp: 2026-07-17

## Resolution

root_cause: |
  FRM is a Game Feature mod: its pak is cooked with a baked-in mount point of
  `Mods/GameFeatures/FicsitRemoteMonitoring/` (because the plugin lives under
  Mods/GameFeatures/ in the SML host project, and Alpakit/PackagePlugin bakes
  that path into the pak). The dedicated server, however, deployed the plugin
  (.uplugin + Content/Paks + Binaries) to `FactoryGame/Mods/FicsitRemoteMonitoring/`
  — one directory level too shallow, missing the GameFeatures/ segment.
  The plugin's registered content root (`/FicsitRemoteMonitoring/` -> the .uplugin's
  physical dir) therefore did NOT match the pak's baked mount point. As a result
  the cooked packages (including Content/InitGameWorld, the GameWorldModule BP) did
  not resolve under the FicsitRemoteMonitoring plugin, so SML's asset-registry
  root-module scan (FindBlueprintAssetsByTag bRootModule=True) never found FRM's
  module. SML logged "Discovered 2 world modules" (SML + ArduinoKit only), and no
  FRM subsystem spawned. C++ modules still loaded from Binaries (hence SML logging
  version 1.5.2), masking the content-mount failure.
  The asset was cooked correctly all along — the "not cooked/staged" framing in
  the session title was wrong; this was a DEPLOY-PATH mismatch, not a cook gap.

fix: |
  Deploy FRM under the GameFeatures segment so the runtime plugin location matches
  the pak's baked mount point, exactly like the official mod:
    FactoryGame/Mods/GameFeatures/FicsitRemoteMonitoring/
  (NOT FactoryGame/Mods/FicsitRemoteMonitoring/).
  Applied on the live server by moving the deployed plugin dir into a new
  Mods/GameFeatures/ parent and restarting. Documented durably in build/RUNBOOK.md
  Step 5 (Deploy) so the pipeline unzips the LinuxServer artifact into
  Mods/GameFeatures/<PluginName>/, mirroring the Step 1 symlink requirement.

verification: |
  Redeployed to Mods/GameFeatures/FicsitRemoteMonitoring/, restarted server, save
  auto-loaded (FRMSmoke_autosave_0). Server log now shows:
    - "Discovered 3 world modules of class GameWorldModule" (was 2)
    - 93 "Registered API Endpoint" lines, peak count 93 (was 0)
    - Registered subsystem classes /FicsitRemoteMonitoring/Subsystems/FRM_Notifications
      and /FicsitRemoteMonitoringServer_BP (content resolves under /FicsitRemoteMonitoring/)
    - "Registered chat command FicsitRemoteMonitoring:frm" (was "Unknown command")
  Live data proof: set uWS.Port=8091 (default 8080 was held by the local wine game
  client) and uWS.Autostart=1 in GameUserSettings.ini, restarted; uWS opened and
  LISTENs on :8091 (FactoryServer pid). curl returned:
    - GET /getModList -> JSON listing "Ficsit Remote Monitoring" 1.5.2 + ArduinoKit
    - GET /getPower   -> [] (valid empty JSON; no power in smoke save)
    - GET /getWorldInv -> HTTP 200
  End-to-end monitoring channel confirmed live on the dedicated server.

files_changed:
  - build/RUNBOOK.md (Step 5 Deploy — document GameFeatures deploy path)
  - "server-side (not repo): moved Mods/FicsitRemoteMonitoring -> Mods/GameFeatures/FicsitRemoteMonitoring; set uWS.Port/Autostart in GameUserSettings.ini for verification"

note: |
  Aside surfaced during verification (NOT this bug): the game Server API on :7777
  returns errorCode bad_function for function "Frm"/"frm" even after the FRM server
  subsystem (FicsitRemoteMonitoringServer_BP) spawns. The mod's custom
  RegisterRequestHandler(Handler_Frm) does not appear in the :7777 dispatch table.
  The uWS/:8091 path (the primary FRM interface) works, so data serving is proven;
  the :7777 custom-function path is a separate concern worth its own session if the
  dedicated-server Server-API route is required.
