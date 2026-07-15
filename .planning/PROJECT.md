# FicsitRemoteMonitoring

## What This Is

An Unreal Engine 5 plugin for the Satisfactory dedicated server that exposes an HTTP/WebSocket API for remote monitoring and control of game state. External tools — a bundled web UI, Arduino integrations, custom dashboards — connect to this API to read factory, world, and player data in real time.

## Core Value

The remote API must return accurate, real-time game state without crashing or corrupting the server — reliability of the monitoring channel matters more than feature breadth.

## Requirements

### Validated

- ✓ HTTP/WebSocket remote API with endpoints spanning factory (Power, Logistics, Support), travel (Trains, Drones, Vehicles, Hypertubes), and world (Inventory, Research, Session, Events, Resources, Player, Hazards) domains — existing
- ✓ Real-time push updates to subscribed WebSocket clients via a 5-second loop — existing
- ✓ Bundled web UI (`www/`) consuming the API for visualization — existing
- ✓ Token-based authentication for API access — existing
- ✓ File-based configuration system (`UFRMConfigManager`) — existing

### Active

- [ ] `getPlayer` endpoint returns camera/look pitch (player controller's control rotation, not actor body rotation)
- [ ] WebSocket callbacks (onData/onOpen/onClose) marshaled to the game thread via AsyncTask, eliminating the unsynchronized-access races on `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop`
- [ ] Outbound WebSocket sends in `PushUpdatedData` (currently called directly from the push-pacing thread) wrapped in `Loop::defer()` so the fix covers both the inbound and outbound halves of the uWebSockets thread-ownership violation
- [ ] Player Library null-safety hardening: null checks after casts to `AFGCharacterPlayer`, `fgcheck` crash risks replaced with conditional returns
- [ ] Input validation on JSON payloads in `ProcessClientRequest` (endpoint name and request structure validated before dispatch)
- [ ] Fallback error page when web UI files are missing or unreadable
- [ ] Icon assets bundled with the plugin so dedicated-server web UI icons don't break
- [ ] Player name available in `getPlayer` response even after the player disconnects

### Out of Scope

- Actor body pitch (`GetActorRotation().Pitch`) for `getPlayer` — meaningless for bipedal characters; camera/look pitch chosen instead
- Extending pitch to the shared `getActorJSON` helper (would propagate to vehicles/drones/trains/creatures) — deferred to limit blast radius to `getPlayer` only
- Per-endpoint authorization / role-based access control — larger design change, deferred
- Auth token cryptographic RNG hardening — deferred, not selected for this milestone
- Data history/archival, API rate limiting, live config reload — pre-existing gaps, not addressed this milestone

## Context

- Plugin is at v1.5.2, spanning two UE modules: a runtime client module and a server-only module (`Source/FicsitRemoteMonitoringServer`)
- Codebase mapped via `/gsd-map-codebase` on 2026-07-15 — see `.planning/codebase/`
- Player rotation is currently exposed only as a normalized Yaw-derived `rotation` value inside a shared `location` object (`URemoteMonitoringLibrary::getActorJSON`, reused by ~10 endpoint types). Pitch and Roll are never read from `FRotator` anywhere in the codebase.
- `getPlayer` is implemented in `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp`
- Threading issues (race conditions in `FicsitRemoteMonitoring.cpp`) are pre-existing and documented in `.planning/codebase/CONCERNS.md`
- Linux dev environment setup for SML: https://docs.ficsit.app/satisfactory-modding/latest/Development/Linux/LinuxSetup.html
- No test framework detected in the codebase — verification for this milestone will be manual/compile-time, consistent with existing project practice

## Constraints

- **Tech stack**: C++20, Unreal Engine 5, uWebSockets (vendored third-party library) — changes must stay within the existing architecture, no new external dependencies
- **Compatibility**: Satisfactory Mod Loader (SML) `^3.12.0` dependency — avoid breaking changes against this constraint
- **Testing**: No automated test framework exists — new code should favor null-safety and defensive checks over relying on test coverage to catch regressions

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use camera/look pitch (player controller's control rotation) rather than actor body pitch | Bipedal player actors don't tilt their body; look direction is the meaningful "pitch" for external tools | — Pending |
| Add pitch to `getPlayer` only, not the shared `getActorJSON` helper | Limits blast radius; other actor types (vehicles, drones) may need different pitch semantics later | — Pending |
| Fix WebSocket threading via AsyncTask marshaling to the game thread (root cause), not per-variable locks | One architectural fix supersedes three separate lock-based patches on `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop` | — Pending |
| Include outbound `PushUpdatedData` sends (via `Loop::defer()`) in the threading fix, not just inbound callbacks | Research found the push-pacing thread calls `Client->send()` directly, violating the same uWebSockets thread-ownership contract as the inbound races — fixing only inbound would leave the bug half-fixed | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-07-15 after initialization*
