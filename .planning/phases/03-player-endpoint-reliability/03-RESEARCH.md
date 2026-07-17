# Phase 3: Player Endpoint Reliability - Research

**Researched:** 2026-07-17
**Domain:** Unreal Engine 5 / Satisfactory Mod Loader (SML) C++ plugin — `getPlayer` endpoint reliability, FactoryGame player-lifecycle APIs
**Confidence:** HIGH

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Disconnected-player representation (PLYR-03)**
- **D-01:** `getPlayer` RETURNS an entry for disconnected players — enumerated from the name cache — with `Name` (from cache), `Online: false`, and default values for the live-only fields. Do NOT cache last-known state (position/HP/etc.); offline entries use defaults, not stale snapshots. This is consistent with the already-present `Online` boolean field.

**Null-safety response shape (PLYR-02)**
- **D-02:** When any `Cast<AFGCharacterPlayer>` or dependent component getter (`GetInventory()`, `GetHealthComponent()`, the controller, etc.) is null (e.g. a player mid-disconnect), `getPlayer` returns a **partial but coherent** entry: the fields that are available + safe defaults for the null ones + `Online: false`. Never crash, never silently omit the player. Replace `fgcheck()` / unchecked dereferences with `IsValid()` guards and conditional defaults where nullness is a legitimate runtime condition. Known crash sites today: `PlayerLibrary.cpp:22` (`GetInventory()->GetInventoryStacks`) and `:34` (`GetHealthComponent()->GetCurrentHealth`).

**Pitch field placement (PLYR-01)**
- **D-03:** The camera/look pitch is placed **inside the `location` object**, next to the existing yaw-derived `rotation` value — via a **getPlayer-LOCAL injection** into the object returned by the shared `getActorJSON()`. Do **NOT** modify the shared `getActorJSON` helper (that would add pitch to vehicles/drones/trains/creatures with wrong semantics — the deliberate out-of-scope blast-radius limit in PROJECT.md/REQUIREMENTS). Pitch is signed **-90..90 degrees**, sourced from the **PlayerController's control rotation** (not actor body rotation), always present, **default 0.0** when there is no PlayerController (offline / mid-disconnect).
  - **Deliberate deviation from PLYR-01 literal wording:** PLYR-01 says "as a top-level field." The user explicitly chose to nest it in `location` beside the yaw for API cleanliness (rotation data grouped), which still honors the real intent of PLYR-01's "top-level" clause (avoid touching the shared helper). Downstream: the pitch lives at `location.pitch`, not the response root.

**Name cache (PLYR-03)**
- **D-04:** A name cache keyed by the **stable platform/Epic user ID** (survives reconnect), populated on player **connect**. In-memory, persists for the **whole server session** (cleared on restart), **no eviction** — player count is bounded, so unbounded growth is a non-issue. This cache is ALSO the enumeration source for disconnected-player entries (D-01). Research must find the correct FactoryGame connect signal/hook to populate it and the stable ID accessor.

### Claude's Discretion
- Exact FG API for the connect hook, the stable-ID accessor, and the control-rotation getter; the precise default JSON shape of an offline/partial entry (which fields → which defaults) — for research/planning to determine within D-01..D-04.

### Deferred Ideas (OUT OF SCOPE)
- Extending pitch to the shared `getActorJSON` helper (vehicles, drones, trains, creatures) — remains out of scope (different pitch semantics per actor type).
- Caching last-known offline state (position/HP at disconnect) — not done; offline entries use defaults, not stale snapshots.
</user_constraints>

## Summary

This phase modifies exactly one function family in one file (`UPlayerLibrary::getPlayer`,
`Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp`) plus a small amount of
new subsystem state (a name cache). Nothing here requires a new external dependency — every API
needed (`AFGCharacterPlayer`, `AFGPlayerController`, `AFGPlayerState`, `AGameModeBase::PostLogin`,
SML's `NativeHookManager.h`) is already vendored in the linked FactoryGame/SML source tree at
`/home/fabrice/dev/SatisfactoryModLoader`, which this research read directly. That source tree is
the **authoritative primary source** for this phase — stronger than any web search, since it is
the exact header set the plugin compiles against.

Three findings materially change the plan the planner would otherwise write from CONTEXT.md alone:

1. **The shared JSON helpers `CreateBaseJsonObject`, `getActorJSON`, and `getActorFeaturesJSON`
   all unconditionally dereference an `AActor*`/`UObject*` parameter with no null check.** A
   disconnected player has no `AFGCharacterPlayer` actor to pass to them. D-01's offline branch
   therefore **cannot** reuse these helpers — it must hand-assemble a same-shaped JSON object
   (matching field names/types) using cached data and defaults instead. This is not
   "hand-rolling a solved problem" — it's an unavoidable consequence of the helpers' actor-required
   signature, and D-03 already blocks the alternative (modifying the shared helpers).
2. **A `PlayerID` field using `PlayerState->GetUserID()` was already attempted and abandoned** —
   `PlayerLibrary.cpp:31` has it commented out (`//JPlayer->Values.Add("PlayerID", ...
   PlayerState->GetUserID())`), with no `PlayerState` variable even declared in the current
   function. This is strong corroborating evidence (not a guess) that `AFGPlayerState::GetUserID()`
   is the correct, previously-identified stable-ID accessor for D-04's cache key.
3. **This codebase has never successfully exercised a native-hook-based game event before.**
   `InitOutageNotification()` and `InitTrainDerailNotification()` (same file family, same hook
   macros this phase will need) are declared, defined, and **never called from `BeginPlay` or
   anywhere else** — dead code. The `EFlavorType::PlayerLogin`/`PlayerLogout` webhook flavors in
   `Notifications.cpp` are similarly unwired. There is no proven-working precedent for a
   player-connect hook in this repo; the planner should budget for a genuine first-time
   compile-and-runtime verification of the hook, not treat it as "copy an existing pattern."

**Primary recommendation:** Hook `AGameModeBase::PostLogin` via SML's
`SUBSCRIBE_UOBJECT_METHOD_AFTER` (the exact macro already used successfully in
`InitOutageNotification`, syntactically, even though that call site is dead code) to populate a
`TMap<FString, FString>` name cache (`AFGPlayerState::GetUserID()` → display name) on the
`AFicsitRemoteMonitoring` subsystem. In `getPlayer`, keep the existing live-actor loop but replace
every unchecked cast/getter with `IsValid()` guards and defaults, inject `pitch` locally into the
`location` object returned by `getActorJSON`, then add a second loop over cache keys not seen in
the live loop to emit offline entries built from scratch (not via `CreateBaseJsonObject`).

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| PLYR-01 | `getPlayer` returns camera/look pitch (signed -90..90, from control rotation) always present with consistent default | `AFGPlayerController` inherits `APlayerController::GetControlRotation()`; `AFGCharacterPlayer::GetFGPlayerController()` is the accessor; normalization pattern documented in Code Examples; pitch clamp range flagged as an open empirical question |
| PLYR-02 | Null-check every `AFGCharacterPlayer` cast and dependent getter in `PlayerLibrary.cpp`; replace crash-risk patterns with conditional returns | Exact crash sites identified (`:22`, `:34`) plus two more not previously flagged (`GetFGPlayerController()` return, `GetPlayerState()`); `IsValid()` pattern confirmed as the project's established idiom (`GetPlayerName` in `RemoteMonitoringLibrary.cpp:656/680`) |
| PLYR-03 | `getPlayer` returns player name after disconnect via a connect-populated name cache | `AGameModeBase::PostLogin` confirmed (via SML's own source) as the correct, SML-blessed connect hook; `AFGPlayerState::GetUserID()` confirmed as the stable-ID accessor (previously attempted, abandoned in a code comment); storage location (`AFicsitRemoteMonitoring` subsystem) and dedupe strategy documented |
</phase_requirements>

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Camera/look pitch retrieval | API / Backend (dedicated server, game thread) | — | Server-authoritative `AFGPlayerController::GetControlRotation()`; no client tier exists for a dedicated server |
| Null-safety guards on player state | API / Backend | — | Defensive checks live entirely inside the `getPlayer` endpoint handler, server-side |
| Name cache (connect-populated) | API / Backend | — | In-memory `TMap` on the existing `AFicsitRemoteMonitoring` subsystem (already the home for `ConnectedClients`/`EndpointSubscribers`); no persistence tier per D-04 (cleared on restart) |
| Player-connect signal | API / Backend | — | `AGameModeBase::PostLogin` fires on the game thread inside the dedicated server process; not a network/HTTP concern |

## Standard Stack

### Core
No new libraries. This phase is pure usage of already-vendored/already-linked APIs:

| API | Source | Purpose | Why Standard |
|-----|--------|---------|---------------|
| `AFGCharacterPlayer` | `FactoryGame` module (`FGCharacterPlayer.h`) | Player pawn; existing `getPlayer` iteration target | Already used by `getPlayer` |
| `AFGPlayerController` | `FactoryGame` module (`FGPlayerController.h`) | Holds the server-authoritative control rotation for pitch | `AFGCharacterPlayer::GetFGPlayerController()` is the documented accessor |
| `AFGPlayerState` | `FactoryGame` module (`FGPlayerState.h`) | Holds stable user ID (`GetUserID()`) and display name (`GetPlayerName()`, inherited from `APlayerState`) | Already referenced (name path) by `RemoteMonitoringLibrary::GetPlayerName` |
| `AGameModeBase::PostLogin` | Unreal Engine core (`GameFramework/GameModeBase.h`), overridden in `FGGameMode.h` | Player-connect signal | Confirmed via SML's own source (`SMLNetworkManager.h`) as "the first place where APlayerController is available" post-join |
| `Patching/NativeHookManager.h` (`SUBSCRIBE_UOBJECT_METHOD_AFTER`) | SML module | Native-function hooking without modifying FactoryGame source | Already vendored via the `Mods/SML/Source/SML` dependency; already used (syntactically) once in this codebase |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `SUBSCRIBE_UOBJECT_METHOD_AFTER(AGameModeBase, PostLogin, ...)` (hook the base virtual) | `SUBSCRIBE_UOBJECT_METHOD_AFTER(AFGGameMode, PostLogin, ...)` (hook the FactoryGame override) | Either works — `AFGGameMode::PostLogin` is a normal `override` of the same virtual slot, so hooking the derived class is equally valid and arguably clearer given the codebase already includes `FGGameMode.h`-family headers elsewhere. Hooking the base `AGameModeBase` is what SML itself does (`SMLNetworkManager.h`) and is guaranteed to fire regardless of which `AGameModeBase` subclass is active at runtime. **Recommend hooking `AGameModeBase::PostLogin`** for that robustness reason. |
| Poll-based cache refresh (scan all `AFGPlayerState` each `getPlayer` call, no hook) | Connect-hook-populated cache (D-04, locked) | Locked decision already rules this out — D-04 requires "populated on connect." Documented only for completeness. |
| `AFGPlayerState::GetUniqueNetId()` (returns `FUniqueNetIdRepl`) | `AFGPlayerState::GetUserID()` (returns `FString` directly) | `GetUserID()` is simpler (no `.ToString()` conversion needed for a `TMap<FString,...>` key) and is the accessor the original developer already reached for (see commented-out `PlayerLibrary.cpp:31`). Both are declared adjacent in `FGPlayerState.h` with identical doc comments ("Get the unique ID of the user from the online subsystem"). |

**Installation:** None — no new packages. All APIs are already part of the existing `FactoryGame`/`SML` module dependencies declared in `FicsitRemoteMonitoring.build.cs`.

**Version verification:** N/A (no npm/pip/cargo packages). FactoryGame/SML API surface confirmed directly against the checked-out source at `/home/fabrice/dev/SatisfactoryModLoader` (the same host project the plugin's `build/RUNBOOK.md` compiles against).

## Package Legitimacy Audit

**Not applicable.** This phase installs no new external packages, npm/pip/cargo dependencies, or third-party libraries. All APIs used are already-vendored FactoryGame/SML C++ headers already linked into the existing build (`FicsitRemoteMonitoring.build.cs` / `FicsitRemoteMonitoringServer.build.cs` — unchanged by this phase).

**Packages removed due to [SLOP] verdict:** none — no packages evaluated (none proposed).
**Packages flagged as suspicious [SUS]:** none.

## Architecture Patterns

### System Architecture Diagram

```
Client login/connect (Steam/EOS handshake)
        │
        ▼
UE networking layer: AGameModeBase::Login() → PlayerState created & assigned
        │
        ▼
AGameModeBase::PostLogin(APlayerController* newPlayer)   ◄── SML hook point (new, this phase)
        │  [game thread]
        ▼
Handler: Cast newPlayer->PlayerState to AFGPlayerState
        │  IsValid() guard
        ▼
PlayerNameCache.Add(PlayerState->GetUserID(), PlayerState->GetPlayerName())
   (TMap<FString,FString> on AFicsitRemoteMonitoring subsystem)


HTTP/WS request → /getPlayer  ─────────────────────────────────────────────►
        │  [marshaled to game thread via bRequireGameThread — already true]
        ▼
UPlayerLibrary::getPlayer()
        │
        ├─► Loop 1: GetAllActorsOfClass(AFGCharacterPlayer)  (connected players)
        │      │
        │      ├─ IsValid(Cast<AFGCharacterPlayer>) guard
        │      ├─ IsValid(GetInventory()) guard        → Inventory / default []
        │      ├─ IsValid(GetHealthComponent()) guard  → PlayerHP/Dead / defaults
        │      ├─ IsValid(GetFGPlayerController()) guard → pitch / default 0.0
        │      ├─ getActorJSON(Player) + local pitch injection → location.pitch
        │      ├─ record PlayerState->GetUserID() into VisitedIDs (dedupe)
        │      └─ emit JPlayer entry, Online:true/false via IsPlayerOnline()
        │
        └─► Loop 2: for each key in PlayerNameCache NOT IN VisitedIDs
               └─ emit hand-built JPlayer entry: Name=cached, Online:false,
                  location={x:0,y:0,z:0,rotation:0,pitch:0}, Speed:0,
                  PlayerHP:0, Dead:false, Inventory:[], features:{defaults}
        │
        ▼
OutJsonArray → HTTP/WS response
```

### Recommended Project Structure
No new files needed. Changes are localized to:
```
Source/FicsitRemoteMonitoring/
├── Public/FicsitRemoteMonitoring.h              # add TMap<FString,FString> PlayerNameCache member
│                                                 # + accessor(s); add Init*PlayerConnect* hook decl
├── Private/FicsitRemoteMonitoring.cpp           # install PostLogin hook in BeginPlay()
├── Public/Endpoints/World/PlayerLibrary.h       # no signature change needed
└── Private/Endpoints/World/PlayerLibrary.cpp    # rewrite getPlayer(); add offline-entry helper
```

### Pattern 1: Native hook for player-connect signal
**What:** Use SML's `SUBSCRIBE_UOBJECT_METHOD_AFTER` to run a handler after
`AGameModeBase::PostLogin` completes, without modifying FactoryGame/engine source.
**When to use:** Any FactoryGame/engine virtual function this plugin needs to observe but must not
subclass or patch.
**Example:**
```cpp
// Source: SML NativeHookManager.h (Mods/SML/Source/SML/Public/Patching/NativeHookManager.h)
// and SML's own precedent: SMLNetworkManager.h documents PostLogin as
// "the first place where APlayerController is available and is called after NMT_Join is received"
#include "Patching/NativeHookManager.h"

void AFicsitRemoteMonitoring::InitPlayerConnectCache()
{
    SUBSCRIBE_UOBJECT_METHOD_AFTER(AGameModeBase, PostLogin, [this](AGameModeBase* GameMode, APlayerController* NewPlayer)
    {
        if (!IsValid(NewPlayer)) { return; }
        const AFGPlayerState* PlayerState = Cast<AFGPlayerState>(NewPlayer->PlayerState);
        if (!IsValid(PlayerState)) { return; }

        const FString UserID = PlayerState->GetUserID();
        if (UserID.IsEmpty()) { return; } // defensive: never cache an empty key

        PlayerNameCache.Add(UserID, PlayerState->GetPlayerName());
    });
}
```
Call `InitPlayerConnectCache()` from `BeginPlay()` alongside the existing `InitAPIRegistry()` /
`InitSerialDevice()` calls.

**Caveat (from this codebase, not generic SML docs):** the syntactically-identical
`SUBSCRIBE_UOBJECT_METHOD_AFTER` call in `InitOutageNotification()` has **never been exercised** —
that function is dead code, never called from `BeginPlay`. Treat this as a first-time integration:
compile, deploy, and runtime-verify (a real client connecting to the dedicated server) rather than
assuming the macro "already works here."

### Pattern 2: Local pitch injection into `location` without touching the shared helper
**What:** `getActorJSON` returns a mutable `TSharedPtr<FJsonObject>`. `getPlayer` can add a key to
that same object after the call returns, without changing `RemoteMonitoringLibrary::getActorJSON`.
**When to use:** Exactly this case — D-03 forbids modifying the shared helper.
**Example:**
```cpp
// Source: this repo, RemoteMonitoringLibrary.cpp:33-55 (getActorJSON) — read-only reference
TSharedPtr<FJsonObject> LocationJson = getActorJSON(Player); // x, y, z, rotation (yaw) already set

float Pitch = 0.0; // default when no controller — required by D-03
if (const AFGPlayerController* PC = PlayerCharacter->GetFGPlayerController())
{
    float RawPitch = PC->GetControlRotation().Pitch;
    if (RawPitch > 180.f) { RawPitch -= 360.f; }       // defend against 0..360-style storage
    Pitch = FMath::Clamp(RawPitch, -90.f, 90.f);        // enforce documented signed range
}
LocationJson->Values.Add("pitch", MakeShared<FJsonValueNumber>(Pitch));

JPlayer->Values.Add("location", MakeShared<FJsonValueObject>(LocationJson));
```

### Pattern 3: Offline entry — hand-built JSON, not the shared helpers
**What:** Because `CreateBaseJsonObject`, `getActorJSON`, and `getActorFeaturesJSON` all
dereference an `AActor*`/`UObject*` unconditionally, an offline entry (no actor) must build a
same-shaped object manually.
**When to use:** D-01's offline-player branch.
**Example:**
```cpp
// Source: this repo — shape matches RemoteMonitoringLibrary.cpp:33-55 / 215-244 field-for-field
TSharedPtr<FJsonObject> JPlayer = MakeShared<FJsonObject>();
JPlayer->Values.Add("ID", MakeShared<FJsonValueString>(UserID));      // stable ID, not Actor->GetName()
JPlayer->Values.Add("Name", MakeShared<FJsonValueString>(CachedName));
JPlayer->Values.Add("ClassName", MakeShared<FJsonValueString>(AFGCharacterPlayer::StaticClass()->GetName()));

TSharedPtr<FJsonObject> Location = MakeShared<FJsonObject>();
Location->Values.Add("x", MakeShared<FJsonValueNumber>(0));
Location->Values.Add("y", MakeShared<FJsonValueNumber>(0));
Location->Values.Add("z", MakeShared<FJsonValueNumber>(0));
Location->Values.Add("rotation", MakeShared<FJsonValueNumber>(0));
Location->Values.Add("pitch", MakeShared<FJsonValueNumber>(0));
JPlayer->Values.Add("location", MakeShared<FJsonValueObject>(Location));

JPlayer->Values.Add("Speed", MakeShared<FJsonValueNumber>(0));
JPlayer->Values.Add("Online", MakeShared<FJsonValueBoolean>(false));
JPlayer->Values.Add("PlayerHP", MakeShared<FJsonValueNumber>(0));
JPlayer->Values.Add("Dead", MakeShared<FJsonValueBoolean>(false));
JPlayer->Values.Add("Inventory", MakeShared<FJsonValueArray>(TArray<TSharedPtr<FJsonValue>>{}));
// features: mirror getActorFeaturesJSON's GeoJSON-like shape with zeroed coordinates
```
Exact default values (PlayerHP:0 vs omitted, Dead:false vs true) are Claude's-discretion per
CONTEXT.md — plan should pick one consistent convention and document it in the endpoint's response
shape.

### Anti-Patterns to Avoid
- **Calling `CreateBaseJsonObject`/`getActorJSON`/`getActorFeaturesJSON` with a null or dummy actor
  for the offline branch:** these functions dereference their `Actor` parameter on the first line
  with no guard — passing `nullptr` crashes immediately (exactly the class of bug this phase
  exists to fix, just relocated).
- **Treating `Cast<AFGCharacterPlayer>(Player)` as the risky null site:** in the current
  `GetAllActorsOfClass(AFGCharacterPlayer::StaticClass())` loop, this cast cannot realistically
  return null (the array is already filtered to that exact class). PLYR-02 still requires the
  guard defensively, but the **real** crash sites are the *downstream* getters
  (`GetInventory()`, `GetHealthComponent()`, `GetFGPlayerController()`, `GetPlayerState()`), which
  legitimately can be null mid-disconnect even while the actor itself is valid.
- **Wrapping the `PostLogin` hook body in `AsyncTask(ENamedThreads::GameThread, ...)`:**
  unnecessary — `AGameModeBase::PostLogin` already executes on the game thread as part of normal
  UE networking/gameplay flow (unlike the raw uWS socket callbacks Phase 2 had to marshal). Adding
  a redundant hop only delays cache population.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Detecting player connect | A custom polling loop diffing `GetAllActorsOfClass` snapshots | `AGameModeBase::PostLogin` via SML's `SUBSCRIBE_UOBJECT_METHOD_AFTER` | Standard, single, authoritative UE signal; SML's own network manager relies on the same hook |
| Stable per-player identity | Actor name / `FGuid` derived from the pawn | `AFGPlayerState::GetUserID()` | Survives reconnect by design (platform/Epic account ID); actor names are per-session and regenerate on rejoin |
| Pitch normalization | Reimplementing FRotator wrap/clamp math from scratch each call | `FMath::Clamp` + the existing yaw-normalization idiom already in `getActorJSON` (`fmod`/`+450` pattern) as a style reference — pitch needs the simpler signed-range clamp shown in Pattern 2, not the 0-360 wrap `rotation` uses | Consistency with the file's existing normalization conventions; avoids inventing a third rotation-handling style in the same response object |

**Key insight:** Nothing in this phase requires a new abstraction or library — the risk is entirely
in *reusing helpers designed for a different precondition* (a live actor) in a new context (no
actor). The correct move is a small amount of duplicated-but-explicit JSON assembly for the offline
branch, not a generalized "build JSON from optional actor" abstraction (that would be over-engineering
for a single call site, and CONTEXT.md's scope boundary already forbids touching the shared helpers).

## Common Pitfalls

### Pitfall 1: Assuming the `PostLogin` hook "just works" because similar code exists in this file
**What goes wrong:** `InitOutageNotification`/`InitTrainDerailNotification` use the same
`SUBSCRIBE_METHOD_AFTER`/`SUBSCRIBE_UOBJECT_METHOD_AFTER` macros but are **dead code** (never
called from `BeginPlay`), and one of them (`InitTrainDerailNotification`) is itself commented-out
and doesn't even compile as written (`FString::(PriTrain->GetTrainName())` is a syntax error).
**Why it happens:** Pattern-matching against existing code in the file without checking whether
that code is actually wired up and exercised.
**How to avoid:** Treat the `PostLogin` hook as new, unverified integration surface. Compile it,
deploy it, and confirm via live server log / curl (see Validation Architecture) that it actually
fires on a real client connect — don't just confirm it compiles.
**Warning signs:** Hook "installs" successfully (no compile error) but `PlayerNameCache` stays
empty after a real player connects.

### Pitfall 2: Passing a null/placeholder actor into `getActorJSON`/`CreateBaseJsonObject` for offline entries
**What goes wrong:** Both functions dereference their `Actor`/`UObject` parameter unconditionally
on the first executable line (`Actor->GetActorLocation()`, `Actor->GetName()`). A null actor
crashes the server exactly the way this phase is meant to prevent.
**Why it happens:** Reaching for the existing helpers by habit, since every other endpoint in the
file uses them.
**How to avoid:** The offline branch must build its `location`/`features`/base object fields
manually (see Pattern 3), matching field names/types but skipping the helper functions entirely.
**Warning signs:** Any code path in the offline loop calls `getActorJSON(...)`,
`getActorFeaturesJSON(...)`, or `CreateBaseJsonObject(...)`.

### Pitfall 3: Confusing the (defensively-required-but-low-risk) `AFGCharacterPlayer` cast with the actual crash sites
**What goes wrong:** Spending review/verification effort primarily on the
`Cast<AFGCharacterPlayer>(Player)` line while under-guarding `GetInventory()`,
`GetHealthComponent()`, `GetFGPlayerController()`, and `GetPlayerState()` — the getters that can
legitimately return null while the actor itself remains valid mid-disconnect.
**Why it happens:** PLYR-02's wording ("null-checks every cast ... and every dependent component
getter") reads as one undifferentiated list; the underlying risk is not evenly distributed.
**How to avoid:** Guard all of them per the requirement (defense in depth, matches CLAUDE.md's
"favor null-safety over test coverage"), but prioritize verification effort (manual disconnect
testing) on the dependent-getter guards, since those are where a real crash was previously possible.
**Warning signs:** Plan/tests that only exercise "player never existed" rather than "player mid-disconnect
with a stale-but-present actor and a null controller/inventory/health component."

### Pitfall 4: Duplicate player entries (live actor found AND cache has an entry for the same player)
**What goes wrong:** If the offline-enumeration loop (Loop 2) doesn't exclude stable IDs already
emitted by the live loop (Loop 1), a connected player appears twice in the response — once with
real data, once as a stale "offline" duplicate.
**Why it happens:** The live loop iterates `AFGCharacterPlayer` actors; the cache loop iterates
cached user IDs. These are two different keyspaces with no natural intersection check unless one
is explicitly built.
**How to avoid:** During Loop 1, record each visited player's `AFGPlayerState::GetUserID()` into a
`TSet<FString>`. Loop 2 skips any cache key present in that set.
**Warning signs:** `getPlayer` response array length exceeds the actual connected+ever-connected
player count; the same `Name` appears twice with different `Online` values.

### Pitfall 5: `fgcheck()`/`check()` crash even in Shipping builds — don't extend its use
**What goes wrong:** Coffee Stain's `fgcheck()` (aliased via `checkDev`/`DO_CHECK_DEV` in
`FactoryGame.h`) is explicitly documented [CITED: docs.ficsit.app via search summary] as "enabled
in Shipping builds" — i.e. it crashes the dedicated server in production, not just in editor/debug
builds. This is exactly the failure mode PLYR-02 exists to eliminate.
**Why it happens:** `fgcheck()` is the existing idiom elsewhere in `PlayerLibrary.cpp`
(`getDoggo`/`getHazards`, lines ~53/110 — outside this phase's `AFGCharacterPlayer`-cast scope, but
same file) for asserting a subsystem pointer is non-null.
**How to avoid:** Do not reach for `fgcheck()`/`checkDev()` anywhere in the new/modified
`getPlayer` code — every null case here (`GetInventory()`, `GetHealthComponent()`,
`GetFGPlayerController()`, `GetPlayerState()`, the cast itself) is a *legitimate runtime condition*
(a disconnecting player), not a programmer-error invariant, so it must degrade to a safe default,
never assert/crash.
**Warning signs:** Any `fgcheck(...)` or `check(...)` call introduced inside `getPlayer`.

## Code Examples

### Existing name-resolution helper (read-only reference — already handles the online case)
```cpp
// Source: this repo, RemoteMonitoringLibrary.cpp:654-690
FString URemoteMonitoringLibrary::GetPlayerName(AFGCharacterPlayer* Character)
{
    if (!IsValid(Character)) { return ""; }
    FString CachedPlayerName = Character->GetCachedPlayerName();
    if (!CachedPlayerName.IsEmpty() && CachedPlayerName != " ") { return CachedPlayerName; }
    const APlayerState* PlayerState = Character->GetPlayerState();
    if (!IsValid(PlayerState)) { return ""; }
    FString PlayerName = PlayerState->GetPlayerName();
    // ... falls through to more fallbacks
}
```
This function already handles "actor exists but `PlayerState` is null" (returns `""`), which is
exactly the class of guard PLYR-02 wants generalized to the rest of `getPlayer`. It remains the
right call for the *online* branch; it is not a substitute for the cache (it has no path for "no
actor at all").

### Existing `Online` semantics (read-only reference)
```cpp
// Source: SatisfactoryModLoader FGCharacterPlayer.h:1321-1323 (doc comment)
/** True if player is online. By online we mean this player or the driven vehicle has a
 *  player state and someone is controlling it (either directly or indirectly) */
UFUNCTION( BlueprintPure, Category = "Character" )
bool IsPlayerOnline() const;
```
Confirms `Online: false` for a live-but-disconnecting actor is an expected, already-modeled state
— not a new concept this phase invents.

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| `getPlayer` only enumerates live `AFGCharacterPlayer` actors (current code) | Enumerate live actors + a connect-populated name cache for offline players | This phase | Response now includes every player who has ever connected this session, not just currently-online ones |
| Root-level `pitch` (PLYR-01's literal wording) | `location.pitch`, nested beside yaw `rotation` | D-03 (locked, this phase's CONTEXT.md) | Deliberate deviation from the literal requirement text; documented and accepted by the user |

**Deprecated/outdated:**
- The commented-out `//TODO: Find way to get player's name when they are offline` at
  `PlayerLibrary.cpp:25` and the commented-out `PlayerID` line at `:31` are superseded by this
  phase's cache-based design — remove both comments as part of the rewrite rather than leaving them
  as stale TODOs.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | `AGameModeBase::PostLogin` fires with `NewPlayer->PlayerState` already valid and castable to `AFGPlayerState`, and `PlayerState->GetPlayerName()`/`GetUserID()` are already populated at that point on a dedicated server | Pattern 1, Standard Stack | If `PlayerName` isn't populated yet at `PostLogin` time (e.g. replicated slightly later from the platform identity service), the cache would store an empty name on first connect. Mitigation already suggested in this doc: also opportunistically refresh the cache from the live loop in `getPlayer` itself using the same accessors, so a slightly-late name gets corrected on the next request while the player is still online. |
| A2 | Control-rotation `Pitch` for a remote player's `AFGPlayerController` on a dedicated server reflects a recent, meaningfully-accurate value (server-authoritative, updated via the client's movement/view-rotation replication) without needing any extra replication setup | Pattern 2, PLYR-01 | If pitch lags or reads stale/zero for remote (non-locally-controlled) controllers on a dedicated server, the field would technically satisfy "always present with a default" but not deliver a useful signal. Verify empirically per the Validation Architecture section — connect a real client, move the camera up/down, and confirm the served `location.pitch` value tracks it. |
| A3 | `AFGCharacterPlayer`'s effective camera pitch clamp range at runtime is close enough to the documented ±90° that no additional clamping beyond `FMath::Clamp(Pitch, -90.f, 90.f)` loses meaningful precision | Pattern 2, PLYR-01 | Carried over from `.planning/STATE.md`'s Phase 3 blocker note — no `ViewPitchMin`/`ViewPitchMax` override was found in the available FactoryGame headers, so this could be an engine-default clamp (commonly ~±89.9°) rather than a Coffee-Stain-customized one. Either way, clamping to exactly [-90, 90] as PLYR-01 specifies is safe (it can only ever tighten, never widen, a narrower engine clamp) — but the exact real value can only be confirmed by an in-game reading, not by static header inspection. |
| A4 | `fgcheck()`/`checkDev()` crashes (does not merely log) in the `Shipping` configuration this project packages with (`build/RUNBOOK.md` uses `-clientconfig=Shipping -serverconfig=Shipping`) | Common Pitfalls (Pitfall 5) | Sourced from a WebSearch summary of `docs.ficsit.app` content (the site itself returned HTTP 403 to direct fetch during this research session — matches the STATE.md blocker "docs.ficsit.app was unreachable"). If wrong (i.e. `fgcheck` is actually compiled to a no-op/log-only in Shipping), the pitfall's severity is overstated, but the locked decision (D-02: replace all such call sites with `IsValid()` guards regardless) is unaffected either way. |

**If this table is empty:** N/A — see entries above.

## Open Questions

1. **Does `PostLogin` fire with a fully-populated `PlayerState->GetPlayerName()` on this project's
   dedicated server, or does the name arrive slightly later via replication?**
   - What we know: `PostLogin` is the standard, SML-endorsed point where `PlayerController` first
     becomes available post-join (A1 above).
   - What's unclear: The exact timing of `PlayerName` availability relative to `PostLogin` for a
     dedicated server (no local player) has not been empirically confirmed in this research session.
   - Recommendation: Plan should include a live-verification step (connect a real client, `curl`
     `/getPlayer` immediately after join, confirm `Name` is non-empty) rather than assuming success
     from a green compile. If the name is empty at `PostLogin`, add an opportunistic
     cache-refresh-on-read fallback (see A1 mitigation) as a plan task, not a follow-up phase.

2. **What is `AFGCharacterPlayer`'s actual runtime camera pitch clamp range?**
   - What we know: No `ViewPitchMin`/`ViewPitchMax` override exists in the available FactoryGame
     headers; PLYR-01 specifies signed -90..90 regardless.
   - What's unclear: Whether the true in-game clamp is tighter (e.g. ±89.9°) — cosmetic only, since
     `FMath::Clamp` to exactly [-90, 90] is safe either way.
   - Recommendation: Treat as informational only; no plan task strictly required, but the
     verification step in this research's Validation Architecture (look up/down fully in a live
     client, inspect served `pitch` value) will surface the real range for free.

3. **Should the name cache also be refreshed on every `getPlayer` call for currently-online
   players (not just at `PostLogin`)?**
   - What we know: D-04 requires population "on connect"; it doesn't forbid additional refreshes.
   - What's unclear: Whether a name can change mid-session (e.g. platform display-name edits)
     and whether that matters for this plugin's use case.
   - Recommendation: Claude's-discretion per CONTEXT.md. A cheap opportunistic refresh
     (`PlayerNameCache.Add(UserID, CurrentName)` inside the existing live loop, using data already
     being read) costs nothing extra and closes the A1 timing gap — recommend including it.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| UE5 (Satisfactory CSS fork) at `/mnt/data/UE` | Compile verification | ✓ | per Phase 1 RESEARCH/RUNBOOK | — |
| SML host project at `/home/fabrice/dev/SatisfactoryModLoader` | Compile verification, FactoryGame/SML header source | ✓ | checked out locally; used directly for this research | — |
| Plugin symlink `Mods/GameFeatures/FicsitRemoteMonitoring` | Build/deploy loop | ✓ | already linked (Phase 1) | — |
| Dedicated server at `/mnt/data/satisfactory-server` | Live runtime verification (connect hook firing, `getPlayer` output) | ✓ | already provisioned (Phase 1/2) | — |
| A real Satisfactory game client to connect/disconnect for verification | Live runtime verification of connect hook + pitch + offline entries | Not probed in this research session (requires interactive game client) | — | If unavailable at execution time, verification must at minimum exercise compile success + a synthetic curl against `/getPlayer` with zero players connected (confirms no crash on empty state), and flag full interactive verification as a manual follow-up per the project's no-automated-test-framework convention |

**Missing dependencies with no fallback:** none identified.
**Missing dependencies with fallback:** interactive game client for full live verification — see fallback above.

## Validation Architecture

This project has no automated test framework (`.claude/CLAUDE.md`: "No automated test framework
exists — new code should favor null-safety and defensive checks... over relying on test coverage").
Verification for this phase is therefore **compile + live manual inspection**, matching the
established pattern from Phase 2 (`build/RUNBOOK.md`'s WebSocket stress harness section) — except no
new throwaway harness script is needed here; a handful of `curl`/log-grep steps suffice.

### Test Framework
| Property | Value |
|----------|-------|
| Framework | None (manual verification per project convention) |
| Config file | none |
| Quick run command | `bash build/package.sh compile` (compile-only gate) |
| Full suite command | `bash build/package.sh compile && bash build/package.sh package` + deploy + live `curl` checks below |

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| PLYR-01 | `location.pitch` present, signed -90..90, default 0.0 with no controller | manual (compile + live curl) | `curl -s http://localhost:8080/getPlayer \| jq '.[].location.pitch'` after connecting a client and looking up/down | ❌ Wave 0 — no fixture exists; live client required |
| PLYR-02 | `getPlayer` never crashes when a player is mid-disconnect (any null cast/getter) | manual (compile + observe server survives a disconnect + repeated `getPlayer` calls) | `curl -sf http://localhost:8080/getPlayer` looped during/after a client disconnect, confirm HTTP 200 throughout and server process stays alive | ❌ Wave 0 — no fixture; requires deliberately disconnecting a client mid-session |
| PLYR-03 | `getPlayer` returns correct cached name after disconnect | manual (connect, capture name, disconnect, re-query) | connect client → `curl .../getPlayer` (capture `Name`) → disconnect client → `curl .../getPlayer` again (confirm same `Name`, `Online:false`, no duplicate entry) | ❌ Wave 0 — requires live connect/disconnect cycle |

### Sampling Rate
- **Per task commit:** `bash build/package.sh compile` (fast compile-only feedback; confirms the
  hook/null-guard code is syntactically and type-correct against the real FactoryGame headers)
- **Per wave merge:** Full package + deploy + the three manual `curl` checks above against a live
  dedicated server with at least one real client connect/disconnect cycle
- **Phase gate:** All three manual checks pass before `/gsd-verify-work`; additionally confirm via
  server log (`grep 'Discovered .* world modules'` / no crash/`Fatal error` lines) that the new
  `PostLogin` hook did not destabilize plugin load, per `build/RUNBOOK.md` Step 5's existing
  discovery-log check.

### Wave 0 Gaps
- No test fixtures exist for any of PLYR-01/02/03 — all three require a live dedicated server plus
  a real (or scripted) game client connect/disconnect cycle. Unlike Phase 2's WS stress harness
  (which could be driven by a headless Node script against the raw WebSocket protocol), there is no
  practical headless way to simulate a Satisfactory game client's login handshake — this must be a
  manual verification step with an actual client, consistent with the project's no-test-framework
  convention.
- Recommend the plan's verification step explicitly script the `curl`+`jq` commands above (not a
  new committed test file) as manual runbook additions, mirroring how Phase 2 documented its
  WS-harness usage in `build/RUNBOOK.md` rather than adding it to an automated suite.

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-------------------|
| V2 Authentication | No | Unchanged — `getPlayer`'s existing auth gate (`RequiresAuthentication()` if configured at the endpoint-registration level) is untouched by this phase |
| V3 Session Management | No | No session/token logic touched |
| V4 Access Control | No | No authorization logic touched |
| V5 Input Validation | No | `getPlayer` takes no new request parameters; this phase's "validation" is defensive null-checking of *internal game state*, not attacker-controlled input — it is a reliability/availability concern (crash prevention), not an ASVS input-validation control |
| V6 Cryptography | No | Not touched |

### Known Threat Patterns for {stack}
No new attacker-facing surface is introduced by this phase — `getPlayer`'s request shape
(GET, no body/params consumed) is unchanged. The defensive-null-check work mitigates a
**denial-of-service via crash** (an untrusted disconnect timing causing a server crash is,
loosely, an availability concern) but is better understood as a reliability fix than a formal
ASVS-category security control, per the phase's own framing ("crash-safe" in the phase goal,
not "attack-resistant").

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|----------------------|
| Server crash triggered by a naturally-occurring game-state transition (player disconnect) during an in-flight `getPlayer` request | Denial of Service | `IsValid()` guards + safe defaults (this phase's entire scope) — no new mitigation needed beyond what PLYR-02 already specifies |

## Sources

### Primary (HIGH confidence)
- `/home/fabrice/dev/SatisfactoryModLoader/Source/FactoryGame/Public/FGCharacterPlayer.h` — `GetInventory()`, `IsPlayerOnline()`, `GetFGPlayerController()`, `GetCachedPlayerName()` signatures/doc comments
- `/home/fabrice/dev/SatisfactoryModLoader/Source/FactoryGame/Public/FGPlayerController.h` — confirms `AFGPlayerController` inherits standard UE `APlayerController`/`AController` interface (control rotation accessor)
- `/home/fabrice/dev/SatisfactoryModLoader/Source/FactoryGame/Public/FGPlayerState.h` — `GetUserID()`, `GetUniqueNetId()` signatures/doc comments
- `/home/fabrice/dev/SatisfactoryModLoader/Source/FactoryGame/Public/FGGameMode.h` — confirms `AFGGameMode::PostLogin` override exists
- `/home/fabrice/dev/SatisfactoryModLoader/Mods/SML/Source/SML/Public/Patching/NativeHookManager.h` — `SUBSCRIBE_METHOD_AFTER`/`SUBSCRIBE_UOBJECT_METHOD_AFTER` macro definitions
- `/home/fabrice/dev/SatisfactoryModLoader/Mods/SML/Source/SML/Public/Network/SMLConnection/SMLNetworkManager.h` — SML's own `PostLogin` hook precedent and doc comment
- This repo: `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp`,
  `Source/FicsitRemoteMonitoring/Public/Endpoints/World/PlayerLibrary.h`,
  `Source/FicsitRemoteMonitoring/Private/RemoteMonitoringLibrary.cpp`,
  `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`,
  `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`,
  `Source/FicsitRemoteMonitoring/Private/Libraries/Notifications.cpp`
- `build/RUNBOOK.md` (this repo) — compile/package/deploy/smoke-test loop used for the Validation Architecture section

### Secondary (MEDIUM confidence)
- WebSearch summary of `docs.ficsit.app` "Debugging" page content — `fgcheck()` behavior in Shipping builds (direct fetch of the page returned HTTP 403 during this session)

### Tertiary (LOW confidence)
- None used directly as a basis for recommendations (all findings above are grounded in local source or corroborated web search).

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — every API confirmed directly against the actual vendored FactoryGame/SML source this plugin compiles against
- Architecture: HIGH — hook pattern, storage location, and dedupe strategy all derived from reading this repo's existing subsystem structure and SML's own precedent
- Pitfalls: HIGH for codebase-specific findings (dead-code hook precedent, unconditional-dereference helpers, abandoned `PlayerID` comment); MEDIUM for `fgcheck()` Shipping-crash behavior (web-search-sourced, official docs site unreachable this session)

**Research date:** 2026-07-17
**Valid until:** Stable — tied to the checked-out FactoryGame/SML source tree, which only changes on an SML/game version bump. No fixed expiry; re-verify if `/home/fabrice/dev/SatisfactoryModLoader` is updated before this phase executes.
