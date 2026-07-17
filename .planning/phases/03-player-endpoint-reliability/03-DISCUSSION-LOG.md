# Phase 3: Player Endpoint Reliability - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-07-17
**Phase:** 3-player-endpoint-reliability
**Areas discussed:** Disconnected-player representation, Null-case policy, Pitch placement, Name cache

---

## Disconnected-player representation

| Option | Description | Selected |
|--------|-------------|----------|
| Return an entry (cached name + Online:false + defaults) | getPlayer includes disconnected players enumerated from the name cache, with default values for live-only fields | ✓ |
| Only connected players | Cache only keeps the name correct during the disconnect window; disconnected players drop from the response | |

**User's choice:** Return an entry with cached name + Online:false + defaults.
**Notes:** No last-known-state caching — offline entries use defaults, not stale snapshots. Consistent with the existing `Online` field.

---

## Null-case policy (PLYR-02)

| Option | Description | Selected |
|--------|-------------|----------|
| Partial entry + safe defaults + Online:false | Never crash: return a coherent entry with available fields + defaults for nulls | ✓ |
| Omit the player | Skip the player from the response while data is incomplete | |

**User's choice:** Partial entry + safe defaults + Online:false.
**Notes:** Replace fgcheck()/unchecked derefs with IsValid() guards. Crash sites today: PlayerLibrary.cpp:22 (GetInventory), :34 (GetHealthComponent).

---

## Pitch field placement

| Option | Description | Selected |
|--------|-------------|----------|
| Top-level `pitch` | Matches PLYR-01's literal "top-level field" wording | |
| Inside `location` (next to yaw) | getPlayer-local injection into the shared-helper-produced location object; groups rotation data | ✓ |

**User's choice:** Inside `location`, alongside the yaw `rotation` (getPlayer-local injection; shared getActorJSON NOT modified). Signed -90..90 from control rotation, default 0.0.
**Notes:** User pushed back on the top-level recommendation ("Pourquoi pas dans location?"). Deliberate deviation from PLYR-01's literal "top-level" wording for API cleanliness, while still honoring the intent (don't touch the shared helper). Discussed the blast-radius trade-off (modifying getActorJSON would affect vehicles/drones/trains/creatures — rejected).

---

## Name cache

| Option | Description | Selected |
|--------|-------------|----------|
| Stable platform/Epic ID, session-persistent, no eviction | Keyed by stable user ID, populated on connect, in-memory whole session, bounded so no eviction needed | ✓ |
| PlayerState key + bounded eviction | LRU/size-capped eviction | |

**User's choice:** Stable platform/Epic user ID, session-persistent, no eviction.
**Notes:** Also serves as the enumeration source for disconnected-player entries.

## Claude's Discretion

- Exact FG connect hook, stable-ID accessor, control-rotation getter, and the precise default JSON shape of an offline/partial entry — left to research/planning within D-01..D-04.

## Deferred Ideas

- Extending pitch to the shared getActorJSON helper — out of scope.
- Caching last-known offline state (position/HP) — not done; offline entries use defaults.
