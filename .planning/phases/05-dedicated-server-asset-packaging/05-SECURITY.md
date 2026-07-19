---
phase: 05
slug: dedicated-server-asset-packaging
status: verified
# threats_open = count of OPEN threats at or above workflow.security_block_on severity (the blocking gate)
threats_open: 0
asvs_level: 1
created: 2026-07-19
---

# Phase 05 — Security

> Per-phase security contract: threat register, accepted risks, and audit trail.

---

## Trust Boundaries

| Boundary | Description | Data Crossing |
|----------|-------------|---------------|
| developer/packager → build pipeline | Source folders (`Icons/`, `www/`) staged into the packaged artifact by Alpakit/UAT at build time. | Static asset files; no runtime input crosses here. |
| documentation → future maintainer | RUNBOOK/requirement wording is the authority a maintainer trusts when reasoning about how packaging works. | Prose (misleading docs = latent tampering vector). |
| HTTP client → uWS server (`/*` and `/Icons/*` handlers) | Untrusted request URL used to build a filesystem path (`FPaths::Combine(UIPath/IconsPath, RelativePath)`) and to select a response branch. | Request path string (untrusted). |
| HTTP client → fallback response | The 503 page returned to any client whose page/navigation request misses. | Fixed compile-time HTML body with a fixed DocsURL; no request data echoed. |

---

## Threat Register

| Threat ID | Category | Component | Severity | Disposition | Mitigation | Status |
|-----------|----------|-----------|----------|-------------|------------|--------|
| T-05A-01 | Tampering | `Config/FilterPlugin.ini` (config that appears load-bearing) | low | mitigate | File marked INERT with explanatory comment (`Config/FilterPlugin.ini:10`); zero functional `/Icons` or `/www` entries. Verified via grep. | closed |
| T-05A-02 | Information Disclosure (misleading docs) | `REQUIREMENTS.md` / ROADMAP SC#1 | low | mitigate | Wording corrected to name `Config/PluginSettings.ini` `[StageSettings] +AdditionalNonUSFDirectories=Icons` as the real mechanism (REQUIREMENTS.md:27, ROADMAP.md:131); the `.ini` actually carries `=www`/`=Icons`. Verified via grep. | closed |
| T-05A-SC | Tampering (supply chain) | package installs | n/a | accept | No new npm/pip/cargo packages introduced this phase (05-RESEARCH.md "Package Legitimacy Audit: Not applicable"). | closed |
| T-05B-01 | Information Disclosure | Path traversal via `RelativePath` in `/*` and `/Icons/*` handlers (no `..`/absolute-path rejection) | medium | accept | Pre-existing gap (05-RESEARCH.md Pitfall 4 / V5), NOT introduced by this phase — the new branches reuse the already-computed `RelativePath`/`FilePath`/`Extension` and add no new traversal instance. Below the `high` block threshold; deferred to a future security-focused phase. | open — below high threshold (non-blocking) |
| T-05B-02 | Tampering (content-type contract) | Fallback swallowing sub-resource 404s as HTML | low | mitigate | Extensionless-only page discriminator + endpoint-registry check: `.js/.css/.avif/.woff2`, `.png`, `/Icons/*`, and `/api/*` never match the fallback. **Verified live** (Test 3 six-case battery: cases 2/3/4 returned `404 application/json`, not HTML). | closed |
| T-05B-03 | Information Disclosure (reflected input) | `SendFallbackPage` HTML body | low | mitigate | `DocsURL` is a fixed compile-time constant (`FicsitRemoteMonitoring.cpp:41`), never sourced from a request parameter; no request data echoed into the page. **Verified live** (Test 2: fallback body is a fixed string, no reflected input). | closed |
| T-05B-SC | Tampering (supply chain) | package installs | n/a | accept | No new npm/pip/cargo packages introduced this phase (05-RESEARCH.md "Package Legitimacy Audit: Not applicable"). | closed |

*Status: open · closed · open — below high threshold (non-blocking)*
*Severity: critical > high > medium > low — only open threats at or above workflow.security_block_on (high) count toward threats_open*
*Disposition: mitigate (implementation required) · accept (documented risk) · transfer (third-party)*

---

## Accepted Risks Log

| Risk ID | Threat Ref | Rationale | Accepted By | Date |
|---------|------------|-----------|-------------|------|
| R-05-01 | T-05B-01 | Path traversal in `/*` and `/Icons/*` handlers is a pre-existing gap not introduced by Phase 05; medium severity, below the `high` block threshold. Reusing already-computed path components adds no new traversal surface. Deferred to a dedicated request-hardening phase. | Fabrice (project owner) | 2026-07-19 |
| R-05-02 | T-05A-SC, T-05B-SC | No new third-party packages introduced this phase; supply-chain checkpoint not applicable. | Fabrice (project owner) | 2026-07-19 |

*Accepted risks do not resurface in future audit runs.*

---

## Security Audit Trail

| Audit Date | Threats Total | Closed | Open | Run By |
|------------|---------------|--------|------|--------|
| 2026-07-19 | 7 | 5 | 1 (medium, below high threshold — non-blocking) | gsd-secure-phase (L1, orchestrator-verified) |

Notes:
- Register was authored at plan time (`register_authored_at_plan_time: true`) across both plans (05-01, 05-02); ASVS L1 grep-depth verification.
- The two `mitigate` threats introduced by 05-02 (T-05B-02, T-05B-03) were additionally confirmed **live** against the deployed dedicated server during Phase 05 UAT (see `05-UAT.md` Tests 2 & 3).
- `threats_open` counts only OPEN threats at or above the `high` block threshold → **0**.

---

## Sign-Off

- [x] All threats have a disposition (mitigate / accept / transfer)
- [x] Accepted risks documented in Accepted Risks Log
- [x] `threats_open: 0` confirmed
- [x] `status: verified` set in frontmatter

**Approval:** verified 2026-07-19
