---
phase: 03-player-endpoint-reliability
plan: 02
subsystem: api
tags: [unreal-engine, ue5, satisfactory-mod-loader, cpp, json, player-endpoint, online-subsystem, net-id]

# Dependency graph
requires:
  - phase: 03-player-endpoint-reliability (plan 01)
    provides: getPlayer live-actor loop hardened against null dependent getters, location.pitch on live entries
provides:
  - "PlayerNameCache (TMap<FString,FString>) on the AFicsitRemoteMonitoring subsystem, keyed by the crash-safe engine stable online id (APlayerState::GetUniqueId().ToString()), populated from the getPlayer live loop while a player is online, session-persistent, no eviction"
  - "getPlayer emits a hand-built offline entry for every cached player NOT present as a live actor, deduped against the live loop by net-id AND display name, so every player appears exactly once regardless of connection state"
affects: [getPlayer-consumers, phase-completion-verification]

# Tech tracking
tech-stack:
  added:
    - "CoreOnline (first-party UE engine module) added to FicsitRemoteMonitoring.build.cs PublicDependencyModuleNames — provides FUniqueNetIdWrapper::ToString(); not a third-party/vendored dependency, so the no-new-external-deps constraint holds"
  patterns:
    - "Crash-safe stable online id: APlayerState::GetUniqueId() (member ref) guarded by FUniqueNetIdRepl::IsValid() then ::ToString() — both null-check the underlying net-id internally, unlike FactoryGame's asserting AFGPlayerState::GetUserID()"
    - "Two-source enumeration merge (live actor loop + persistent cache) deduped by BOTH net-id and display name — name bridges the id-space gap for a disconnected-but-persisted actor that has lost its net-id"
    - "Hand-built same-shaped JSON object (file-local static helper) as the only safe way to emit an entry for a player with no live actor"

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
    - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
    - Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp
    - Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs

key-decisions:
  - "The originally-planned AGameModeBase::PostLogin connect-hook (D-04 'populated on connect') was BUILT, then REMOVED after live verification: AFGPlayerState::GetUserID() SIGSEGVs at PostLogin time (net-id TSharedPtr not yet populated). The cache is now populated from the getPlayer live loop instead — 'populated while online', preserving PLYR-03's observable outcome."
  - "Stable id comes from the ENGINE accessor APlayerState::GetUniqueId() + FUniqueNetIdRepl::IsValid()/ToString(), which null-check internally, NOT FactoryGame's AFGPlayerState::GetUserID(), which uses the asserting operator-> path and crashes the dedicated server whenever the net-id is unset. Verified live: the extracted id (e.g. 03CD7B6D…) matches the login ClientIdentity."
  - "Offline-entry default convention: Name from cache (only real field), Online:false, PlayerHP:0, Dead:false, Speed:0, Inventory:[], location {x:0,y:0,z:0,rotation:0,pitch:0} — no last-known snapshot cached or replayed (D-01). ID = the stable net-id string."
  - "Offline enumeration deduped by net-id (VisitedIDs, online players) AND display name (VisitedNames, every live actor). Live verification showed disconnected players keep their character actor on this server — the live loop already emits them keyed by actor name, so a net-id-only dedupe produced a duplicate; the name check suppresses it."
  - "features on the offline entry mirrors getActorFeaturesJSON's GeoJSON-like shape with zeroed coordinates, so consumers need no offline-specific branch."

patterns-established:
  - "Never call FactoryGame's AFGPlayerState::GetUserID() on a dedicated server — it asserts on an unset net-id. Use APlayerState::GetUniqueId().IsValid() + ToString() (requires linking the CoreOnline module)."
  - "When merging a live-object enumeration with a persistent cache whose key can drift from the live representation (net-id lost on disconnect while the actor persists), dedupe by a stable secondary attribute (display name), not the primary key alone."

requirements-completed: [PLYR-02, PLYR-03]

coverage:
  - id: D1
    description: "PlayerNameCache on the subsystem, keyed by the crash-safe stable online id (GetUniqueId().ToString()), populated from the getPlayer live loop while a player is online. The originally-planned PostLogin hook was removed after it crashed the server."
    requirement: "PLYR-03"
    verification:
      - kind: other
        ref: "bash build/package.sh compile (exit 0, both plugin modules build clean with CoreOnline linked)"
        status: pass
      - kind: manual_procedural
        ref: "Live dedicated server + real client: connect, curl /getPlayer while online (non-empty Name, Online:true, numeric location.pitch), disconnect, curl again — name survives with Online:false; net-id extracted matches login ClientIdentity (03CD7B6D…)"
        status: pass
    human_judgment: true
    rationale: "Verified live on the dedicated server (:8091) with a real Satisfactory client on 2026-07-17: cache populated from the live loop, name survived disconnect, no crash. The PostLogin approach that a compile could not validate was proven unsafe at runtime and replaced."
  - id: D2
    description: "getPlayer emits exactly one entry per player (dedup by net-id AND display name across live loop + cache); offline entries hand-built (no getActorJSON/CreateBaseJsonObject/getActorFeaturesJSON with a null actor); server never crashes on connect, disconnect, or repeated polling."
    requirement: "PLYR-02, PLYR-03"
    verification:
      - kind: other
        ref: "bash build/package.sh compile (exit 0); git diff shows only the 4 declared source files changed; RemoteMonitoringLibrary.cpp untouched"
        status: pass
      - kind: manual_procedural
        ref: "Live: connect->exactly 1 entry Online:true; aim up/down->location.pitch +59.4/-88.4 (signed, tracks look); disconnect->exactly 1 entry Online:false (duplicate eliminated by name dedupe); repeated polls HTTP 200, no crash"
        status: pass
    human_judgment: true
    rationale: "Full connect/disconnect cycle verified live. A first pass exposed a duplicate (disconnected player kept its actor -> live loop + cache both emitted it); fixed by adding VisitedNames dedupe and re-verified to a single entry."

# Metrics
duration: ~3h (incl. two live-crash debug cycles + fixes)
completed: 2026-07-17
status: complete
---

# Phase 3 Plan 2: Player Name Cache + Offline Enumeration — Summary

**A subsystem name cache keyed by the crash-safe engine stable online id, populated from the getPlayer live loop, plus an offline-enumeration loop that hand-builds entries for cached players with no live actor — deduped by net-id and display name so every player appears exactly once. The blocking live checkpoint (Task 3) passed after two runtime-crash fixes that a compile could never have caught.**

## What shipped (final state)

- `TMap<FString, FString> PlayerNameCache{}` on `AFicsitRemoteMonitoring`, keyed by `APlayerState::GetUniqueId().ToString()` (the stable online id), session-persistent, no eviction.
- `getPlayer` live loop records each player's net-id (`VisitedIDs`) and display name (`VisitedNames`), and opportunistically caches `netid -> name` while the player is online.
- A second loop over `PlayerNameCache` emits a hand-built offline entry (`BuildOfflinePlayerJson`) for every cached player NOT already shown by the live loop (skipped by net-id OR name), never calling the actor-dereferencing shared JSON helpers.
- `CoreOnline` engine module linked in `FicsitRemoteMonitoring.build.cs` so `FUniqueNetIdWrapper::ToString()` resolves.

## Task Commits

1. **Task 1 (as planned): PlayerNameCache + PostLogin connect hook** — `8c47df3`
2. **Task 2 (as planned): offline enumeration + dedupe + refresh** — `fe97ac1`
3. **Fix: remove crashing PostLogin hook; cache from live loop** — `f4dd4c5`
4. **Fix: key cache by crash-safe engine net-id, not GetUserID()** — `e1b8205`
5. **Fix: dedupe offline entries by name for persisted disconnected actors** — `08db0c7`

## Deviations from Plan (significant — driven by live verification)

The plan's core mechanism (a `PostLogin` hook calling `AFGPlayerState::GetUserID()`) was unsafe on the real dedicated server. Task 3's blocking checkpoint did exactly its job — it surfaced two runtime crashes and a duplicate that no compile pass could catch:

1. **PostLogin hook crashed the server on connect.** `AFGPlayerState::GetUserID()` dereferences the player's unique-net-id `TSharedPtr` via the asserting `operator->` path; at `PostLogin` the net-id is not yet populated → SIGSEGV (`SharedPointer.h:1071`). **Fix (user-approved):** remove the hook + `InitPlayerConnectCache()` + BeginPlay wiring + hook-only includes; populate the cache from the live loop instead. Deviation from D-04 "populated on connect" → "populated while online (on poll)"; PLYR-03 outcome preserved.

2. **GetUserID() crashed from the live loop too.** After the hook was removed, `getPlayer`'s own `GetUserID()` call crashed on the connected, online player (net-id still unset for a server-side `AFGPlayerState`). Root cause confirmed from engine source: `FUniqueNetIdWrapper::IsValid()`/`ToString()` null-check internally, but `operator->`/`GetV1()` assert. **Fix (elegant, honors D-04's stable-id intent):** read the id via the engine accessor `APlayerState::GetUniqueId()` guarded by `FUniqueNetIdRepl::IsValid()` + `ToString()`, which cannot fault. Required linking the first-party `CoreOnline` module.

3. **Duplicate entry after disconnect.** On this server a disconnected player keeps their character actor, so the live loop emits them (keyed by actor name) AND the cache emits them (keyed by net-id); a net-id-only dedupe could not bridge the two because the offline actor loses its net-id. **Fix:** add a `VisitedNames` set and skip a cache entry whose display name is already shown live.

The research assumption that offline players have no actor (Pitfall 4, net-id-only dedupe) proved false on this server — hence the name-based dedupe.

## Live verification (Task 3 checkpoint — PASSED)

Dedicated server (`:8091`) + real Satisfactory client, 2026-07-17:

- No crash on connect, disconnect, or repeated polling (all HTTP 200).
- Online: exactly one entry, `Online:true`; `location.pitch` tracked look direction (**+59.4** aiming up, **−88.4** aiming down, signed −90..90); no root-level `pitch` (D-03).
- Disconnect: exactly one entry, name `coredmp` survived with `Online:false`, `location.pitch` default; duplicate eliminated by the name dedupe.
- Stable net-id extracted (`03CD7B6D…`), matching the login `ClientIdentity` — D-04's stable-id intent realized via the safe accessor.

## Next Phase Readiness
- PLYR-01, PLYR-02, PLYR-03 are code-complete and live-verified on the dedicated server. `git diff` confirms only `PlayerLibrary.cpp`, `FicsitRemoteMonitoring.{h,cpp}`, and `FicsitRemoteMonitoring.build.cs` changed; `RemoteMonitoringLibrary.cpp` (shared helper) untouched (D-03).
- Note for future work: on this server disconnected players persist as world actors retaining live-ish data (HP/position) with `Online:false` — so the offline-cache branch rarely fires; it remains the safety net for the case where an actor is fully removed.

---
*Phase: 03-player-endpoint-reliability*
*Completed: 2026-07-17*

## Self-Check: PASSED
- FOUND: Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
- FOUND: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
- FOUND: Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp
- FOUND: Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs
- FOUND commit: 8c47df3
- FOUND commit: fe97ac1
- FOUND commit: e1b8205
