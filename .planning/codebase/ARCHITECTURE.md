<!-- refreshed: 2026-07-15 -->
# Architecture

**Analysis Date:** 2026-07-15

## System Overview

This is an Unreal Engine plugin (v1.5.2) for the Satisfactory game that provides remote monitoring and control of game state via HTTP/WebSocket APIs. The plugin spans two modules: a runtime client module and a server-only module.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                     Web & Socket Clients (UI/External)                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Browser (www/) | Custom HTTP Clients | External Integrations  │   │
│  └────────────────────────────────────┬──────────────────────────┘   │
└──────────────────────────────────────┼──────────────────────────────┘
                                       │
                    HTTP/WebSocket over uWebSockets
                                       │
        ┌──────────────────────────────┴──────────────────────────────┐
        │                                                               │
┌───────▼────────────────────────────────────────────────────────────┐
│            AFicsitRemoteMonitoring (Main ModSubsystem)              │
│        `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`│
├────────────────────────────────────────────────────────────────────┤
│  • WebSocket Server Management (uWebSockets)                       │
│  • Endpoint Registry (TArray<FAPIEndpoint>)                        │
│  • Request Routing & Authentication                               │
│  • Client Connection Management                                    │
└───────┬────────────────────────────────────────────────────────────┘
        │
        │  Routes requests to domain-specific endpoints
        │
        ├─────────────────────────────────────────────────────────────┐
        │                                                               │
┌───────▼────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  Factory Endpoints  │  │ Travel Endpoints  │  │ World Endpoints  │   │
├────────────────────┤  ├──────────────────┤  ├──────────────────┤   │
│ • Power.cpp         │  │ • Trains.cpp      │  │ • Inventory.cpp  │   │
│ • Logistics.cpp     │  │ • Drones.cpp      │  │ • Research.cpp   │   │
│ • Support.cpp       │  │ • Vehicles.cpp    │  │ • Session.cpp    │   │
│ • FactoryLibrary.cpp│  │ • Hypertubes.cpp  │  │ • Events.cpp     │   │
│                     │  │                   │  │ • Resources.cpp  │   │
│ Location:          │  │ Location:         │  │ • PlayerLibrary..│   │
│ Private/Endpoints/ │  │ Private/Endpoints/│  │ Private/Endpoints│   │
└────────┬───────────┘  └────────┬──────────┘  └────────┬──────────┘   │
         │                       │                      │              │
         └───────────────────────┼──────────────────────┘              │
                                 │                                     │
┌────────────────────────────────▼──────────────────────────────────┐  │
│         URemoteMonitoringLibrary (Base Library Class)             │  │
│     `Public/RemoteMonitoringLibrary.h`                           │  │
├───────────────────────────────────────────────────────────────────┤  │
│ JSON Conversion Utilities:                                        │  │
│  • getActorJSON() / CreateBuildableBaseJsonObject()             │  │
│  • GetInventoryJSON() / GetItemValueObject()                    │  │
│  • ConvertVectorToFJsonObject() / GetResourceNodeJSON()         │  │
│                                                                   │  │
│ Data Access Patterns:                                            │  │
│  • SafeDivide_Float/Double() - Safe mathematical operations     │  │
│  • CreateBaseJsonObject() - Standardized object wrapping        │  │
│  • GetGroupedInventoryItems() - Inventory aggregation           │  │
└───────────────────────────────────────────────────────────────────┘  │
                                 │                                     │
                                 ▼                                     │
                    ┌────────────────────────┐                        │
                    │  Satisfactory Game API  │                        │
                    │  (Unreal Subsystems &   │                        │
                    │   Game World Queries)   │                        │
                    │                        │                        │
                    │ • AFGBuildableSubsystem│                        │
                    │ • AFGCircuitSubsystem  │                        │
                    │ • AFGInventoryLibrary  │                        │
                    │ • AFGRailroadSubsystem│                        │
                    └────────────────────────┘                        │
                                                                       │
┌──────────────────────────────────────────────────────────────────┐  │
│              Supporting Infrastructure                            │  │
├──────────────────────────────────────────────────────────────────┤  │
│                                                                   │  │
│ Configuration (Libraries/FRMConfigManager.h):                    │  │
│  • Load/save plugin configuration                               │  │
│  • Manage authentication tokens                                 │  │
│                                                                   │  │
│ Validation (Libraries/Validation.h):                            │  │
│  • Input validation for API requests                            │  │
│  • Query parameter parsing                                      │  │
│                                                                   │  │
│ Notifications (Libraries/Notifications.h):                      │  │
│  • ANotifications subsystem for event notifications            │  │
│  • Webhook delivery on events (power, trains, etc.)           │  │
│  • Flavor text randomization for messages                       │  │
│                                                                   │  │
│ RCO (RemoteCallObjects/FicsitRemoteMonitoringRCO.h):          │  │
│  • Multiplayer-safe server-side endpoint invocation            │  │
│  • Server_StartWebSocketServer / Server_StopWebSocketServer    │  │
│                                                                   │  │
└──────────────────────────────────────────────────────────────────┘  │
                                                                       │
│ Chat Commands (Private/Commands/multi.cpp):                        │
│  • /frm command - in-game console interface to control plugin    │
│  • Debug endpoints, start/stop servers, manage config           │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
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

**Overall:** Endpoint-based REST/WebSocket API architecture with a registry pattern for dynamic endpoint discovery.

**Key Characteristics:**
- **Endpoint Registration Pattern**: Endpoints register themselves with the main `AFicsitRemoteMonitoring` subsystem via `RegisterEndpoint(FAPIEndpoint)` with callback function pointers
- **Functional Endpoints**: Each endpoint is implemented as a static function on a library class (e.g., `UPower::getPower(...)`)
- **Dual Interface Support**: Endpoints accessible via HTTP GET/POST and WebSocket push subscriptions
- **JSON-First Serialization**: All game data converted to `TArray<TSharedPtr<FJsonValue>>` for transport
- **Late Binding via Function Pointers**: Endpoint logic bound at registration time via `typedef void (*FEndpointFunction)(...)`
- **Request/Response Decoupling**: Requests carry metadata (`FRequestData`), endpoints return JSON arrays
- **Thread-Safe Subsystem Pattern**: `AFicsitRemoteMonitoring` extends `AModSubsystem` for automatic lifecycle management
- **Event-Driven Notifications**: `ANotifications` subsystem for async event delivery (outages, derailments, research completions)

## Layers

**API Request Handler:**
- Purpose: Accept incoming HTTP/WebSocket requests, validate authentication, route to endpoints
- Location: `AFicsitRemoteMonitoring::HandleApiRequest()` and `AFicsitRemoteMonitoring::OnMessageReceived()`
- Contains: Request parsing, authentication checks, error response building
- Depends on: uWebSockets library, FRM_RequestData
- Used by: Web clients, external tools

**Endpoint Layer:**
- Purpose: Implement domain-specific game data queries and mutations
- Location: `Source/FicsitRemoteMonitoring/Private/Endpoints/*`
- Contains: Factory, Travel, and World endpoint libraries (3 categories, 15 endpoints total)
- Depends on: Satisfactory game API, RemoteMonitoringLibrary utilities
- Used by: API request handler

**Data Transform Layer:**
- Purpose: Convert game objects to JSON, serialize inventory, safe math
- Location: `URemoteMonitoringLibrary` and utilities
- Contains: `getActorJSON()`, `CreateBuildableBaseJsonObject()`, `GetInventoryJSON()`, `ConvertVectorToFJsonObject()`
- Depends on: FJsonObject/FJsonValue, Satisfactory data types
- Used by: Endpoints

**Game API Access Layer:**
- Purpose: Query Satisfactory subsystems for game state
- Location: Satisfactory game code (not in this plugin)
- Contains: `AFGBuildableSubsystem`, `AFGCircuitSubsystem`, `AFGRailroadSubsystem`, etc.
- Depends on: Satisfactory game implementation
- Used by: Endpoints

## Data Flow

### Primary Request Path (HTTP GET to JSON Response)

1. Client sends HTTP GET to endpoint, e.g. `/api/factory/power` (`AFicsitRemoteMonitoring::HandleGetRequest()`)
2. URL parsed, endpoint name extracted: `"factory/power"` → `"getPower"`
3. Request routed to `AFicsitRemoteMonitoring::HandleApiRequest()` (`FicsitRemoteMonitoring.cpp`)
4. Authentication checked via token if required (`IsAuthorizedRequest()`)
5. `FRequestData` struct created with query parameters, method, and body
6. Endpoint function looked up in registry (e.g., `UPower::getPower`)
7. Endpoint called with world context and request data (`FEndpointFunction(UObject*, FRequestData, TArray<...>&)`)
8. Endpoint queries game state via Satisfactory subsystems (e.g., `AFGCircuitSubsystem::Get()`)
9. Endpoint builds JSON objects and appends to `OutJsonArray`
10. JSON array serialized to string (`APItoJSON()` in RemoteMonitoringLibrary)
11. Response sent to client via `res->end(JsonString)`

### WebSocket Push Data Flow (Subscriptions)

1. Client connects to WebSocket at `/ws`
2. Connection stored in `ConnectedClients` set
3. Client sends subscription message: `{"subscribe": ["factory/power", "world/session"]}`
4. Endpoint names parsed, clients added to `EndpointSubscribers[endpoint]` map
5. Background loop `StartWebSocketPushDataLoop()` runs every tick
6. For each subscribed endpoint, call endpoint function and get latest JSON
7. Push JSON data to all subscribed clients via WebSocket

### Mutation Flow (HTTP POST / WebSocket RPC)

1. Client sends POST with method="PUT" and JSON body (e.g., `{"switch_id": 5, "state": true}`)
2. Body parsed into `RequestData.Body` as `TArray<TSharedPtr<FJsonValue>>`
3. Endpoint function (e.g., `UPower::setSwitches()`) checks body and iterates items
4. Each item contains mutation parameters (ID, new state)
5. Endpoint performs game-world changes (e.g., call `SetSwitchOn()` on actor)
6. Returns confirmation JSON with new state
7. Client receives response

### Notification / Event Flow

1. Game event occurs (power outage, train derail, research complete)
2. Blueprint or C++ code calls `ANotifications::SendWebhook(webhookData, flavorType)`
3. Notifications subsystem looks up configured webhook URL
4. HTTP POST sent to external webhook with event data and flavor text
5. External system (dashboard, Discord, etc.) receives notification

**State Management:**
- **Client tracking**: `TSet<uWS::WebSocket<...>*> ConnectedClients` - tracks all connected clients
- **Subscription tracking**: `TMap<FString, TSet<uWS::WebSocket<...>*>> EndpointSubscribers` - maps endpoint names to subscribed clients
- **Endpoint registry**: `TArray<FAPIEndpoint> APIEndpoints` - all available endpoints
- **Authentication**: `FString AuthenticationToken` - per-game authentication token (optional)
- **Server state**: `bool bShouldStop` and `TFuture<void> WebServer` - lifecycle management

## Key Abstractions

**FAPIEndpoint:**
- Purpose: Represents an API endpoint with metadata (name, HTTP method, auth requirement, game-thread requirement)
- Examples: `FAPIEndpoint("GET", "factory/power", UPower::getPower)` returns all power circuits
- Pattern: Builder pattern with `RequiresAuthentication()`, `RequiresGameThread()`, `UseFirstObject()` chainable methods

**FRequestData:**
- Purpose: Encapsulates a single API request (query params, HTTP method, body, interface type)
- Examples: Query param parsing for filtering (e.g., `/api/trains?filter=idle` → `RequestData.QueryParams["filter"] = "idle"`)
- Pattern: Data structure passed to all endpoint functions

**FClientInfo:**
- Purpose: Tracks per-client subscription state
- Fields: `SubscribedEndpoints` (string list), `Client[]` (WebSocket pointers array)
- Pattern: One entry per unique client IP/port

**WebSocket User Data (FWebSocketUserData):**
- Purpose: Per-connection metadata on uWebSockets
- Fields: `ClientID`, `ClientName`
- Pattern: Embedded in uWebSockets template to track custom data per connection

**Endpoint Function Pointer (FEndpointFunction):**
- Purpose: Untyped callback for endpoint handlers
- Signature: `void (*FEndpointFunction)(UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray)`
- Pattern: Late binding of endpoint logic via function pointers

## Entry Points

**Game Module Initialization (Engine):**
- Location: `FFicsitRemoteMonitoringModule::StartupModule()` (`Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoringModule.cpp`)
- Triggers: Unreal Engine module system on game load
- Responsibilities: Declare log categories; actual server startup happens in `BeginPlay()`

**World Initialization (Game):**
- Location: `AFicsitRemoteMonitoring::BeginPlay()` (`Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`)
- Triggers: When the subsystem is spawned in the world (game starts)
- Responsibilities: Initialize endpoint registry, start WebSocket server, start push data loop

**Chat Command:**
- Location: `AFRMCommand::RemoteMonitoringCommand()` (`Source/FicsitRemoteMonitoring/Private/Commands/multi.cpp`)
- Triggers: Player types `/frm` in-game chat
- Responsibilities: Debug endpoints, start/stop servers, configure plugin
- Usage examples:
  - `/frm http start` - start HTTP server
  - `/frm serial start` - start RS232 serial device
  - `/frm debug info getPower` - print Power endpoint response

**Multiplayer Server Control (RPC):**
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

**What happens:** Endpoint functions call external HTTP APIs (webhooks) synchronously, blocking game thread until response received.

**Why it's wrong:** Can cause frame rate drops or hard freezes if external service is slow or unreachable.

**Do this instead:** Use `ANotifications` subsystem which queues webhooks to be sent asynchronously. Store webhook URLs in `UFRMConfigManager` and trigger from `ANotifications::SendWebhook()`, not from endpoints directly. See `Source/FicsitRemoteMonitoring/Private/Libraries/Notifications.cpp`.

### Inline Complex Queries Without Helpers

**What happens:** Endpoints embed nested loops and subsystem lookups directly (e.g., looping all power circuits and fetching details per circuit in inner loop).

**Why it's wrong:** Duplicates logic across endpoints; hard to maintain; inefficient if accessed frequently.

**Do this instead:** Add helper methods to `URemoteMonitoringLibrary` (e.g., `getGenerators_Helper()` in `Power.h` line 49). Reuse across similar endpoints. Example: `UPower::getBiomassGenerator()` and `UPower::getCoalGenerator()` both use `getGenerators_Helper(WorldContext, ClassRef)`.

### Unvalidated Query Parameters

**What happens:** Endpoint reads `RequestData.QueryParams["id"]` and casts directly without checking if key exists or value is valid integer.

**Why it's wrong:** Crashes or silent failures if malformed requests received.

**Do this instead:** Use validation utilities in `Libraries/Validation.h` to check parameters before use. Example: `IsIntInRange(ActorID, 0, MaxID)` before accessing actor by ID.

### Mixing Data Access and Serialization

**What happens:** Endpoint function queries Satisfactory API and directly creates FJsonObject fields inline within a loop.

**Why it's wrong:** Hard to test; tight coupling to JSON format; serialization logic scattered across files.

**Do this instead:** Separate concerns: data fetch in endpoint, JSON conversion in `URemoteMonitoringLibrary` methods. Example: `CreateBuildableBaseJsonObject()` always applies consistent structure. See `Source/FicsitRemoteMonitoring/Private/RemoteMonitoringLibrary.cpp`.

## Error Handling

**Strategy:** Return JSON error objects in response array with `"error"` field. HTTP status codes used minimally (rely on JSON error messages).

**Patterns:**

- **Missing Authorization:** If `bRequiresAuthentication && !RequestData.bIsAuthorized`, respond with JSON `{"error": "Unauthorized"}` and HTTP 401.
- **Invalid Endpoint:** If endpoint name not in registry, return JSON `{"error": "Endpoint not found: <name>"}`.
- **Endpoint Logic Errors:** Endpoints append error JSON via `AddErrorJson(OutJsonArray, "description")` helper. Example in `Power.cpp`: if switch not found, append `{"error": "Switch ID 5 not found"}`.
- **Request Parse Errors:** `UFRM_RequestLibrary::SendErrorMessage()` used to return HTTP error with text message.
- **Game State Errors:** If subsystem lookup returns nullptr (world is shutting down), endpoint returns empty array or error JSON rather than crashing.

**Logging:** Errors logged to multiple categories:
- `LogFRMAPI` - API request/response flow
- `LogWSServer` - WebSocket connection events
- `LogHttpServer` - HTTP server lifecycle
- `LogFRMDebug` - Debug output from `/frm debug` commands

## Cross-Cutting Concerns

**Logging:** Unstructured via UE_LOG macros targeting category `LogFRMAPI`, `LogWSServer`, etc. No centralized logging abstraction.

**Validation:** Ad-hoc in endpoints (check null, check range). `Libraries/Validation.h` provides helper `IsIntInRange()`. No request schema validation framework.

**Authentication:** Optional per-endpoint via `FAPIEndpoint::bRequiresAuthentication` flag. Token comparison in `IsAuthorizedRequest()` is string equality check. No OAuth/JWT; tokens are random strings generated at startup.

**CORS & Headers:** Response headers added in `AddResponseHeaders()` including `Access-Control-Allow-Origin: *` for browser CORS. No request/response middleware framework.

---

*Architecture analysis: 2026-07-15*
