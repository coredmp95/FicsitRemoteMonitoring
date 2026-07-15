# Project Research Summary

**Project:** FicsitRemoteMonitoring (Satisfactory Mod Loader plugin, v1.5.2)
**Domain:** UE5 C++ plugin — WebSocket/HTTP remote monitoring API (reliability/hardening milestone)
**Researched:** 2026-07-15
**Confidence:** MEDIUM

## Executive Summary

This milestone is not new-product work — it's a targeted reliability retrofit on an established UE5 plugin that exposes a WebSocket/HTTP monitoring API for Satisfactory dedicated servers. Research across stack, features, architecture, and pitfalls converges on one dominant theme: three uWebSockets I/O-thread callbacks (`open`/`close`/`message`) and a separate push-loop thread currently mutate shared game-thread state (`EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop`) without synchronization. The correct, idiomatic UE5 fix — already precedented elsewhere in this codebase — is to marshal all inbound callback bodies onto the game thread via `AsyncTask(ENamedThreads::GameThread, ...)` with `TWeakObjectPtr` captures, rather than patching each shared variable with individual locks (explicitly rejected in PROJECT.md). Architecture research surfaces a second, symmetric half of the same defect that the milestone's stated scope doesn't explicitly name: `PushUpdatedData`'s direct `Client->send()` calls from a third (push-pacing) thread violate uWebSockets' own thread-ownership contract independently of the TMap/TSet races, and should be explicitly scoped in or documented as a residual risk rather than silently left unfixed.

The remaining six requirements are lower-risk, mostly independent, additive fixes: null-safety hardening in `PlayerLibrary.cpp` (replacing unguarded `Cast<>`/`fgcheck()` with `IsValid()` + early-return, matching the codebase's existing 20+ call-site convention), input validation in `ProcessClientRequest` before dispatch (hand-rolled, no new JSON-schema dependency — the project explicitly disallows new external dependencies), a new `Pitch` field on `getPlayer` sourced from `APawn::GetControlRotation().Pitch` (not actor body rotation, which is always ~0 for bipedal characters), player-name caching across disconnect, a fallback error page for missing web-UI files, and bundling icon assets so they survive packaging for dedicated servers. Feature research confirms none of these introduce new capabilities requiring roadmap-level product decisions — they're bug/gap closures against already-documented issues in `CONCERNS.md`.

The primary risk is under-scoping the threading fix (fixing only the documented three variables, not the symmetric outbound-send hazard) and reintroducing the exact bug class via careless pointer capture (raw `this`/`ws` in `AsyncTask` lambdas instead of `TWeakObjectPtr` + liveness re-checks). Secondary risks are schema-compatibility mistakes when adding the `Pitch` field (wrong angle convention, conditional presence breaking embedded/Arduino JSON clients) and packaging blind spots (`Config/FilterPlugin.ini` currently has no active entries, so `Icons/`/`www/` folders are silently excluded from released dedicated-server builds even though they work fine when running from source — this is invisible in editor testing and must be verified against an actual packaged CI artifact).

## Key Findings

### Recommended Stack

No new dependencies are introduced or needed; everything uses APIs already present via Engine/CoreUObject/SML. The core fix is `AsyncTask(ENamedThreads::GameThread, ...)` for thread marshaling (extending an existing pattern already used twice in this codebase) combined with `TWeakObjectPtr<AFicsitRemoteMonitoring>` captures and `IsValid()` re-validation on the game-thread side. Null-safety work should follow the codebase's existing, dominant idiom (`Cast<T>()` + `IsValid()` + early return/continue), reserving `fgcheck()` (which — unlike UE's `check()` — is compiled into Shipping builds) only for true unrecoverable invariants, not per-request/per-actor data that can legitimately be null. JSON validation extends the existing hand-rolled `Libraries/Validation.h` rather than adopting a schema library.

**Core technologies:**
- `AsyncTask(ENamedThreads::GameThread, ...)` — marshal uWS I/O-thread callbacks onto the game thread — idiomatic UE5 fire-and-forget pattern, already precedented in this file
- `TWeakObjectPtr<AFicsitRemoteMonitoring>` — safe UObject capture across the thread hop — prevents use-after-free when the subsystem is torn down mid-flight
- `IsValid()` after `Cast<T>()` — established 20+ call-site convention in this codebase — catches pending-kill/GC'd objects that a raw nullptr check misses
- `APawn::GetControlRotation().Pitch` — correct source for player look/camera pitch — internally null-safe (falls back to actor rotation if no controller), unlike actor body rotation which is always ~0 for bipedal characters
- Extended `Libraries/Validation.h` — request-shape validation before dispatch — matches project's "no new external dependencies" constraint

### Expected Features

All seven requirements are pre-scoped, already-committed "Active" items from PROJECT.md — this is not a feature-triage exercise. Feature research frames them as severity-ordered defect closures, not competitive product decisions.

**Must have (table stakes for a trusted, unattended monitoring API):**
- Thread-safe WebSocket callback marshaling (AsyncTask) — P1, HIGH severity (heap corruption/crash risk)
- Null-checks after casts / fgcheck removal in PlayerLibrary.cpp — P1, HIGH severity (server crash on null deref)
- Input validation in ProcessClientRequest — P1, MEDIUM severity (malformed/malicious payload risk)
- Icon assets bundled with plugin for dedicated servers — P1, MEDIUM severity (broken UI on primary deployment target)

**Should have (still committed, lower urgency):**
- Fallback error page when web UI files are missing — P2
- Player name cached and retrievable after disconnect — P2
- Camera/look pitch exposed in `getPlayer` — P2, the one genuinely new capability in this milestone (no other Satisfactory mod exposes look-direction data)

**Explicitly out of scope (anti-features, do not add):**
- Full JSON-schema validation library (violates no-new-dependencies constraint)
- Per-variable locks instead of AsyncTask marshaling (patches symptoms, not root cause — rejected in PROJECT.md)
- Extending pitch to all actor types via `getActorJSON` (different, non-comparable pitch semantics per actor type)
- Per-endpoint authorization/RBAC, full WebSocket reconnection/replay protocol, auth-token RNG hardening (all explicitly deferred in PROJECT.md)

### Architecture Approach

Two thread boundaries exist, not one: uWS loop thread → game thread (inbound, the milestone's named scope) and game thread/push-pacing thread → uWS loop thread (outbound, via `Loop::defer()` — the only uWS API documented as callable from any thread). The recommended pattern is "marshal at the callback entry point, not inside `ProcessClientRequest`": every uWS callback should copy its payload into an owned value type and immediately enqueue `AsyncTask(GameThread, ...)`, returning without touching shared state — making "WS thread never touches shared containers" a checkable, greppable invariant rather than something re-verified deep in call chains.

**Major components:**
1. `wsBehavior.open/close/message`, `app.post` `onData` lambdas — copy-then-enqueue only, runs on uWS loop thread
2. `ProcessClientRequest`/`OnClientDisconnected` — parses JSON, mutates `EndpointSubscribers`/`ConnectedClients` — game thread only, post-fix
3. `PushUpdatedData` — iterates subscribers, builds JSON — game thread (mostly already true)
4. Outbound send step (new/decision-pending) — wraps `Client->send()` in `Loop::defer()` to satisfy uWS's thread-ownership contract — currently violated by the push-pacing thread's direct sends, a related defect not explicitly named in PROJECT.md's scope
5. `StartWebSocketPushDataLoop`'s raw thread — becomes pacing-only (Option A, minimal diff) or is retired in favor of `FTSTicker` (Option B, larger change — recommend as fast-follow, not this milestone)

### Critical Pitfalls

1. **Raw pointer capture in AsyncTask lambdas** — capturing `this`/`ws` by value instead of `TWeakObjectPtr` + re-validation produces intermittent, load-dependent crashes that look "fixed" in casual dev testing and then fail in production under real connect/disconnect churn. Always capture `TWeakObjectPtr<AFicsitRemoteMonitoring>`, re-validate with `.Get()`, and treat socket liveness as `ConnectedClients.Contains(ws)` checked on the game thread — never dereference `ws` directly to test validity.
2. **Fixing only the inbound half of the threading bug** — auditing `EndpointSubscribers`/`ConnectedClients`/`bHasRunningPushDataLoop` reads/writes without also auditing every outbound `ws->send()`/`res->end()` call leaves a second, symmetric uWS thread-ownership violation live. Must explicitly decide whether outbound sends get `Loop::defer()`-wrapped this milestone, or document the gap as a known residual risk — not silently declare the threading bug "fixed."
3. **Angle-convention inconsistency on the new `Pitch` field** — the existing `rotation` field uses a bespoke 0-360-north-relative transform; naively adding raw UE-native signed pitch without documenting the different convention will break client assumptions. Do not apply yaw-style `fmod` wrapping to pitch; clamp near ±90 instead, and document the sign/range explicitly.
4. **Conditional field presence breaking embedded/fixed-schema JSON clients** — FRM has real Arduino/dashboard consumers; omitting `Pitch` (or any new field) only when data is unavailable, rather than emitting a consistent default, breaks naive parsers. Always emit the key with a sane default.
5. **Non-`.uasset` folders silently excluded from packaged builds** — `Config/FilterPlugin.ini` currently has no active entries, so `Icons/` and `www/` never make it into released dedicated-server archives despite working when run from source. This is invisible in editor testing; must be verified against an actual CI-packaged zip.

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: WebSocket Thread-Safety Marshaling
**Rationale:** Highest-severity defect (heap corruption/crash), and other work benefits from a stable "always on game thread" invariant once this lands. Architecture research's suggested build order (wrap all four WS entry points → move shared-state logic to assume game-thread-only → resolve push-loop timing → decide the outbound-send scoping question) should structure this phase's internal steps.
**Delivers:** All uWS callbacks (`open`/`close`/`message`, POST `onData`) marshaled via `AsyncTask(GameThread, ...)` with `TWeakObjectPtr` captures; `EndpointSubscribers`/`ConnectedClients`/`bHasRunningPushDataLoop` mutated only on the game thread; explicit decision (not silent omission) on whether outbound `Loop::defer()` wrapping is included this milestone.
**Addresses:** Thread-safe WebSocket callback marshaling (table stakes, P1)
**Avoids:** Pitfall 1 (dangling pointer capture), Pitfall 2 (partial marshal / outbound-send gap)

### Phase 2: Player Library Null-Safety Hardening
**Rationale:** Second-highest severity (server crash on null deref), independent of the threading fix, touches a different file (`PlayerLibrary.cpp`) with no shared code path — can be sequenced immediately after or in parallel once Phase 1's game-thread invariant is established.
**Delivers:** Null checks after every `Cast<AFGCharacterPlayer>()` and component getter (`GetInventory()`, `GetHealthComponent()`) in disconnect-sensitive paths; `fgcheck()` replaced with conditional returns where nullness is a legitimate runtime condition (player mid-disconnect), not a programmer error; player-name cache populated on connect and consulted as final fallback.
**Addresses:** Null-checks/fgcheck removal (P1), player name cached across disconnect (P2) — these two are naturally bundled since both concern player state surviving disconnect
**Avoids:** Pitfall 5 (stale pointer access on disconnect)

### Phase 3: Input Validation in ProcessClientRequest
**Rationale:** Depends conceptually on Phase 1 — validation logic should run on the (now-guaranteed) game thread rather than being added to code paths that might still execute on the WS thread pre-fix. Sequencing the threading fix first gives this phase a simple invariant to build on.
**Delivers:** Structural/type validation of JSON request payloads (endpoint-name registry membership, required-field presence/type) before dispatch to endpoint handlers, using the existing `Libraries/Validation.h` conventions and `AddErrorJson` + HTTP 4xx response pattern.
**Addresses:** Input validation before dispatch (table stakes, P1)
**Avoids:** Security Mistake — validating endpoint name only, not nested field structure

### Phase 4: getPlayer Camera Pitch Field
**Rationale:** Fully independent (touches only `PlayerLibrary.cpp` read logic, no shared code path with threading/validation/file-serving). The one genuinely new capability in this milestone; can land any time after Phase 2 touches the same file (sequence to avoid merge conflicts only, not a functional dependency).
**Delivers:** New `Pitch` field on `getPlayer`, sourced from `APawn::GetControlRotation().Pitch`, signed range ~-90..90 degrees, documented convention distinct from the existing yaw `rotation` field, always present with a consistent default (including offline/no-controller cases).
**Addresses:** Camera/look pitch differentiator (P2)
**Avoids:** Pitfall 3 (angle-convention inconsistency), Pitfall 4 (conditional field presence)

### Phase 5: Dedicated-Server Asset Packaging (Icons + Web UI Fallback)
**Rationale:** Independent packaging/Resources concern, unrelated to runtime logic in the other phases. Can be built and verified in parallel with any other phase, but should land together since both icon bundling and the fallback error page share the same root packaging-verification requirement.
**Delivers:** `Config/FilterPlugin.ini` entries whitelisting `Icons/` and `www/` for staging into packaged dedicated-server archives; icon PNGs bundled as loose files rather than runtime-extracted from client assets; a fallback error page for missing/unreadable web UI files, implemented as an inline C++ string literal (not a file read) to avoid inheriting the same packaging gap it exists to cover.
**Addresses:** Icon assets bundled with plugin (P1), fallback error page (P2)
**Avoids:** Pitfall 6 (non-.uasset folders excluded from packaged builds), Pitfall 7 (fallback page inheriting the same packaging gap)

### Phase Ordering Rationale

- Phase 1 (threading) is sequenced first because it establishes a "you're always on the game thread here" invariant that Phase 3 (validation) explicitly depends on, and because it's the highest-severity defect (crash/corruption class).
- Phase 2 (null-safety) is sequenced early because it's the second-highest severity defect and is fully independent of threading — no reason to delay it behind Phase 1 except that both eventually touch shared understanding of "what's safe to dereference when."
- Phases 4 and 5 are independent, additive, lower-urgency (P2) work that can be parallelized against Phases 1-3 without blocking — architecture and feature research both confirm no shared code paths.
- This ordering avoids Pitfall 2 (declaring the threading bug fixed while only addressing half of it) by treating Phase 1 as a single phase that must explicitly resolve the outbound-send question, not split arbitrarily across phases in a way that could let the outbound half get silently dropped.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1 (WebSocket Thread-Safety Marshaling):** Needs explicit design-time verification of uWS's per-connection callback ordering guarantee and a firm decision on `Loop::defer()` scoping for outbound sends — architecture research flagged this as a "verify explicitly, don't assume" item, not a solved question.
- **Phase 4 (getPlayer Camera Pitch Field):** Needs in-editor empirical verification of `AFGCharacterPlayer`'s actual camera pitch clamp range (SML/Coffee Stain may have customized `ViewPitchMin`/`ViewPitchMax` beyond UE defaults) before locking the documented field range.

Phases with standard patterns (skip research-phase):
- **Phase 2 (Player Library Null-Safety Hardening):** Directly extends an already-established, 20+ call-site codebase convention (`Cast<>` + `IsValid()`); no open design questions.
- **Phase 3 (Input Validation):** Extends existing `Libraries/Validation.h` patterns; well-scoped, no new architecture.
- **Phase 5 (Asset Packaging):** Standard UE plugin packaging fix (`FilterPlugin.ini` whitelisting); mechanically well-documented in research.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Official Epic docs (Context7) for API signatures; codebase-grounded for conventions; cross-checked web sources for threading pitfalls. No new dependencies to evaluate, which reduces overall risk. |
| Features | MEDIUM | Engine/plugin-packaging conventions well-corroborated by official docs; the `Pitch` field shape has no direct Satisfactory-modding precedent, so that specific recommendation is a LOW-confidence extrapolation from general UE convention. |
| Architecture | MEDIUM | Current-behavior analysis is HIGH confidence (read directly from source); external pattern guidance (uWS threading contract, AsyncTask ordering guarantees) is MEDIUM — cross-checked community/maintainer-adjacent sources, no single canonical Epic doc covers this exact uWS+UE5 integration scenario. |
| Pitfalls | MEDIUM | General UE5/uWebSockets/API-design findings are web-sourced and cross-checked across multiple independent sources; codebase-specific findings (exact line numbers, existing conventions) are HIGH confidence, verified directly by reading this repo. |

**Overall confidence:** MEDIUM

### Gaps to Address

- **uWS per-connection callback ordering guarantee:** Architecture research relies on an empirically-reliable-but-not-formally-documented assumption that `AsyncTask` preserves FIFO order for jobs enqueued from a single producer thread onto a single named thread. Verify this explicitly (or add a defensive re-check via `ConnectedClients.Contains(ws)`) during Phase 1 planning rather than assuming it holds under load.
- **Outbound-send scoping decision:** PROJECT.md's Active scope names only `onData/onOpen/onClose` (inbound), but architecture and pitfalls research both independently identified `PushUpdatedData`'s direct `Client->send()` as the same defect class on the outbound path. This must be an explicit, recorded decision (in scope this milestone, or documented residual risk) — not resolved by omission.
- **`AFGCharacterPlayer`'s actual camera pitch clamp range:** No Satisfactory-modding precedent exists for a pitch field; confirm empirically in-editor before finalizing the documented range/sign convention for the new `Pitch` field.
- **`docs.ficsit.app` fgcheck() semantics:** Stack research could not directly fetch `docs.ficsit.app`'s debugging documentation (HTTP 403 during research); recommend consulting the SML source directly for the `fgcheck` macro definition before finalizing which call sites are safe to convert to conditional returns.

## Sources

### Primary (HIGH confidence)
- Direct codebase inspection (this repo, commit `453ad8d`) — `FicsitRemoteMonitoring.cpp`, `FicsitRemoteMonitoring.h`, `PlayerLibrary.cpp`, `RemoteMonitoringLibrary.cpp`, `Config/FilterPlugin.ini`, `.github/workflows/build.yml`, `.planning/codebase/CONCERNS.md`, `.planning/codebase/TESTING.md`
- Context7 `/websites/dev_epicgames_unreal-engine` (UE 5.7 official docs) — `APawn::GetControlRotation()`, `Cast<>()`, TaskGraph/AsyncTask reference points
- `FTSTicker::Tick` — Unreal Engine 5.6/5.7/5.8 Documentation (official Epic API docs)

### Secondary (MEDIUM confidence)
- uNetworking/uWebSockets GitHub Discussions #1200 and #1050 — thread-ownership contract, `Loop::defer()` as the only cross-thread-safe API
- voithos.io "Creating UObjects From Async Threads" — TWeakObjectPtr capture guidance, cross-checked against multiple sources
- Epic Developer Community Forums threads on AsyncTask capture lifetime, PlayerState/Character nulls on logout
- Zalando REST API guidelines / Zuplo API versioning — JSON backward-compatibility conventions applied to the new `Pitch` field

### Tertiary (LOW confidence)
- WebSearch summary of `docs.ficsit.app` fgcheck() semantics (direct fetch blocked, HTTP 403) — verify directly during implementation
- General WebSocket/game-server architecture articles (oneuptime.com, websocket.org, DraftKings blog) — used only to validate that server-side state caching is standard, not for implementation specifics
- C++ JSON-schema-validator library docs (nlohmann, jsoncons) — used only to characterize the rejected alternative pattern

---
*Research completed: 2026-07-15*
*Ready for roadmap: yes*
