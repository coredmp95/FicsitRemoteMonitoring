---
phase: 03-player-endpoint-reliability
plan: 02
subsystem: api
tags: [unreal-engine, ue5, satisfactory-mod-loader, cpp, json, player-endpoint, native-hooks]

# Dependency graph
requires:
  - phase: 03-player-endpoint-reliability (plan 01)
    provides: getPlayer live-actor loop hardened against null dependent getters, location.pitch on live entries
provides:
  - "PlayerNameCache (TMap<FString,FString>, keyed by AFGPlayerState::GetUserID()) on the AFicsitRemoteMonitoring subsystem, populated on connect via a PostLogin hook, session-persistent, no eviction"
  - "getPlayer emits a hand-built offline entry for every cached-but-disconnected player, deduped by stable ID against the live loop, with opportunistic name refresh from the live loop"
affects: [getPlayer-consumers, phase-completion-verification]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "SUBSCRIBE_UOBJECT_METHOD_AFTER(AGameModeBase, PostLogin, ...) as a first-time-EXERCISED native hook (wired into BeginPlay, unlike the dead InitOutageNotification/InitTrainDerailNotification siblings)"
    - "Dedupe-by-stable-ID across two enumeration sources (live actor loop + cache) via a TSet<FString> visited-set"
    - "Hand-built same-shaped JSON object (file-local static helper) as the only safe way to emit an entry for an object with no live actor"

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
    - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
    - Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp

key-decisions:
  - "Offline-entry default convention (documented per plan's Claude's-discretion clause): Name from cache (only real field), Online:false, PlayerHP:0, Dead:false, Speed:0, Inventory:[], location {x:0,y:0,z:0,rotation:0,pitch:0} — no last-known snapshot is ever cached or replayed (D-01). ID uses the stable UserID, not Actor->GetName() (no actor exists)."
  - "features field on the offline entry mirrors getActorFeaturesJSON's GeoJSON-like shape exactly (properties.name/type + geometry.coordinates/type) with zeroed coordinates and type:'Point', so downstream consumers parsing that shape don't need an offline-specific branch."
  - "Subsystem pointer (AFicsitRemoteMonitoring::Get) is fetched once before the live loop and reused for both the opportunistic in-loop cache refresh and the post-loop offline-enumeration loop — IsValid()-guarded once via a bHasValidSubsystem bool, never fgcheck()."
  - "InitPlayerConnectCache() wrapped in #if (!WITH_EDITOR), matching InitOutageNotification's existing scoping convention — compiles out in editor builds, present in packaged (Shipping) dedicated-server builds where this phase actually targets runtime verification."
  - "PostLogin hook installed on the base AGameModeBase (not the FGGameMode override), per RESEARCH.md's recommendation — guaranteed to fire regardless of which AGameModeBase subclass is active, matching SML's own SMLNetworkManager.h precedent."

patterns-established:
  - "Two-loop enumeration with a shared dedupe TSet: live actors first (record visited IDs + refresh cache), then cache keys not in the visited set (emit synthetic entries) — this shape will recur anywhere else this plugin needs to merge a live-object enumeration with a persistent-but-detached-from-actor cache."

requirements-completed: [PLYR-02, PLYR-03]

coverage:
  - id: D1
    description: "PlayerNameCache exists on the subsystem, keyed by AFGPlayerState::GetUserID(), and InitPlayerConnectCache() installs a PostLogin hook that populates it — guards NewPlayer/PlayerState/empty UserID, no AsyncTask hop, wired into BeginPlay (not dead code)"
    requirement: "PLYR-03"
    verification:
      - kind: other
        ref: "bash build/package.sh compile (exit 0, both plugin modules build clean)"
        status: pass
      - kind: other
        ref: "grep -n 'InitPlayerConnectCache' FicsitRemoteMonitoring.cpp shows both a definition (line 1091) and a BeginPlay() call site (line 71)"
        status: pass
      - kind: manual_procedural
        ref: "Connect a real client to the dedicated server, curl /getPlayer immediately after join, confirm a non-empty Name — proves the hook actually fires at runtime (first-time integration, no working precedent in this codebase)"
        status: unknown
    human_judgment: true
    rationale: "This is the first SUBSCRIBE_UOBJECT_METHOD_AFTER hook ever exercised in this codebase (the sibling InitOutageNotification/InitTrainDerailNotification are dead code, one doesn't even compile). A green compile proves the code is syntactically/type valid against the real FactoryGame headers but cannot prove PostLogin actually fires or that PlayerState/GetUserID are populated at that point on a dedicated server — only a live client connect can prove that. This is exactly what plan Task 3's blocking checkpoint exists to verify."
  - id: D2
    description: "getPlayer emits exactly one entry per player (live-and-cached dedup via VisitedIDs), and every cached-but-disconnected player gets a hand-built offline entry (Name from cache, Online:false, zeroed/empty defaults incl. location.pitch:0) without ever calling getActorJSON/CreateBaseJsonObject/getActorFeaturesJSON with a null actor"
    requirement: "PLYR-03"
    verification:
      - kind: other
        ref: "bash build/package.sh compile (exit 0); git diff --stat a07ec16 HEAD -- Source/ shows only PlayerLibrary.cpp/FicsitRemoteMonitoring.h/FicsitRemoteMonitoring.cpp changed"
        status: pass
      - kind: other
        ref: "Source inspection: offline branch (BuildOfflinePlayerJson) contains no call to getActorJSON/CreateBaseJsonObject/getActorFeaturesJSON; live loop records GetUserID() into VisitedIDs before the offline loop runs; ModSubsystem is IsValid()-guarded, never fgcheck()"
        status: pass
      - kind: manual_procedural
        ref: "Connect client -> curl /getPlayer (capture Name, confirm exactly one entry) -> disconnect -> curl /getPlayer again (confirm same Name persists, Online:false, location.pitch==0, no duplicate entry, server did not crash)"
        status: unknown
    human_judgment: true
    rationale: "Dedupe correctness and the offline-entry shape can be verified statically (done, both pass above), but whether a disconnected player's name genuinely survives and the response stays coherent under a real connect/disconnect cycle on a live dedicated server requires an interactive game client — no headless simulation exists for the Satisfactory login handshake (03-RESEARCH.md Validation Architecture). This is Task 3's blocking checkpoint."

# Metrics
duration: ~20min
completed: 2026-07-17
status: complete
---

# Phase 3 Plan 2: Connect-Populated Player Name Cache + Offline Enumeration Summary

**PostLogin-hooked PlayerNameCache on the subsystem (first native hook ever exercised in this codebase) plus a getPlayer offline-enumeration loop that deduplicates by stable GetUserID and hand-builds offline entries instead of touching the actor-dereferencing shared JSON helpers.**

## Performance

- **Duration:** ~20 min (Tasks 1-2; Task 3 is a blocking human checkpoint, not yet executed)
- **Started:** 2026-07-17T12:15:00Z (approx, session start reading plan/context)
- **Completed:** 2026-07-17T12:35:47Z (Task 2 final commit)
- **Tasks:** 2 of 3 completed (Task 3 is `checkpoint:human-verify`, blocking)
- **Files modified:** 3

## Accomplishments
- Added `TMap<FString, FString> PlayerNameCache{}` to `AFicsitRemoteMonitoring`, keyed by `AFGPlayerState::GetUserID()` (stable across reconnect), session-persistent, no eviction (D-04).
- Added `InitPlayerConnectCache()`, installing `SUBSCRIBE_UOBJECT_METHOD_AFTER(AGameModeBase, PostLogin, ...)` — guards `IsValid(NewPlayer)`, casts+guards `AFGPlayerState`, skips an empty `GetUserID()`, and populates the cache with no `AsyncTask` hop (PostLogin already runs on the game thread).
- **Wired `InitPlayerConnectCache()` into `BeginPlay()`** alongside `InitAPIRegistry()` — the plan's explicitly-flagged essential step, since the two sibling `Init*` hooks in this file are dead code precisely because nobody ever called them.
- Extended `getPlayer`'s live loop with a `TSet<FString> VisitedIDs` dedupe set and an opportunistic cache refresh (`PlayerNameCache.Add(UserID, PlayerName)` using the name already computed), closing the A1 timing gap (a name empty at `PostLogin` time self-corrects on the next live read).
- Added a second enumeration loop over `PlayerNameCache` after the live loop: for every cached ID not in `VisitedIDs`, emits a hand-built offline `FJsonObject` (`BuildOfflinePlayerJson`, a file-local static helper) matching the live entry's field names/types exactly, including a `features` object mirroring `getActorFeaturesJSON`'s shape.
- Zero calls to `getActorJSON`/`CreateBaseJsonObject`/`getActorFeaturesJSON` anywhere in the offline branch — verified by source inspection, since all three unconditionally dereference their actor argument.
- Subsystem pointer fetched once via `AFicsitRemoteMonitoring::Get(...)`, guarded with `IsValid()` (never `fgcheck()`), reused for both the in-loop refresh and the post-loop offline enumeration.

## Task Commits

Each task was committed atomically:

1. **Task 1: Add PlayerNameCache + PostLogin connect hook to the subsystem** - `8c47df3` (feat)
2. **Task 2: Emit offline players + dedupe + opportunistic refresh in getPlayer** - `fe97ac1` (feat)

Task 3 is a `checkpoint:human-verify` (`gate="blocking"`) — not executed by this agent. See "Manual Follow-Up Required" below for the exact human verification steps.

_Note: no plan-metadata commit is included in this list yet — it follows this SUMMARY per the execute-plan protocol._

## Files Created/Modified
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` - Added `PlayerNameCache` member (with doc comment) and `InitPlayerConnectCache()` declaration, both adjacent to their respective existing analogs.
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` - Added `#include "FGPlayerState.h"` and `#include "GameFramework/GameModeBase.h"`; defined `InitPlayerConnectCache()` (placed after `InitTrainDerailNotification()`, with a comment explicitly distinguishing it from its dead sibling hooks); called it from `BeginPlay()`.
- `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` - Added `#include "FGPlayerState.h"`; added file-local `BuildOfflinePlayerJson()` helper; extended `getPlayer`'s live loop with dedupe/refresh; added the post-loop offline-enumeration loop.

## Decisions Made
- **Offline-entry default convention** (documented per the plan's "Claude's discretion" clause): `Name` is the only field sourced from real (cached) data; every live-only field gets a neutral default — `PlayerHP:0`, `Dead:false`, `Speed:0`, `Inventory:[]`, `location {x:0,y:0,z:0,rotation:0,pitch:0}`, `Online:false`. No last-known snapshot (position/HP at disconnect time) is ever cached or replayed, per D-01. `ID` uses the stable `UserID` string (there is no actor to call `GetName()` on).
- `features` on the offline entry mirrors `getActorFeaturesJSON`'s exact shape (`properties.name`/`properties.type` + `geometry.coordinates.{x,y,z}`/`geometry.type:"Point"`) with zeroed coordinates, so a consumer parsing the `features` field doesn't need an offline-specific branch.
- Subsystem pointer fetched **once**, before the live loop starts (not only "after the live loop" as the plan's action text literally describes for the offline-enumeration step) — this is needed because the opportunistic in-loop refresh also touches `PlayerNameCache`, which lives on the subsystem. Guarded with a single `IsValid()` check stored in `bHasValidSubsystem`, reused for both the in-loop refresh and the post-loop enumeration — avoids re-deriving/re-guarding the pointer twice for what is logically one fetch.
- `InitPlayerConnectCache()` wrapped in `#if (!WITH_EDITOR)`, matching `InitOutageNotification`'s existing scoping convention in this file (compiles out in the editor, present in packaged/Shipping dedicated-server builds — the actual runtime target for this phase's live verification).
- Hooked the base `AGameModeBase::PostLogin` (not the `AFGGameMode` override), per `03-RESEARCH.md`'s explicit recommendation — fires regardless of which `AGameModeBase` subclass is active, matching SML's own `SMLNetworkManager.h` precedent.
- `GetPlayerState()` result cast to `AFGPlayerState` inside `getPlayer`'s live loop (not the templated `GetPlayerState<AFGPlayerState>()`) to keep the same explicit two-step `IsValid()`-guard-then-cast style already used for `GetInventory()`/`GetHealthComponent()`/`GetFGPlayerController()` in the same function (03-01's established idiom).

## Deviations from Plan

None - plan executed exactly as written. Both auto tasks matched their `<action>` specs precisely:
- Task 1: `PlayerNameCache` + `InitPlayerConnectCache()` declared/defined/wired exactly per the plan's hook-body guard sequence (NewPlayer -> PlayerState cast -> empty-UserID skip -> `Add`), no `AsyncTask` wrap.
- Task 2: `VisitedIDs` dedupe + opportunistic refresh inside the live loop, hand-built offline loop after it, `IsValid()`-not-`fgcheck()` subsystem guard, no forbidden helper calls in the offline branch.

No Rule 1-4 auto-fixes were needed.

## Issues Encountered
None. `bash build/package.sh compile` succeeded (exit 0) after both Task 1 and Task 2, with no new warnings on the changed paths.

## User Setup Required
None - no external service configuration required.

## Manual Follow-Up Required — Task 3 (BLOCKING checkpoint, not yet approved)

**Phase 3 is NOT complete.** Task 3 is a `type="checkpoint:human-verify" gate="blocking"` task. A green compile on Tasks 1-2 does **not** prove the `PostLogin` hook fires at runtime — this is the first time a `SUBSCRIBE_UOBJECT_METHOD_AFTER` hook has ever been exercised in this codebase (the two existing declared hooks, `InitOutageNotification`/`InitTrainDerailNotification`, are dead code, never called from `BeginPlay`, and one doesn't even compile as written).

**What was built (this plan):** The `PostLogin` name-cache hook (Task 1) + offline enumeration/dedupe/refresh in `getPlayer` (Task 2).

**Exact live verification steps for the human to perform**, on the dedicated server (package + deploy per `build/RUNBOOK.md` — repackage, copy to `Mods/GameFeatures/FicsitRemoteMonitoring/`, restart the server):

1. Confirm plugin load is clean: server log shows the normal discovery line and **no** `Fatal error`/crash after adding the hook (per RUNBOOK Step 5).
2. Connect a real game client. Immediately run:
   ```
   curl -s http://localhost:8080/getPlayer | jq '.[] | {Name, Online, pitch: .location.pitch}'
   ```
   Confirm the player appears with a non-empty `Name`, `Online:true`, and a numeric `location.pitch`. If `Name` is empty right after connect, curl again a few seconds later — the opportunistic refresh should fill it; note the observed timing.
3. Confirm the connected player appears **exactly once** (no duplicate entry from the cache loop).
4. Disconnect the client. `curl` `/getPlayer` again — confirm the same player **still** appears with the correct cached `Name`, now `Online:false`, `location.pitch == 0`, and default values (`PlayerHP:0`, `Dead:false`, `Inventory:[]`); server did not crash.
5. Loop `curl -sf /getPlayer` during the disconnect transition — confirm HTTP 200 throughout and the server process stays alive (PLYR-02 mid-disconnect path).

If a real game client is unavailable, at minimum confirm: compile passes (already done above), the server starts with the hook installed without crashing, and `curl /getPlayer` with zero players returns `[]` (HTTP 200, no crash) — and flag full interactive verification as a manual follow-up per the project's no-automated-test convention.

**Resume signal:** Type "approved" once the cache populates on connect, the name survives disconnect with `Online:false`, there are no duplicate entries, and the server never crashed — or describe what failed (e.g. empty `Name` after connect, or the cache stays empty, indicating the hook did not fire).

## Next Phase Readiness
- PLYR-02 (offline-path defaults) and PLYR-03 (name-survives-disconnect, dedupe) are code-complete and compile clean. `git diff --stat` confirms only the three declared files changed.
- Phase 3's full success criteria (PLYR-01/02/03) cannot be closed until Task 3's live checkpoint is approved — do not run `/gsd-verify-work` or mark the phase done on this SUMMARY alone.
- If Task 3 verification reveals the `PostLogin` hook does not fire (cache stays empty), the most likely culprits per `03-RESEARCH.md` are: (a) `NewPlayer->PlayerState` not yet valid at `PostLogin` time on this SML/game version, or (b) the `#if (!WITH_EDITOR)` guard excluding the hook from the build config actually being tested — check both before assuming the macro itself is broken.

---
*Phase: 03-player-endpoint-reliability*
*Completed: 2026-07-17*

## Self-Check: PASSED
- FOUND: Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h
- FOUND: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
- FOUND: Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp
- FOUND commit: 8c47df3
- FOUND commit: fe97ac1
