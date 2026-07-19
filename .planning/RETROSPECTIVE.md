# Project Retrospective

*A living document updated after each milestone. Lessons feed forward into future planning.*

## Milestone: v1.0 — Reliability Retrofit

**Shipped:** 2026-07-19
**Phases:** 5 | **Plans:** 13 | **Tasks:** 26

### What Was Built
- Linux SML/UE5 build+package pipeline (`build/package.sh`, `build/RUNBOOK.md`) so the plugin compiles and packages on this dev machine.
- End-to-end thread-safe WebSocket handling: inbound callbacks marshaled to the game thread, outbound sends/close deferred onto the uWS loop, guarded by a ClientID generation-tag registry.
- `getPlayer` reliability: crash-safe getters, `location.lookPitch` (camera pitch), and disconnect-surviving player names via a net-id-keyed cache.
- Strict WS subscribe-envelope validation (`ValidateWSSubscriptionEnvelope`) rejecting malformed input before dispatch.
- Dedicated-server packaging: branded 503 fallback when the web UI is missing, verified icon staging, plus zero-dependency Node WS stress + validation harnesses.

### What Worked
- **Live verification against a real deployed dedicated server** caught bugs a compile never could (two runtime crashes in the player name cache; the C4459 MSVC-only unity-build shadow that only surfaces in a full Windows package).
- Zero-dependency Node harnesses (built-in `WebSocket`/`fetch`) gave repeatable regression checks with no new deps — reused across phases.
- Root-cause threading fix (game-thread marshaling + generation tags) instead of per-variable locks kept the change coherent.

### What Was Inefficient
- Two phases (3 and 4) were fully verified but left in `human_needed` and never formally closed — surfaced late (at milestone close) and needed retroactive canonicalization.
- The initial PR targeted `main` and was intra-fork; had to be re-checked against the maintainer's convention and re-opened against `porisius:dev`. A base-branch check belongs earlier.
- Field naming (`pitch`) collided conceptually with an in-flight upstream PR (#297); caught in review and renamed to `lookPitch` — checking open upstream PRs before naming public fields would have avoided the churn.

### Patterns Established
- Contribute upstream via a clean fork branch (`gsd-pr-branch` strips `.planning/`) targeting `porisius:dev`, never `main`.
- Keep a personal integration branch (`perso/dev`) that carries all work regardless of upstream acceptance.
- Verify packaging/runtime behavior with a full `package` + live deploy, not just `compile` (Linux-only compile misses Windows MSVC warnings-as-errors).

### Key Lessons
1. On this project, "verified" means **live on a deployed dedicated server** — the no-test-framework constraint makes runtime probes the real gate.
2. Formally close each phase (canonicalize verification, run the security gate) as you go; don't let bookkeeping pile up to milestone close.
3. Check the maintainer's branch convention and open PRs **before** opening a PR or naming public API fields.

### Cost Observations
- Model mix: predominantly Opus (Claude Opus 4.8) for orchestration, planning, and review; Haiku for lightweight checks.
- Notable: the expensive miss (Windows-only C4459) was cheap to fix once a real `package` run exposed it — front-loading a full package earlier would have caught it sooner.

---

## Cross-Milestone Trends

### Process Evolution

| Milestone | Phases | Key Change |
|-----------|--------|------------|
| v1.0 | 5 | First milestone; established live-server verification + upstream-contribution flow |

### Cumulative Quality

| Milestone | Automated tests | Live-verified | Zero-Dep Additions |
|-----------|-----------------|---------------|--------------------|
| v1.0 | 0 (no framework) | yes (all phases) | 2 (ws-stress-harness, ws-validation-probe) |

### Top Lessons (Verified Across Milestones)

1. Live dedicated-server verification is the real quality gate on this codebase.
