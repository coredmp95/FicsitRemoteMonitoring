# Phase 5: Dedicated-Server Asset Packaging - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-07-17
**Phase:** 5-dedicated-server-asset-packaging
**Areas discussed:** Icon source, Bundle scope, Fallback trigger, Fallback content

---

## Icon source (PKG-01)

| Option | Description | Selected |
|--------|-------------|----------|
| Commit vanilla baseline set | Generate icons on a client, commit the PNGs into repo `Icons/`, list in FilterPlugin.ini — every build ships icons out-of-box. Cost: repo weight, stale-on-patch, vanilla-only. | |
| Manifest-only + workflow | Add `/Icons/...` to FilterPlugin.ini, keep repo `Icons/` empty, document generate→copy→package release step. No repo bloat; out-of-box builds ship no icons until the step runs. | ✓ |
| Hybrid | Commit baseline AND keep the wildcard for extra/modded icons. Same repo-weight cost as baseline. | |

**User's choice:** Manifest-only + workflow ("go for B").
**Notes:** User initially asked for the implications to be spelled out. After a plain-language walkthrough (icons are client-generated from UE textures; generation is disabled on dedicated servers; the empty repo `Icons/` + empty FilterPlugin.ini are two stacked gaps; the decision only fills the "what sits in Icons/ at package time" gap), user chose to keep the repo lean and move icon population to a release-time step, explicitly accepting that a fresh clone → package ships no icons.

---

## Bundle scope (PKG-01)

| Option | Description | Selected |
|--------|-------------|----------|
| www/ + Icons/ | List both `/www/...` and `/Icons/...` — bundles the whole web UI plus the icon path. Treats the real root cause (raw folders excluded by default). | |
| Icons/ only | List only `/Icons/...` (literal PKG-01 scope). Safe only if www/ already ships by another mechanism. | |
| Verify first, then decide | Hold the scope decision until a real packaged CI artifact is inspected to confirm whether www/ is currently included. | ✓ |

**User's choice:** Verify first, then decide.
**Notes:** Scouting found `www/` is a raw root folder in the same excluded-by-default category as `Icons/`, and the RUNBOOK's verified deploy tree lists `.uplugin` + `Content/Paks/...` but no `www/` — strongly suggesting `www/` is also excluded. User declined to assume; the `FilterPlugin.ini` lines are gated on inspecting an actual packaged artifact first (matches the phase's STATE blocker: the packaging gap is invisible in-editor). Likely resolution is www/ + Icons/.

---

## Fallback trigger (PKG-02)

| Option | Description | Selected |
|--------|-------------|----------|
| Page/navigation requests | Fire fallback for `/`, `/index.html`, extensionless/`.html` page paths on missing OR unreadable file. Sub-resources → normal 404; `/api/*` → JSON; `/Icons/*` → documented 404. | ✓ |
| Root/index only | Only `/` and `/index.html` get the fallback; deep-linked pages still return JSON 404. | |
| Any web-UI file | Any missing/unreadable www path returns HTML fallback — but sends HTML for missing `.js`/`.css`, wrong content-type, masks bugs. | |

**User's choice:** Page/navigation.
**Notes:** User asked for the impact. Walkthrough established the choice is low-stakes: in the primary scenario (whole `www/` missing) all three options serve the same friendly page at the root, and sub-resources are never requested because the HTML page never loads. The options only diverge on (1) deep-linked sub-pages and (2) partial breakage where one asset is missing. User chose the balanced middle: friendly page for anything a human navigates to, honest 404s for machine sub-requests.

---

## Fallback content (PKG-02)

| Option | Description | Selected |
|--------|-------------|----------|
| Branded + actionable | Named FRM page: likely cause + setup-docs link + "API still live at /api/". Longer string to maintain. | ✓ |
| Minimal generic | Short neutral one-liner, no branding/links. | |

**Status sub-question:**

| Option | Description | Selected |
|--------|-------------|----------|
| 503 Service Unavailable | "UI should be here but isn't" — distinguishes from a genuine wrong-URL 404. | ✓ |
| 404 Not Found | Simple, consistent with existing not-found path; doesn't distinguish UI-broken from wrong-URL. | |
| 200 OK | Guarantees render, but misreports an error state to monitoring/health checks. | |

**User's choice:** Branded + actionable page, served as 503 Service Unavailable.
**Notes:** —

---

## Claude's Discretion

- Exact HTML/copy of the fallback page (beyond required elements) and where the inline string lives.
- Exact page-vs-sub-resource detection in the `/*` handler.
- Whether the "missing" and "unreadable" cases are unified behind one fallback helper or handled at their two existing sites.
- Exact `FilterPlugin.ini` wildcard syntax/paths (subject to the D-02 verification outcome).

## Deferred Ideas

- Committing a pre-generated vanilla icon set into the repo (icon-self-sufficient out-of-box builds) — declined this phase; revisit if zero-manual-steps dedicated servers become a hard requirement.
- Server-side icon generation — out of scope, likely infeasible (UE textures absent in server builds).
- Startup validation of `www/`/`Icons/` presence with a logged warning — not chosen; per-request fallback is the agreed mechanism; could be added later as a complementary diagnostic.
