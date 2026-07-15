# Testing Patterns

**Analysis Date:** 2026-07-15

## Test Framework

**Status:** No dedicated testing framework configured

**Runner:**
- Not detected
- No Catch2, Google Test, or other C++ test framework found
- No test executables or test build configuration in `.build.cs` files

**Assertion Library:**
- Not applicable — no test framework present

**Run Commands:**
```bash
# No test suite configured
# Tests would be run via Unreal Engine's built-in testing if configured
```

## Test File Organization

**Location:**
- No dedicated test files found in repository
- No `Tests/`, `Test/`, or `*Test/` directories containing test code
- All code is production code without accompanying test files

**Naming:**
- Not applicable — no test files present
- Convention would follow Unreal Engine standards if tests existed

**Structure:**
- No test structure observed

## Current Testing Approach

**Manual Testing Only:**
- Plugin functionality is tested manually through:
  - Unreal Editor play-testing in Satisfactory mod environment
  - Runtime API calls via WebSocket/HTTP clients
  - Debug logging output in Unreal Engine logs

**Integration Testing:**
- WebSocket server tested by connecting actual clients and sending requests
- HTTP endpoint testing through manual API calls
- No automated integration tests

**Blueprint Testing:**
- Blueprint-callable functions (marked with `UFUNCTION(BlueprintCallable)`) can be tested through Blueprint test actors
- No automated Blueprint test suites found

## Mocking

**Framework:** 
- Not used — no mocking libraries detected

**Patterns:**
- Manual test doubles would use Unreal Engine's object system
- `NewObject<>()` pattern used to create test instances (e.g., `NewObject<UFRM_Controller>()` in `FicsitRemoteMonitoringServer.cpp` line 15)

**What to Mock (if implementing tests):**
- Unreal Engine subsystems (`AFGRailroadSubsystem`, `UFGServerSubsystem`)
- Game world context (`UWorld*`)
- WebSocket connections (`uWS::WebSocket` instances)
- HTTP responses (`uWS::HttpResponse`)

**What NOT to Mock (if implementing tests):**
- Core Unreal Engine types (FVector, FString, FMatrix, etc.)
- JSON serialization (test with real serialization to catch format issues)
- Satisfactory factory game types (these are part of the Satisfactory mod framework)

## Fixtures and Factories

**Test Data:**
- Not used — no test framework present

**Location:**
- Would belong in `Tests/` or `Source/Tests/` if implemented

## Coverage

**Requirements:** 
- No coverage targets enforced
- No coverage tools configured

**View Coverage:**
```bash
# Not applicable — no coverage tooling configured
```

## Test Types

**Unit Tests:**
- Not implemented
- Good candidates for unit testing:
  - `UFRMValidation::IsTcpPortAvailable()` — pure validation logic with clear inputs/outputs (`Validation.cpp` lines 7-46)
  - `URemoteMonitoringLibrary` static helper methods — JSON conversion utilities (`RemoteMonitoringLibrary.h` lines 27-70)
  - `UFRM_RequestLibrary` JSON error generation — `GenerateError()`, `TryGetStringField()` (`FRM_Request.cpp` lines 37-68)
  - Safe divide operations — `SafeDivide_Float()`, `SafeDivide_Double()` (`RemoteMonitoringLibrary.h` lines 53-61)

**Integration Tests:**
- Not implemented
- Good candidates for integration testing:
  - WebSocket server startup/shutdown flow (`FicsitRemoteMonitoring.cpp::StartWebSocketServer()`, `StopWebSocketServer()`)
  - API endpoint registration and request handling (`FicsitRemoteMonitoring.cpp::InitAPIRegistry()`, `HandleEndpoint()`)
  - Authentication flow with token validation (`FRM_Controller.cpp::Handler_Frm()` lines 22-84)
  - JSON serialization roundtrips across all endpoint types

**E2E Tests:**
- Not implemented
- Could use external HTTP/WebSocket clients to test:
  - Full request-response cycle through uWebSockets server
  - Real game world state queries (train positions, power consumption, inventory)
  - Streaming WebSocket subscription updates
  - Authentication token generation and validation

## Testing Recommendations

### High Priority (Most Impact)
1. **Unit tests for core utilities** — `RemoteMonitoringLibrary` and `Validation` helpers are pure functions ideal for unit testing
2. **API endpoint parameter validation** — Catch missing/malformed request parameters early (see `FRM_Request.cpp` lines 50-68 for pattern)
3. **WebSocket message parsing** — Test malformed JSON handling in `OnMessageReceived()` (`FicsitRemoteMonitoring.h` line 194)

### Medium Priority (Important Logic)
4. **Authentication flow** — Verify token generation and validation works correctly (see `GenerateAuthToken()` in `FicsitRemoteMonitoring.cpp` and `Handler_Frm()` in `FRM_Controller.cpp`)
5. **JSON serialization** — Test all endpoint data structures round-trip through JSON correctly
6. **WebSocket subscription filtering** — Ensure clients only receive updates for subscribed endpoints

### Low Priority (Stability Only)
7. **Graceful shutdown** — Verify WebSocket server closes cleanly without resource leaks
8. **Large payload handling** — Test behavior with massive JSON arrays (hundreds of trains, items, etc.)

## Suggested Test Framework Setup

**For C++ Unit Tests:**
- Google Test (Catch2 as alternative) — widely used in Unreal Engine projects
- Configure separate test build target in `.build.cs` files
- Keep tests in `Source/Tests/` parallel to main code

**For Blueprint/Integration Tests:**
- Use Unreal Engine's built-in Functional Test Framework
- Create test maps with Blueprint test actors
- Run via `RunTests` console command in editor

**For WebSocket/API Tests:**
- External test suite using Python (requests, websockets libraries) or Node.js
- Mock game state fixtures for consistent test data
- Run against standalone server builds

## Error Handling in Current Code

**Validation Pattern** (from `Validation.cpp` lines 7-46):
```cpp
bool UFRMValidation::IsTcpPortAvailable(int32 Port, FString& OutReason)
{
    OutReason.Empty();
    
    if (Port < 1 || Port > 65535)
    {
        OutReason = TEXT("Port is outside valid range 1-65535.");
        return false;
    }
    
    // ... perform operation ...
    
    return bBindSucceeded;
}
```
**Test approach:** Verify boundary conditions (0, 1, 65535, 65536) and actual port availability

**API Request Validation** (from `FRM_Request.cpp` lines 50-68):
```cpp
TSharedPtr<FJsonObject> UFRM_RequestLibrary::TryGetStringField(
    const TSharedPtr<FJsonObject>& JsonObject, 
    const FString& FieldName, 
    FString& OutString, 
    TArray<TSharedPtr<FJsonValue>>& OutResponses)
{
    if (JsonObject->TryGetStringField(FieldName, OutString)) return nullptr;
    
    const TSharedPtr<FJsonObject> JError = GetFieldError(FieldName);
    OutResponses.Add(MakeShared<FJsonValueObject>(JError));
    
    return JError;
}
```
**Test approach:** Verify missing/null/wrong-type fields are caught and appropriate error objects generated

## Code Structure for Testing

**Dependencies to Consider:**
- `AFicsitRemoteMonitoring` has `TFuture<void> WebServer` member — testable by checking state after async operations
- Endpoint functions are static, making them easy to unit test
- Logger categories are global but configurable per test run
- `UWorld*` context needed for game world queries — can be mocked or isolated in test world

**Testable Entry Points:**
- Static endpoint methods: `UTrains::getTrains()`, `UPower::getPower()`, etc.
- Request validation: `UFRM_RequestLibrary::TryGetStringField()`, `TryGetBoolField()`
- JSON conversion: `URemoteMonitoringLibrary::getActorJSON()`, `GetInventoryJSON()`
- Authentication: `AFicsitRemoteMonitoring::GenerateAuthToken()`, validation in `UFRM_Controller::Handler_Frm()`

---

*Testing analysis: 2026-07-15*
