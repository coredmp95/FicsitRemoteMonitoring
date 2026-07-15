# Codebase Concerns

**Analysis Date:** 2026-07-15

## Tech Debt

**Debugging Logs Left in Production Code:**
- Issue: Commented-out UE_LOGFMT debug statements scattered throughout codebase
- Files: `Source/FicsitRemoteMonitoring/Private/Libraries/FRMConfigManager.cpp` (line 256), `Source/FicsitRemoteMonitoring/Public/Libraries/FRMConfigManager.h` (multiple lines), `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (line 71), `Source/FicsitRemoteMonitoring/Private/Libraries/Notifications.cpp` (lines 98, 154)
- Impact: Code quality degradation, makes debugging harder, suggests previous production incidents
- Fix approach: Remove all commented debug logs; establish logging standard and use conditional compilation for debug-only logs

**TypeScript Type Unsafety:**
- Issue: Use of `any` type annotations in map generation code
- Files: `www/map/markers.ts` (lines 45, 50)
- Impact: Loses type safety benefits, potential runtime errors in icon generation
- Fix approach: Replace `any` with proper types for image canvas data; add strict null checks to tsconfig

**Disabled Configuration Validation:**
- Issue: Multiple disabled debug logs in FRMConfigManager prevent runtime visibility into configuration state
- Files: `Source/FicsitRemoteMonitoring/Public/Libraries/FRMConfigManager.h` (lines 37, 44, 51, 62, 72, 79, 90, 100, 112, 120, 130, 137, 144, 151)
- Impact: Configuration issues silently fail without diagnostic information
- Fix approach: Replace debug logs with proper error logging; add configuration validation tests

## Threading Issues (Critical)

**Race Condition in Push Data Loop Flag:**
- Issue: `bHasRunningPushDataLoop` bool is checked and modified from multiple threads without synchronization
  - Checked/set from WebSocket server thread (line 108)
  - Checked/set from game thread in ProcessClientRequest (lines 520, 543)
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`
- Symptoms: Multiple PushUpdatedData loops could start simultaneously; loop might not properly shut down; memory leaks possible
- Workaround: None - requires synchronization fix
- Fix approach: Use FThreadSafeCounter or FCriticalSection to protect this flag; implement proper thread-safe start/stop mechanism

**Unsynchronized Map Access (Critical):**
- Issue: `EndpointSubscribers` TMap accessed from both WebSocket thread and game thread without synchronization
- Files: `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (line 171), `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 516-586)
- Symptoms: Heap corruption, crashes when multiple clients subscribe/unsubscribe simultaneously, data loss
- Workaround: Limit concurrent clients or restart server to stabilize
- Fix approach: Use FCriticalSection or thread-safe container (TDoubleLinkedList with FCriticalSection) to protect all access to EndpointSubscribers

**Unsynchronized Client Set Access:**
- Issue: `ConnectedClients` TSet accessed without locks when WebSocket callbacks fire
- Files: `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (line 173)
- Symptoms: Crashes when clients connect/disconnect during server updates
- Workaround: Keep client count low to reduce contention
- Fix approach: Protect with FCriticalSection; consider redesigning with thread-safe queue pattern

**WebSocket Callback Threading:**
- Issue: uWebSockets callbacks (onData, onOpen, onClose) fire in WebSocket thread; directly modify shared state
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 200-430)
- Impact: All ProcessClientRequest calls and subsequent map mutations happen off game thread
- Fix approach: Post callbacks to game thread via AsyncTask before processing; marshal all game-side operations to game thread

## Known Bugs

**Player Name Retrieval Offline:**
- Symptoms: Player names unavailable in API response when player is offline
- Files: `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` (line 25)
- Trigger: Call getPlayer endpoint when player has disconnected
- Workaround: Name field returns empty string for offline players
- Fix approach: Cache player names on disconnect, or retrieve from player state history before cleanup

**Missing Error Handling in File Responses:**
- Symptoms: 404 or malformed responses if web UI files are missing or unreadable
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 629-660)
- Trigger: Move or delete `www/` directory; access web UI
- Workaround: Ensure files exist in deployment
- Fix approach: Add fallback error page; validate file paths on startup

**Icon System Fails on Dedicated Servers:**
- Symptoms: Icons missing/broken on dedicated server web UI
- Files: Documentation mentions this, likely affects multiple endpoints serving icons
- Trigger: Deploy to Linux/Windows dedicated server
- Workaround: Manually copy Icons folder after running locally
- Fix approach: Include Icons in plugin bundle; ship precompiled icon assets

## Security Considerations

**Authentication Token Generation:**
- Risk: Token generation may not be cryptographically secure
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (line 75), likely calls GenerateAuthToken(32)
- Current mitigation: Token stored in config only - no transmission/logging of token visible in reviewed code
- Recommendations: 
  - Verify GenerateAuthToken uses cryptographically secure RNG (FRandomStream inadequate)
  - Document token rotation procedures
  - Add rate limiting on API endpoints
  - Add token expiration/refresh mechanism

**No Input Validation on JSON Payloads:**
- Risk: Malformed or malicious JSON could cause crashes or unexpected behavior
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 501-556 ProcessClientRequest)
- Current mitigation: None observed
- Recommendations:
  - Validate endpoint names exist in registry before calling
  - Validate RequestData structure
  - Add max payload size limits
  - Sanitize string fields from JSON

**No Endpoint Authorization Beyond Authentication:**
- Risk: Authenticated users can call all endpoints; no per-endpoint permissions
- Files: All endpoint handlers
- Recommendations:
  - Add role-based access control
  - Implement endpoint whitelisting per connection
  - Add audit logging for sensitive operations

**Config Manager Could Expose Sensitive Data:**
- Risk: If config file stored in accessible location, port and other settings exposed
- Files: `Source/FicsitRemoteMonitoring/Private/Libraries/FRMConfigManager.cpp`
- Recommendations:
  - Document secure file permissions required
  - Encrypt sensitive config values
  - Add config file integrity checking

## Performance Bottlenecks

**Expensive Actor Queries on Every Request:**
- Problem: Each API call using GetAllActorsOfClass scans entire world
- Files: `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` (lines 14, 48, 102), `Source/FicsitRemoteMonitoring/Private/Endpoints/World/Resources.cpp` (lines 24, 50, 157, 181, 378), `Source/FicsitRemoteMonitoring/Private/Endpoints/World/Inventory.cpp` (line 40), and 8+ more locations
- Cause: No caching; linear scan of all actors each time; called frequently from subscribed endpoints pushed every 5 seconds
- Improvement path:
  - Implement actor registry/subsystem tracking
  - Cache queries with 1-5 second TTL
  - Use FGBuildableSubsystem and other game subsystems where available
  - Add profiling counters to identify worst offenders

**PushUpdatedData Loop Makes Synchronous Queries:**
- Problem: Push loop sleeps 5 seconds, then queries all endpoints for all subscribers
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 102-120, 559-586)
- Impact: Large subscriber lists cause game thread stalls; UI responsiveness degradation during push cycles
- Improvement path:
  - Implement incremental/dirty-flag updates
  - Spread endpoint queries across frames
  - Add configurable push cycle
  - Consider event-driven updates instead of polling

**Large JSON Serialization Overhead:**
- Problem: Entire world state serialized to JSON for each push cycle and request
- Impact: Memory allocation and string conversion overhead; network bandwidth waste
- Improvement path:
  - Implement differential updates (only changed fields)
  - Add compression
  - Implement streaming JSON serialization
  - Add field filtering/projection

## Fragile Areas

**Player Library Endpoints:**
- Files: `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp`
- Why fragile: 
  - Casts to AFGCharacterPlayer without null checks (lines 18)
  - fgcheck(ModSubsystem) will crash if subsystem null (lines 53, 110)
  - Depends on UFGInventoryComponent which may have breaking changes
- Safe modification: 
  - Add null checks after all casts
  - Replace fgcheck with conditional returns
  - Add null coalesce operators for optional data
- Test coverage: No test files found for endpoints

**WebSocket Connection Management:**
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 140-160, 500-586)
- Why fragile:
  - No cleanup of dead client pointers in EndpointSubscribers
  - No validation that ws pointer is valid before use
  - Disconnected clients remain in TSet
  - Multiple race conditions during connection lifecycle
- Safe modification:
  - Implement connection lifecycle tracking
  - Add validity checks before using pointers
  - Implement automatic cleanup on disconnect
- Test coverage: No tests for WebSocket lifecycle

**Async Server Startup:**
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines 186-230)
- Why fragile:
  - Multiple retry logic with AsyncTask scheduling
  - bSocketRunning flag manipulated from different threads
  - No timeout mechanism if server hangs
- Safe modification:
  - Centralize thread management
  - Add startup timeout
  - Improve error reporting
- Test coverage: No startup/shutdown tests

## Scaling Limits

**Actor Query Scalability:**
- Current capacity: Tested performance not documented; likely degrades with >1000 actors per type
- Limit: GetAllActorsOfClass becomes O(n) on world size; push cycle will stall with large factories
- Scaling path:
  - Implement indexing/caching (months of work)
  - Reduce push frequency as player world grows
  - Add sampling/LOD for non-critical data

**Connected Client Scalability:**
- Current capacity: No documented limits
- Limit: EndpointSubscribers TMap grows linearly; push loop broadcasts to all clients sequentially
- Scaling path:
  - Implement connection pooling/load balancing
  - Batch client updates
  - Separate read/write servers

**Memory Growth:**
- Current: Each endpoint result creates new JSON TArray; arrays not cleared between calls
- Limit: Long-running servers may accumulate temp allocations
- Fix: Profile with detailed memory tracking; consider object pooling for JSON values

## Dependencies at Risk

**uWebSockets Library (ThirdParty):**
- Risk: Embedded C++ library with custom maintenance burden
- Files: `Source/ThirdParty/uWebSockets/` (1912 line uv.h, 1938 line zlib.h, multiple others)
- Impact: Security updates must be manually merged; no vulnerability scanning
- Migration plan:
  - Evaluate Unreal's built-in HTTP server capabilities
  - Consider Epic's OnlineSubsystem WebSocket implementation
  - If staying with uWebSockets, set up automated dependency updates

**SML Plugin Dependency:**
- Risk: Plugin marked with SemVersion requirement `^3.12.0`
- Impact: Breaking changes in SML 4.x could break FRM
- Recommendations:
  - Monitor SML releases for breaking changes
  - Implement version compatibility matrix
  - Add SML version in CI testing

## Missing Critical Features

**No Connection Persistence:**
- Problem: Server restart drops all WebSocket clients
- Blocks: Long-running monitoring, automated dashboards
- Impact: WebUI requires manual refresh; subscriber list lost
- Fix approach: Implement connection cleanup with client reconnection queue

**No Data History/Archival:**
- Problem: API returns only current state
- Blocks: Trend analysis, historical reports
- Impact: Can't answer "how much power did we use yesterday?"
- Fix approach: Implement time-series database integration

**No API Rate Limiting:**
- Problem: No protection against DDoS or excessive queries
- Impact: Malicious client can crash server with rapid requests
- Fix approach: Implement per-IP rate limiting; add request queue

**No Configuration Live Reload:**
- Problem: Port/auth changes require server restart
- Impact: Downtime required for configuration changes
- Fix approach: Add dynamic configuration update handlers

## Test Coverage Gaps

**No WebSocket Unit Tests:**
- What's not tested: 
  - Subscribe/unsubscribe flow
  - Client connection/disconnection
  - Concurrent client operations
  - Error handling in ProcessClientRequest
  - PushUpdatedData loop correctness
- Files: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (all WebSocket code)
- Risk: Race conditions, pointer use-after-free, data corruption can occur silently
- Priority: High

**No Endpoint Integration Tests:**
- What's not tested:
  - All GET endpoints return valid JSON
  - Null/empty data handling
  - Error cases (missing actors, null components)
  - Large world performance
- Files: `Source/FicsitRemoteMonitoring/Private/Endpoints/` (25 .cpp files)
- Risk: Endpoints silently fail or crash on edge cases; no regression detection
- Priority: High

**No Configuration Manager Tests:**
- What's not tested:
  - Config validation for invalid values
  - Port range validation
  - Fallback to defaults
  - Config persistence/retrieval
- Files: `Source/FicsitRemoteMonitoring/Private/Libraries/FRMConfigManager.cpp`
- Risk: Invalid configs accepted silently; server fails at runtime
- Priority: Medium

**No TypeScript Type Tests:**
- What's not tested:
  - Icon generation type safety
  - API response schema validation
  - Client-server contract enforcement
- Files: `www/map/markers.ts`
- Risk: Frontend crashes from unexpected API response structure
- Priority: Medium

---

*Concerns audit: 2026-07-15*
