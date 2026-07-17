# Phase 4: Request Validation Hardening - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-07-17
**Phase:** 4-request-validation-hardening
**Areas discussed:** Validation scope, WS error feedback, Partial-failure policy, Structural strictness, Field-validation coverage

---

## Validation scope

| Option | Description | Selected |
|--------|-------------|----------|
| WS path, confirm HTTP | Harden ProcessClientRequest; verify existing HTTP validation, add nothing there beyond a no-regression check | |
| WS + audit HTTP body | Harden WS path AND re-audit the HTTP body-parse paths | |
| Both paths, unified validator | Build one shared validator used by both WS and HTTP dispatch | ✓ |

**User's choice:** Both paths, unified validator — refined in follow-up to "shared helper, HTTP checks intact" (see below).
**Notes:** Flagged that a full re-route rewrites the working HTTP path (SC#3 regression risk); follow-up narrowed the interpretation.

### Follow-up: Unify how

| Option | Description | Selected |
|--------|-------------|----------|
| Shared helper, HTTP checks intact | Extract shared helper, call from WS; leave HTTP inline checks in place, route through helper only where drop-in | ✓ |
| Full re-route both paths | Route both paths through the single validator, replacing HTTP's inline checks | |

**User's choice:** Shared helper, HTTP checks intact.
**Notes:** "One place for the rules" achieved without rewriting a working path — lowest SC#3 regression risk.

---

## WS error feedback

| Option | Description | Selected |
|--------|-------------|----------|
| Send JSON error frame | Send offending client `{"error": "..."}` and keep connection open | ✓ |
| Log and drop (current) | Keep silently dropping invalid requests, log server-side only | |
| Error frame + close on abuse | Send error frame, additionally close connection for egregious malformed input | |

**User's choice:** Send JSON error frame.
**Notes:** Matches SC#1's "descriptive error response" for the WS path; no protocol redesign; connection stays open to avoid disconnecting flaky-but-legit clients.

---

## Partial-failure policy

| Option | Description | Selected |
|--------|-------------|----------|
| Partial: subscribe valid, error invalid | Subscribe valid endpoint names; return error listing only the invalid ones | ✓ |
| All-or-nothing reject | Reject the entire request if any endpoint name is invalid | |

**User's choice:** Partial: subscribe valid, error invalid.
**Notes:** Forgiving for clients that batch subscriptions — one bad name shouldn't drop the good ones.

---

## Structural strictness

| Option | Description | Selected |
|--------|-------------|----------|
| Strict: reject unknown/mistyped | Reject unknown action values, non-string endpoint entries, wrong-typed endpoints field | ✓ |
| Lenient: validate existence only | Only validate endpoint names exist; tolerate coercion and ignore unknown actions | |

**User's choice:** Strict: reject unknown/mistyped.
**Notes:** Replaces current silent `EndpointValue->AsString()` coercion; aligns with SC#2's "wrong type" clause.

---

## Field-validation coverage

| Option | Description | Selected |
|--------|-------------|----------|
| Envelope + consumed params | Validate envelope (action, endpoints types) plus params dispatch actually reads; no new per-endpoint schema | ✓ |
| Envelope only | Validate only WS envelope structure | |
| Add per-endpoint schema | Extend FAPIEndpoint with declared required fields/types, validate generically | |

**User's choice:** Envelope + consumed params.
**Notes:** Realistic under the no-new-dependency / no-schema-lib constraint; per-endpoint schema explicitly rejected for blast radius.

---

## Claude's Discretion

- Shared validation helper signature/location (free function vs. subsystem method vs. `UFRM_RequestLibrary` addition).
- How WS endpoint names match the method-keyed `APIEndpoints` registry (all endpoints vs GET-only subscribable set) — research question.
- Precise error message wording (beyond the `{"error": ...}` envelope); which HTTP inline checks, if any, are cleanly refactored onto the shared helper.
- Ordering of `action` vs `endpoints` validation.

## Deferred Ideas

- Per-endpoint field schema on `FAPIEndpoint` — rejected this phase.
- Authorization on the WS subscribe path — out of scope (per-endpoint auth/RBAC deferred).
- Closing the WS connection on egregious malformed input — declined; revisit only if abuse/DoS becomes a real concern.
