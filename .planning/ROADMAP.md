# Roadmap: FicsitRemoteMonitoring

## Overview

This milestone is a targeted reliability retrofit on an established UE5 plugin, not new-feature work. Before any code change can be built or verified, a foundational phase stands up the Satisfactory modding toolchain on this Linux dev machine so the plugin actually compiles. After that, four vertical slices deliver the eight v1 requirements: first, the WebSocket request-handling pipeline is made thread-safe end-to-end (inbound callback marshaling and outbound send wrapping — two halves of one architectural fix); second, the `getPlayer` endpoint is hardened and enriched as a complete capability (camera pitch, null-safety, and persistent player naming across disconnect all live in the same file and the same endpoint); third, JSON request validation is added on top of the now-guaranteed game-thread invariant from the threading phase; fourth, dedicated-server packaging is fixed so icons and a fallback error page survive a real packaged build. Each phase ships a coherent, independently verifiable capability.

## Phases

**Phase Numbering:**

- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Build Environment Configuration** - The plugin compiles end-to-end against the SML/UE5 toolchain on this Linux dev machine, so every subsequent phase can be built and verified (completed 2026-07-17)
- [x] **Phase 2: Thread-Safe WebSocket Request Handling** - All inbound and outbound WebSocket traffic is marshaled through the game thread, eliminating race-condition crashes and state corruption (completed 2026-07-17)
- [x] **Phase 3: Player Endpoint Reliability** - `getPlayer` returns accurate, crash-safe data — including camera pitch and a persistent player name — regardless of connection state
- [x] **Phase 4: Request Validation Hardening** - Malformed or malicious API requests are rejected with a clear error before reaching endpoint logic (completed 2026-07-19)
- [x] **Phase 5: Dedicated-Server Asset Packaging** - Packaged dedicated-server builds ship working web UI icons and a safe fallback when web UI files are missing (completed 2026-07-19)

## Phase Details

### Phase 1: Build Environment Configuration

**Goal**: The FicsitRemoteMonitoring plugin compiles successfully against the Satisfactory Mod Loader / Unreal Engine 5 modding toolchain on this Linux dev machine, producing a working build — establishing the prerequisite that every subsequent phase can be compiled and verified.
**Mode:** mvp
**Depends on**: Nothing (foundational — must precede all other phases; nothing can be built or verified until this is done)
**Requirements**: Build enablement (prerequisite for THRD-01/02, PLYR-01/02/03, VALD-01, PKG-01/02 — no functional requirement of its own)
**Success Criteria** (what must be TRUE):

  1. The modding toolchain is configured per the Satisfactory modding docs (https://docs.ficsit.app/satisfactory-modding/latest/index.html) using the available local resources — UE at `/mnt/data/UE`, `wwise-cli` on PATH, and the configured `wine` — and the setup is documented so it is reproducible.
  2. The plugin's C++ modules (`FicsitRemoteMonitoring`, `FicsitRemoteMonitoringServer`) compile without errors via Unreal Build Tool / RunUAT against the SML `^3.12.0` dependency.
  3. A full build (packaged plugin and/or editor build) completes end-to-end, confirming that the code changes in later phases can be compiled and their success criteria verified against a real build.

**Plans**: 3/3 plans executed
**Wave 1**

- [x] 01-01-PLAN.md — Symlink plugin into host project, verify SML patch, compile both modules (SC #2)

**Wave 2** *(blocked on Wave 1 completion)*

- [x] 01-02-PLAN.md — Package both platform artifacts (Win64 client + Linux server) via PackagePlugin (SC #3)

**Wave 3** *(blocked on Wave 2 completion)*

- [x] 01-03-PLAN.md — Deploy packaged mod, prove endpoint answers live, finalize runbook (D-03/D-05)

### Phase 2: Thread-Safe WebSocket Request Handling

**Goal**: Concurrent WebSocket client activity (connect, subscribe, disconnect, push updates) is handled safely — all shared server state is mutated only on the game thread, closing both the inbound and outbound halves of the uWebSockets thread-ownership violation.
**Mode:** mvp
**Depends on**: Phase 1 (must be buildable to compile and verify the fix)
**Requirements**: THRD-01, THRD-02
**Success Criteria** (what must be TRUE):

  1. Inbound WebSocket callbacks (`onData`/`onOpen`/`onClose`) mutate `EndpointSubscribers`, `ConnectedClients`, and `bHasRunningPushDataLoop` only via game-thread-marshaled `AsyncTask` calls — never directly from the uWS I/O thread.
  2. Outbound sends in `PushUpdatedData` are wrapped in `Loop::defer()` instead of calling `Client->send()` directly from the push-pacing thread.
  3. The server remains stable — no crash, no corrupted subscriber/client state — under rapid, concurrent client connect/subscribe/disconnect activity.

**Plans**: 3/3 plans executed

**Wave 1**

- [x] 02-01-PLAN.md — Throwaway WS stress harness (concurrent churn + liveness probe), the D-01 verification instrument (SC #3)

**Wave 2** *(blocked on Wave 1 completion)*

- [x] 02-02-PLAN.md — Marshal inbound open/close/subscribe-unsubscribe + bHasRunningPushDataLoop to the game thread with generation guard (THRD-01, SC #1)

**Wave 3** *(blocked on Wave 2 completion)*

- [x] 02-03-PLAN.md — Wrap outbound PushUpdatedData sends + shutdown close loop in Loop::defer() with game-thread snapshot and liveness re-validation (THRD-02, SC #2)

### Phase 3: Player Endpoint Reliability

**Goal**: The `getPlayer` endpoint returns accurate, crash-safe data — including camera/look pitch and a name that survives disconnect — for any player regardless of connection state.
**Mode:** mvp
**Depends on**: Phase 1 (buildable environment). Independent of Phase 2 — different file, no shared code path.
**Requirements**: PLYR-01, PLYR-02, PLYR-03
**Success Criteria** (what must be TRUE):

  1. `getPlayer` response includes a `pitch` field (signed, -90 to 90 degrees, sourced from the player controller's control rotation) that is always present with a consistent default.
  2. Calling `getPlayer` for a player mid-disconnect, or in any state where a cast to `AFGCharacterPlayer` or a dependent component getter would otherwise be null, returns a safe response instead of crashing the server.
  3. `getPlayer` continues to return the correct player name after that player has disconnected, sourced from a name cache populated on connect.

**Plans**: 2/2 plans executed

**Wave 1**

- [x] 03-01-PLAN.md — Null-safety-harden the getPlayer live loop + inject location.pitch (PLYR-01, PLYR-02 online path)

**Wave 2** *(blocked on Wave 1 completion)*

- [x] 03-02-PLAN.md — Name cache + offline-player entries + dedupe (PLYR-03, PLYR-02 offline path). Live checkpoint replaced the planned PostLogin/GetUserID mechanism with a crash-safe GetUniqueId() net-id keyed cache populated from the live loop; verified live on the dedicated server.

### Phase 4: Request Validation Hardening

**Goal**: Malformed or malicious JSON API requests are rejected with a clear error response before reaching endpoint handler logic, instead of risking undefined behavior.
**Mode:** mvp
**Depends on**: Phase 2 (validation logic runs under the game-thread invariant that phase establishes, rather than being added to code paths that might still execute on the WS I/O thread) — and Phase 1 for a buildable environment.
**Requirements**: VALD-01
**Success Criteria** (what must be TRUE):

  1. A request naming an endpoint not present in the registry returns a descriptive error response instead of being dispatched to a handler.
  2. A request with missing required fields, or fields of the wrong type, is rejected before endpoint handler logic executes.
  3. Existing well-formed requests continue to succeed exactly as before — no regression for valid clients.

**Plans**: 3/3 plans executed

**Wave 1**

- [x] 04-01-PLAN.md — Wave-0 malformed-payload WS validation probe (`ws-validation-probe.mjs`, zero-dependency) encoding all VALD-01 cases

**Wave 2** *(blocked on Wave 1 completion)*

- [x] 04-02-PLAN.md — `ValidateWSSubscriptionEnvelope` (strict envelope, GET-only registry match, partial success) + `{"error"}` frame wiring in `ProcessClientRequest`/`OnMessageReceived` (VALD-01)

**Wave 3** *(blocked on Wave 2 completion)*

- [x] 04-03-PLAN.md — Live-verify checkpoint: deploy + probe battery + SC#3 stress-harness regression on the dedicated server

### Phase 5: Dedicated-Server Asset Packaging

**Goal**: Packaged dedicated-server builds ship with working web UI icons and serve a safe fallback page when web UI files are missing, instead of silently breaking on deployment.
**Mode:** mvp
**Depends on**: Phase 1 (packaging is only meaningful once a packaged build can be produced). Independent of the runtime logic in Phases 2–4.
**Requirements**: PKG-01, PKG-02
**Success Criteria** (what must be TRUE):

  1. A packaged (not run-from-source) dedicated-server build includes the icon assets via `Config/PluginSettings.ini` (`[StageSettings] +AdditionalNonUSFDirectories=Icons`), and the web UI renders icons correctly instead of showing broken images.
  2. When web UI files are missing or unreadable, requests to the web UI return a legible inline fallback error page (not a file read) instead of a blank or broken response.

**Plans**: 2/2 plans executed
**UI hint**: yes

**Wave 1**

- [x] 05-01-PLAN.md — PKG-01: correct the packaging record (PluginSettings.ini verify + FilterPlugin.ini inert comment + requirement/SC#1 wording) and document the icon release workflow + zip verification

**Wave 2** *(blocked on Wave 1 completion)*

- [x] 05-02-PLAN.md — PKG-02: SendFallbackPage 503 inline page + two call-site wirings + RUNBOOK fallback smoke battery

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Build Environment Configuration | 3/3 | Complete    | 2026-07-17 |
| 2. Thread-Safe WebSocket Request Handling | 3/3 | Complete    | 2026-07-17 |
| 3. Player Endpoint Reliability | 2/2 | Complete |  |
| 4. Request Validation Hardening | 3/3 | Complete    | 2026-07-19 |
| 5. Dedicated-Server Asset Packaging | 2/2 | Complete    | 2026-07-19 |
