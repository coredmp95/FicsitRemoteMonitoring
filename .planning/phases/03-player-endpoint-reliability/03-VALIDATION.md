---
phase: 3
slug: player-endpoint-reliability
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-07-17
---

# Phase 3 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.
> This project has **no automated unit-test framework** (documented constraint: favor
> null-safety/defensive checks + manual/compile-time verification). Validation here is
> **compile + live `getPlayer` inspection** on the dedicated server (connected AND
> disconnected player) + source assertions.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — no unit-test framework (project convention). Validation = compile check + live endpoint inspection + source-assertion greps. |
| **Config file** | none |
| **Quick run command** | `bash build/package.sh compile` (both plugin modules build clean) |
| **Full suite command** | Deploy build, connect a player, then `curl http://<host>:<port>/getPlayer` — inspect JSON; disconnect the player and curl again |
| **Estimated runtime** | compile ~60s; live inspection ~2–3 min |

---

## Sampling Rate

- **After every task commit:** `bash build/package.sh compile` — must build with no new warnings on the changed player paths.
- **After every plan wave:** repackage → deploy to the dedicated server (`Mods/GameFeatures/FicsitRemoteMonitoring/`) → live `getPlayer` inspection.
- **Before `/gsd-verify-work`:** all three behaviors observed live: (1) `location.pitch` present + signed -90..90; (2) no server crash when a player is mid-disconnect / has null getters; (3) a disconnected player still appears with the correct cached `Name` + `Online:false`.
- **Max feedback latency:** ~60s (compile) between commits.

---

## Per-Task Verification Map

*Populated by the planner per plan tasks (each maps to PLYR-01/02/03, a compile check, and a live `getPlayer` observation). The name-cache connect hook (`PostLogin`) is first-time integration in this codebase — it REQUIRES a live runtime observation, not just a compile check.*

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 3-01-01 | 01 | 1 | PLYR-01/02/03 | — | Both plugin modules compile with the player changes | compile | `bash build/package.sh compile` | ✅ | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

*None — existing build tooling (`build/package.sh`, `build/RUNBOOK.md`) + the live dedicated server cover all Phase 3 verification. No new harness needed (unlike Phase 2). The name-cache `PostLogin` hook must be runtime-verified because it has no working precedent in this codebase.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| `location.pitch` present, signed -90..90 from control rotation, default 0.0 | PLYR-01 | Requires a live player controller with a real look direction | Connect a client, aim up/down, `curl /getPlayer`, confirm `location.pitch` tracks look pitch within [-90,90]; for an offline entry confirm `location.pitch == 0.0`. |
| No crash for a player mid-disconnect / null getters | PLYR-02 | Race/lifecycle state not unit-testable here | Disconnect a player while polling `getPlayer` in a loop; server stays up, returns a coherent partial entry (`Online:false`), no `fgcheck`/null-deref crash in the log. |
| Name survives disconnect (cache) | PLYR-03 | Requires a real connect→disconnect lifecycle on a dedicated server | Connect player (name cached on `PostLogin`), disconnect, `curl /getPlayer` — the disconnected player still appears with the correct `Name` + `Online:false`. |

---

## Validation Sign-Off

- [ ] Every task has a compile check and/or a live `getPlayer` observation
- [ ] Sampling continuity: no 3 consecutive tasks without a verification hook
- [ ] The `PostLogin` name-cache hook is runtime-verified (first-time integration — no working precedent)
- [ ] No watch-mode flags
- [ ] Feedback latency < 60s (compile)
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
