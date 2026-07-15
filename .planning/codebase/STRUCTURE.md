# Codebase Structure

**Analysis Date:** 2026-07-15

## Directory Layout

```
FicsitRemoteMonitoring/
├── Source/                          # C++ source code (UE plugin standard)
│   ├── FicsitRemoteMonitoring/      # Main plugin module (runtime)
│   │   ├── Public/                  # Public headers (exported interfaces)
│   │   │   ├── FicsitRemoteMonitoring.h
│   │   │   ├── FicsitRemoteMonitoringModule.h
│   │   │   ├── FRM_Request.h
│   │   │   ├── FRM_RequestData.h
│   │   │   ├── RemoteMonitoringLibrary.h
│   │   │   ├── FRMBPLibrary.h
│   │   │   ├── Endpoints/
│   │   │   │   ├── Factory/
│   │   │   │   │   ├── Power.h
│   │   │   │   │   ├── Logistics.h
│   │   │   │   │   ├── Support.h
│   │   │   │   │   └── FactoryLibrary.h
│   │   │   │   ├── Travel/
│   │   │   │   │   ├── Trains.h
│   │   │   │   │   ├── Drones.h
│   │   │   │   │   ├── Vehicles.h
│   │   │   │   │   └── Hypertubes.h
│   │   │   │   └── World/
│   │   │   │       ├── Inventory.h
│   │   │   │       ├── Research.h
│   │   │   │       ├── Session.h
│   │   │   │       ├── Events.h
│   │   │   │       ├── Resources.h
│   │   │   │       ├── PlayerLibrary.h
│   │   │   │       └── Communication.h
│   │   │   ├── Libraries/
│   │   │   │   ├── Notifications.h
│   │   │   │   ├── FRMConfigManager.h
│   │   │   │   └── Validation.h
│   │   │   ├── Commands/
│   │   │   │   └── multi.h
│   │   │   └── RemoteCallObjects/
│   │   │       └── FicsitRemoteMonitoringRCO.h
│   │   │
│   │   └── Private/                 # Private implementation
│   │       ├── FicsitRemoteMonitoringModule.cpp
│   │       ├── FicsitRemoteMonitoring.cpp (main subsystem impl)
│   │       ├── RemoteMonitoringLibrary.cpp
│   │       ├── FRMBPLibrary.cpp
│   │       ├── Endpoints/
│   │       │   ├── Factory/
│   │       │   │   ├── Power.cpp
│   │       │   │   ├── Logistics.cpp
│   │       │   │   ├── Support.cpp
│   │       │   │   └── FactoryLibrary.cpp
│   │       │   ├── Travel/
│   │       │   │   ├── Trains.cpp
│   │       │   │   ├── Drones.cpp
│   │       │   │   ├── Vehicles.cpp
│   │       │   │   └── Hypertubes.cpp
│   │       │   └── World/
│   │       │       ├── Inventory.cpp
│   │       │       ├── Research.cpp
│   │       │       ├── Session.cpp
│   │       │       ├── Events.cpp
│   │       │       ├── Resources.cpp
│   │       │       ├── PlayerLibrary.cpp
│   │       │       └── Communication.cpp
│   │       ├── Libraries/
│   │       │   ├── Notifications.cpp
│   │       │   ├── FRMConfigManager.cpp
│   │       │   └── Validation.cpp
│   │       ├── Commands/
│   │       │   └── multi.cpp
│   │       └── RemoteCallObjects/
│   │           └── FicsitRemoteMonitoringRCO.cpp
│   │
│   ├── FicsitRemoteMonitoringServer/  # Server-only module
│   │   ├── Public/
│   │   │   ├── FicsitRemoteMonitoringServer.h
│   │   │   ├── FicsitRemoteMonitoringServerModule.h
│   │   │   └── FRM_Controller.h
│   │   └── Private/
│   │       ├── FicsitRemoteMonitoringServerModule.cpp
│   │       ├── FicsitRemoteMonitoringServer.cpp
│   │       └── FRM_Controller.cpp
│   │
│   └── ThirdParty/
│       └── uWebSockets/             # WebSocket library (embedded)
│           └── lib/
│
├── Content/                          # Unreal Engine asset directory
│   ├── FicsitRemoteMonitoring.uasset # Main blueprint
│   ├── InitGameWorld.uasset          # World initialization blueprint
│   ├── GameInstance.uasset           # Custom game instance blueprint
│   ├── Commands/                     # Command blueprints
│   ├── IconSystem/                   # Icon generation system
│   ├── SessionSettings/              # Session configuration UI
│   │   ├── Categories/
│   │   ├── Client/
│   │   ├── DediUI/
│   │   └── UI/
│   └── Subsystems/                   # Subsystem blueprints
│
├── www/                              # Web frontend (built Next.js app)
│   ├── index.html                    # Dashboard home
│   ├── power.html                    # Power network visualization
│   ├── map.html                      # Factory map view
│   ├── drone.html                    # Drone network view
│   ├── detailedprod.html            # Production line details
│   ├── overallprod.html             # Overall production
│   ├── session.html                  # Session/player info
│   ├── resourcesink.html            # Resource sink stats
│   ├── thanks.html                   # Credits
│   ├── settings.html                 # Configuration panel
│   ├── 404.html                      # Error page
│   ├── favicon.avif                  # Branding
│   ├── _next/                        # Next.js compiled assets
│   └── map/                          # Map overlay assets
│       ├── classnamed/
│       ├── normal/
│       └── utils/
│
├── Config/                           # UE editor config directory
│
├── Resources/                        # Additional resources
│
├── Debug/                            # Debug utilities/scripts
│
├── Examples/                         # Example configurations
│
├── Patches/                          # Game patches/modifications
│
├── Icons/                            # Icon assets
│
├── JSON/                             # JSON schema or examples
│
├── images/                           # Documentation images
│
├── docs/                             # AsciiDoc documentation
│   └── modules/
│       └── ROOT/
│
├── .planning/codebase/              # GSD analysis documents
│   ├── ARCHITECTURE.md
│   └── STRUCTURE.md
│
├── .github/workflows/               # CI/CD pipelines
│
├── FicsitRemoteMonitoring.uplugin  # Plugin manifest (Unreal descriptor)
├── README.md                        # Project overview
└── CONTRIBUTING.md                  # Development guidelines
```

## Directory Purposes

**Source/FicsitRemoteMonitoring/Public/:**
- Purpose: Public C++ API for the FicsitRemoteMonitoring module
- Contains: Header files for subsystems, endpoints, libraries, and utilities
- Key responsibility: Define interfaces exposed to other modules and external code

**Source/FicsitRemoteMonitoring/Private/:**
- Purpose: Implementation of the API
- Contains: .cpp files for all modules, endpoints, and utilities
- Key responsibility: Contain all business logic and Satisfactory game interaction

**Source/FicsitRemoteMonitoring/Private/Endpoints/Factory/:**
- Purpose: Implement API endpoints related to factory infrastructure
- Contains: Power (generators, circuits, switches), Logistics (conveyors, pipes), Support (buildings, productivity), FactoryLibrary
- Accessed by: HTTP GET requests to `/api/factory/*` paths

**Source/FicsitRemoteMonitoring/Private/Endpoints/Travel/:**
- Purpose: Implement API endpoints for transportation systems
- Contains: Trains (railroad networks), Drones (logistics drones), Vehicles, Hypertubes
- Accessed by: HTTP GET requests to `/api/travel/*` paths

**Source/FicsitRemoteMonitoring/Private/Endpoints/World/:**
- Purpose: Implement API endpoints for world-level data
- Contains: Inventory, Research, Session, Events, Resources, PlayerLibrary, Communication
- Accessed by: HTTP GET requests to `/api/world/*` paths

**Source/FicsitRemoteMonitoring/Private/Libraries/:**
- Purpose: Provide cross-cutting utilities and support systems
- Contains:
  - `Notifications.cpp` - Event webhook delivery and flavor text generation
  - `FRMConfigManager.cpp` - Configuration persistence and token management
  - `Validation.cpp` - Input validation helpers
- Used by: Endpoints and main subsystem

**Source/FicsitRemoteMonitoring/Private/Commands/:**
- Purpose: Implement in-game chat commands for debugging and control
- Contains: `multi.cpp` - `/frm` command handler
- Usage: Players type `/frm http start` to start server, `/frm debug info power` to test endpoint, etc.

**Source/FicsitRemoteMonitoringServer/:**
- Purpose: Server-only module for dedicated server support
- Contains: Server-exclusive multiplayer RPC handlers and configuration
- Loaded only: On Editor and Server target platforms (see FicsitRemoteMonitoring.uplugin)

**Content/:**
- Purpose: Unreal asset directory for Blueprints, UI, and game content
- Key assets:
  - `FicsitRemoteMonitoring.uasset` - Main subsystem Blueprint spawner
  - `InitGameWorld.uasset` - Initialization logic on game start
  - `GameInstance.uasset` - Custom game instance blueprint
  - `SessionSettings/` - Player-facing in-game settings UI for configuring API

**www/:**
- Purpose: Web frontend served by the HTTP server
- Contains: Pre-built HTML/JS pages (Next.js output) for browser-based monitoring dashboard
- Served by: uWebSockets HTTP server running on port 8080 (default)
- Pages:
  - `index.html` - Main dashboard with production overview
  - `power.html` - Power grid visualization
  - `map.html` - Factory map with buildables
  - `drone.html` - Drone network routing view
  - `session.html` - Player list and save state
  - `settings.html` - Server configuration panel

**docs/:**
- Purpose: User-facing documentation in AsciiDoc format
- Format: For docs.ficsit.app portal (see DocsURL in .uplugin)

**.planning/codebase/:**
- Purpose: GSD analysis and architecture reference documents
- Contains: ARCHITECTURE.md, STRUCTURE.md (this file), CONVENTIONS.md, TESTING.md, CONCERNS.md (as generated by codebase-mapping)

## Key File Locations

**Entry Points:**
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoringModule.h` - UE module definition
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoringModule.cpp` - Module startup/shutdown
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` - Main subsystem (API server, endpoint registry)
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` - Subsystem implementation

**Core API Handling:**
- `Source/FicsitRemoteMonitoring/Public/FRM_RequestData.h` - Request data structure
- `Source/FicsitRemoteMonitoring/Public/FRM_Request.h` - Request utility library
- `Source/FicsitRemoteMonitoring/Public/RemoteMonitoringLibrary.h` - Base library for JSON conversion

**Configuration & Support:**
- `Source/FicsitRemoteMonitoring/Public/Libraries/FRMConfigManager.h` - Config persistence
- `Source/FicsitRemoteMonitoring/Public/Libraries/Notifications.h` - Event notification system
- `Source/FicsitRemoteMonitoring/Public/Libraries/Validation.h` - Input validation

**In-Game Control:**
- `Source/FicsitRemoteMonitoring/Public/Commands/multi.h` - Chat command handler
- `Source/FicsitRemoteMonitoring/Private/Commands/multi.cpp` - `/frm` command implementation

**Web Frontend:**
- `www/index.html` - Main dashboard page
- `www/_next/` - Next.js compiled JavaScript and styles

**Plugin Manifest:**
- `FicsitRemoteMonitoring.uplugin` - Defines modules, dependencies, version, and metadata

## Naming Conventions

**Files:**
- **Header files (Public):** PascalCase, `.h` extension. Example: `FicsitRemoteMonitoring.h`, `RemoteMonitoringLibrary.h`, `Notifications.h`
- **Implementation files:** PascalCase, `.cpp` extension. Example: `FicsitRemoteMonitoring.cpp`, `Power.cpp`
- **Acronym files:** All caps followed by descriptive. Example: `FRM_Request.h`, `FRM_RequestData.h` (FRM = FicsitRemoteMonitoring)

**Directories:**
- **Module root:** Match module name. Example: `FicsitRemoteMonitoring/`, `FicsitRemoteMonitoringServer/`
- **Feature groupings:** PascalCase plural. Example: `Endpoints/`, `Libraries/`, `RemoteCallObjects/`, `Commands/`
- **Sub-feature groupings:** PascalCase. Example: `Factory/`, `Travel/`, `World/`

**Classes:**
- **Engine subsystems:** `A` prefix (Actor-based). Example: `AFicsitRemoteMonitoring` (main subsystem), `ANotifications`, `AModSubsystem`
- **Libraries/utilities:** `U` prefix (Object-based). Example: `URemoteMonitoringLibrary`, `UPower`, `UFRMConfigManager`, `UValidation`
- **Blueprint libraries:** `U...BPLibrary`. Example: `UFRMBPLibrary`
- **RPC/multiplayer objects:** `U...RCO`. Example: `UFicsitRemoteMonitoringRCO`
- **Remote Call Objects:** Extend `UFGRemoteCallObject`. Example: `UFicsitRemoteMonitoringRCO`

**Functions:**
- **Endpoint functions:** camelCase, descriptive prefix. Example: `getPower()`, `getSwitches()`, `setBiomassGenerator()`
- **Utility functions:** camelCase. Example: `getActorJSON()`, `CreateBuildableBaseJsonObject()`, `SafeDivide_Float()`
- **Blueprint-callable:** PascalCase when called from Blueprint. Example: `StartWebSocketServer()`, `HandleEndpoint()`
- **Private/internal:** camelCase with leading underscore optional. Example: `_handleConnectedClient()`, `AddResponseHeaders()`

**Structs:**
- **Request data:** `FRequestData` - F prefix (Struct convention)
- **Configuration:** `FArduinoConfig`, `FWebSocketUserData`, `FClientInfo`
- **API metadata:** `FAPIEndpoint`

**Enums:**
- **Interface type:** `EInterfaceType` (E prefix). Values: `Serial`, `Web`, `Socket`, `Command`, `Server`
- **Flavor type:** `EFlavorType` (E prefix). Values: `Battery`, `Doggo`, `PowerOutage`, `TrainDerail`, etc.

**Variables:**
- **Member variables:** Prefix with `m` or `b` (for bools). Example: `mCircuitGroups`, `bShouldStop`, `bIsAuthorized`
- **Local variables:** camelCase. Example: `outJsonArray`, `clientID`, `powerCircuit`
- **Constants:** ALL_CAPS with `constexpr` or `#define`. Example: `DEFAULT_PORT = 8080`

## Where to Add New Code

**New Factory Endpoint:**
1. **Header:** `Source/FicsitRemoteMonitoring/Public/Endpoints/Factory/[FeatureName].h`
   - Extend `URemoteMonitoringLibrary` class (see `Power.h` as template)
   - Declare static functions with signature: `static void get[Name](UObject* WorldContext, FRequestData RequestData, TArray<TSharedPtr<FJsonValue>>& OutJsonArray)`
2. **Implementation:** `Source/FicsitRemoteMonitoring/Private/Endpoints/Factory/[FeatureName].cpp`
   - Implement endpoint logic: query Satisfactory subsystems, build JSON, append to OutJsonArray
   - Use `RemoteMonitoringLibrary` helpers for JSON conversion
3. **Registration:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` → `InitAPIRegistry()`
   - Add: `RegisterEndpoint(FAPIEndpoint("GET", "factory/[featureName]", U[FeatureName]::get[Name]));`
4. **Tests:** If testing infrastructure exists, add unit test in corresponding `Tests/` directory

**New Travel or World Endpoint:** Same as above, but use `Endpoints/Travel/` or `Endpoints/World/` directory instead.

**New Support Library:**
1. **Header:** `Source/FicsitRemoteMonitoring/Public/Libraries/[LibraryName].h`
   - Extend `UFGBlueprintFunctionLibrary` or use as utility collection
2. **Implementation:** `Source/FicsitRemoteMonitoring/Private/Libraries/[LibraryName].cpp`
3. **Usage:** Include in relevant endpoint .cpp files

**New Chat Command:**
1. **Handler function:** Add case in `AFRMCommand::RemoteMonitoringCommand()` (`Source/FicsitRemoteMonitoring/Private/Commands/multi.cpp`)
   - Parse `Arguments` array
   - Call subsystem methods or log results
   - Return `FChatReturn` with status and message

**New Blueprint UI/Settings:**
1. **Asset:** Create in `Content/SessionSettings/` or `Content/[Category]/`
2. **Reference:** Link in `Content/InitGameWorld.uasset` or `Content/GameInstance.uasset` for auto-initialization

**New Web Frontend Page:**
1. **Asset:** Create .html file in `www/`
2. **Connect:** Link in `www/index.html` menu
3. **API calls:** Use `/api/[domain]/[endpoint]` endpoints (same structure as C++ endpoints)
4. **Build:** Rebuild `www/` from Next.js source (external repo or build step)

**New Notification/Webhook Type:**
1. **Enum:** Add to `EFlavorType` in `Source/FicsitRemoteMonitoring/Public/Libraries/Notifications.h`
2. **Flavor text:** Add array in `AFicsitRemoteMonitoring` (e.g., `Flavor_[Type]`) and populate in blueprint
3. **Trigger:** Call `ANotifications::SendWebhook()` from relevant game event handler

## Special Directories

**Content/:**
- Purpose: Unreal asset database
- Generated: Some assets auto-generated (icons)
- Committed: Yes, but binary format (.uasset files)
- Notes: Do not edit .uasset files in text editor; use Unreal Editor

**www/:**
- Purpose: Pre-built web frontend
- Generated: Yes, from external Next.js build process
- Committed: Yes, compiled HTML/JS
- Notes: Do not edit .html files directly; regenerate from source if changes needed

**Source/ThirdParty/uWebSockets/:**
- Purpose: Embedded WebSocket library
- Generated: No
- Committed: Yes
- Notes: Third-party library; updates require careful testing

**.planning/codebase/:**
- Purpose: GSD analysis documentation
- Generated: Automatically via `/gsd-map-codebase` command
- Committed: Yes
- Notes: Reference documents for future development phases

**Config/:**
- Purpose: Unreal Engine configuration overrides for this plugin
- Generated: No
- Committed: Typically yes (if customized)

**docs/:**
- Purpose: User documentation in AsciiDoc
- Generated: No
- Committed: Yes
- Published: On docs.ficsit.app

---

*Structure analysis: 2026-07-15*
