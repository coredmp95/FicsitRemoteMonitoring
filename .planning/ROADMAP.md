# Roadmap: FicsitRemoteMonitoring

## Overview

This milestone is a targeted reliability retrofit on an established UE5 plugin, not new-feature work. Four vertical slices deliver the eight v1 requirements: first, the WebSocket request-handling pipeline is made thread-safe end-to-end (inbound callback marshaling and outbound send wrapping — two halves of one architectural fix); second, the `getPlayer` endpoint is hardened and enriched as a complete capability (camera pitch, null-safety, and persistent player naming across disconnect all live in the same file and the same endpoint); third, JSON request validation is added on top of the now-guaranteed game-thread invariant from phase one; fourth, dedicated-server packaging is fixed so icons and a fallback error page survive a real packaged build. Each phase ships a coherent, independently verifiable capability.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Thread-Safe WebSocket Request Handling** - All inbound and outbound WebSocket traffic is marshaled through the game thread, eliminating race-condition crashes and state corruption
- [ ] **Phase 2: Player Endpoint Reliability** - `getPlayer` returns accurate, crash-safe data — including camera pitch and a persistent player name — regardless of connection state
- [ ] **Phase 3: Request Validation Hardening** - Malformed or malicious API requests are rejected with a clear error before reaching endpoint logic
- [ ] **Phase 4: Dedicated-Server Asset Packaging** - Packaged dedicated-server builds ship working web UI icons and a safe fallback when web UI files are missing

## Phase Details

### Phase 1: Thread-Safe WebSocket Request Handling
**Goal**: Concurrent WebSocket client activity (connect, subscribe, disconnect, push updates) is handled safely — all shared server state is mutated only on the game thread, closing both the inbound and outbound halves of the uWebSockets thread-ownership violation.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: THRD-01, THRD-02
**Success Criteria** (what must be TRUE):
  1. Inbound WebSocket callbacks (`onData`/`onOpen`/`onClose`) mutate `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop` only via game-thread-marshaled `AsyncTask` calls — never directly from the uWS I/O thread.
  2. Outbound sends in `PushUpdatedData` are wrapped in `Loop::defer()` instead of calling `Client->send()` directly from the push-pacing thread.
  3. The server remains stable — no crash, no corrupted subscriber/client state — under rapid, concurrent client connect/subscribe/disconnect activity.
**Plans**: TBD

### Phase 2: Player Endpoint Reliability
**Goal**: The `getPlayer` endpoint returns accurate, crash-safe data — including camera/look pitch and a name that survives disconnect — for any player regardless of connection state.
**Mode:** mvp
**Depends on**: Nothing (independent of Phase 1 — different file, no shared code path)
**Requirements**: PLYR-01, PLYR-02, PLYR-03
**Success Criteria** (what must be TRUE):
  1. `getPlayer` response includes a `pitch` field (signed, -90 to 90 degrees, sourced from the player controller's control rotation) that is always present with a consistent default.
  2. Calling `getPlayer` for a player mid-disconnect, or in any state where a cast to `AFGCharacterPlayer` or a dependent component getter would otherwise be null, returns a safe response instead of crashing the server.
  3. `getPlayer` continues to return the correct player name after that player has disconnected, sourced from a name cache populated on connect.
**Plans**: TBD

### Phase 3: Request Validation Hardening
**Goal**: Malformed or malicious JSON API requests are rejected with a clear error response before reaching endpoint handler logic, instead of risking undefined behavior.
**Mode:** mvp
**Depends on**: Phase 1 (validation logic runs under the game-thread invariant that phase establishes, rather than being added to code paths that might still execute on the WS I/O thread)
**Requirements**: VALD-01
**Success Criteria** (what must be TRUE):
  1. A request naming an endpoint not present in the registry returns a descriptive error response instead of being dispatched to a handler.
  2. A request with missing required fields, or fields of the wrong type, is rejected before endpoint handler logic executes.
  3. Existing well-formed requests continue to succeed exactly as before — no regression for valid clients.
**Plans**: TBD

### Phase 4: Dedicated-Server Asset Packaging
**Goal**: Packaged dedicated-server builds ship with working web UI icons and serve a safe fallback page when web UI files are missing, instead of silently breaking on deployment.
**Mode:** mvp
**Depends on**: Nothing (independent packaging/Resources concern, unrelated to runtime logic in other phases)
**Requirements**: PKG-01, PKG-02
**Success Criteria** (what must be TRUE):
  1. A packaged (not run-from-source) dedicated-server build includes the icon assets via `Config/FilterPlugin.ini`, and the web UI renders icons correctly instead of showing broken images.
  2. When web UI files are missing or unreadable, requests to the web UI return a legible inline fallback error page (not a file read) instead of a blank or broken response.
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Thread-Safe WebSocket Request Handling | 0/TBD | Not started | - |
| 2. Player Endpoint Reliability | 0/TBD | Not started | - |
| 3. Request Validation Hardening | 0/TBD | Not started | - |
| 4. Dedicated-Server Asset Packaging | 0/TBD | Not started | - |
