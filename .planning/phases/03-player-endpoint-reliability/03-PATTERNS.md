# Phase 3: Player Endpoint Reliability - Pattern Map

**Mapped:** 2026-07-17
**Files analyzed:** 4 (2 modified source, 2 modified header)
**Analogs found:** 4 / 4 (all analogs are within-repo, self-referential — same-file/same-module rewrite, not cross-module borrowing)

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|--------------------|------|-----------|-----------------|----------------|
| `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` (`getPlayer`, lines 10-41) | endpoint handler (data-gathering) | request-response (CRUD-read) | itself, pre-rewrite — plus `getDoggo`/`getHazards` in same file for the `fgcheck`→`IsValid` null-guard idiom, and `getActorJSON`/`GetPlayerName` for the "already-null-safe" reference style | exact (same function) |
| `Source/FicsitRemoteMonitoring/Public/Endpoints/World/PlayerLibrary.h` | endpoint declaration header | request-response | itself | exact (likely no signature change; may add private helper declarations) |
| `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (add `PlayerNameCache` member + `InitPlayerConnectCache()` decl) | model/state (subsystem member) + event-driven hook installer | event-driven (connect signal) + CRUD (in-memory map) | `ConnectedClients` / `EndpointSubscribers` TMap/TSet members (lines 183-190) for storage pattern; `InitOutageNotification()`/`InitTrainDerailNotification()` declarations (lines 201-202) for the `Init*` hook-installer declaration pattern | role-match (storage), CAVEAT on hook (see below) |
| `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (add `InitPlayerConnectCache()` def + call in `BeginPlay()`) | event-driven hook installer | event-driven | `InitOutageNotification()` (lines 1051-1067) for `SUBSCRIBE_UOBJECT_METHOD_AFTER` syntax; `BeginPlay()` (lines 61-100) for where `Init*()` calls are wired in | role-match, syntax-valid but **UNPROVEN AT RUNTIME** — see Shared Patterns caveat |

## Pattern Assignments

### `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` (endpoint handler, request-response)

**Analog:** the function's own current body (rewrite target) + `getActorJSON`/`GetPlayerName` (already-null-safe reference) + `getDoggo`/`getHazards` (same-file sibling handlers)

**Current state — imports** (lines 1-8):
```cpp
#include "Endpoints/World/PlayerLibrary.h"

#include "FGCharacterPlayer.h"
#include "FGCreatureSubsystem.h"
#include "FGSporeFlower.h"
#include "FicsitRemoteMonitoring.h"
#include "RemoteMonitoringLibrary.h"
#include "Kismet/GameplayStatics.h"
```
New includes needed: `FGPlayerController.h` (control rotation for pitch), `FGPlayerState.h` (`GetUserID()`).

**Current body — the function being rewritten** (lines 10-41):
```cpp
void UPlayerLibrary::getPlayer(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray) {

	TArray<AActor*> FoundActors;

	UGameplayStatics::GetAllActorsOfClass(WorldContext->GetWorld(), AFGCharacterPlayer::StaticClass(), FoundActors);
	for (AActor* Player : FoundActors) {
		TSharedPtr<FJsonObject> JPlayer = CreateBaseJsonObject(Player);

		AFGCharacterPlayer* PlayerCharacter = Cast<AFGCharacterPlayer>(Player);

		// get player inventory
		TArray<FInventoryStack> InventoryStacks;
		PlayerCharacter->GetInventory()->GetInventoryStacks(InventoryStacks);          // CRASH SITE (:22)
		TMap<TSubclassOf<UFGItemDescriptor>, int32> PlayerInventory = GetGroupedInventoryItems(InventoryStacks);

		//TODO: Find way to get player's name when they are offline                    // stale TODO — remove, superseded by cache
		FString PlayerName = GetPlayerName(PlayerCharacter);

		JPlayer->Values.Add("Name", MakeShared<FJsonValueString>(PlayerName));
		JPlayer->Values.Add("ClassName", MakeShared<FJsonValueString>(Player->GetClass()->GetName()));
		JPlayer->Values.Add("location", MakeShared<FJsonValueObject>(getActorJSON(Player)));
		//JPlayer->Values.Add("PlayerID", MakeShared<FJsonValueString>(PlayerState->GetUserID())); // dead comment — remove; corroborates GetUserID() as the ID accessor
		JPlayer->Values.Add("Speed", MakeShared<FJsonValueNumber>(PlayerCharacter->GetVelocity().Length() * 0.036));
		JPlayer->Values.Add("Online", MakeShared<FJsonValueBoolean>(PlayerCharacter->IsPlayerOnline()));
		JPlayer->Values.Add("PlayerHP", MakeShared<FJsonValueNumber>(PlayerCharacter->GetHealthComponent()->GetCurrentHealth())); // CRASH SITE (:34)
		JPlayer->Values.Add("Dead", MakeShared<FJsonValueBoolean>(PlayerCharacter->GetHealthComponent()->IsDead()));
		JPlayer->Values.Add("Inventory", MakeShared<FJsonValueArray>(GetInventoryJSON(PlayerInventory)));
		JPlayer->Values.Add("features", MakeShared<FJsonValueObject>(getActorFeaturesJSON(Player, PlayerName, "Player")));

		OutJsonArray.Add(MakeShared<FJsonValueObject>(JPlayer));
	};
};
```

**Null-safety idiom to copy — `getDoggo`'s `ModSubsystem` guard style** (lines 43-70, esp. 52-53) — note this uses `fgcheck` which PLYR-02/D-02 explicitly forbids reintroducing for legitimate-nullness cases; copy the *shape* (fetch pointer, guard, branch) not the `fgcheck` call itself:
```cpp
AFicsitRemoteMonitoring* ModSubsystem = AFicsitRemoteMonitoring::Get(WorldContext->GetWorld());
fgcheck(ModSubsystem);   // DO NOT COPY THIS CALL — replace with IsValid()+early-continue/default per D-02
```

**Already-null-safe reference pattern to copy — `GetPlayerName`** (`RemoteMonitoringLibrary.cpp:654-692`, read-only, do not modify):
```cpp
FString URemoteMonitoringLibrary::GetPlayerName(AFGCharacterPlayer* Character)
{
	if (!IsValid(Character))
	{
		return "";
	}

	FString CachedPlayerName = Character->GetCachedPlayerName();
	if (!CachedPlayerName.IsEmpty() && CachedPlayerName != " ")
	{
		return CachedPlayerName;
	}

	const APlayerState* PlayerState = Character->GetPlayerState();
	if (!IsValid(PlayerState))
	{
		return "";
	}

	FString PlayerName = PlayerState->GetPlayerName();

	if (!PlayerName.IsEmpty() && PlayerName != " ")
	{
		return PlayerName;
	}

	return "";
}
```
This is the codebase's one clean example of "guard every dereference, fall through to a safe default" — the exact idiom PLYR-02 wants applied to `GetInventory()`, `GetHealthComponent()`, `GetFGPlayerController()`, `GetPlayerState()` inside `getPlayer`.

**Shared `location` producer — READ ONLY, do not modify** (`RemoteMonitoringLibrary.cpp:33-55`):
```cpp
TSharedPtr<FJsonObject> URemoteMonitoringLibrary::getActorJSON(AActor* Actor) {

	TSharedPtr<FJsonObject> JLibrary = MakeShared<FJsonObject>();

	long double primaryX = Actor->GetActorLocation().X;
	long double primaryY = Actor->GetActorLocation().Y;
	long double primaryZ = Actor->GetActorLocation().Z;

	// UE rotations range from -180 to 180 with zero as "forward" and negative values "left".
	// In Satisfactory this results in a rotation of zero being due east.
	// FRM will normalise this to a range of 0 <= x < 360 with zero as due north.
	long double rotation = Actor->GetActorRotation().Yaw;
	rotation += 450;
	rotation = fmod(rotation, 360);

	JLibrary->Values.Add("x", MakeShared<FJsonValueNumber>(primaryX));
	JLibrary->Values.Add("y", MakeShared<FJsonValueNumber>(primaryY));
	JLibrary->Values.Add("z", MakeShared<FJsonValueNumber>(primaryZ));
	JLibrary->Values.Add("rotation", MakeShared<FJsonValueNumber>(rotation));

	return JLibrary;
};
```
**Unconditional dereference on line 37** (`Actor->GetActorLocation()`) — this is *why* the offline branch (D-01) cannot call `getActorJSON(nullptr)`. Injection point for `location.pitch` is immediately after this call returns, in `getPlayer` itself:
```cpp
TSharedPtr<FJsonObject> LocationJson = getActorJSON(Player); // x, y, z, rotation already set
// ... compute Pitch with IsValid(PlayerController) guard, default 0.0f ...
LocationJson->Values.Add("pitch", MakeShared<FJsonValueNumber>(Pitch));
JPlayer->Values.Add("location", MakeShared<FJsonValueObject>(LocationJson));
```

**`CreateBaseJsonObject` — also unconditional dereference, also read-only, also unusable for offline entries** (`RemoteMonitoringLibrary.cpp:510-516`):
```cpp
TSharedPtr<FJsonObject> URemoteMonitoringLibrary::CreateBaseJsonObject(const UObject* Actor)
{
	TSharedPtr<FJsonObject> JObject = MakeShared<FJsonObject>();
	JObject->Values.Add("ID", MakeShared<FJsonValueString>(Actor->GetName()));

	return JObject;
}
```
Field shape to mirror by hand for the offline branch: `{"ID": <string>}` as the object's first key — offline `ID` should be the stable `UserID` (not `Actor->GetName()`, since there is no actor).

**Error handling / defaults pattern:** No exceptions are used anywhere in this module (project convention). The correct "error handling" for this phase is exclusively `IsValid()` guards + inline safe-default assignment — there is no `AddErrorJson`/error-object pattern to apply here, since PLYR-02 requires *always* emitting a coherent player entry, never an error object in its place.

---

### `Source/FicsitRemoteMonitoring/Public/Endpoints/World/PlayerLibrary.h`

**Analog:** itself (current declarations, lines 1-17) — likely unchanged; add a `private:`/`static` helper declaration only if the offline-entry JSON assembly is factored into a named static function (planner's discretion) rather than left inline in `getPlayer`.

```cpp
#pragma once

#include "CoreMinimal.h"
#include "RemoteMonitoringLibrary.h"
#include "PlayerLibrary.generated.h"

UCLASS()
class FICSITREMOTEMONITORING_API UPlayerLibrary : public URemoteMonitoringLibrary
{
	GENERATED_BODY()

public:
	static void getPlayer(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray);
	static void getDoggo(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray);
	static void getCreatures(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray);
	static void getHazards(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray);
};
```

---

### `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (subsystem state + event-driven hook declaration)

**Analog (storage pattern):** existing `TMap`/`TSet` subsystem members (lines 180-190):
```cpp
// Array of API endpoints
TArray<FAPIEndpoint> APIEndpoints{};

TMap<FString, TSet<uWS::WebSocket<false, true, FWebSocketUserData>*>> EndpointSubscribers{};

TSet<uWS::WebSocket<false, true, FWebSocketUserData>*> ConnectedClients{};

// Game-thread-owned authoritative (ws -> ClientID) liveness/generation map. ...
TMap<uWS::WebSocket<false, true, FWebSocketUserData>*, int32> ClientGenerations{};
```
New member follows the same "declared inline with `{}` default-init, no accessor boilerplate" convention:
```cpp
// Player display-name cache, keyed by AFGPlayerState::GetUserID() (stable across reconnect).
// Populated on connect via InitPlayerConnectCache(); never evicted (cleared only on server restart).
TMap<FString, FString> PlayerNameCache{};
```

**Analog (hook-installer declaration pattern):** lines 200-202:
```cpp
void InitAPIRegistry();
void InitOutageNotification();
void InitTrainDerailNotification();
```
New declaration follows the same signature shape:
```cpp
void InitPlayerConnectCache();
```

---

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (hook installer definition + `BeginPlay` wiring)

**Analog:** `InitOutageNotification()` (lines 1051-1067) — **syntactically valid precedent, but never called from `BeginPlay`, hence unproven at runtime**:
```cpp
void AFicsitRemoteMonitoring::InitOutageNotification() {
	#if (!WITH_EDITOR)
	{
		auto World = GetWorld();
		SUBSCRIBE_UOBJECT_METHOD_AFTER(UFGPowerCircuitGroup, OnFuseSet, [World](UFGPowerCircuitGroup* PowerGroup)
			{
				AFicsitRemoteMonitoring* FicsitRemoteMonitoring = AFicsitRemoteMonitoring::Get(World);
				TArray<FString> FlavorArray = FicsitRemoteMonitoring->Flavor_Power;


				if (UFGPowerCircuit* PowerCircuit = GetValid(PowerGroup->mCircuits[0])) {
					const int32 CircuitID = PowerCircuit->GetCircuitGroupID();
				}
			});
	}
	#endif
}
```
**Sibling dead-code warning:** `InitTrainDerailNotification()` (lines 1069-1080) is worse — it's commented out AND doesn't compile as written (`FString::(PriTrain->GetTrainName())` is a syntax error). Do not pattern-match its body; only the macro name/shape (`SUBSCRIBE_METHOD_AFTER`) is informative.

**Wiring point — `BeginPlay()`** (lines 61-100), where new `Init*()` calls belong, alongside the existing ones:
```cpp
void AFicsitRemoteMonitoring::BeginPlay()
{
	Super::BeginPlay();

	// Load FRM's API Endpoints
	InitAPIRegistry();
	// ... AuthToken setup ...
	if (UFRMConfigManager::GetConfigOrDefault<bool>(TEXT("uWS.Autostart"), false))
	{
		StartWebSocketServer(true);
	}

	if (UFRMConfigManager::GetConfigOrDefault<bool>(TEXT("Serial.Autostart"), false))
	{
		InitSerialDevice();
	}

	// Register the callback to ensure WebSocket is stopped on crash/exit
	FCoreDelegates::OnExit.AddUObject(this, &AFicsitRemoteMonitoring::StopWebSocketServer);
}
```
`InitOutageNotification()`/`InitTrainDerailNotification()` are declared but genuinely never called anywhere in this file — confirms these are dead/unwired, not a "this is how it's always been called" precedent. `InitPlayerConnectCache()` must be **added** to `BeginPlay()`, not merely defined.

**Include already present** for the hook macro (line 33): `#include "Patching/NativeHookManager.h"` — no new include needed in this file for `SUBSCRIBE_UOBJECT_METHOD_AFTER`.

---

## Shared Patterns

### `IsValid()` null-guard idiom
**Source:** `RemoteMonitoringLibrary.cpp:656/680` (`GetPlayerName`)
**Apply to:** every cast/getter in `getPlayer` — `Cast<AFGCharacterPlayer>`, `GetInventory()`, `GetHealthComponent()`, `GetFGPlayerController()`, `GetPlayerState()`.
```cpp
if (!IsValid(Character)) { return ""; }
```
Generalize to: on null, skip the dependent field(s) and substitute the documented default (0 / false / empty array), never `return`/`continue`-skip the whole player — D-02 requires a **partial but present** entry, not omission.

### Native hook installation (`SUBSCRIBE_UOBJECT_METHOD_AFTER`)
**Source:** `FicsitRemoteMonitoring.cpp:1051-1067` (`InitOutageNotification`, syntax-valid but never exercised at runtime — the only structurally-valid precedent in this repo)
**Apply to:** `InitPlayerConnectCache()`, hooking `AGameModeBase::PostLogin`
**Caveat — must be stated in the plan, not silently inherited:** this is the first time this hook macro family will actually run in production in this codebase. Both existing declared uses (`InitOutageNotification`, `InitTrainDerailNotification`) are dead code never invoked from `BeginPlay`; one of them doesn't even compile. Treat `InitPlayerConnectCache()` as new, unverified integration surface requiring live compile + runtime (real client connect) verification per `build/RUNBOOK.md`, not a "just copy the working pattern" task.

### Subsystem in-memory `TMap` storage
**Source:** `FicsitRemoteMonitoring.h:183-190` (`EndpointSubscribers`, `ConnectedClients`, `ClientGenerations`)
**Apply to:** `PlayerNameCache` member declaration — same inline-`{}`-init convention, same "no getter/setter boilerplate, direct member access from within the subsystem and from `getPlayer` via `AFicsitRemoteMonitoring::Get(WorldContext->GetWorld())`" pattern already used by `getDoggo` (`PlayerLibrary.cpp:52`).

### Actor-dereferencing shared JSON helpers — DO NOT call with null
**Source:** `RemoteMonitoringLibrary.cpp:33-55` (`getActorJSON`), `:510-516` (`CreateBaseJsonObject`), `:215+` (`getActorFeaturesJSON`, not fully read but same-file, same convention — first-line `Actor->` dereference confirmed by RESEARCH.md)
**Apply to:** the offline-entry branch of `getPlayer` — must hand-build a same-shaped `FJsonObject` (see Pattern 3 in RESEARCH.md, corroborated here against the real `CreateBaseJsonObject`/`getActorJSON` bodies) instead of calling these helpers with a null/placeholder actor.

## No Analog Found

| File | Role | Data Flow | Reason |
|------|------|-----------|--------|
| Offline-entry JSON assembly (new code inside `getPlayer`, no separate file) | data transform | transform (hand-built JSON) | No existing code path in this repo builds a player-shaped JSON object without a live `AActor*` — every base-object helper (`CreateBaseJsonObject`, `getActorJSON`, `getActorFeaturesJSON`) assumes one. Must be assembled field-by-field per RESEARCH.md Pattern 3, matching `getPlayer`'s live-branch field names/types exactly. |

## Metadata

**Analog search scope:** `Source/FicsitRemoteMonitoring/Private/Endpoints/World/`, `Source/FicsitRemoteMonitoring/Public/Endpoints/World/`, `Source/FicsitRemoteMonitoring/Private/RemoteMonitoringLibrary.cpp`, `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`, `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`, `Source/FicsitRemoteMonitoring/Private/Libraries/Notifications.cpp` (checked, not separately excerpted — same dead-hook pattern as `InitTrainDerailNotification`, no additional signal)
**Files scanned:** 7
**Pattern extraction date:** 2026-07-17
