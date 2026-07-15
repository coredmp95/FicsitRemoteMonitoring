# External Integrations

**Analysis Date:** 2026-07-15

## APIs & External Services

**Satisfactory Game API:**
- Satisfactory Mod Loader (SML) interface - Access to game world state, factory data, player data
  - SDK/Client: Part of SML framework (linked at compile-time)
  - Auth: Built-in with Satisfactory's mod permission system
  - Usage: `Source/FicsitRemoteMonitoring/` endpoint implementations query game world via Unreal reflection

**Satisfactory Dedicated Server API:**
- FGServerControllerBase - HTTP request handling for dedicated servers
  - SDK/Client: FactoryDedicatedServer module (Unreal plugin)
  - Auth: Server authentication token (configurable)
  - Location: `Source/FicsitRemoteMonitoringServer/Private/FRM_Controller.cpp`
  - Purpose: Handle server-specific monitoring requests and session data

## Data Storage

**Game World State:**
- In-memory only - No persistent storage layer
- State source: Satisfactory game save file (read during gameplay)
- No database or ORM used

**Configuration Storage:**
- File-based via `UFRMConfigManager` (platform-dependent user settings)
- No external databases
- Configuration persisted to game's configuration directory

## Communication Protocols

**WebSocket Server:**
- Protocol: uWebSockets (RFC 6455 WebSocket + HTTP)
- Host: `localhost` or `0.0.0.0` (configurable)
- Port: `8080` (default, configurable via `uWS.Port` setting)
- Compression: SHARED_COMPRESSOR enabled
- Connection handling: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:StartWebSocketServer()`

**HTTP Server:**
- Part of uWebSockets library
- Serves static files and API requests
- CORS headers added by `AddResponseHeaders()` in `Source/FicsitRemoteMonitoring/Public/FRM_Request.h`
- Compression support for responses

**Serial Communication (RS232):**
- Protocol: UART 8-N-1 (8 bits, no parity, 1 stop bit)
- Configurable baud rate (stored in `FArduinoConfig` struct)
- Purpose: Send factory monitoring data to Arduino or other serial devices
- Implementation: Blueprint-based via `InitSerialDevice()` event (`Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`)
- Port configurable via: `FArduinoConfig::RS232_Port`

## Authentication & Identity

**Auth Provider:**
- Custom token-based authentication
- Token generation: `GenerateAuthToken(32)` - 32-character random alphanumeric
- Token storage: Config key `uWS.AuthenticationToken`
- Validation: `IsAuthorizedRequest()` in `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`
- Implementation approach: Bearer token in HTTP headers or WebSocket message headers

**Request Authorization:**
- Endpoint attribute: `FAPIEndpoint::bRequiresAuthentication` flag
- Applied to endpoints that modify state or access sensitive data
- Default: Most read-only endpoints require no authentication

## Monitoring & Observability

**Error Tracking:**
- None - No external error tracking service

**Logging:**
- Unreal Engine logging system
- Log categories defined in `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoringModule.h`:
  - `LogHttpServer` - HTTP/WebSocket server operations
  - `LogWSServer` - WebSocket protocol events
  - `LogArduino` - Serial communication
  - `LogFRMAPI` - API endpoint calls
  - `LogFRMNotification` - Notification system
  - `LogFRMDebug` - Debug output
- Output: Unreal Engine log files (typically in `Saved/Logs/`)

## CI/CD & Deployment

**Hosting:**
- Embedded within Satisfactory game or dedicated server
- No external hosting required
- Plugin runs as part of the game process

**CI Pipeline:**
- GitHub Actions - Automated build workflow
- Workflow file: `.github/workflows/build.yml`
- Triggers: Pushes to main/dev, pull requests
- Build matrix: Windows (Editor + Server), Linux (Server only)
- Artifact output: Packaged plugin ZIP files for each platform

**Build Process:**
1. Unreal Build Tool compiles C++ modules
2. RunUAT packages plugin for all platforms
3. DLLs copied to output binaries
4. Archives created for Windows and Linux server targets

## Webhooks & Callbacks

**Incoming:**
- None - This is a monitoring plugin, not webhook-receiving service

**Outgoing:**
- None - Plugin does not make outbound API calls to external services
- All communication is request-response based (client requests data from plugin)

## Event/Notification System

**Internal Events:**
- Outage Detection - Triggered when factory power drops below threshold
- Train Derailment - Triggered when trains derail
- Player Online/Offline - Triggered by player connection events
- Research Completion - Triggered when research finishes
- Schematic Unlocking - Triggered when new schematic is unlocked

**Notification Configuration:**
- JSON-based notification templates in `JSON/` directory
- Templates: `Derail.json`, `Outage.json`, `PlayerOnline.json`, `PlayerOffline.json`, `Research.json`, `Schematic.json`, `TrainError.json`, `TrainIdle.json`, `UPSPower.json`
- Flavor text support for randomized messages

**Notification Delivery:**
- WebSocket broadcast to subscribed clients (`TMap<FString, TSet<WebSocket*>> EndpointSubscribers`)
- Serial port output (if configured)
- Chat messages (in-game via game API)

## API Endpoint Categories

**Travel Monitoring:**
- Trains: `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Trains.h`
- Hypertubes: `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Hypertubes.h`
- Vehicles: `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Vehicles.h`
- Drones: `Source/FicsitRemoteMonitoring/Public/Endpoints/Travel/Drones.h`

**Factory Monitoring:**
- Power: `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/Power.h`
- Logistics: `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/Logistics.h`
- Support Structures: `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/Support.h`
- Factory Library: `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/FactoryLibrary.h`

**World State:**
- Player data: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/PlayerLibrary.h`
- Inventory: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Inventory.h`
- Resources: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Resources.h`
- Session: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Session.h`
- Research: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Research.h`
- Events: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/EventsLibrary.h`
- Communication: `Source/FicsitRemoteMonitoring/Public/Endpoints/World/Communication.h`

## Remote Call Objects (RCO)

**Game Server Integration:**
- FicsitRemoteMonitorRCO - Handles remote procedure calls from web clients to game
- Location: `Source/FicsitRemoteMonitoring/Private/RemoteCallObjects/FicsitRemoteMonitorRCO.cpp`
- Purpose: Bridge between HTTP API and in-game game thread operations
- Pattern: Used for operations that require game thread execution

## Server-Side Integration

**Dedicated Server Support:**
- Module: FicsitRemoteMonitoringServer (runtime, server-only)
- Target platforms: Editor, Server
- Location: `Source/FicsitRemoteMonitoringServer/`
- Purpose: Provide monitoring for Satisfactory dedicated servers
- SML patch application: `FicsitRemoteMonitoringServer.build.cs` applies patch to FGServerAPIManager
- Patch file: `Patches/FGServerAPIManager-FRM-04162025.patch`

## External Client Applications

**Web UI:**
- Framework: Next.js (TypeScript/React)
- Repository: https://github.com/V0IDL355/FRM-s-WebUI-Source (external)
- Built output served from: `www/` directory
- Communication: HTTP REST + WebSocket

**Companion Apps:**
- Multiple community-built companion applications listed in README
- These apps communicate via the standard REST/WebSocket API

---

*Integration audit: 2026-07-15*
