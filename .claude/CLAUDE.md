<!-- GSD:project-start source:PROJECT.md -->

## Project

**FicsitRemoteMonitoring**

An Unreal Engine 5 plugin for the Satisfactory dedicated server that exposes an HTTP/WebSocket API for remote monitoring and control of game state. External tools — a bundled web UI, Arduino integrations, custom dashboards — connect to this API to read factory, world, and player data in real time.

**Core Value:** The remote API must return accurate, real-time game state without crashing or corrupting the server — reliability of the monitoring channel matters more than feature breadth.

### Constraints

- **Tech stack**: C++20, Unreal Engine 5, uWebSockets (vendored third-party library) — changes must stay within the existing architecture, no new external dependencies
- **Compatibility**: Satisfactory Mod Loader (SML) `^3.12.0` dependency — avoid breaking changes against this constraint
- **Testing**: No automated test framework exists — new code should favor null-safety and defensive checks over relying on test coverage to catch regressions

<!-- GSD:project-end -->

<!-- GSD:stack-start source:codebase/STACK.md -->

## Technology Stack

## Languages

- C++ 20 - Unreal Engine plugin modules (client and server-side gameplay code)
- TypeScript/JavaScript - Web UI (Next.js, separate repository)
- AsciiDoc - Documentation source for Antora

## Runtime

- Unreal Engine 5 (specifically version 491125 and later as per `FicsitRemoteMonitoring.uplugin`)
- Satisfactory game engine (built on UE5)
- Node.js 18+ - Documentation build pipeline
- npm - For documentation generation and web UI dependencies
- Unreal Build Tool - C++ module compilation
- Lockfile: Not present in this repo (web UI source is external)

## Frameworks

- Satisfactory Mod Loader (SML) ^3.12.0 - Required plugin dependency
- Unreal Engine 5 - Game engine framework
- uWebSockets - HTTP/WebSocket server for remote API (`Source/ThirdParty/uWebSockets/`)
- None detected in codebase (compile-time validation only)
- Unreal Automation Tool (RunUAT) - Plugin packaging and compilation
- MSBuild - Windows C++ compilation
- Antora 2.3.4 - Documentation site generator

## Key Dependencies

- SML (Satisfactory Mod Loader) - Provides mod framework and access to Satisfactory game APIs
- uWebSockets - Lightweight WebSocket/HTTP server library (vendored in `Source/ThirdParty/`)
- uv (libuv) 1.x - Async I/O library for uWebSockets
- zlib - Compression library for WebSocket frames
- Unreal Engine core modules: Core, CoreUObject, Engine, Json, JsonUtilities, HTTP, HTTPServer
- Chaos - Physics engine module (for vehicle and elevator data)
- ChaosVehicles, ChaosVehiclesCore, ChaosSolverEngine - Vehicle physics
- FactoryGame - Satisfactory game API module
- FactoryDedicatedServer - Server-specific functionality for dedicated servers
- @antora/cli 2.3.4 - CLI for building Antora documentation
- @antora/site-generator-default 2.3.4 - Default Antora site generator
- local-web-server 4.2.1 - Development server for documentation

## Configuration

- Configuration manager: `UFRMConfigManager` - File-based configuration system
- Default config location: Game's user settings directory (platform-dependent)
- Configuration keys: See `FicsitRemoteMonitoring.cpp` for `uWS.*` keys
- `.uplugin` file: `FicsitRemoteMonitoring.uplugin` - Plugin manifest and metadata
- Build configuration: `Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs` - UE module rules
- Build configuration: `Source/FicsitRemoteMonitoringServer/FicsitRemoteMonitoringServer.build.cs` - Server module rules
- Antora configuration: `docs/antora-playbook.yml` - Documentation build configuration

## Platform Requirements

- Windows: Visual Studio 2019+ (for MSBuild)
- Linux: GCC 11+ (for server builds)
- Unreal Engine 5 source or binary installation
- Satisfactory Mod Loader project setup
- Satisfactory dedicated server (Windows Server or Linux)
- Port 8080 (HTTP/WebSocket, configurable via `uWS.Port`)
- RS232/Serial port (optional, for Arduino integration)

## Platform Support

- Windows (via Satisfactory game client)
- Linux (partial support, limited to server mode)
- Windows Server
- Linux Server (community servers)

## Third-Party Libraries (Vendored)

- uWebSockets - Complete HTTP and WebSocket server implementation
- libuv (`lib/libuv.a`, `lib/uv.lib`) - Async I/O and threading
- zlib (`lib/libz.a`, `lib/zlib.lib`) - Data compression
- Pre-built binaries for Win64 and Linux platforms included

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

## Naming Patterns

- Header files: `PascalCase.h` (e.g., `FicsitRemoteMonitoring.h`, `FRM_Controller.h`)
- Implementation files: `PascalCase.cpp` matching header name
- Generated files: `Name.generated.h` suffix for Unreal reflection metadata
- Actor classes: `A` prefix (e.g., `AFicsitRemoteMonitoring`, `AFicsitRemoteMonitoringServer`)
- UObject/Component classes: `U` prefix (e.g., `UFRM_Controller`, `UTrains`, `UFRMValidation`)
- Structures: `F` prefix (e.g., `FRequestData`, `FAPIEndpoint`, `FWebSocketUserData`)
- Enumerations: `E` prefix (e.g., `EInterfaceType`, `EHttpServerResponseCodes`)
- Boolean member variables: `b` prefix (e.g., `bShouldStop`, `bIsAuthorized`, `bRequiresAuthentication`)
- Pointers to UObjects: Standard naming without pointer indicator prefix
- Unreal Engine lifecycle methods: PascalCase (e.g., `BeginPlay()`, `EndPlay()`, `StartupModule()`)
- Custom API endpoint methods: camelCase (e.g., `getTrains()`, `getTrainStation()`, `getPowerConsumption()`)
- Helper/utility methods: PascalCase or camelCase depending on context
- Example: `AFicsitRemoteMonitoring::Get()`, `UFRM_Controller::Handler_Frm()`, `URemoteMonitoringLibrary::getActorJSON()`
- Local variables: camelCase (e.g., `CurrentStop`, `TrainStation`, `ErrorCode`)
- Member variables: camelCase with `b` prefix for booleans (e.g., `AuthenticationToken`, `bHasRunningPushDataLoop`)
- Constants/Config parameters: Uppercase or descriptor case as needed
- Out parameters: Prefix with `Out` (e.g., `OutJsonArray`, `OutReason`, `OutFileResponse`)
- Format: `Log` + PascalCase (e.g., `LogHttpServer`, `LogWSServer`, `LogFRMAPI`, `LogFRMNotification`)
- Declared in `FicsitRemoteMonitoringModule.h` using `DECLARE_LOG_CATEGORY_EXTERN`
- Available categories: `LogHttpServer`, `LogWSServer`, `LogArduino`, `LogFRMAPI`, `LogFRMNotification`, `LogFRMDebug`, `LogWebSocketServer`

## Code Style

- Unreal Engine standard formatting conventions
- Curly braces on same line for class/function declarations
- Indentation: Tabs (Unreal Engine default)
- Line endings: Not strictly enforced in codebase
- C++20 (`CppStandard = CppStandardVersion.Cpp20` in `FicsitRemoteMonitoring.build.cs`)
- Includes are wrapped with `#pragma once`
- Third-party includes wrapped in `THIRD_PARTY_INCLUDES_START` and `THIRD_PARTY_INCLUDES_END` macros
- No ESLint or Clang-Tidy configuration detected
- Relies on Unreal Engine's Visual Studio integration for code analysis
- No automated formatting tools configured (no .clang-format or similar)

## Import Organization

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

- No custom path aliases configured
- Relative includes used for local plugin modules (e.g., `#include "../../FicsitRemoteMonitoring/..."`)

## Error Handling

- **Out Parameters**: Functions return success/error status through `bool& bSuccess` and `int32& ErrorCode` parameters
- **HTTP Error Codes**: Standard HTTP status codes (200, 401, 404, 405, 500) passed through `ErrorCode` parameter
- **Null Checks**: Use `IsValid()` macro for UObject pointers, explicit `nullptr` checks for other pointers
- **JSON Error Objects**: Errors serialized as JSON objects with `"error"` field
- **HTTP Response Errors**: `FFGServerErrorResponse::Error()` static methods for server API errors
- Early return pattern: Validate inputs immediately and return error if validation fails
- No exception handling for business logic (exceptions disabled by default in Unreal plugins)
- Async operations check return futures for validity before use

## Logging

- Use `UE_LOG(CategoryName, Verbosity, Format, Args...)` for traditional format strings
- Use `UE_LOGFMT(CategoryName, Verbosity, "Format string", NamedArgs...)` for named parameter logging
- Verbosity levels used: `Log` (info), `Warning`, `Error` (not seen, uses error codes instead)
- Debug logs: Commented out with `//` prefix, left in code for future debugging
- Provide actionable context (e.g., what failed and why)
- Include relevant object/actor names and IDs when debugging state issues
- Format: Capitalize first letter, use descriptive verbs

## Comments

- Complex business logic that isn't immediately obvious from code (e.g., WebSocket multimaster handling in `Trains.cpp` lines 39-43)
- Important assumptions or preconditions (e.g., "If this does not build, add `friend class` in FGServerAPIManager.h" from `FRM_Controller.cpp` line 28)
- Workarounds or known limitations (e.g., "uWebSockets does not automatically handle HTTP connection closing" from `FRM_Request.cpp` line 29-30)
- TODO/FIXME notes for future work
- Not used in this C++ codebase
- Instead, Unreal Engine reflection metadata is used via UPROPERTY/UFUNCTION macros with metadata tags
- Example: `UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = "Request Data")` declares properties visible in editor
- Macros like `UCLASS()`, `USTRUCT()`, `UPROPERTY()`, `UFUNCTION()` provide type information and editor/blueprint visibility

## Function Design

- Generally keep functions under 50 lines for readability
- Larger functions (100+ lines like `getTrains()` in `Trains.cpp`) are justified when they're data-gathering operations
- Complex logic broken into helper methods
- Limit to 4-5 primary parameters per function
- Use structs/objects for related parameters (e.g., `FRequestData` bundles query params, authorization, method, body)
- Out parameters passed by reference for multiple returns (e.g., `OutJsonArray`, `OutFileResponse`)
- Example pattern: `void getTrains(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray)`
- Primary logic: Return data through `TArray<TSharedPtr<FJsonValue>>& OutJsonArray` out parameter
- Status: Return through `bool& bSuccess` and `int32& ErrorCode` parameters
- Simple utilities: Return values directly (e.g., `IsValid()`, division helpers return calculated values)

## Module Design

- Use `FICSITREMOTEMONITORING_API` macro on public classes/functions for visibility in other modules
- Examples: `class FICSITREMOTEMONITORING_API AFicsitRemoteMonitoring`, `class FICSITREMOTEMONITORINGSERVER_API UFRM_Controller`
- Defined in module build configuration
- No barrel file pattern observed
- Includes are direct to specific headers
- **Public directory** (`Source/FicsitRemoteMonitoring/Public/`): Headers for external module consumption
- **Private directory** (`Source/FicsitRemoteMonitoring/Private/`): Implementation files
- **Subdirectories by feature**: `Endpoints/Travel/`, `Endpoints/Factory/`, `Endpoints/World/`, `Libraries/`, `Commands/`, `RemoteCallObjects/`

## Unreal Engine Specific Conventions

- All public classes use `UCLASS()`, `USTRUCT()`, `UENUM()` macros for Unreal reflection
- Blueprint-exposed functions use `UFUNCTION(BlueprintCallable, Category = "...")` 
- Properties use `UPROPERTY()` with visibility/editability metadata
- Every `.h` file with reflection includes corresponding `.generated.h` at end
- Generated code handled by Unreal Header Tool
- Smart pointers: `TSharedPtr<>`, `TSharedRef<>` for shared ownership
- Raw UObject pointers: Allowed (Unreal manages lifecycle)
- Output parameters use references for efficiency
- Example: `TArray<TSharedPtr<FJsonValue>>& OutJsonArray`

<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

## System Overview

```text

```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| `AFicsitRemoteMonitoring` | Main subsystem: API endpoint registration, WebSocket server lifecycle, request routing, client connection tracking | `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` |
| `URemoteMonitoringLibrary` | Utility base class: JSON serialization, data transformation, safe math operations | `Source/FicsitRemoteMonitoring/Public/RemoteMonitoringLibrary.h` |
| `UPower` | Factory power system endpoints: generators, power circuits, switches, cables | `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/Power.h` |
| `ULogistics` | Factory logistics: conveyors, pipes, item transport | `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/Logistics.h` |
| `USupport` | Factory support: buildings, power info, productivity | `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/Support.h` |
| `UFactoryLibrary` | Factory library endpoints | `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/FactoryLibrary.h` |
| `UTrains` | Travel: train networks, routes, status | `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Trains.h` |
| `UDrones` | Travel: drone networks, logistics | `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Drones.h` |
| `UVehicles` | Travel: vehicles and transportation | `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Vehicles.h` |
| `UHypertubes` | Travel: hypertube transit networks | `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Hypertubes.h` |
| `UInventory` | World inventory access and queries | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Inventory.h` |
| `UResearch` | World research trees and unlocks | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Research.h` |
| `USession` | World: game session, players, save state | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Session.h` |
| `UEvents` | World event notifications | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Events.h` |
| `UResources` | World: resource nodes and deposits | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Resources.h` |
| `UPlayerLibrary` | World: player characters and inventory | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/PlayerLibrary.h` |
| `UCommunication` | World: intercoms and messaging | `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Communication.h` |
| `ANotifications` | Subsystem for event-triggered webhooks and notifications | `Source/FicsitRemoteMonitoring/Public/Libraries/Notifications.h` |
| `UFRMConfigManager` | Configuration management (API tokens, settings) | `Source/FicsitRemoteMonitoring/Public/Libraries/FRMConfigManager.h` |
| `UFRMBPLibrary` | Blueprint utilities (array sorting) | `Source/FicsitRemoteMonitoring/Public/FRMBPLibrary.h` |
| `UFicsitRemoteMonitoringRCO` | Multiplayer RPC calls to start/stop servers | `Source/FicsitRemoteMonitoring/Public/RemoteCallObjects/FicsitRemoteMonitoringRCO.h` |
| `FFicsitRemoteMonitoringModule` | Engine module initialization | `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoringModule.h` |

## Pattern Overview

- **Endpoint Registration Pattern**: Endpoints register themselves with the main `AFicsitRemoteMonitoring` subsystem via `RegisterEndpoint(FAPIEndpoint)` with callback function pointers
- **Functional Endpoints**: Each endpoint is implemented as a static function on a library class (e.g., `UPower::getPower(...)`)
- **Dual Interface Support**: Endpoints accessible via HTTP GET/POST and WebSocket push subscriptions
- **JSON-First Serialization**: All game data converted to `TArray<TSharedPtr<FJsonValue>>` for transport
- **Late Binding via Function Pointers**: Endpoint logic bound at registration time via `typedef void (*FEndpointFunction)(...)`
- **Request/Response Decoupling**: Requests carry metadata (`FRequestData`), endpoints return JSON arrays
- **Thread-Safe Subsystem Pattern**: `AFicsitRemoteMonitoring` extends `AModSubsystem` for automatic lifecycle management
- **Event-Driven Notifications**: `ANotifications` subsystem for async event delivery (outages, derailments, research completions)

## Layers

- Purpose: Accept incoming HTTP/WebSocket requests, validate authentication, route to endpoints
- Location: `AFicsitRemoteMonitoring::HandleApiRequest()` and `AFicsitRemoteMonitoring::OnMessageReceived()`
- Contains: Request parsing, authentication checks, error response building
- Depends on: uWebSockets library, FRM_RequestData
- Used by: Web clients, external tools
- Purpose: Implement domain-specific game data queries and mutations
- Location: `Source/FicsitRemoteMonitoring/Private/Endpoints/*`
- Contains: Factory, Travel, and World endpoint libraries (3 categories, 15 endpoints total)
- Depends on: Satisfactory game API, RemoteMonitoringLibrary utilities
- Used by: API request handler
- Purpose: Convert game objects to JSON, serialize inventory, safe math
- Location: `URemoteMonitoringLibrary` and utilities
- Contains: `getActorJSON()`, `CreateBuildableBaseJsonObject()`, `GetInventoryJSON()`, `ConvertVectorToFJsonObject()`
- Depends on: FJsonObject/FJsonValue, Satisfactory data types
- Used by: Endpoints
- Purpose: Query Satisfactory subsystems for game state
- Location: Satisfactory game code (not in this plugin)
- Contains: `AFGBuildableSubsystem`, `AFGCircuitSubsystem`, `AFGRailroadSubsystem`, etc.
- Depends on: Satisfactory game implementation
- Used by: Endpoints

## Data Flow

### Primary Request Path (HTTP GET to JSON Response)

### WebSocket Push Data Flow (Subscriptions)

### Mutation Flow (HTTP POST / WebSocket RPC)

### Notification / Event Flow

- **Client tracking**: `TSet<uWS::WebSocket<...>*> ConnectedClients` - tracks all connected clients
- **Subscription tracking**: `TMap<FString, TSet<uWS::WebSocket<...>*>> EndpointSubscribers` - maps endpoint names to subscribed clients
- **Endpoint registry**: `TArray<FAPIEndpoint> APIEndpoints` - all available endpoints
- **Authentication**: `FString AuthenticationToken` - per-game authentication token (optional)
- **Server state**: `bool bShouldStop` and `TFuture<void> WebServer` - lifecycle management

## Key Abstractions

- Purpose: Represents an API endpoint with metadata (name, HTTP method, auth requirement, game-thread requirement)
- Examples: `FAPIEndpoint("GET", "factory/power", UPower::getPower)` returns all power circuits
- Pattern: Builder pattern with `RequiresAuthentication()`, `RequiresGameThread()`, `UseFirstObject()` chainable methods
- Purpose: Encapsulates a single API request (query params, HTTP method, body, interface type)
- Examples: Query param parsing for filtering (e.g., `/api/trains?filter=idle` → `RequestData.QueryParams["filter"] = "idle"`)
- Pattern: Data structure passed to all endpoint functions
- Purpose: Tracks per-client subscription state
- Fields: `SubscribedEndpoints` (string list), `Client[]` (WebSocket pointers array)
- Pattern: One entry per unique client IP/port
- Purpose: Per-connection metadata on uWebSockets
- Fields: `ClientID`, `ClientName`
- Pattern: Embedded in uWebSockets template to track custom data per connection
- Purpose: Untyped callback for endpoint handlers
- Signature: `void (*FEndpointFunction)(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray)`
- Pattern: Late binding of endpoint logic via function pointers

## Entry Points

- Location: `FFicsitRemoteMonitoringModule::StartupModule()` (`Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoringModule.cpp`)
- Triggers: Unreal Engine module system on game load
- Responsibilities: Declare log categories; actual server startup happens in `BeginPlay()`
- Location: `AFicsitRemoteMonitoring::BeginPlay()` (`Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`)
- Triggers: When the subsystem is spawned in the world (game starts)
- Responsibilities: Initialize endpoint registry, start WebSocket server, start push data loop
- Location: `AFRMCommand::RemoteMonitoringCommand()` (`Source/FicsitRemoteMonitoring/Private/Commands/multi.cpp`)
- Triggers: Player types `/frm` in-game chat
- Responsibilities: Debug endpoints, start/stop servers, configure plugin
- Usage examples:
- Location: `UFicsitRemoteMonitoringRCO::Server_StartWebSocketServer()` (`Source/FicsitRemoteMonitoringServer/Public/FRM_Controller.h`)
- Triggers: Called from client, executed on server
- Responsibilities: Replicated startup of server components in multiplayer

## Architectural Constraints

- **Threading:** Single-threaded game thread for Satisfactory queries. uWebSockets runs in a background `TFuture<void>` thread. Data passed to endpoints must be queried from game thread context via `WorldContext->GetWorld()`.
- **Global state:** Singleton `AFicsitRemoteMonitoring` per world (accessed via `Get(world)`). Game token stored in `FString AuthenticationToken`. Endpoint registry is mutable during startup (`APIEndpoints` array).
- **Circular imports:** Minimal; headers in `Public/` are carefully ordered. `FicsitRemoteMonitoring.h` includes endpoint headers but endpoints only forward-declare `FRequestData`.
- **WebSocket connection limit:** Tracked implicitly in `ConnectedClients` set; no hard limit enforced (scales to memory).
- **Synchronous JSON building:** All endpoints build JSON synchronously on the game thread; large responses (hundreds of objects) may cause frame hitches.
- **No async endpoint execution:** Endpoints must complete within one call; long operations (e.g., deep world traversal) block the game thread.
- **Request body size:** Limited by uWebSockets' internal buffer (default 16KB); large mutation requests must split into multiple calls.

## Anti-Patterns

### Blocking Game Thread for External I/O

### Inline Complex Queries Without Helpers

### Unvalidated Query Parameters

### Mixing Data Access and Serialization

## Error Handling

- **Missing Authorization:** If `bRequiresAuthentication && !RequestData.bIsAuthorized`, respond with JSON `{"error": "Unauthorized"}` and HTTP 401.
- **Invalid Endpoint:** If endpoint name not in registry, return JSON `{"error": "Endpoint not found: <name>"}`.
- **Endpoint Logic Errors:** Endpoints append error JSON via `AddErrorJson(OutJsonArray, "description")` helper. Example in `Power.cpp`: if switch not found, append `{"error": "Switch ID 5 not found"}`.
- **Request Parse Errors:** `UFRM_RequestLibrary::SendErrorMessage()` used to return HTTP error with text message.
- **Game State Errors:** If subsystem lookup returns nullptr (world is shutting down), endpoint returns empty array or error JSON rather than crashing.
- `LogFRMAPI` - API request/response flow
- `LogWSServer` - WebSocket connection events
- `LogHttpServer` - HTTP server lifecycle
- `LogFRMDebug` - Debug output from `/frm debug` commands

## Cross-Cutting Concerns

<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
