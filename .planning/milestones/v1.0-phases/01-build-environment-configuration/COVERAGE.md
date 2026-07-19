# API Coverage — Build Environment Configuration (Phase 1)

> Full coverage by default. Opt-outs are explicit, reasoned decisions.

This phase is build-enablement tooling. It introduces **no new runtime API surface**. Two
capability surfaces are touched, both recorded below so the seal-time `verify:pre`
api-coverage gate is satisfied.

## Wwise SDK provisioning (`wwise-cli`)

| capability | decision | reason |
|---|---|---|
| One-time Wwise SDK download + project integration (`wwise-cli`) | INTEGRATE (already done) | Provisioning tool, not a multi-verb capability surface. Already integrated into the host `SatisfactoryModLoader_WwiseProject` (SDK 2023.1.14.8770) per RESEARCH.md Pitfall 6 / D-06. NOT part of the repeatable build/package script — a single project-level provisioning invocation, not a per-build step. |

## Existing HTTP/WebSocket monitoring API (`:8080`)

| capability | decision | reason |
|---|---|---|
| `GET /api/getWorldInv` (read-only, no auth) | INTEGRATE | Used as the end-to-end smoke test (D-03/D-04): proves the monitoring channel is live after packaging. Consumed read-only, unchanged. |
| All other `:8080` HTTP/WebSocket endpoints (factory/world/travel getters, subscriptions, mutations) | OPT-OUT | Pre-existing surface, not integrated, extended, or modified this phase. This phase changes build tooling/docs only (CONTEXT.md out-of-scope). Endpoints are consumed by later phases' own work, not here. |

**Assessment:** These signals are build-provisioning and read-only smoke-test consumption, not a
rich external-API integration whose capability surface could be silently under-built. Recorded
here to unblock the seal; no functional API is added or extended in Phase 1.
