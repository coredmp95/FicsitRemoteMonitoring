# Feature Research

**Domain:** UE5 game-server remote-monitoring/modding API (Satisfactory Mod Loader plugin, WebSocket/HTTP)
**Researched:** 2026-07-15
**Confidence:** MEDIUM (engine/plugin-packaging conventions are well-corroborated by official Epic docs; game-specific conventions — e.g. a "pitch" field shape — have no direct precedent in the Satisfactory modding ecosystem, so those are LOW-confidence extrapolations from general UE conventions)

## Feature Landscape

This milestone is not adding market-facing product features — it is closing seven reliability/correctness gaps in an established API (v1.5.2). "Table stakes" here means "table stakes for a monitoring API that operators trust to run unattended on a dedicated server," not consumer feature parity. Each item below maps 1:1 to a target feature from `PROJECT.md`.

### Table Stakes (Users Expect These)

A dedicated-server operator running this plugin unattended expects it not to crash, not to corrupt state, and not to silently degrade. These are baseline reliability expectations, not competitive differentiators.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Thread-safe WebSocket callback marshaling (AsyncTask to game thread) | Any UE5 plugin touching UObjects/game state from a non-engine network thread is expected to hop to the game thread first — this is baseline UE engine etiquette, not an advanced feature. Current code mutates `EndpointSubscribers`/`ConnectedClients`/`bHasRunningPushDataLoop` directly from the uWebSockets thread. | MEDIUM | Standard pattern: `AsyncTask(ENamedThreads::GameThread, [WeakThis = TWeakObjectPtr<AFicsitRemoteMonitoring>(this), ...]() { if (!WeakThis.IsValid()) return; ... })`. Capture `TWeakObjectPtr`, not raw `this`/`AActor*`, because the subsystem or a client's actor context can be torn down between the callback firing and the task running. This single fix supersedes the three separate lock-based patches noted in `CONCERNS.md` (Decision already logged in PROJECT.md). |
| Defensive null-checks around casts and `fgcheck` in PlayerLibrary.cpp | A monitoring API endpoint should never crash the host game server just because a queried actor is momentarily null (player mid-respawn, subsystem not yet initialized). `fgcheck` is SML's assert-and-crash macro — appropriate for game-logic invariants, wrong for a read-only external API surface that gets hit continuously. | LOW | Replace `Cast<AFGCharacterPlayer>(Player)` usage with a null check + `continue`/`return` before dereferencing; replace `fgcheck(ModSubsystem)` in `getDoggo`/`getHazards` with `if (!ModSubsystem) { continue; }` (or skip the actor) so one malformed actor doesn't take down the whole endpoint or the server process. |
| Input validation before dispatch in `ProcessClientRequest` | Any request-handling entry point that accepts external JSON is expected to validate shape/type before touching business logic — this is the universal first line of defense pattern (parse → structural validation → business validation) found across REST/WebSocket API guidance. Currently `ProcessClientRequest` has no validation per `CONCERNS.md`. | MEDIUM | Validate: (1) payload parses as JSON, (2) the endpoint/request-name field exists and matches a registered handler, (3) required fields for that request type are present and correctly typed, before calling into the handler map. Reject with a structured error response rather than crashing or falling through to undefined behavior. No JSON-schema library needed for this scope — manual field/type checks are the standard approach for a small, fixed set of request shapes (per research findings; a full schema-validator library like nlohmann/json-schema-validator would be over-engineering here — see Anti-Features). |
| Fallback error page when web UI files are missing | Any HTTP server that serves static files is expected to return a clean error (404/500 with a body) rather than a malformed or empty response when files are absent — this is basic HTTP server hygiene, not a monitoring-specific feature. | LOW | Check file existence/read success before attempting to serve; on failure, return a minimal static HTML/JSON error body with an actionable message ("web UI files not found — reinstall or check `www/` directory") instead of whatever uWebSockets does by default on a failed file read. |
| Icon assets bundled with the plugin (dedicated server) | This is a known, previously-documented gap (`docs/icons.adoc`, `CONCERNS.md`): today icons are extracted from the client's loaded game assets at runtime and explicitly do NOT work on dedicated/headless servers — the doc tells operators to manually copy files after running a client once. A monitoring web UI with broken icons on the primary deployment target (dedicated server) is a baseline defect, not a nice-to-have. | MEDIUM-HIGH | UE5 plugins ship non-uasset static files two ways: (1) under `Content/` where the cooker pak's them, or (2) as loose files the plugin loads itself via direct filesystem path (e.g. `IPluginManager::Get().FindPlugin(TEXT("FicsitRemoteMonitoring"))->GetBaseDir()`), which are copied into the packaged/deployed plugin folder without being pak'd. The existing `Icons/` directory (currently empty/runtime-populated) and the `Resources/Icon128.png` precedent in this repo both point at loose-file bundling as the right mechanism — precompile/ship the ~900 icon PNGs as loose files under the plugin's own directory so the dedicated server's file server can read them directly without needing a live client render/extraction step. Complexity is elevated because it likely means committing/generating a large static asset set and updating the plugin's `.uplugin`/build packaging to include it. |
| Player name cached and retrievable after disconnect | Users of the monitoring API (dashboards, Discord bots) expect `getPlayer` to still identify *who* was last at a location/inventory state even if they log off mid-session — losing the name on disconnect while keeping the rest of the actor's last-known data is an inconsistent, confusing API contract. Already a documented known bug (`CONCERNS.md`: "Player Name Retrieval Offline"). | LOW-MEDIUM | `GetPlayerName()` already has a fallback chain (`GetCachedPlayerName()` → `PlayerState->GetPlayerName()`) but nothing populates/persists a cache keyed by a stable player identity across disconnect. Add an explicit name cache (e.g. `TMap<FUniqueNetIdRepl/PlayerId, FString>` or similar stable key) populated on connect/name-available, read as final fallback in `GetPlayerName()`. This generalizes the existing per-call fallback into a genuinely persistent cache, per the general WebSocket/game-server pattern of caching last-known entity state server-side rather than depending on a live object still existing. |

### Differentiators (Competitive Advantage)

Within this milestone's scope, there is one feature that goes beyond "stop it from breaking" into "expose new capability" — this is the one item competitively meaningful for downstream tool builders (dashboards, VR overlays, aim-assist visualizations).

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Camera/look pitch exposed in `getPlayer` | No other documented Satisfactory mod or the current FRM API exposes player look/aim direction beyond horizontal yaw. Exposing pitch lets external tools (e.g. a 3D minimap, drone-follow-cam, or aim overlay) reconstruct full look direction, not just facing. This is a genuinely new capability, not a bug fix. | LOW | Use the player controller's control rotation / camera rotation (`APlayerCameraManager::GetCameraRotation().Pitch` or the controller's `GetControlRotation().Pitch`), not `GetActorRotation().Pitch` — bipedal character actors don't tilt their body, so actor-rotation pitch is always ~0 and meaningless (already correctly identified and logged as a Key Decision in PROJECT.md). **Field shape recommendation:** signed range **-90 (looking straight down) to +90 (looking straight up)**, in **degrees**, matching UE's own `ViewPitchMin`/`ViewPitchMax` default clamp and the "normalized rotation" convention (confidence: MEDIUM, general UE convention — not a Satisfactory-specific precedent, since no other FRM field or Satisfactory mod documents a pitch value to match against). This intentionally differs in shape from the existing `location.rotation` yaw field, which is normalized to `0 <= x < 360` compass-style — do not force pitch into that same 0-360 convention, since "0 to 360 pitch" has no natural interpretation (there's no such thing as looking "270 degrees up"). Add as a top-level `Pitch` (or `LookPitch`) field on the `getPlayer` object, not nested inside `location`, so it's clear this is camera/look data and not actor transform data (matches the PROJECT.md decision to scope this to `getPlayer` only, not the shared `getActorJSON` helper). |

### Anti-Features (Commonly Requested, Often Problematic)

Things that look like natural extensions of this milestone's scope but would over-extend it, contradicting the explicit Out-of-Scope list in PROJECT.md or general good judgment for a bug-fix-flavored milestone.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|------------------|-------------|
| Full JSON-schema validation library (e.g. nlohmann/json-schema-validator, jsoncons) for request validation | Research surfaced this as the "correct" heavyweight C++ pattern for JSON API validation, and it's tempting to reach for a real schema validator since it's the textbook answer. | Adds a new third-party dependency, which PROJECT.md's constraints explicitly rule out ("no new external dependencies"). FRM has a small, fixed set of request shapes — hand-rolled field/type checks fully cover the need without adding build/vendoring surface to an already-vendored uWebSockets dependency. | Manual validation function: check request-name registry membership + required-field presence/type before dispatch, same pattern the "Input Validation" table-stakes row above already specifies. |
| Per-variable locks (`FCriticalSection` around `EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop` individually) | This is literally what `CONCERNS.md`'s "Fix approach" bullets suggest for each symptom in isolation, and it is the more incremental/lower-risk-looking patch. | Three separate locks patch symptoms, not the root cause (callbacks executing on the wrong thread at all), and risk lock-ordering deadlocks or partial fixes that leave other unguarded access paths. PROJECT.md's Key Decision already rejects this in favor of the AsyncTask marshaling approach. | AsyncTask-to-game-thread marshaling for all uWebSockets callbacks (onData/onOpen/onClose), as specified in the Table Stakes row above — this makes per-variable locking unnecessary because all mutation happens on a single thread. |
| Extending pitch to `getActorJSON` (all ~10 endpoint types: vehicles, drones, trains, creatures) | Once pitch exists for players, it's a natural-feeling next step to "just add it everywhere" for consistency, and touches a single shared helper so it looks cheap. | Vehicles/trains/drones/creatures have different, non-human-camera pitch semantics (e.g. vehicle body pitch on slopes is meaningful and different from "look direction"); folding them into one field risks conflating actor-body pitch and camera-look pitch under the same field name across endpoint types. PROJECT.md explicitly defers this to limit blast radius. | Keep pitch addition scoped to `getPlayer` only this milestone; treat other actor types as a separate, later research/design question with their own semantics. |
| Per-endpoint authorization / role-based access control | Natural-feeling complement to "input validation" — once you're validating requests, access control feels like the next layer. | Explicitly called out as out of scope in PROJECT.md ("larger design change, deferred"); conflating it with this milestone's input-validation work would blow the scope of a defensive-hardening milestone into a security-architecture milestone. | Track separately; input validation in this milestone only covers structural/type correctness of payloads, not who is allowed to call what. |
| Full connection-recovery / message-replay protocol for WebSocket reconnects | General WebSocket best-practice research strongly surfaces reconnection/replay/message-buffering as "the standard pattern" for production WebSocket services. | This milestone's disconnect-related fix is narrowly about **player name caching in the game-state layer** (an FRM-side data problem), not about **WebSocket client reconnection** (a transport-layer problem covering subscriber-list survival across a dropped socket) — the latter is a separate, larger "No Connection Persistence" gap already logged as a pre-existing, out-of-scope issue in `CONCERNS.md`. Building a replay/buffer system now would conflate two unrelated "disconnect" concepts. | Solve player-name caching as a targeted `TMap` keyed by stable player identity (Table Stakes row above); leave WebSocket-transport reconnection/session-resume as a future, separately-scoped milestone. |
| Auth token cryptographic RNG hardening bundled into this milestone | It's adjacent security work discovered while touching the same files/security-conscious mindset as input validation. | Explicitly logged as Out of Scope in PROJECT.md ("deferred, not selected for this milestone"). | Track as a separate future security-hardening milestone alongside rate limiting and RBAC. |

## Feature Dependencies

```
Thread-safe WebSocket callback marshaling (AsyncTask)
    └──must land before/alongside──> Input validation in ProcessClientRequest
                                          (validation code added to ProcessClientRequest should
                                           run on the game thread post-marshal, not pre-marshal,
                                           to avoid adding new unsynchronized access)

Player name caching on connect/disconnect
    └──enhances──> Player name available in getPlayer after disconnect
                       (the cache IS the fix; "cache it" and "retrieve it in getPlayer" are
                        two halves of one feature, not independent features)

Camera/look pitch in getPlayer
    └──independent──> all other six features (no shared code path; touches PlayerLibrary.cpp
                       read logic only, not the WebSocket/threading/validation/file-serving layers)

Icon assets bundled with plugin
    └──independent──> all other six features (packaging/Resources concern, not runtime logic)

Fallback error page for missing web UI files
    └──related-but-independent──> Icon assets bundled with plugin
                       (both are "don't break when static assets are missing" fixes, but for
                        different asset classes — web UI HTML/JS/CSS vs. per-item icon PNGs —
                        and can be built/verified independently)

Null-checks after Cast<AFGCharacterPlayer>() and fgcheck()
    └──independent──> all other six features (defensive hardening within existing PlayerLibrary.cpp
                       control flow, no new data or threading model)
```

### Dependency Notes

- **AsyncTask marshaling should land before or alongside input validation:** once callbacks are marshaled to the game thread, `ProcessClientRequest` itself runs entirely on the game thread. Adding validation logic to `ProcessClientRequest` before the marshaling fix lands means that validation code briefly executes off the game thread too — not incorrect per se (pure validation doesn't touch UObjects) but easy to get wrong if a future edit start touching engine state inside the validation path. Sequencing the threading fix first gives every subsequent change (validation, and any future endpoint work) a simple "you're always on the game thread here" invariant.
- **Player name caching and the getPlayer-after-disconnect fix are the same feature, not two:** `GetPlayerName()`'s existing fallback chain reads `GetCachedPlayerName()` and `PlayerState->GetPlayerName()`, but nothing currently writes a value that survives the player's state being torn down. The "cache it" work (populate a `TMap` on name-available/connect) and the "retrieve it" work (extend the fallback chain to consult that map) must ship together — retrieval logic with nothing populating the cache is a no-op, and a populated cache nothing reads is dead code.
- **Pitch, icons, error page, and null-checks are all independently shippable:** none of the four touch the WebSocket threading model, the request-validation path, or each other's files (`PlayerLibrary.cpp` pitch/null-check work is read-path only in one file; icon bundling is a packaging/Resources change; the fallback error page is in the HTTP file-serving path in `FicsitRemoteMonitoring.cpp`). They can be built, tested, and landed in any order or in parallel without blocking one another. Note `PlayerLibrary.cpp` null-checks and pitch both touch the same file (different functions/lines) — sequence to avoid merge conflicts, not because of a functional dependency.

## MVP Definition

Not applicable in the traditional sense — this is a fixed, pre-scoped bug-fix/hardening milestone (all seven items are already committed as "Active" requirements in PROJECT.md), not a feature set to be triaged into launch/v1.x/v2+ tiers. All seven items are "launch with v1" for this milestone; there is no deferred tier within scope. The Anti-Features table above documents what was deliberately excluded from this milestone rather than deferred to a "v1.x" tier of it.

## Feature Prioritization Matrix

Ordered by risk reduction per unit of effort — highest-value, lowest-risk-if-skipped items first is the wrong frame here since these are correctness fixes, not adoption drivers. Instead, this matrix reflects severity of the defect being fixed (HIGH = crash/corruption risk) crossed with implementation cost.

| Feature | Defect Severity | Implementation Cost | Priority |
|---------|------------------|----------------------|----------|
| AsyncTask marshaling for WebSocket callbacks | HIGH (heap corruption, crashes — `CONCERNS.md` "Critical") | MEDIUM | P1 |
| Null-checks after casts / fgcheck removal in PlayerLibrary.cpp | HIGH (server crash on null deref) | LOW | P1 |
| Input validation in ProcessClientRequest | MEDIUM (malformed/malicious payload could crash or misbehave) | MEDIUM | P1 |
| Icon assets bundled with plugin | MEDIUM (broken UI on the primary deployment target — dedicated server) | MEDIUM-HIGH | P1 |
| Fallback error page for missing web UI files | LOW-MEDIUM (degraded UX, not a crash) | LOW | P2 |
| Player name cached across disconnect | LOW-MEDIUM (data quality/UX, not stability) | LOW-MEDIUM | P2 |
| Camera/look pitch in getPlayer | N/A (new capability, not a defect) | LOW | P2 |

**Priority key:**
- P1: Addresses a crash/corruption/breakage-class defect
- P2: Data-quality, UX, or capability addition; lower urgency but still committed scope for this milestone

## Competitor Feature Analysis

Not directly applicable — no other Satisfactory mod exposes an equivalent WebSocket/HTTP remote-monitoring API surface at FRM's scope (confirmed via web search: no competing "pitch"/look-direction API field found in the Satisfactory modding ecosystem). The closest comparison point is general UE5 game-server/plugin engineering conventions rather than a feature-for-feature competitor, which is why this document leans on engine/ecosystem conventions (thread marshaling, plugin resource bundling, rotation conventions) rather than a feature matrix against rival products.

| Feature | General UE5/game-server convention | FRM's current state | Our approach |
|---------|--------------------------------------|----------------------|--------------|
| Background-thread-to-game-thread marshaling | `AsyncTask(ENamedThreads::GameThread, ...)` with `TWeakObjectPtr` captures | Direct mutation of shared state from the uWebSockets thread | Adopt standard AsyncTask marshaling for all three callback types (onData/onOpen/onClose) |
| Plugin static asset bundling for dedicated/headless servers | Loose files under the plugin's own directory, loaded via `IPluginManager`-resolved path, not runtime-extracted from client assets | Icons extracted at runtime from client-loaded game assets; explicitly documented as broken on dedicated servers | Precompile/ship icon PNGs as loose files bundled with the plugin package |
| Look/aim direction API exposure | No direct precedent in Satisfactory modding; general UE convention is signed -90..90 degrees via camera/control rotation pitch | Not exposed at all (only yaw, via actor rotation) | Add camera/control-rotation-derived `Pitch`, signed -90..90 degrees, scoped to `getPlayer` only |

## Sources

- FRM in-repo documentation and source (`docs/modules/ROOT/pages/icons.adoc`, `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp`, `Source/FicsitRemoteMonitoring/Private/RemoteMonitoringLibrary.cpp`, `FicsitRemoteMonitoring.uplugin`) — HIGH confidence, primary source
- `.planning/codebase/CONCERNS.md` (this repo, mapped 2026-07-15) — HIGH confidence, primary source
- Epic Developer Community docs: `APlayerCameraManager::GetCameraRotation`, `TRotator`/`FRotator` API reference, "Build-time Asset and Plugin Exclusion" tutorial, "Packaging Your Project" — MEDIUM confidence (official docs, general web search corroboration)
- Unreal Engine forums / community wiki threads on camera pitch clamping and rotation-format differences — MEDIUM confidence (community-corroborated, consistent with official docs)
- General WebSocket/game-server architecture articles (oneuptime.com, websocket.org reconnection guide, DraftKings engineering blog) — LOW confidence (generic backend-engineering guidance, not game-specific or Satisfactory-specific; used only to validate that server-side state caching is a standard pattern, not to source implementation specifics)
- Satisfactory Mod Loader (SML) community documentation on headless/dedicated-server mod compatibility (supercraft.host wiki, docs.ficsit.app) — LOW-MEDIUM confidence (community-maintained, but consistent with FRM's own documented icon-extraction limitation)
- C++ JSON validation library documentation (nlohmann/json-schema-validator, jsoncons) — LOW confidence, used only to characterize the general pattern (validate-before-dispatch); explicitly NOT recommended for adoption in this milestone (see Anti-Features)

---
*Feature research for: UE5 game-server remote-monitoring plugin (FicsitRemoteMonitoring) — reliability/hardening milestone*
*Researched: 2026-07-15*
