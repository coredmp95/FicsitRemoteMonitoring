# Coding Conventions

**Analysis Date:** 2026-07-15

## Naming Patterns

**Files:**
- Header files: `PascalCase.h` (e.g., `FicsitRemoteMonitoring.h`, `FRM_Controller.h`)
- Implementation files: `PascalCase.cpp` matching header name
- Generated files: `Name.generated.h` suffix for Unreal reflection metadata

**Classes and Structures:**
- Actor classes: `A` prefix (e.g., `AFicsitRemoteMonitoring`, `AFicsitRemoteMonitoringServer`)
- UObject/Component classes: `U` prefix (e.g., `UFRM_Controller`, `UTrains`, `UFRMValidation`)
- Structures: `F` prefix (e.g., `FRequestData`, `FAPIEndpoint`, `FWebSocketUserData`)
- Enumerations: `E` prefix (e.g., `EInterfaceType`, `EHttpServerResponseCodes`)
- Boolean member variables: `b` prefix (e.g., `bShouldStop`, `bIsAuthorized`, `bRequiresAuthentication`)
- Pointers to UObjects: Standard naming without pointer indicator prefix

**Functions:**
- Unreal Engine lifecycle methods: PascalCase (e.g., `BeginPlay()`, `EndPlay()`, `StartupModule()`)
- Custom API endpoint methods: camelCase (e.g., `getTrains()`, `getTrainStation()`, `getPowerConsumption()`)
- Helper/utility methods: PascalCase or camelCase depending on context
- Example: `AFicsitRemoteMonitoring::Get()`, `UFRM_Controller::Handler_Frm()`, `URemoteMonitoringLibrary::getActorJSON()`

**Variables:**
- Local variables: camelCase (e.g., `CurrentStop`, `TrainStation`, `ErrorCode`)
- Member variables: camelCase with `b` prefix for booleans (e.g., `AuthenticationToken`, `bHasRunningPushDataLoop`)
- Constants/Config parameters: Uppercase or descriptor case as needed
- Out parameters: Prefix with `Out` (e.g., `OutJsonArray`, `OutReason`, `OutFileResponse`)

**Logging Categories:**
- Format: `Log` + PascalCase (e.g., `LogHttpServer`, `LogWSServer`, `LogFRMAPI`, `LogFRMNotification`)
- Declared in `FicsitRemoteMonitoringModule.h` using `DECLARE_LOG_CATEGORY_EXTERN`
- Available categories: `LogHttpServer`, `LogWSServer`, `LogArduino`, `LogFRMAPI`, `LogFRMNotification`, `LogFRMDebug`, `LogWebSocketServer`

## Code Style

**Formatting:**
- Unreal Engine standard formatting conventions
- Curly braces on same line for class/function declarations
- Indentation: Tabs (Unreal Engine default)
- Line endings: Not strictly enforced in codebase

**Language Standard:**
- C++20 (`CppStandard = CppStandardVersion.Cpp20` in `FicsitRemoteMonitoring.build.cs`)
- Includes are wrapped with `#pragma once`
- Third-party includes wrapped in `THIRD_PARTY_INCLUDES_START` and `THIRD_PARTY_INCLUDES_END` macros

**Linting/Code Analysis:**
- No ESLint or Clang-Tidy configuration detected
- Relies on Unreal Engine's Visual Studio integration for code analysis
- No automated formatting tools configured (no .clang-format or similar)

## Import Organization

**Order:**
1. `#pragma once` at top of header files
2. Standard library includes (e.g., `#include <sstream>`)
3. Unreal Engine Core includes (e.g., `#include "CoreMinimal.h"`, `#include "Modules/ModuleManager.h"`)
4. Framework-specific includes (e.g., `#include "Engine/GameInstance.h"`, `#include "Async/Async.h"`)
5. Plugin-specific includes (e.g., `#include "FactoryGame/..."`  from the Satisfactory mod framework)
6. Third-party includes wrapped in `THIRD_PARTY_INCLUDES_START`/`THIRD_PARTY_INCLUDES_END` (e.g., uWebSockets)
7. Generated reflection includes (e.g., `#include "FicsitRemoteMonitoring.generated.h"`)

**Example from `FRM_Controller.cpp` (lines 1-20):**
```cpp
#include "FRM_Controller.h"

#include "../../FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h"
#include "../../FicsitRemoteMonitoring/Public/FRM_RequestData.h"
#include "FicsitRemoteMonitoringServerModule.h"
#include "FactoryDedicatedServer/Public/Controller/FGServerSaveGameController.h"
#include "../../FicsitRemoteMonitoring/Public/FRM_Request.h"
#include "HttpServerConstants.h"
#include "Logging/StructuredLog.h"
#include "Networking/FGServerAPIDataTypes.h"
#include "Server/HTTPSharedDataTypes.h"
```

**Path Aliases:**
- No custom path aliases configured
- Relative includes used for local plugin modules (e.g., `#include "../../FicsitRemoteMonitoring/..."`)

## Error Handling

**Patterns:**
- **Out Parameters**: Functions return success/error status through `bool& bSuccess` and `int32& ErrorCode` parameters
  - Example: `HandleEndpoint(FString InEndpoint, FRequestData RequestData, bool& bSuccess, int32& ErrorCode, FString& Out_Data, EInterfaceType Interface)`
- **HTTP Error Codes**: Standard HTTP status codes (200, 401, 404, 405, 500) passed through `ErrorCode` parameter
- **Null Checks**: Use `IsValid()` macro for UObject pointers, explicit `nullptr` checks for other pointers
  - Example: `if (IsValid(TimeTable))` from `Trains.cpp` line 60
  - Example: `if (World == nullptr) return;` from `FicsitRemoteMonitoringServer.cpp` line 21
- **JSON Error Objects**: Errors serialized as JSON objects with `"error"` field
  - Helper function: `UFRM_RequestLibrary::GenerateError(const FString& Message)` (`FRM_Request.cpp` line 37-42)
  - Pattern: `{"error": "error_code", "message": "Human readable message"}`
- **HTTP Response Errors**: `FFGServerErrorResponse::Error()` static methods for server API errors
  - Example: `return FFGServerErrorResponse::Error("missing_parameter", "Parameter 'endpoint' was not found.");` from `FRM_Controller.cpp` line 35

**Error Recovery:**
- Early return pattern: Validate inputs immediately and return error if validation fails
- No exception handling for business logic (exceptions disabled by default in Unreal plugins)
- Async operations check return futures for validity before use
  - Example: `if (WebServer.IsValid())` from `FicsitRemoteMonitoring.cpp` line 134

## Logging

**Framework:** Unreal Engine's native logging system (UE_LOG, UE_LOGFMT macros)

**Patterns:**
- Use `UE_LOG(CategoryName, Verbosity, Format, Args...)` for traditional format strings
  - Example: `UE_LOG(LogTemp, Warning, TEXT("Failed to apply setting"));` from `FicsitRemoteMonitoring.cpp` line 77
- Use `UE_LOGFMT(CategoryName, Verbosity, "Format string", NamedArgs...)` for named parameter logging
  - Example: `UE_LOGFMT(LogFRMServerAPI, Log, "API Not Found: {Endpoint}", Endpoint);` from `FRM_Controller.cpp` line 76
- Verbosity levels used: `Log` (info), `Warning`, `Error` (not seen, uses error codes instead)
- Debug logs: Commented out with `//` prefix, left in code for future debugging
  - Example: `// UE_LOGFMT(LogHttpServer, Log, "DEBUG: AuthToken - {AuthToken}", *AuthToken);` from `FicsitRemoteMonitoring.cpp` line 71

**Log Messages:**
- Provide actionable context (e.g., what failed and why)
- Include relevant object/actor names and IDs when debugging state issues
- Format: Capitalize first letter, use descriptive verbs

## Comments

**When to Comment:**
- Complex business logic that isn't immediately obvious from code (e.g., WebSocket multimaster handling in `Trains.cpp` lines 39-43)
- Important assumptions or preconditions (e.g., "If this does not build, add `friend class` in FGServerAPIManager.h" from `FRM_Controller.cpp` line 28)
- Workarounds or known limitations (e.g., "uWebSockets does not automatically handle HTTP connection closing" from `FRM_Request.cpp` line 29-30)
- TODO/FIXME notes for future work

**JSDoc/TSDoc:**
- Not used in this C++ codebase
- Instead, Unreal Engine reflection metadata is used via UPROPERTY/UFUNCTION macros with metadata tags
- Example: `UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = "Request Data")` declares properties visible in editor

**Macro Documentation:**
- Macros like `UCLASS()`, `USTRUCT()`, `UPROPERTY()`, `UFUNCTION()` provide type information and editor/blueprint visibility

## Function Design

**Size:** 
- Generally keep functions under 50 lines for readability
- Larger functions (100+ lines like `getTrains()` in `Trains.cpp`) are justified when they're data-gathering operations
- Complex logic broken into helper methods

**Parameters:** 
- Limit to 4-5 primary parameters per function
- Use structs/objects for related parameters (e.g., `FRequestData` bundles query params, authorization, method, body)
- Out parameters passed by reference for multiple returns (e.g., `OutJsonArray`, `OutFileResponse`)
- Example pattern: `void getTrains(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray)`

**Return Values:** 
- Primary logic: Return data through `TArray<TSharedPtr<FJsonValue>>& OutJsonArray` out parameter
- Status: Return through `bool& bSuccess` and `int32& ErrorCode` parameters
- Simple utilities: Return values directly (e.g., `IsValid()`, division helpers return calculated values)

## Module Design

**Exports:** 
- Use `FICSITREMOTEMONITORING_API` macro on public classes/functions for visibility in other modules
- Examples: `class FICSITREMOTEMONITORING_API AFicsitRemoteMonitoring`, `class FICSITREMOTEMONITORINGSERVER_API UFRM_Controller`
- Defined in module build configuration

**Barrel Files:** 
- No barrel file pattern observed
- Includes are direct to specific headers

**Organization:**
- **Public directory** (`Source/FicsitRemoteMonitoring/Public/`): Headers for external module consumption
- **Private directory** (`Source/FicsitRemoteMonitoring/Private/`): Implementation files
- **Subdirectories by feature**: `Endpoints/Travel/`, `Endpoints/Factory/`, `Endpoints/World/`, `Libraries/`, `Commands/`, `RemoteCallObjects/`

## Unreal Engine Specific Conventions

**Reflection Metadata:**
- All public classes use `UCLASS()`, `USTRUCT()`, `UENUM()` macros for Unreal reflection
- Blueprint-exposed functions use `UFUNCTION(BlueprintCallable, Category = "...")` 
- Properties use `UPROPERTY()` with visibility/editability metadata

**Generated Code:**
- Every `.h` file with reflection includes corresponding `.generated.h` at end
- Generated code handled by Unreal Header Tool

**Pointers and References:**
- Smart pointers: `TSharedPtr<>`, `TSharedRef<>` for shared ownership
- Raw UObject pointers: Allowed (Unreal manages lifecycle)
- Output parameters use references for efficiency
- Example: `TArray<TSharedPtr<FJsonValue>>& OutJsonArray`

---

*Convention analysis: 2026-07-15*
