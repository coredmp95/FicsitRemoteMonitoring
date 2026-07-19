---
gsd_state_version: 1.0
milestone: v1.0
milestone_name: Reliability Retrofit
status: Awaiting next milestone
stopped_at: Completed 05-02-PLAN.md
last_updated: "2026-07-19T09:18:54.590Z"
last_activity: 2026-07-19
last_activity_desc: Milestone v1.0 completed and archived
progress:
  total_phases: 5
  completed_phases: 5
  total_plans: 13
  completed_plans: 13
current_phase: 05
current_phase_name: Dedicated-Server Asset Packaging
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-07-19)

**Core value:** The remote API must return accurate, real-time game state without crashing or corrupting the server — reliability of the monitoring channel matters more than feature breadth.
**Current focus:** v1.0 shipped (PR porisius#298 open) — planning next milestone

## Current Position

Phase: Milestone v1.0 complete
Plan: —
Status: Awaiting next milestone
Last activity: 2026-07-19 — Milestone v1.0 completed and archived

## Performance Metrics

**Velocity:**

- Total plans completed: 11
- Average duration: N/A
- Total execution time: 0 hours

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| 1 | 3 | - | - |
| 2 | 3 | - | - |
| 05 | 2 | - | - |
| 04 | 3 | - | - |

**Recent Trend:**

- Last 5 plans: N/A
- Trend: N/A

*Updated after each plan completion*
**Per-Plan Metrics:**

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 01 P01-01 | 25min | 2 tasks | 2 files |
| Phase 01 P01-02 | ~30min | 2 tasks | 2 files |
| Phase 01 P03 | 25min | 2 tasks | 1 files |
| Phase 02 P01 | 25min | 2 tasks | 2 files |
| Phase 02 P02 | 15min | 3 tasks | 2 files |
| Phase 02 P03 | 6min | 3 tasks | 1 files |
| Phase 03 P01 | 7min | 2 tasks | 1 files |
| Phase 04 P01 | 5min | 1 tasks | 1 files |
| Phase 04 P02 | 12min | 2 tasks | 2 files |
| Phase 05 P01 | 1min | 3 tasks | 4 files |
| Phase 05 P02 | 3min | 3 tasks | 4 files |

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- Roadmap: Use camera/look pitch (control rotation), not actor body pitch, for `getPlayer` — bipedal actors don't tilt their body.
- Roadmap: Fix WebSocket threading via AsyncTask marshaling to the game thread (root cause), not per-variable locks.
- Roadmap: Include outbound `PushUpdatedData` sends (via `Loop::defer()`) in the Phase 1 threading fix, not just inbound callbacks — closes both halves of the same thread-ownership violation.
- Roadmap: Bundle all three `getPlayer` fixes (pitch, null-safety, name-cache) into one phase — same file, same endpoint, one shippable capability, rather than splitting by defect severity.
- Roadmap: Sequence Request Validation (now Phase 4) after Thread-Safe WebSocket Request Handling (now Phase 2) — validation logic should run under the game-thread invariant the threading phase establishes.
- Roadmap: Added a foundational Build Environment Configuration phase as the new Phase 1 (renumbering the four reliability phases to 2–5) — nothing can be compiled or verified until the SML/UE5 toolchain builds the plugin on this Linux dev machine (UE at /mnt/data/UE, wwise-cli, wine).
- [Phase ?]: Manually applied SML header patch after build.cs auto-apply silently skipped it (line-index check bug); left build.cs unmodified per threat model accept disposition
- [Phase ?]: build/package.sh has no shebang (literal set -euo pipefail as line 1 to match plan's exact acceptance criteria); must be invoked via 'bash build/package.sh <stage>', not executed directly
- [Phase ?]: Cloned only ArduinoKit (not DiscIt) into SatisfactoryModLoader/Mods/ArduinoKit — the cook failure only referenced ArduinoKit; DiscIt was never cloned since it did not surface as a dependency in practice
- [Phase ?]: After cloning ArduinoKit, a second-order 'module could not be found' cook failure was resolved by re-running the existing compile stage (Rule 3 blocking-issue fix) before re-packaging with -nocompileeditor, rather than treating it as a new architectural checkpoint
- [Phase ?]: Documented canonical :8080/api/getWorldInv smoke test as RUNBOOK.md headline, with port-override note for colocated-client setups
- [Phase ?]: Added GameFeatures-vs-Mods deploy path as explicit Known pitfalls entry (root cause of a prior live-verification debug session)
- [Phase ?]: Used Node built-in WebSocket/fetch (v24.15.0) instead of npm ws package for the D-01 stress harness — zero new dependency, ws was audited and rejected in RESEARCH.md
- [Phase ?]: Harness pass criterion reads ConnectedClients/EndpointSubscribers baseline from existing LogHttpServer connection-count log lines (no new debug endpoint added)
- [Phase ?]: Retired OnClientDisconnected; folded its EndpointSubscribers cleanup into wsBehavior.close's marshaled game-thread block (THRD-01)
- [Phase ?]: Unified endpoints-array/endpoints-string subscribe/unsubscribe forms in ProcessClientRequest behind one marshaled loop body, fixing a TMap::operator[] side effect (Rule 1 auto-fix)
- [Phase ?]: bHasRunningPushDataLoop writes are now fully game-thread owned: true set synchronously by StartWebSocketPushDataLoop's marshaled caller, false marshaled back via AsyncTask(GameThread)+TWeakObjectPtr
- [Phase ?]: PushUpdatedData uses a synchronous FThreadSafeBool spin-wait game-thread hop (mirrors CallEndpoint's existing hop) rather than fire-and-forget AsyncTask, since the push-pacing thread's job is this periodic wait and it never blocks the uWS loop thread (D-02 governs only the inbound path).
- [Phase ?]: Every Loop::defer() callback captures TWeakObjectPtr<AFicsitRemoteMonitoring> instead of raw this, since WebServer.Reset() doesn't join the loop thread and a deferred callback can run after the subsystem is destroyed.
- [Phase ?]: getPlayer null-safety uses IsValid()+safe-default idiom (not fgcheck) on Cast/GetInventory/GetHealthComponent/GetFGPlayerController per D-02
- [Phase ?]: location.pitch injected getPlayer-locally into getActorJSON's returned object; shared helper untouched per D-03
- [Phase ?]: Wave-0 WS validation probe (ws-validation-probe.mjs) mirrors ws-stress-harness.mjs conventions exactly (DEFAULTS/printUsage/parseArgs/Node built-in WebSocket) — each of the 8 VALD-01 cases opens a fresh connection to keep frame-collection windows isolated
- [Phase ?]: VALD-01: WS envelope validation via ValidateWSSubscriptionEnvelope — strict TryGet*+EJson::String, GET-only registry match, D-03 partial-success batching capped at 20 problems
- [Phase ?]: Did not edit Config/FilterPlugin.ini as a functional fix (per D-02) — it is a genuine no-op for build/package.sh's Alpakit PackagePlugin/BuildCookRun pipeline; marked it inert with a comment instead, and corrected PKG-01/SC#1 to name Config/PluginSettings.ini as the real bundling mechanism
- [Phase ?]: DocsURL is a file-scope static const FString in FicsitRemoteMonitoring.cpp (matches FicsitRemoteMonitoring.uplugin) rather than a new IPluginManager lookup
- [Phase ?]: Page-vs-sub-resource discriminator (FPaths::GetExtension == empty/html/htm) applied identically at both fallback call sites, reusing already-computed RelativePath/Extension variables
- [Phase ?]: Did not add path-traversal sanitization or touch the /Icons/* handler — pre-existing gap accepted per threat register, out of scope for PKG-02

### Pending Todos

None yet.

### Blockers/Concerns

- Phase 1: Toolchain assembly (UE at `/mnt/data/UE`, `wwise-cli`, `wine`) must be validated by an actual successful compile — treat build success, not just configuration steps, as the phase's proof; capture the exact build/package commands so later phases can re-run them.
- Phase 2: uWS per-connection callback ordering guarantee under `AsyncTask` is empirically reliable but not formally documented — verify during Phase 2 planning, or add a defensive `ConnectedClients.Contains(ws)` re-check rather than assuming FIFO ordering holds under load.
- Phase 3 (RESOLVED): camera pitch clamp range verified live — control-rotation pitch tracked to +59.4 (up) / -88.4 (down), within the documented signed [-90,90] range.
- Phase 5: `Config/FilterPlugin.ini` currently has no active entries — verify the fix against an actual packaged CI artifact, not just editor/run-from-source testing, since the packaging gap is invisible in-editor.
- Phase 3 (RESOLVED, key learning): `AFGPlayerState::GetUserID()` SIGSEGVs on a dedicated server (asserts on an unset unique-net-id TSharedPtr) — both from a PostLogin hook AND from a normal getPlayer poll on an online player. Never call it. The crash-safe stable-id path is `APlayerState::GetUniqueId().IsValid()` + `.ToString()` (engine accessor, null-checks internally), which requires linking the first-party `CoreOnline` module in build.cs. Also: on this dedicated server disconnected players PERSIST as world actors retaining their name/HP/position with Online:false (research had assumed they vanish), so the offline-cache branch is a rarely-hit safety net and must be deduped by display name, not just net-id.

### Roadmap Evolution

- Phase 1 inserted after Phase 0: Build Environment Configuration added as new Phase 1; prior reliability phases renumbered 1->2, 2->3, 3->4, 4->5 (foundational, non-urgent prerequisite so the plugin can be compiled/verified on this Linux dev machine)

## Deferred Items

Items acknowledged and carried forward from previous milestone close:

| Category | Item | Status | Deferred At |
|----------|------|--------|-------------|
| debug | `:7777` game Server-API `Frm` `bad_function` route (uWS `:8091` is the primary, working interface) — see `debug/knowledge-base.md` | non-blocking | 2026-07-19 (v1.0 close) |

## Session Continuity

Last session: 2026-07-18T17:03:29.014Z
Stopped at: Completed 05-02-PLAN.md
Resume file: None

## Operator Next Steps

- Start the next milestone with /gsd-new-milestone
