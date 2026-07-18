# Requirements: FicsitRemoteMonitoring

**Defined:** 2026-07-15
**Core Value:** The remote API must return accurate, real-time game state without crashing or corrupting the server

## v1 Requirements

Requirements for this milestone. Each maps to roadmap phases.

### Threading

- [x] **THRD-01**: Inbound WebSocket callbacks (onData/onOpen/onClose) are marshaled to the game thread via AsyncTask, eliminating unsynchronized-access races on `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop`
- [x] **THRD-02**: Outbound WebSocket sends in `PushUpdatedData` (currently called directly from the push-pacing thread) are wrapped in `Loop::defer()`, closing the outbound half of the same thread-ownership violation

### Player Endpoint

- [x] **PLYR-01**: `getPlayer` returns camera/look pitch (signed -90..90 degrees, sourced from the player controller's control rotation, not actor body rotation) as a top-level field, always present with a consistent default
- [x] **PLYR-02**: `PlayerLibrary.cpp` null-checks every cast to `AFGCharacterPlayer` and every dependent component getter; `fgcheck()` crash risks are replaced with conditional returns where nullness is a legitimate runtime condition
- [x] **PLYR-03**: `getPlayer` returns the player's name even after the player has disconnected, via a name cache populated on connect

### Input Validation

- [x] **VALD-01**: `ProcessClientRequest` validates JSON payload structure (endpoint name exists in the registry, required fields present with correct types) before dispatching to endpoint handlers

### Packaging

- [x] **PKG-01**: Icon assets are bundled with the plugin (via `Config/PluginSettings.ini`'s `[StageSettings] +AdditionalNonUSFDirectories=Icons`) so dedicated-server web UI icons render correctly once generated on a client and copied into the source `Icons/` folder before packaging, instead of being silently excluded from packaged builds
- [x] **PKG-02**: A fallback error page (inline string, not a file read) is served when web UI files are missing or unreadable

## v2 Requirements

None deferred — full scope for this milestone is captured above.

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Actor body pitch (`GetActorRotation().Pitch`) for `getPlayer` | Meaningless for bipedal characters; camera/look pitch is the meaningful signal |
| Extending pitch to the shared `getActorJSON` helper (vehicles, drones, trains, creatures) | Different actor types need different pitch semantics; deferred to limit blast radius |
| Per-endpoint authorization / role-based access control | Larger design change, deferred |
| Auth token cryptographic RNG hardening | Not selected for this milestone |
| Data history/archival, API rate limiting, live config reload | Pre-existing gaps, not addressed this milestone |
| Full JSON-schema validation library | Violates the project's no-new-external-dependencies constraint |
| Per-variable locks (`FCriticalSection`) as the threading fix | Root-cause AsyncTask marshaling was chosen instead — locks would patch symptoms, not the cause |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| THRD-01 | Phase 2 | Complete |
| THRD-02 | Phase 2 | Complete |
| PLYR-01 | Phase 3 | Complete |
| PLYR-02 | Phase 3 | Complete |
| PLYR-03 | Phase 3 | Complete |
| VALD-01 | Phase 4 | Complete |
| PKG-01 | Phase 4 | Complete |
| PKG-02 | Phase 4 | Complete |

**Coverage:**

- v1 requirements: 8 total
- Mapped to phases: 8 (100%)
- Unmapped: 0 ✓

---
*Requirements defined: 2026-07-15*
*Last updated: 2026-07-15 after roadmap creation*
