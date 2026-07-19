# Milestones

## v1.0 Reliability Retrofit (Shipped: 2026-07-19)

**Phases completed:** 5 phases, 13 plans, 26 tasks

**Key accomplishments:**

- Symlinked FicsitRemoteMonitoring into the SML host project, manually resolved a silent SML-patch-apply bug, and got both plugin C++ modules compiling cleanly via a new parameterized `build/package.sh` compile stage.
- Extended build/package.sh with a PackagePlugin package stage that now successfully produces both required platform zips, after cloning the ArduinoKit companion dependency (human-approved) and recompiling the editor to build its module before packaging.
- Packaged Linux dedicated-server mod verified live (3 world modules discovered, 93 endpoints registered, GET /getWorldInv returns HTTP 200 JSON), and build/RUNBOOK.md finalized with the full symlink-to-smoke-test pipeline plus the GameFeatures deploy-path pitfall.
- Zero-dependency Node.js WS stress/churn harness (build/tools/ws-stress-harness.mjs) using Node v24's built-in global WebSocket and fetch, smoke-tested against the live dedicated server with 99 clean churn cycles and confirmed no connection-count leak.
- Rewrote wsBehavior.open/close and ProcessClientRequest so every mutation of ConnectedClients, EndpointSubscribers, and bHasRunningPushDataLoop happens on the game thread via AsyncTask, defended by a ClientID generation-tag registry (ClientGenerations/IsClientCurrent) against stale-pointer use-after-free.
- Closed the outbound half of the uWS thread-ownership violation: PushUpdatedData now snapshots its subscriber list on the game thread and routes every send() through CapturedLoop->defer() with LoopLiveSockets liveness re-validation, and StopWebSocketServer's shutdown close() loop is deferred the same way.
- getPlayer's live-actor loop now guards every dependent getter (GetInventory/GetHealthComponent/GetFGPlayerController) with IsValid() and safe defaults, and every live entry carries a getPlayer-local `location.pitch` sourced from the PlayerController's control rotation.
- A subsystem name cache keyed by the crash-safe engine stable online id, populated from the getPlayer live loop, plus an offline-enumeration loop that hand-builds entries for cached players with no live actor — deduped by net-id and display name so every player appears exactly once. The blocking live checkpoint (Task 3) passed after two runtime-crash fixes that a compile could never have caught.
- Zero-dependency Node WS probe (`build/tools/ws-validation-probe.mjs`) encoding all eight VALD-01 malformed/well-formed payload cases, mirroring Phase 2's `ws-stress-harness.mjs` conventions
- New `ValidateWSSubscriptionEnvelope` method enforces strict action/endpoints typing and GET-only registry matching on the WebSocket subscribe path, replacing silent coercion with descriptive `{"error": ...}` frames while keeping connections open and preserving the unchanged game-thread mutation body
- VALD-01 verified live on the deployed dedicated server: 8/8 malformed-payload probe cases pass (descriptive `{"error"}` frames, connection stays open, D-03 partial success), and the SC#3 churn harness leaves zero leaked connections.
- Corrected PKG-01 documentation to name `Config/PluginSettings.ini` (not the inert `Config/FilterPlugin.ini`) as the real icon-bundling mechanism, and documented the client-generate → copy → package → zip-verify release workflow in RUNBOOK.md

---
