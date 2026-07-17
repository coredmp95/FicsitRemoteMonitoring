# Phase 4: Request Validation Hardening - Context

**Gathered:** 2026-07-17
**Status:** Ready for planning

<domain>
## Phase Boundary

Reject malformed or malicious JSON API requests with a clear, descriptive error **before** they reach endpoint handler logic. The real gap is the **WebSocket** request path (`AFicsitRemoteMonitoring::ProcessClientRequest`): it currently accepts any string as an endpoint name (blindly `EndpointSubscribers.Add`), silently ignores unknown `action` values, silently coerces wrong-typed fields (`EndpointValue->AsString()`), and gives the client no feedback on malformed input (`OnMessageReceived` only logs server-side and drops).

The **HTTP** path (`CallEndpoint`) already validates endpoint-existence (404), method (405), auth (401), and request body (400 "Invalid Request Body") — that behavior is preserved, not rewritten. Validation rules are consolidated into a **shared helper** that the WS path uses; HTTP keeps its working inline checks intact.

Scope is the request-envelope / dispatch-entry validation only. It does NOT add per-endpoint field schemas, per-endpoint authorization, or a JSON-schema library (all out of scope per REQUIREMENTS). Validation runs on the game thread, after the Phase 2 marshaling hop.

</domain>

<decisions>
## Implementation Decisions

### Validation surface / architecture
- **D-01:** Consolidate validation rules (registry lookup, envelope structure, type checks) into a **shared validation helper**, and call it from the WS `ProcessClientRequest` path. **HTTP's existing inline checks stay in place** — the already-working 404/405/401/400 behavior in `CallEndpoint` is NOT rewritten. Route HTTP through the helper only where it is a clean drop-in that provably preserves current behavior. Rationale: "one place for the rules" without regressing valid HTTP clients (SC#3). Do NOT do a full re-route/rewrite of the HTTP dispatch path.

### WS error feedback channel (SC#1 on the WS path)
- **D-02:** On any invalid WS request (unparseable JSON, unknown `action`, unknown/invalid endpoint name, wrong field type), send the offending client a descriptive **`{"error": "..."}` JSON frame** describing what was rejected, and **keep the connection open**. This replaces today's silent log-and-drop. Do NOT close the connection on malformed input (would risk disconnecting flaky-but-legitimate clients). Reuse the existing error JSON shape (mirrors `AddErrorJson`'s `{"error": ...}` convention used by the HTTP path).

### Multi-endpoint partial-failure policy
- **D-03:** For a subscribe/unsubscribe request naming multiple endpoints where some are invalid (e.g. `["factory/power", "bogus"]`), **subscribe the valid names and return an error listing only the invalid ones** (partial success). Do NOT reject the whole request all-or-nothing. Rationale: real clients batch subscriptions; one bad name shouldn't drop the good ones.

### Structural strictness (SC#2)
- **D-04:** **Strict** envelope validation: reject unknown `action` values (anything other than `subscribe`/`unsubscribe`), reject non-string entries in the `endpoints` array, and reject a wrong-typed `endpoints` field (e.g. number/object). This replaces the current silent coercion via `EndpointValue->AsString()`. Each rejection produces the D-02 error frame.

### Field-validation coverage (definition of SC#2 "required fields / correct types")
- **D-05:** Field validation covers the **request envelope** (`action` present and ∈ {subscribe, unsubscribe}; `endpoints` present and is a string or an array of strings) **plus the params that dispatch actually reads**. Do **NOT** add a per-endpoint field schema to `FAPIEndpoint` (rejected: largest blast radius, touches every endpoint registration, and the no-new-dependency / no-schema-lib constraint makes generic schema validation out of scope). "Required fields present with correct types" is satisfied at the envelope/dispatch-entry level, not per-handler-body.

### Claude's Discretion
- Exact signature and location of the shared validation helper (free function vs. method on the subsystem vs. a small `UFRM_RequestLibrary` addition).
- How a WS endpoint name is matched against the **method-keyed** `APIEndpoints` registry (e.g. whether all registered endpoints are subscribable or only GET-data endpoints) — a research question; the registry today keys by `APIName` + `Method`.
- Precise wording/shape of the error messages (beyond the `{"error": ...}` envelope) and which HTTP inline checks, if any, are cleanly refactored onto the shared helper under D-01.
- Whether to validate the `action` field's presence before or after extracting `endpoints` — ordering detail.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements & locked approach
- `.planning/ROADMAP.md` §"Phase 4: Request Validation Hardening" — goal + the 3 success criteria (SC#1 descriptive error for unknown endpoint; SC#2 reject missing/wrong-typed fields; SC#3 no regression for valid clients).
- `.planning/REQUIREMENTS.md` — **VALD-01** (`ProcessClientRequest` validates JSON payload structure before dispatch); and the **Out of Scope** rows: **"Full JSON-schema validation library"** (violates no-new-external-dependencies) and **"Per-endpoint authorization / RBAC"** (deferred — do not add auth to the WS subscribe path).
- `.planning/PROJECT.md` — Core Value: reliability of the monitoring channel over feature breadth; "Input validation on JSON payloads in `ProcessClientRequest`" is the active requirement.

### Code under change
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`:
  - `OnMessageReceived` (~591–607) — JSON parse; today logs+drops on failure with **no client feedback** (D-02 changes this).
  - `ProcessClientRequest` (~609–673) — **the primary target.** Extracts `action` (~615), `endpoints` string-or-array (~622–632), `EndpointNames.Num()==0` early return (~634), then game-thread `AsyncTask` that blindly `EndpointSubscribers.Add(Endpoint, ...)` for any string (~648–671). Silent `AsString()` coercion at ~626. Runs under the Phase 2 marshaling hop + `IsClientCurrent`/`bShouldStop` guards.
  - `CallEndpoint` (~1090–1181) — HTTP dispatch that **already** validates registry existence (404 ~1173–1176), method (405 ~1165–1171), auth (401 ~1119–1125). Reference for D-01's shared rules; keep intact.
  - HTTP body-parse errors (~432/452/460) — existing `400 "Invalid Request Body"` via `UFRM_RequestLibrary::SendErrorMessage`.
  - `AddErrorJson` (~1184–1189) — the `{"error": ...}` JSON shape to mirror for D-02.
  - `RegisterEndpoint` / `APIEndpoints` (~1084) — the registry to validate endpoint names against.
- `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` — `ProcessClientRequest` decl (~219); `APIEndpoints`, `EndpointSubscribers`, `FWebSocketUserData`, `FAPIEndpoint` declarations.

### Build / verify loop
- `build/RUNBOOK.md` — compile (`bash build/package.sh compile`) → package → deploy (`Mods/GameFeatures/FicsitRemoteMonitoring/`) → smoke. Manual/compile-time verification (no test framework). Reuse the local dev deploy targets (Linux dedicated server + Windows client).
- `.planning/codebase/CONCERNS.md`, `.planning/codebase/ARCHITECTURE.md` — request-handling / threading model notes.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `AddErrorJson` (`FicsitRemoteMonitoring.cpp:1184`) already emits the `{"error": "..."}` shape — the format to reuse for the D-02 WS error frame.
- `CallEndpoint`'s registry walk (`for (FAPIEndpoint& EndpointInfo : APIEndpoints)`, ~1109) is the existing "does this endpoint exist" logic — the shared helper (D-01) should express the same lookup once.
- `UFRM_RequestLibrary::SendErrorMessage` is the HTTP-side error emitter (used at ~432/452/460/868) — parallel to the new WS error frame.

### Established Patterns
- WS validation must run **inside/after** the game-thread `AsyncTask` marshaling and the `IsClientCurrent(ws, RequestClientID)` / `bShouldStop` guards established in Phase 2 (D-04 of Phase 2) — do not validate on the uWS I/O thread. Sending the D-02 error frame back to `ws` is an **outbound send** and must respect Phase 2's `Loop::defer()` + `TWeakObjectPtr` / generation-guard discipline (see [[Phase 2 context]] — outbound sends are not issued raw from the game thread).
- Error responses across the codebase are JSON `{"error": ...}`; HTTP additionally carries status codes. WS has no status-code channel — hence the error-frame approach (D-02).

### Integration Points
- `ProcessClientRequest` is the single WS dispatch entry; the shared validator plugs in here (before the subscribe/unsubscribe mutations at ~648–671).
- The registry is **method-keyed** (`APIName` + `Method`) — matching a WS subscription's bare endpoint name against it is the open research question (all endpoints vs GET-only subscribable set).

</code_context>

<specifics>
## Specific Ideas

- The user explicitly weighed the broadest "full re-route both paths" option and chose the **shared-helper-with-HTTP-intact** middle path specifically to avoid regressing the already-working HTTP validation (SC#3) — "one place for the rules" without rewriting a working path.
- The user explicitly rejected adding a per-endpoint field schema to `FAPIEndpoint`, scoping SC#2 to envelope + consumed-params validation.

</specifics>

<deferred>
## Deferred Ideas

- **Per-endpoint field schema on `FAPIEndpoint`** (generic declared required-fields/types validation) — rejected for this phase (blast radius across every endpoint registration; conflicts with the no-schema-lib constraint). Candidate for a future phase if per-endpoint mutation validation is ever needed.
- **Authorization on the WS subscribe path** — not added; per-endpoint auth/RBAC is out of scope for this milestone (REQUIREMENTS).
- **Closing the WS connection on egregious malformed input** — considered and declined (D-02 keeps the connection open); revisit only if abuse/DoS becomes a real concern.

</deferred>

---

*Phase: 4-request-validation-hardening*
*Context gathered: 2026-07-17*
