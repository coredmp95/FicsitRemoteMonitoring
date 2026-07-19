# Phase 3: Player Endpoint Reliability - Context

**Gathered:** 2026-07-17
**Status:** Ready for planning

<domain>
## Phase Boundary

Make the `getPlayer` endpoint (`UPlayerLibrary::getPlayer`) accurate and crash-safe: add camera/look pitch, null-check every cast and dependent getter so no player state can crash the server, and return each player's name even after they disconnect via a connect-populated name cache. Scope is `PlayerLibrary.cpp`/`.h` and a name cache — it does NOT touch the shared `getActorJSON` helper or other endpoints.

</domain>

<decisions>
## Implementation Decisions

### Disconnected-player representation (PLYR-03)
- **D-01:** `getPlayer` RETURNS an entry for disconnected players — enumerated from the name cache — with `Name` (from cache), `Online: false`, and default values for the live-only fields. Do NOT cache last-known state (position/HP/etc.); offline entries use defaults, not stale snapshots. This is consistent with the already-present `Online` boolean field.

### Null-safety response shape (PLYR-02)
- **D-02:** When any `Cast<AFGCharacterPlayer>` or dependent component getter (`GetInventory()`, `GetHealthComponent()`, the controller, etc.) is null (e.g. a player mid-disconnect), `getPlayer` returns a **partial but coherent** entry: the fields that are available + safe defaults for the null ones + `Online: false`. Never crash, never silently omit the player. Replace `fgcheck()` / unchecked dereferences with `IsValid()` guards and conditional defaults where nullness is a legitimate runtime condition. Known crash sites today: `PlayerLibrary.cpp:22` (`GetInventory()->GetInventoryStacks`) and `:34` (`GetHealthComponent()->GetCurrentHealth`).

### Pitch field placement (PLYR-01)
- **D-03:** The camera/look pitch is placed **inside the `location` object**, next to the existing yaw-derived `rotation` value — via a **getPlayer-LOCAL injection** into the object returned by the shared `getActorJSON()`. Do **NOT** modify the shared `getActorJSON` helper (that would add pitch to vehicles/drones/trains/creatures with wrong semantics — the deliberate out-of-scope blast-radius limit in PROJECT.md/REQUIREMENTS). Pitch is signed **-90..90 degrees**, sourced from the **PlayerController's control rotation** (not actor body rotation), always present, **default 0.0** when there is no PlayerController (offline / mid-disconnect).
  - **Deliberate deviation from PLYR-01 literal wording:** PLYR-01 says "as a top-level field." The user explicitly chose to nest it in `location` beside the yaw for API cleanliness (rotation data grouped), which still honors the real intent of PLYR-01's "top-level" clause (avoid touching the shared helper). Downstream: the pitch lives at `location.pitch`, not the response root.

### Name cache (PLYR-03)
- **D-04:** A name cache keyed by the **stable platform/Epic user ID** (survives reconnect), populated on player **connect**. In-memory, persists for the **whole server session** (cleared on restart), **no eviction** — player count is bounded, so unbounded growth is a non-issue. This cache is ALSO the enumeration source for disconnected-player entries (D-01). Research must find the correct FactoryGame connect signal/hook to populate it and the stable ID accessor.

### Claude's Discretion
- Exact FG API for the connect hook, the stable-ID accessor, and the control-rotation getter; the precise default JSON shape of an offline/partial entry (which fields → which defaults) — for research/planning to determine within D-01..D-04.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements & locked approach
- `.planning/ROADMAP.md` §"Phase 3: Player Endpoint Reliability" — goal + the 3 success criteria.
- `.planning/REQUIREMENTS.md` — **PLYR-01, PLYR-02, PLYR-03**; and the **Out of Scope** rows: "Actor body pitch for getPlayer" (meaningless for bipeds — use camera/look pitch) and "Extending pitch to the shared getActorJSON helper" (deferred to limit blast radius — D-03 respects this by injecting pitch getPlayer-locally, not in the helper).
- `.planning/PROJECT.md` — note that player rotation is currently exposed as a normalized yaw-derived `rotation` inside the shared `location` object (getActorJSON), reused by ~10 endpoint types; Pitch/Roll are never read from `FRotator` anywhere today.

### Code under change
- `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` — `getPlayer` (~10–41); existing fields (Name, ClassName, location, Speed, Online, PlayerHP, Dead, Inventory, features); the `//TODO: Find way to get player's name when they are offline` at `:25`; crash sites `:22`/`:34`; `fgcheck` usages `:53`/`:110`.
- `Source/FicsitRemoteMonitoring/Public/Endpoints/World/PlayerLibrary.h` — `getPlayer` declaration; add name-cache storage/accessors here or on the subsystem.
- `URemoteMonitoringLibrary::getActorJSON` (the shared `location` producer) — **read-only reference**; it builds the `location` object with the yaw `rotation`. `getPlayer` injects `pitch` into the returned object locally. MUST NOT be modified for pitch.

### Build / verify loop
- `build/RUNBOOK.md` — compile (`bash build/package.sh compile`) + package + deploy (`Mods/GameFeatures/FicsitRemoteMonitoring`) + smoke; used to live-verify `getPlayer` on the dedicated server and/or client. See the local dev deploy targets.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `getPlayer` already emits an `Online` boolean via `PlayerCharacter->IsPlayerOnline()` (`:33`) and a `Name` via `GetPlayerName()` (`:26`) — extend these rather than inventing parallel fields.
- The `location` object comes from the shared `getActorJSON(Player)` (`:30`) and already carries a yaw `rotation` — the injection point for `location.pitch`.

### Established Patterns
- `getPlayer` iterates `GetAllActorsOfClass(AFGCharacterPlayer)` — CONNECTED players only. Disconnected players have no character actor, so D-01/D-03 require the name cache as a separate enumeration source (a second loop over cached IDs not present in the live-actor set).
- Other endpoints in the file (`getDoggo`) use `fgcheck(ModSubsystem)` — the crash-on-null pattern PLYR-02 replaces with conditional handling where nullness is legitimate.

### Integration Points
- Name cache storage lives on the subsystem or PlayerLibrary; population needs a player-connect hook (FG event) and a stable-ID accessor — the main research question.

</code_context>

<specifics>
## Specific Ideas

- The user specifically chose `location.pitch` (grouped with yaw) over a root-level `pitch`, after weighing it against PLYR-01's literal "top-level field" wording — API cleanliness won, with the shared helper kept untouched.

</specifics>

<deferred>
## Deferred Ideas

- Extending pitch to the shared `getActorJSON` helper (vehicles, drones, trains, creatures) — remains out of scope (different pitch semantics per actor type).
- Caching last-known offline state (position/HP at disconnect) — not done; offline entries use defaults, not stale snapshots.

</deferred>

---

*Phase: 3-player-endpoint-reliability*
*Context gathered: 2026-07-17*
