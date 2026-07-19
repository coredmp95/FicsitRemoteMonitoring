---
phase: 5
slug: dedicated-server-asset-packaging
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-07-18
---

# Phase 5 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.
> **This project has NO automated test framework** (per `.claude/CLAUDE.md`). Validation is
> compile-time (`build/package.sh compile`) + manual `curl` smoke tests against a real packaged +
> deployed Linux dedicated server, matching the established Phases 1–4 live-verification convention.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — no automated test framework exists (project convention). Favor null-safety/defensive checks; verify live on deployed server. |
| **Config file** | none |
| **Quick run command** | `bash build/package.sh compile` (compile-time verification: new code must compile cleanly) |
| **Full suite command** | `bash build/package.sh package` → unzip + deploy + `curl` smoke sequence (below) |
| **Estimated runtime** | compile ~minutes; full package + deploy + smoke ~10–20 min (manual) |

---

## Sampling Rate

- **After every task commit:** `bash build/package.sh compile` (compile-time only — no runtime test framework)
- **After every plan wave:** Full manual `curl` smoke pass against a real packaged + deployed dedicated server
- **Before `/gsd-verify-work`:** All manual checks green against an actual packaged (not run-from-source) build
- **Max feedback latency:** compile per-commit; full smoke per-wave

---

## Per-Task Verification Map

| Req ID | Behavior | Test Type | Manual Command | File Exists |
|--------|----------|-----------|----------------|-------------|
| PKG-01 | Packaged LinuxServer zip contains `Icons/` contents (whatever PNGs exist in source at package time) | manual/smoke | `unzip -l Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip \| grep 'Icons/'` (before/after populating source `Icons/` per D-01) | ❌ W0 |
| PKG-01 | `Config/PluginSettings.ini` already lists `Icons` + `www` under `[StageSettings]` (the actual mechanism) | source assertion | `grep -c 'AdditionalNonUSFDirectories=Icons' Config/PluginSettings.ini` → 1 | ✅ exists |
| PKG-01 | Web UI renders icons once `Icons/` populated + deployed | manual | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/Icons/<KnownClassName>_C.png` → 200 | ❌ W0 |
| PKG-02 | `GET /index.html` (or `/`) returns branded **503** HTML when `www/index.html` missing/renamed | manual/smoke | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/index.html` → 503; body contains fallback copy + `/api/` note + DocsURL | ❌ W0 |
| PKG-02 | Missing sub-resource (`/_next/static/nonexistent.js`) still returns plain **404** JSON, not HTML | manual/smoke | `curl -s http://<server>:<port>/_next/static/nonexistent.js` → 404, JSON body (not HTML) | ❌ W0 |
| PKG-02 | `/Icons/*` missing icon still returns documented **404**, unchanged | manual/smoke | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/Icons/Nonexistent_C.png` → 404 | ❌ W0 |
| PKG-02 | `/api/*` still returns JSON, unchanged | manual/smoke | `curl -s http://<server>:<port>/api/nonexistentEndpoint` → JSON body, not HTML | ❌ W0 |

---

## Wave 0 Requirements

- [ ] A documented `curl`-based smoke sequence for PKG-01/PKG-02 added to `build/RUNBOOK.md` (extending existing Step 6 smoke test, which currently only checks `/api/getWorldInv`) — new lines for `/Icons/*`, missing-page (`/index.html` renamed away → 503), and missing-sub-resource (→ 404 JSON) cases.
- [ ] (Optional) A throwaway verification script mirroring `build/tools/ws-stress-harness.mjs` convention (Node built-ins only, no new dependency) that renames `www/` temporarily, curls the cases above, and restores `www/`. Not required.

*No automated test files exist or are expected (project convention). All Wave 0 items are manual-verification-harness gaps, not missing test files.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Packaging behavior (what lands in the zip) | PKG-01 | Packaging is invisible in-editor / run-from-source; only a real UAT/Alpakit package run exercises it | Run `bash build/package.sh package`, `unzip -l` the artifact, grep for `Icons/`/`www/` |
| 503 fallback page + carve-outs (404 sub-resource, 404 Icons, JSON api) | PKG-02 | No HTTP test harness; behavior only observable against a live uWS server | Deploy, temporarily rename `www/`, run the `curl` sequence above, restore `www/` |

---

## Validation Sign-Off

- [ ] Every task has a compile check or manual smoke command
- [ ] Sampling continuity: no task without at least a compile-time verify
- [ ] Wave 0 covers the RUNBOOK smoke-sequence documentation gap
- [ ] No watch-mode flags (N/A — no framework)
- [ ] `nyquist_compliant: true` set in frontmatter (by validate-phase)

**Approval:** pending
