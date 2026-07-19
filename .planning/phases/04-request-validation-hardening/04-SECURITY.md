---
phase: 04
slug: request-validation-hardening
status: verified
# threats_open = count of OPEN threats at or above workflow.security_block_on severity (the blocking gate)
threats_open: 0
asvs_level: 1
created: 2026-07-19
---

# Phase 04 — Security

> Per-phase security contract: threat register, accepted risks, and audit trail.

---

## Trust Boundaries

| Boundary | Description | Data Crossing |
|----------|-------------|---------------|
| WS client → `OnMessageReceived` / `ProcessClientRequest` | Untrusted, attacker-controllable JSON subscribe/unsubscribe envelopes cross here before any endpoint logic runs. This is VALD-01's core surface. | Raw JSON payload (untrusted). |
| loop thread → game thread (`AsyncTask`) | Only validated, string-typed, registered-GET endpoint names cross into the shared-state mutation; the boundary itself (Phase 2) is unchanged. | Validated endpoint-name strings. |
| probe/harness → deployed WS server | Verification-only developer instruments (`ws-validation-probe.mjs`, `ws-stress-harness.mjs`); not shipped code, no runtime attack surface. | Test traffic. |

---

## Threat Register

| Threat ID | Category | Component | Severity | Disposition | Mitigation | Status |
|-----------|----------|-----------|----------|-------------|------------|--------|
| T-04-01 | Denial of Service / Tampering | `ProcessClientRequest` — malformed/malicious JSON reaching dispatch | high | mitigate | Strict `TryGet*` + `EJson::String` envelope validation (`ValidateWSSubscriptionEnvelope`, `FicsitRemoteMonitoring.cpp:1215-1301`) rejects malformed input with a descriptive frame BEFORE any endpoint-handler logic runs; `ProcessClientRequest` returns before the `AsyncTask` when `ValidNames==0`. **Live-verified**: 04-VERIFICATION SC#1/SC#2, `ws-validation-probe.mjs` 8/8 PASS. | closed |
| T-04-02 | Denial of Service | Registry-name confusion — subscribing to a non-GET name that can never be served | medium | mitigate | GET-only registry match (`Endpoint.APIName == Name && Endpoint.Method == TEXT("GET")`, `FicsitRemoteMonitoring.cpp:1304-1306`) rejects such names at subscribe time. **Live-verified**: probe `get-only-rejection-setSwitches` PASS. | closed |
| T-04-03 | Denial of Service (bandwidth) | Large adversarial all-invalid `endpoints` array driving an oversized reflected error frame | low | mitigate | Reported-problems list capped at `MaxReportedProblems = 20` + `"...and %d more"` (`FicsitRemoteMonitoring.cpp:1326-1331`); secondarily bounded by uWS's default 16KB receive buffer. | closed |
| T-04-V-01 | Denial of Service / Tampering | Live validator behavior (VALD-01) | high | mitigate | Plan 04-03 live checkpoint is the end-to-end confirmation that T-04-01/02/03 mitigations hold against real malformed payloads on the deployed dedicated server. **Live-verified**: 8/8 probe PASS + SC#3 stress harness 332/332 clean closes, 0 errors. | closed |
| T-04-SC | Tampering (supply chain) | package installs (plugin) | low | accept | No npm/pip/cargo installs; no new C++ third-party lib. Uses only the already-linked Unreal `Json` module and vendored uWS. `git diff 93e87cd^..0f4f1ce` touches no `package.json`/`.build.cs`/`.uplugin`. | closed |
| T-04-P-SC | Tampering (supply chain) | `build/tools/ws-validation-probe.mjs` | low | accept | Node built-in `WebSocket`/`fetch` only (audited Phase 2); no `package.json`, zero new dependencies. | closed |

*Status: open · closed*
*Severity: critical > high > medium > low — only open threats at or above workflow.security_block_on (high) count toward threats_open*
*Disposition: mitigate (implementation required) · accept (documented risk) · transfer (third-party)*

---

## Accepted Risks Log

| Risk ID | Threat Ref | Rationale | Accepted By | Date |
|---------|------------|-----------|-------------|------|
| R-04-01 | T-04-SC, T-04-P-SC | No new third-party packages introduced this phase (plugin uses only already-linked Unreal `Json` + vendored uWS; probe uses Node built-ins). Supply-chain checkpoint not applicable. | Fabrice (project owner) | 2026-07-19 |

*Accepted risks do not resurface in future audit runs.*

---

## Security Audit Trail

| Audit Date | Threats Total | Closed | Open | Run By |
|------------|---------------|--------|------|--------|
| 2026-07-19 | 6 | 6 | 0 | gsd-secure-phase (L1, orchestrator-verified; retroactive close of Phase 04) |

Notes:
- Register authored at plan time across all three plans (04-01/02/03); ASVS L1 grep-depth verification.
- Both **high** threats (T-04-01, T-04-V-01) were already confirmed **live** against the deployed dedicated server during Phase 04 verification (`04-VERIFICATION.md`, status `passed`, 3/3) — this security pass records that closure formally.
- `threats_open` counts only OPEN threats at or above the `high` block threshold → **0**.

---

## Sign-Off

- [x] All threats have a disposition (mitigate / accept / transfer)
- [x] Accepted risks documented in Accepted Risks Log
- [x] `threats_open: 0` confirmed
- [x] `status: verified` set in frontmatter

**Approval:** verified 2026-07-19
