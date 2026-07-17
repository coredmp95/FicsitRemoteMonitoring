# GSD Debug Knowledge Base

Resolved debug sessions. Used by `gsd-debugger` to surface known-pattern hypotheses at the start of new investigations.

---

## frm-worldmodule-not-cooked — FRM GameWorldModule not discovered on dedicated server (deploy-path mismatch)
- **Date:** 2026-07-17
- **Error patterns:** Discovered 2 world modules of class GameWorldModule, GameWorldModule not discovered, Registered API Endpoint 0, bad_function, Unknown command frm, world module discovery, pak mount point, GameFeatures deploy path, subsystem never spawns, mod loads but inactive, InitGameWorld, SML root module scan
- **Root cause:** Deploy-path mismatch, NOT a cook gap. FRM is a Game Feature mod whose pak is cooked with a baked-in mount point of `Mods/GameFeatures/FicsitRemoteMonitoring/` (Alpakit/PackagePlugin bakes the Step-1 symlink location under `Mods/GameFeatures/` into the pak). The dedicated server deployed the plugin (.uplugin + Content/Paks + Binaries) one level too shallow at `FactoryGame/Mods/FicsitRemoteMonitoring/`, missing the `GameFeatures/` segment. The plugin's registered content root no longer matched the pak's baked mount point, so cooked packages — including `Content/InitGameWorld` (the GameWorldModule BP) — never resolved under the `FicsitRemoteMonitoring` plugin. SML's asset-registry root-module scan (`FindBlueprintAssetsByTag` bRootModule=True) missed FRM → "Discovered 2 world modules" → no subsystem spawned. C++ Binaries still loaded (SML logged version 1.5.2), masking the content-mount failure. The asset was cooked correctly all along.
- **Fix:** Deploy FRM under the GameFeatures segment so the runtime plugin location matches the pak's baked mount point, exactly like the official mod: `FactoryGame/Mods/GameFeatures/FicsitRemoteMonitoring/` (NOT `Mods/FicsitRemoteMonitoring/`). Documented durably in `build/RUNBOOK.md` Step 5 (Deploy, with a path-verification guard) and Step 6 (Smoke test corrected to the uWS autostart route). No code change. Verified live: "Discovered 3 world modules", 93 Registered API Endpoint lines, `frm` chat command registered, uWS LISTENs on :8091, `GET /getWorldInv` → HTTP 200.
- **Files changed:** build/RUNBOOK.md (Step 5 Deploy — document GameFeatures deploy path + verification guard; Step 6 Smoke test — corrected to uWS autostart route); server-side only (not repo): moved Mods/FicsitRemoteMonitoring -> Mods/GameFeatures/FicsitRemoteMonitoring, set uWS.Port/Autostart in GameUserSettings.ini for verification
---

## Open follow-ups (non-blocking, not fixed)
- **:7777 game Server-API `Frm` bad_function** (surfaced during frm-worldmodule-not-cooked verification, separate concern): the game Server API on :7777 returns errorCode `bad_function` for function `Frm`/`frm` even after the FRM server subsystem (`FicsitRemoteMonitoringServer_BP`) spawns. `UFRM_Controller::Handler_Frm` / `RegisterRequestHandler` does not surface in the :7777 dispatch table. The uWS/:8080 (:8091 in test) path is the primary FRM interface and works, so data serving is proven; the :7777 custom-function route warrants its own debug session only if the dedicated-server Server-API route is required.
