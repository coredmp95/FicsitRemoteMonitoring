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
- ✓ Plugin compiles end-to-end on the Linux SML/UE5 toolchain (build/package pipeline + RUNBOOK) — v1.0
- ✓ WebSocket inbound callbacks marshaled to the game thread via AsyncTask (THRD-01) — v1.0
- ✓ Outbound `PushUpdatedData` sends + shutdown `close()` deferred onto the uWS loop (THRD-02) — v1.0
- ✓ `getPlayer` returns camera/look pitch, now as `location.lookPitch` (PLYR-01) — v1.0
- ✓ `getPlayer` null-safety hardening on all dependent getters (PLYR-02) — v1.0
- ✓ Player name survives disconnect via a net-id-keyed name cache + offline enumeration (PLYR-03) — v1.0
- ✓ Strict JSON envelope validation on the WS subscribe path before dispatch (VALD-01) — v1.0
- ✓ Branded 503 fallback page when the web UI bundle is missing (PKG-02) — v1.0
- ✓ Icon assets staged into packaged dedicated-server builds via `PluginSettings.ini` (PKG-01) — v1.0

### Active

- (none yet — next milestone requirements defined via `/gsd-new-milestone`)

### Out of Scope

- Actor body pitch (`GetActorRotation().Pitch`) & extending pitch to the shared `getActorJSON` helper — was out of scope for our `getPlayer`-only change, but the **upstream maintainer added exactly this** generically via porisius/FicsitRemoteMonitoring#297. We deliberately named our player field `location.lookPitch` (camera/aim) so it coexists with upstream's generic actor `pitch` without a key clash. No further action needed on our side.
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
- No test framework detected in the codebase — verification is manual/compile-time + live dedicated-server probes, consistent with existing project practice

## Current State

- **v1.0 Reliability Retrofit shipped 2026-07-19** — 5 phases, 13 plans; all changes verified live on a deployed Linux dedicated server (WS stress harness, validation probe 8/8, packaging zip + 503 fallback battery).
- Contributed upstream as **porisius/FicsitRemoteMonitoring#298** (base `dev`); the intra-fork PR was closed in its favor.
- Personal integration branch `perso/dev` on the fork carries all the work regardless of upstream acceptance; `dev`/`main` mirror the upstream.
- Known deferred (non-blocking): the `:7777` game Server-API `Frm` `bad_function` route (uWS `:8091` is the primary, working interface) — see `.planning/debug/knowledge-base.md`.

## Constraints

- **Tech stack**: C++20, Unreal Engine 5, uWebSockets (vendored third-party library) — changes must stay within the existing architecture, no new external dependencies
- **Compatibility**: Satisfactory Mod Loader (SML) `^3.12.0` dependency — avoid breaking changes against this constraint
- **Testing**: No automated test framework exists — new code should favor null-safety and defensive checks over relying on test coverage to catch regressions

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use camera/look pitch (control rotation) rather than actor body pitch | Bipedal player actors don't tilt their body; look direction is the meaningful "pitch" for external tools | ✓ Good — live-verified (+59.4/-88.4) |
| Add pitch to `getPlayer` only, not the shared `getActorJSON` helper | Limits blast radius; other actor types may need different pitch semantics | ✓ Good — upstream #297 later added the generic actor pitch separately |
| Fix WebSocket threading via AsyncTask marshaling to the game thread (root cause), not per-variable locks | One architectural fix supersedes three separate lock-based patches | ✓ Good — live-verified (stress harness, 0 leaks/crashes) |
| Include outbound `PushUpdatedData` sends (via `Loop::defer()`) in the threading fix | The push-pacing thread called `send()` directly, violating the same thread-ownership contract | ✓ Good — verified |
| Name the player pitch field `location.lookPitch` (not `pitch`) | Coexist with the generic actor `pitch` field the upstream maintainer added in #297 without a JSON key clash | ✓ Good |
| Contribute upstream to `porisius:dev` via a clean fork branch (strip `.planning/` with `gsd-pr-branch`) | Matches the maintainer's convention (features → `dev`); keeps the PR reviewable | ✓ Good — PR porisius#298 open |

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
*Last updated: 2026-07-19 after v1.0 Reliability Retrofit milestone*
