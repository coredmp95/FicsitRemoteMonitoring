---
phase: 03-player-endpoint-reliability
plan: 01
subsystem: api
tags: [unreal-engine, ue5, satisfactory-mod-loader, cpp, json, player-endpoint]

# Dependency graph
requires:
  - phase: 02-thread-safe-websocket-request-handling
    provides: game-thread-marshaled request handling that getPlayer already relies on (bRequireGameThread)
provides:
  - "getPlayer live-actor loop hardened against null dependent getters (GetInventory/GetHealthComponent) — never crashes mid-disconnect"
  - "location.pitch (signed -90..90, from control rotation) on every live getPlayer entry"
affects: [03-02-player-endpoint-reliability, getPlayer-consumers]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "IsValid()-guard-with-safe-default idiom applied to getPlayer's dependent component getters (mirrors GetPlayerName's established shape)"
    - "getPlayer-local JSON key injection into the object returned by a shared read-only helper (getActorJSON), instead of modifying the shared helper"

key-files:
  created: []
  modified:
    - Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp

key-decisions:
  - "Guarded PlayerCharacter cast, GetInventory(), GetHealthComponent(), and GetFGPlayerController() with IsValid() + safe defaults instead of fgcheck()/check() — every null here is a legitimate mid-disconnect runtime condition (D-02)."
  - "pitch injected getPlayer-locally into the TSharedPtr<FJsonObject> returned by getActorJSON, nested at location.pitch — RemoteMonitoringLibrary.cpp untouched (D-03)."
  - "Pitch normalization: raw ControlRotation().Pitch > 180 is treated as a 0..360-style wrap and reduced by 360, then FMath::Clamp to [-90, 90]; default 0.0f when no valid PlayerController."

patterns-established:
  - "Dependent-getter null-safety: capture the pointer to a local, IsValid()-guard it, and only read through it inside the guarded block — never chain -> off an unchecked getter."

requirements-completed: [PLYR-01, PLYR-02]

coverage:
  - id: D1
    description: "getPlayer never crashes on a null cast/GetInventory()/GetHealthComponent() for a live actor mid-disconnect; emits a partial-but-coherent entry with safe defaults"
    requirement: "PLYR-02"
    verification:
      - kind: other
        ref: "bash build/package.sh compile (exit 0, both plugin modules build clean)"
        status: pass
      - kind: manual_procedural
        ref: "Loop curl -sf http://localhost:8080/getPlayer while a real client disconnects; confirm HTTP 200 throughout, server stays alive, entry stays coherent"
        status: unknown
    human_judgment: true
    rationale: "Requires a live dedicated server plus a real Satisfactory game client connect/disconnect cycle — no headless simulation exists for the game's login handshake (per 03-RESEARCH.md Validation Architecture). Deferred to the plan's documented human-check follow-up."
  - id: D2
    description: "Every live getPlayer entry carries location.pitch (signed -90..90, from PlayerController control rotation, default 0.0 with no controller), while RemoteMonitoringLibrary.cpp (getActorJSON/CreateBaseJsonObject) remains unmodified"
    requirement: "PLYR-01"
    verification:
      - kind: other
        ref: "bash build/package.sh compile (exit 0); git diff --stat shows only PlayerLibrary.cpp changed"
        status: pass
      - kind: manual_procedural
        ref: "curl http://localhost:8080/getPlayer | jq '.[].location.pitch' while looking up/down on a connected client; confirm numeric, in [-90,90], tracks look direction; jq '.[].pitch' (root) is null"
        status: unknown
    human_judgment: true
    rationale: "Requires an interactive game client aiming the camera to confirm the served value tracks real look direction — a static/compile check cannot verify runtime accuracy of remote-controller pitch replication (03-RESEARCH.md Open Question 1/A2)."

# Metrics
duration: ~7min
completed: 2026-07-17
status: complete
---

# Phase 3 Plan 1: Null-Safety-Hardened getPlayer + location.pitch Summary

**getPlayer's live-actor loop now guards every dependent getter (GetInventory/GetHealthComponent/GetFGPlayerController) with IsValid() and safe defaults, and every live entry carries a getPlayer-local `location.pitch` sourced from the PlayerController's control rotation.**

## Performance

- **Duration:** ~7 min
- **Started:** 2026-07-17T12:19:54Z (session start, reading plan/context)
- **Completed:** 2026-07-17T12:26:22Z (final commit)
- **Tasks:** 2 completed
- **Files modified:** 1

## Accomplishments
- Removed two known crash sites in `getPlayer` — unchecked `GetInventory()->GetInventoryStacks(...)` and `GetHealthComponent()->GetCurrentHealth()/IsDead()` — replacing them with `IsValid()`-guarded reads that fall back to `Inventory:[]`, `PlayerHP:0`, `Dead:false`.
- Defensively guarded the `Cast<AFGCharacterPlayer>` result too (defense in depth per PLYR-02, even though the class-filtered actor array makes this cast low-risk).
- Removed the stale `//TODO: Find way to get player's name when they are offline` comment and the dead commented-out `PlayerID` line — both superseded by the name-cache design landing in plan `03-02`.
- Added `location.pitch` (signed, clamped to [-90, 90], default `0.0f`) to every live player entry, sourced from `AFGPlayerController::GetControlRotation().Pitch` (camera/look pitch, never actor body rotation), injected getPlayer-locally into the object `getActorJSON` returns — the shared helper itself was not touched.
- No `fgcheck()`/`check()` introduced anywhere in `getPlayer`; `getDoggo`/`getHazards`/`getCreatures` were left untouched (out of scope).

## Task Commits

Each task was committed atomically:

1. **Task 1: Null-safety-harden the getPlayer live-actor loop (PLYR-02, online path)** - `f9a655f` (fix)
2. **Task 2: Inject location.pitch from the control rotation (PLYR-01, D-03)** - `13ac5f1` (feat)

_Note: no plan-metadata commit is included in this list yet — it follows this SUMMARY per the execute-plan protocol._

## Files Created/Modified
- `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp` - `getPlayer` rewritten with `IsValid()` guards + safe defaults on every dependent getter, plus a getPlayer-local `location.pitch` injection; added `#include "FGPlayerController.h"`.

## Decisions Made
- Kept `GetPlayerName(PlayerCharacter)` untouched (already null-safe, read-only per plan) — used as-is for the `Name` field.
- Chose `AFGPlayerController* PlayerController = PlayerCharacter->GetFGPlayerController();` as a named local (not chained inline) so the `IsValid()` guard reads clearly, consistent with the guard style used for `GetInventory()`/`GetHealthComponent()` in the same function.
- Normalized pitch by subtracting 360 only when the raw value exceeds 180 (defends against a 0..360-style storage convention per RESEARCH.md Pattern 2), then applied `FMath::Clamp(RawPitch, -90.f, 90.f)` — matches the plan's exact normalization spec.

## Deviations from Plan

None - plan executed exactly as written. Both tasks matched their `<action>` specs precisely; no Rule 1-4 auto-fixes were needed.

## Issues Encountered
None. `bash build/package.sh compile` succeeded (exit 0) after both Task 1 and Task 2, with no new warnings on the changed player path.

## User Setup Required
None - no external service configuration required.

## Manual Follow-Up Required (not automatable in this environment)

Per the plan's verification section, the following live checks require a real dedicated server + connected Satisfactory game client (not available as an automated gate in this environment, consistent with the project's no-automated-test-framework convention documented in CLAUDE.md):

1. Deploy per `build/RUNBOOK.md`, connect a client, and loop `curl -sf http://localhost:8080/getPlayer` while the client disconnects — confirm HTTP 200 throughout, the server process stays alive, and the disconnecting player's entry stays coherent (no missing keys, no crash in the server log).
2. With a client connected, aim the camera fully up then fully down and `curl -s http://localhost:8080/getPlayer | jq '.[].location.pitch'` after each — confirm the value is present, numeric, within [-90,90], and tracks the look direction; confirm `jq '.[].pitch'` (root-level) is `null`.

Both checks are tracked as `human_judgment: true` coverage items above (D1, D2) pending that live session.

## Next Phase Readiness
- Online-path reliability (PLYR-02) and pitch (PLYR-01) are code-complete and compile clean; `git diff --stat` confirms only `PlayerLibrary.cpp` changed (shared `getActorJSON`/`CreateBaseJsonObject` helpers untouched, preserving the blast-radius limit for `03-02`'s offline-entry work).
- Plan `03-02` (offline players via the name cache + connect hook) can proceed independently — it adds a second enumeration loop over cached player IDs and does not require further changes to the live-actor loop this plan hardened.
- Live verification (see Manual Follow-Up above) should be run before `/gsd-verify-work` closes out the phase.

---
*Phase: 03-player-endpoint-reliability*
*Completed: 2026-07-17*

## Self-Check: PASSED
- FOUND: Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp
- FOUND: .planning/phases/03-player-endpoint-reliability/03-01-SUMMARY.md
- FOUND commit: f9a655f
- FOUND commit: 13ac5f1
