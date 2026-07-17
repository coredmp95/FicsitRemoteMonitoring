# Phase 4: Request Validation Hardening - Research

**Researched:** 2026-07-17
**Domain:** Request-envelope validation for a WebSocket subscribe/unsubscribe dispatch path in a vendored uWebSockets (uWS) server embedded in an Unreal Engine 5 mod subsystem
**Confidence:** HIGH — every finding below is derived from direct reads of this repo's own source (`FicsitRemoteMonitoring.cpp/.h`, `FRM_Request.cpp/.h`, `FRM_RequestData.h`) and the vendored Engine JSON module source (`/mnt/data/UE/Engine/Source/Runtime/Json/`). No new external dependency is introduced, so no package/library research was required.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Phase Boundary:** Reject malformed or malicious JSON API requests with a clear, descriptive error **before** they reach endpoint handler logic. The real gap is the **WebSocket** request path (`AFicsitRemoteMonitoring::ProcessClientRequest`): it currently accepts any string as an endpoint name (blindly `EndpointSubscribers.Add`), silently ignores unknown `action` values, silently coerces wrong-typed fields (`EndpointValue->AsString()`), and gives the client no feedback on malformed input (`OnMessageReceived` only logs server-side and drops).

The **HTTP** path (`CallEndpoint`) already validates endpoint-existence (404), method (405), auth (401), and request body (400 "Invalid Request Body") — that behavior is preserved, not rewritten. Validation rules are consolidated into a **shared helper** that the WS path uses; HTTP keeps its working inline checks intact.

Scope is the request-envelope / dispatch-entry validation only. It does NOT add per-endpoint field schemas, per-endpoint authorization, or a JSON-schema library (all out of scope per REQUIREMENTS). Validation runs on the game thread, after the Phase 2 marshaling hop — **research finding below refines this: envelope/registry validation can and should run synchronously on the loop thread, before the AsyncTask hop; only the actual `EndpointSubscribers` mutation is marshaled to the game thread, exactly as today.**

### Validation surface / architecture
- **D-01:** Consolidate validation rules (registry lookup, envelope structure, type checks) into a **shared validation helper**, and call it from the WS `ProcessClientRequest` path. **HTTP's existing inline checks stay in place** — the already-working 404/405/401/400 behavior in `CallEndpoint` is NOT rewritten. Route HTTP through the helper only where it is a clean drop-in that provably preserves current behavior. Rationale: "one place for the rules" without regressing valid HTTP clients (SC#3). Do NOT do a full re-route/rewrite of the HTTP dispatch path.

### WS error feedback channel (SC#1 on the WS path)
- **D-02:** On any invalid WS request (unparseable JSON, unknown `action`, unknown/invalid endpoint name, wrong field type), send the offending client a descriptive **`{"error": "..."}` JSON frame** describing what was rejected, and **keep the connection open**. This replaces today's silent log-and-drop. Do NOT close the connection on malformed input. Reuse the existing error JSON shape (mirrors `AddErrorJson`'s `{"error": ...}` convention used by the HTTP path).

### Multi-endpoint partial-failure policy
- **D-03:** For a subscribe/unsubscribe request naming multiple endpoints where some are invalid, **subscribe the valid names and return an error listing only the invalid ones** (partial success). Do NOT reject the whole request all-or-nothing.

### Structural strictness (SC#2)
- **D-04:** **Strict** envelope validation: reject unknown `action` values (anything other than `subscribe`/`unsubscribe`), reject non-string entries in the `endpoints` array, and reject a wrong-typed `endpoints` field (e.g. number/object). This replaces the current silent coercion via `EndpointValue->AsString()`. Each rejection produces the D-02 error frame.

### Field-validation coverage (definition of SC#2 "required fields / correct types")
- **D-05:** Field validation covers the **request envelope** (`action` present and ∈ {subscribe, unsubscribe}; `endpoints` present and is a string or an array of strings) **plus the params that dispatch actually reads**. Do **NOT** add a per-endpoint field schema to `FAPIEndpoint`. "Required fields present with correct types" is satisfied at the envelope/dispatch-entry level, not per-handler-body.

### Claude's Discretion
- Exact signature and location of the shared validation helper (free function vs. method on the subsystem vs. a small `UFRM_RequestLibrary` addition). **Research recommendation below: a private method on `AFicsitRemoteMonitoring`** (see Architecture Patterns).
- How a WS endpoint name is matched against the **method-keyed** `APIEndpoints` registry. **Research resolves this: GET-only match — see "Architectural Responsibility Map" and Pattern 1 below.**
- Precise wording/shape of the error messages (beyond the `{"error": ...}` envelope) and which HTTP inline checks, if any, are cleanly refactored onto the shared helper under D-01. **Research recommendation: none — see D-01 discussion below.**
- Whether to validate the `action` field's presence before or after extracting `endpoints` — ordering detail. **Research recommendation: `action` first (matches current code order at line 615 vs 622), collect all envelope problems into one combined error frame rather than short-circuiting after the first — see D-03/D-04 interplay below.**

### Deferred Ideas (OUT OF SCOPE)
- **Per-endpoint field schema on `FAPIEndpoint`** — rejected for this phase; candidate for a future phase if per-endpoint mutation validation is ever needed.
- **Authorization on the WS subscribe path** — not added; out of scope for this milestone.
- **Closing the WS connection on egregious malformed input** — considered and declined (D-02 keeps the connection open).
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| VALD-01 | `ProcessClientRequest` validates JSON payload structure (endpoint name exists in the registry, required fields present with correct types) before dispatching to endpoint handlers | See "Architecture Patterns" (Pattern 1: Synchronous Loop-Thread Envelope Validation, Pattern 2: GET-Only Registry Matching, Pattern 3: Partial-Success Subscribe), "Common Pitfalls", "Code Examples" |
</phase_requirements>

## Summary

The WS dispatch entry (`ProcessClientRequest`, `FicsitRemoteMonitoring.cpp:609-673`) currently performs zero structural validation: `Action` is read with `GetStringField` (silently returns `""` on missing/wrong-type — never fails), `endpoints` entries are read with `AsString()` (which **silently coerces** JSON numbers/booleans to their string representation per Unreal's `FJsonValueNumber::TryGetString`/`FJsonValueBoolean::TryGetString` — verified by reading `/mnt/data/UE/Engine/Source/Runtime/Json/Private/Dom/JsonValue.cpp:446-493`), and every resulting name — valid or not — is blindly `Add`ed to `EndpointSubscribers` inside the existing game-thread `AsyncTask`. No registry-existence check exists on this path at all (unlike the HTTP path's `CallEndpoint`, which already 404s on an unregistered name).

Critically, this research found that the WS subscription mechanism has a **pre-existing latent defect that directly defines the correct registry-matching rule (the open research question)**: `PushUpdatedData` (the WS push loop) always calls `HandleEndpoint(Endpoint, RequestData, ...)` with `RequestData = FRequestData()` — whose `Method` field defaults to `"GET"` (`FRM_RequestData.h:17`) — and never overrides it. Since `CallEndpoint`'s registry loop matches on **both** `APIName` **and** `Method` (`FicsitRemoteMonitoring.cpp:1109-1117`), a WS client subscribing to a `POST`-only endpoint name today (e.g. `setSwitches`) is silently accepted into `EndpointSubscribers`, but every subsequent push tick resolves to a `405` inside `CallEndpoint` and delivers a confusing `{"endpoint":"setSwitches","data":[{"error":"The GET method is not supported..."}]}` frame to the client forever — never the data the client presumably wanted. **No currently-"working" WS subscription depends on a non-GET name**, because non-GET names were never actually deliverable through the push loop in the first place. This means the correct, SC#3-preserving matching rule is: **a WS endpoint name is valid for subscription if and only if it matches a registered entry with `Method == "GET"`.** Rejecting a POST-only name at subscribe time (instead of silently accepting it and then spamming 405 errors on every push tick) is a strict improvement, not a regression.

A second key finding simplifies the outbound error-frame mechanics (open research question #2): the synchronous portion of `ProcessClientRequest` — everything before its `AsyncTask(ENamedThreads::GameThread, ...)` hop — executes **on the uWS loop thread**, inside the same call stack as `wsBehavior.message` (`OnMessageReceived(ws, message, opCode)` is called directly from that lambda, `FicsitRemoteMonitoring.cpp:320-322`). Per uWS's own open→close validity guarantee (already verified and relied upon in Phase 2's research/implementation for the `open`/`close` handlers), `ws` is safe to dereference synchronously anywhere within this callback. **A `ws->send(...)` call issued synchronously from within this validation code needs no `Loop::defer()`/`TWeakObjectPtr` wrapping** — that pattern (established in Phase 2) exists specifically for sends that originate on a *different* thread (the game thread or the push-pacing thread) reaching back onto the loop thread asynchronously. Since JSON-parse failure, unknown-`action`, and endpoint-name/type validation are all synchronously detectable before the AsyncTask hop, the D-02 error frame can be sent with a single direct `ws->send()` call, mirroring the payload-encoding convention already used by `PushUpdatedData` (`FTCHARToUTF8` → `std::string_view` → `uWS::OpCode::TEXT`).

The registry itself (`APIEndpoints`) is populated exactly once, synchronously, in `InitAPIRegistry()` (`BeginPlay`, line 66) — strictly before `StartWebSocketServer()` is called later in the same function (line 90) — and is never mutated again. It is therefore safe to read from the loop thread without any marshaling.

**Primary recommendation:** Add a new private method `AFicsitRemoteMonitoring::ValidateWSSubscriptionEnvelope(...)` (co-located with `AddErrorJson`, reusing `UFRM_RequestLibrary::GenerateError`/`JsonObjectToString` for the error-shape) that runs synchronously in `ProcessClientRequest`, before the existing `AsyncTask` hop: it strictly validates `action` ∈ {subscribe, unsubscribe} (whole-request reject on failure), strictly validates `endpoints` is present and is a string or array-of-strings (whole-request reject on failure), then per-entry validates each name is both a JSON string (D-04) and a registered **GET** endpoint (D-01/D-03) — collecting invalid entries (wrong type OR unregistered) into one combined error message sent via a single synchronous `ws->send()`, while still forwarding the surviving valid names into the unchanged existing `AsyncTask(GameThread)` mutation block (D-03 partial success). HTTP's `CallEndpoint` is not touched.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| WS envelope structural validation (`action`, `endpoints` shape/type) | uWS I/O Loop Thread (synchronous, inside `wsBehavior.message`'s call stack) | — | Pure inspection of already-parsed `TSharedPtr<FJsonObject>` data with no shared mutable state involved; running it before the `AsyncTask` hop avoids an unnecessary game-thread round trip for a purely data-local check. |
| WS registry-existence / method matching (`APIEndpoints` lookup) | uWS I/O Loop Thread (read-only, immutable-after-`BeginPlay` array) | — | `APIEndpoints` is populated once at startup and never mutated afterward — safe to read cross-thread without marshaling, same tier as the structural check above. |
| D-02 error-frame send (synchronous validation failures) | uWS I/O Loop Thread (direct `ws->send()`) | — | Already executing on the loop thread at the point of detection (no thread hop needed); this is the same tier `wsBehavior.open`/`close` already touch `ws` directly from. |
| `EndpointSubscribers` mutation (subscribe/unsubscribe of validated names) | Game Thread | — | Unchanged from the existing (Phase 2-established) design — shared-state mutation stays exclusively on the game thread via the existing `AsyncTask` block; this phase changes only *which* names are passed in (validated subset), not *how* the mutation happens. |
| HTTP registry/method/auth validation (`CallEndpoint`) | API/Backend tier (`AFicsitRemoteMonitoring::CallEndpoint`) | — | Explicitly out of scope for rewrite (D-01) — already correct, already game-thread-safe via its own existing hop; left untouched. |

## Standard Stack

### Core

No new external dependencies. This phase uses only Unreal's existing `Json` module (`FJsonObject`/`FJsonValue`, already linked and used throughout this file) and the vendored uWS `WebSocket::send()` API (already used by `PushUpdatedData`).

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| Unreal `Dom/JsonValue.h` / `Dom/JsonObject.h` (Json module, already linked) | Bundled with UE5 (`/mnt/data/UE/Engine/Source/Runtime/Json/`) | `TryGetStringField`/`TryGetArrayField`, `FJsonValue::Type`/`EJson::String` for strict type checking | Already the project's sole JSON library; no alternative needed — the "silent coercion" bug is a *misuse* of `AsString()`/`GetStringField` (which tolerate missing/wrong-typed fields by design), not a library gap. Switching to the `TryGet*` family (already used elsewhere in this file, e.g. `FRM_Request.cpp:50-68`) is a drop-in fix. [VERIFIED: `/mnt/data/UE/Engine/Source/Runtime/Json/Public/Dom/JsonObject.h:185-274`, `/mnt/data/UE/Engine/Source/Runtime/Json/Private/Dom/JsonValue.cpp:26-60,446-500`] |
| Vendored uWebSockets `WebSocket<...>::send()` | Already vendored, no version file (pinned to what's in `Source/ThirdParty/uWebSockets/`) | Sending the D-02 `{"error": ...}` frame back to the offending client | Already the project's only outbound-send mechanism (used identically by `PushUpdatedData`); the signature `SendStatus send(std::string_view message, OpCode opCode = OpCode::BINARY, ...)` is unchanged from what Phase 2's research already verified. [VERIFIED: `Source/ThirdParty/uWebSockets/WebSocket.h:92`] |

### Supporting

No new supporting libraries. `UFRM_RequestLibrary::GenerateError` and `JsonObjectToString` (both already exist, `FRM_Request.cpp:37-43,89-104`) are the correct reusable building blocks for constructing the `{"error": "..."}` payload string — no new JSON-serialization code is needed.

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Strict `TryGetStringField`/`TryGetArrayField` + manual `EJson::String` type check | A JSON-schema validation library (e.g. `nlohmann/json-schema-validator`, or a hand-rolled generic schema struct) | Rejected — explicitly out of scope (REQUIREMENTS.md "Full JSON-schema validation library" violates the no-new-external-dependencies constraint; D-05 explicitly rejects a generic per-endpoint schema). The envelope here has exactly two fields with a small, fixed shape — a schema library would be overkill and would add a dependency for no real benefit. |
| GET-only registry match for WS subscriptions | Allow subscribing to any registered endpoint regardless of method | Rejected by this research's own finding — `PushUpdatedData` can never deliver a non-GET endpoint's data (it always calls with `Method="GET"`), so allowing non-GET names to "validate successfully" would just move today's silent-garbage-forever bug one step later instead of fixing it. |

**Installation:** None required — no new dependency, no build.cs change, no `.uplugin` change.

**Version verification:** N/A — no new packages. Confirmed the exact Unreal Json API surface used (`TryGetStringField`, `TryGetArrayField`, `FJsonValue::Type`, `EJson::String`) exists in the vendored engine tree at `/mnt/data/UE/Engine/Source/Runtime/Json/` (the same UE version this project already compiles against per `build/RUNBOOK.md`). [VERIFIED: local file reads, this session]

## Package Legitimacy Audit

Not applicable — this phase introduces no new external packages, npm dependencies, or C++ third-party libraries. All APIs used (`TryGetStringField`, `EJson::String`, `WebSocket::send`) are already present in the vendored/linked codebase and used elsewhere in this same file.

## Architecture Patterns

### System Architecture Diagram

```
                          uWS I/O LOOP THREAD
                (wsBehavior.message callback's own stack —
                 ws is provably valid throughout, per uWS's
                 open->close guarantee, same as open/close handlers)

  client message ──► OnMessageReceived(ws, message, opCode)
                            │
                            │ FJsonSerializer::Deserialize
                            ▼
                     JSON parse OK? ──NO──► ws->send({"error":"..."}) [NEW, D-02]
                            │                  (connection stays open)
                           YES
                            ▼
                  ProcessClientRequest(ws, JsonRequest)
                            │
                            ▼
             ValidateWSSubscriptionEnvelope(JsonRequest,   [NEW helper — Pattern 1]
                            APIEndpoints /* read-only,      reads immutable-after-
                               immutable after BeginPlay */  BeginPlay registry;
                            │                                 no thread hop needed
                            ▼
          ┌─────────────────┴─────────────────────┐
          │                                         │
   action invalid, OR                      action valid AND
   endpoints missing/wrong type            endpoints present & typed
   (whole-request reject, D-04)                     │
          │                                         ▼
          ▼                              per-entry: string? registered
   ws->send({"error":"..."})              GET endpoint? (Pattern 2)
   RETURN — no AsyncTask                            │
   (nothing valid to mutate)             ┌───────────┴────────────┐
                                    some/all invalid          all valid
                                    (D-04 type OR              (no error
                                     unknown name)               frame)
                                          │                       │
                                          ▼                       │
                              ws->send({"error":"..."})           │
                              (lists ONLY the invalid              │
                               entries — D-03 partial              │
                               success, connection stays           │
                               open)                                │
                                          │                       │
                                          └───────────┬───────────┘
                                                       ▼
                                     ValidNames.Num() > 0 ?
                                                       │
                                                      YES
                                                       ▼
                                AsyncTask(GameThread, [..., ValidNames]) [UNCHANGED
                                  existing mutation loop over EndpointSubscribers,   mutation
                                  now iterating ValidNames instead of the             logic]
                                  unvalidated EndpointNames]
```

A reader tracing the primary "client sends a bad subscribe request" path: **loop thread parses JSON → envelope validator runs synchronously on the same thread, reading the immutable registry → any problem found is serialized into one `{"error": ...}` frame and sent directly via `ws->send()` (no thread hop) → only the surviving valid names (if any) are handed to the existing, unchanged game-thread `AsyncTask` for the actual `EndpointSubscribers` mutation.** The "well-formed request" path is unchanged end-to-end except that `ValidNames` (post-validation) replaces `EndpointNames` (unvalidated) as the AsyncTask's captured list — the mutation body itself is untouched, satisfying SC#3.

### Recommended Project Structure

No new files or directories — all changes are localized to the two existing files already touched by Phase 2:
```
Source/FicsitRemoteMonitoring/
├── Public/FicsitRemoteMonitoring.h      # add ValidateWSSubscriptionEnvelope(...) private method
│                                          # declaration (co-located with AddErrorJson, IsClientCurrent)
├── Private/FicsitRemoteMonitoring.cpp   # implement ValidateWSSubscriptionEnvelope near AddErrorJson;
│                                          # call it from ProcessClientRequest before the AsyncTask hop
build/tools/
└── ws-stress-harness.mjs                # EXTEND (or add a sibling script) with malformed-payload
                                           # cases for manual verification — see Validation Architecture
```

### Pattern 1: Synchronous Loop-Thread Envelope Validation (satisfies VALD-01 / D-01 / D-02)

**What:** Perform all structural/registry validation *before* the existing `AsyncTask(GameThread, ...)` hop in `ProcessClientRequest`, entirely on the uWS loop thread. Send the D-02 error frame with a **direct** `ws->send()` call — no `Loop::defer()`/`TWeakObjectPtr` marshaling is needed here, because this code is not crossing a thread boundary (unlike `PushUpdatedData`, which originates on the push-pacing thread and *must* defer onto the loop thread).

**When to use:** Any check that only needs already-parsed JSON data (`JsonRequest`) and the immutable `APIEndpoints` registry — i.e., everything VALD-01 asks for. Do not move `EndpointSubscribers`/`bHasRunningPushDataLoop` reads/writes here; those remain exclusively game-thread work per Phase 2's established design.

```cpp
// Source: illustrative pattern derived from this session's direct reads of
// FicsitRemoteMonitoring.cpp:591-673 (existing OnMessageReceived/ProcessClientRequest),
// FicsitRemoteMonitoring.cpp:675-793 (PushUpdatedData's existing send-encoding convention),
// and FRM_Request.cpp:37-43,89-104 (GenerateError/JsonObjectToString) — not final code.

// FicsitRemoteMonitoring.h — new private method, co-located with AddErrorJson:
//   bool ValidateWSSubscriptionEnvelope(const TSharedPtr<FJsonObject>& JsonRequest,
//       FString& OutAction, TArray<FString>& OutValidNames, FString& OutErrorMessage) const;

void AFicsitRemoteMonitoring::ProcessClientRequest(uWS::WebSocket<false, true, FWebSocketUserData>* ws, const TSharedPtr<FJsonObject>& JsonRequest)
{
    const int32 RequestClientID = ws->getUserData()->ClientID;

    FString Action;
    TArray<FString> ValidNames;
    FString ErrorMessage;

    // Synchronous, loop-thread-only. APIEndpoints is populated once in InitAPIRegistry()
    // (BeginPlay, before StartWebSocketServer) and never mutated after — safe to read
    // cross-thread without marshaling (this session's research finding).
    const bool bWholeRequestValid = ValidateWSSubscriptionEnvelope(JsonRequest, Action, ValidNames, ErrorMessage);

    if (!ErrorMessage.IsEmpty())
    {
        // D-02: direct send — we are already on the uWS loop thread (this function runs
        // inside wsBehavior.message's own call stack), so ws is provably valid per uWS's
        // open->close guarantee (same guarantee wsBehavior.open/close already rely on).
        // No Loop::defer()/TWeakObjectPtr hop needed: that pattern (Phase 2) is only for
        // sends that originate OFF the loop thread (game thread / push-pacing thread).
        const FString ErrorJson = UFRM_RequestLibrary::JsonObjectToString(
            UFRM_RequestLibrary::GenerateError(ErrorMessage), /*JSONDebugMode=*/false);
        FTCHARToUTF8 Converted(*ErrorJson);
        ws->send(std::string_view(Converted.Get(), Converted.Length()), uWS::OpCode::TEXT);
    }

    if (!bWholeRequestValid || ValidNames.Num() == 0) return;  // nothing left to mutate

    // Unchanged from today: fire-and-forget marshal to the game thread for the actual
    // EndpointSubscribers mutation — only the input list (ValidNames vs. unvalidated
    // EndpointNames) changes.
    TWeakObjectPtr<AFicsitRemoteMonitoring> WeakThis(this);
    AsyncTask(ENamedThreads::GameThread, [WeakThis, ws, RequestClientID, Action, ValidNames]()
    {
        AFicsitRemoteMonitoring* Self = WeakThis.Get();
        if (!Self || Self->bShouldStop) return;
        if (!Self->IsClientCurrent(ws, RequestClientID)) return;

        for (const FString& Endpoint : ValidNames)
        {
            if (Action == "subscribe")
            {
                if (!Self->EndpointSubscribers.Contains(Endpoint))
                    Self->EndpointSubscribers.Add(Endpoint, TSet<uWS::WebSocket<false, true, FWebSocketUserData>*>());
                if (!Self->bHasRunningPushDataLoop) Self->StartWebSocketPushDataLoop();
                Self->EndpointSubscribers[Endpoint].Add(ws);
            }
            else if (Action == "unsubscribe" && Self->EndpointSubscribers.Contains(Endpoint))
            {
                Self->EndpointSubscribers[Endpoint].Remove(ws);
            }
        }
    });
}
```

### Pattern 2: GET-Only Registry Matching (resolves the flagged open question — satisfies D-01/SC#3)

**What:** `ValidateWSSubscriptionEnvelope` matches each candidate endpoint name against `APIEndpoints` requiring **both** `APIName == Name` **and** `Method == TEXT("GET")`. This is the direct consequence of `PushUpdatedData` always invoking `HandleEndpoint`/`CallEndpoint` with a default-constructed `FRequestData` whose `Method` is `"GET"` (`FRM_RequestData.h:17`) and never overriding it (`FicsitRemoteMonitoring.cpp:718-719` sets only `bIsAuthorized`).

**When to use:** Any time a bare WS endpoint name needs to be checked against the method-keyed registry for subscribability.

```cpp
// Source: derived from direct reads of FicsitRemoteMonitoring.cpp:1109-1117 (CallEndpoint's
// method-aware registry loop) and FicsitRemoteMonitoring.cpp:703-722 (PushUpdatedData's
// hard-coded FRequestData() with Method left at its "GET" default) — not final code.

bool AFicsitRemoteMonitoring::ValidateWSSubscriptionEnvelope(
    const TSharedPtr<FJsonObject>& JsonRequest,
    FString& OutAction,
    TArray<FString>& OutValidNames,
    FString& OutErrorMessage) const
{
    // D-04: strict — TryGetStringField (not today's GetStringField) fails closed on a
    // missing or wrong-typed `action` field instead of silently defaulting to "".
    if (!JsonRequest->TryGetStringField(TEXT("action"), OutAction)
        || (OutAction != TEXT("subscribe") && OutAction != TEXT("unsubscribe")))
    {
        OutErrorMessage = FString::Printf(
            TEXT("Invalid or missing 'action' field (got '%s'); expected 'subscribe' or 'unsubscribe'."),
            *OutAction);
        return false;   // whole-request reject — nothing to mutate
    }

    TArray<FString> RawNames;
    TArray<FString> TypeErrors;
    const TArray<TSharedPtr<FJsonValue>>* EndpointsArray;
    FString SingleEndpoint;

    if (JsonRequest->TryGetArrayField(TEXT("endpoints"), EndpointsArray))
    {
        for (int32 i = 0; i < EndpointsArray->Num(); ++i)
        {
            const TSharedPtr<FJsonValue>& EndpointValue = (*EndpointsArray)[i];
            // D-04: reject non-string entries instead of silently coercing via AsString()
            // (which stringifies numbers/booleans — verified JsonValue.cpp:446-493).
            if (EndpointValue->Type != EJson::String)
            {
                TypeErrors.Add(FString::Printf(TEXT("endpoints[%d] is not a string (got %s)"), i, *EndpointValue->GetType()));
                continue;
            }
            RawNames.Add(EndpointValue->AsString());
        }
    }
    else if (JsonRequest->TryGetStringField(TEXT("endpoints"), SingleEndpoint))
    {
        RawNames.Add(SingleEndpoint);
    }
    else
    {
        // Covers both "missing" and "wrong top-level type" (e.g. endpoints: 5) — D-04/D-05.
        OutErrorMessage = TEXT("'endpoints' field is required and must be a string or an array of strings.");
        return false;   // whole-request reject
    }

    // D-01/Pattern 2: GET-only match — see rationale above. APIEndpoints is read-only here
    // (immutable after InitAPIRegistry(), called once from BeginPlay before the WS server starts).
    TArray<FString> UnknownNames;
    for (const FString& Name : RawNames)
    {
        const bool bIsRegisteredGet = APIEndpoints.ContainsByPredicate([&Name](const FAPIEndpoint& Endpoint)
        {
            return Endpoint.APIName == Name && Endpoint.Method == TEXT("GET");
        });
        if (bIsRegisteredGet) OutValidNames.Add(Name);
        else UnknownNames.Add(Name);
    }

    // D-03: partial success — combine type errors + unknown names into ONE error frame,
    // but still return true (the envelope itself — action/endpoints shape — was valid).
    if (TypeErrors.Num() > 0 || UnknownNames.Num() > 0)
    {
        TArray<FString> Problems = TypeErrors;
        for (const FString& Name : UnknownNames)
        {
            Problems.Add(FString::Printf(TEXT("Unknown endpoint: %s"), *Name));
        }
        OutErrorMessage = FString::Join(Problems, TEXT("; "));
    }

    return true;
}
```

### Pattern 3: Partial-Success Subscribe (satisfies D-03)

**What:** A single `{"error": "endpoints[1] is not a string (got Number); Unknown endpoint: bogus"}` frame is sent describing every problem in the batch, while `OutValidNames` still carries every entry that passed both checks (string type AND registered GET endpoint) — these are the names forwarded into the unchanged `AsyncTask(GameThread)` mutation. This treats D-04 (what counts as invalid: non-string entries, unregistered names) and D-03 (how batch partial-invalidity is handled: subscribe the good, report the bad in one frame) as complementary, not conflicting — see Assumptions Log A1 for the reasoning and residual ambiguity.

**When to use:** Any `endpoints` array containing a mix of valid and invalid entries, for both `subscribe` and `unsubscribe` actions (an `unsubscribe` naming an unknown/never-subscribed name is likewise reported as invalid but does not error the whole batch — consistent with D-03's spirit, though CONTEXT.md's example is subscribe-specific; flagged in Open Questions).

### Anti-Patterns to Avoid

- **Rewriting `CallEndpoint`'s registry/method/auth loop to call the new WS-oriented helper:** `CallEndpoint`'s loop (`FicsitRemoteMonitoring.cpp:1109-1177`) conflates method-matching, auth-check, and invocation in one pass with working 404/405/401 early-exit semantics — extracting a piece of it to share with the WS path risks behavior drift for zero benefit (D-01 explicitly forbids this: "Do NOT do a full re-route/rewrite of the HTTP dispatch path").
- **Validating on the game thread inside the existing `AsyncTask` block:** unnecessarily delays the D-02 error frame by one AsyncTask round-trip and complicates the send call (would then need Phase 2's `Loop::defer()`/`TWeakObjectPtr` pattern, since the game thread is not the loop thread) for no benefit — the registry is already safely readable synchronously.
- **Reusing `AddErrorJson` for the WS error frame:** `AddErrorJson` appends into an existing `TArray<TSharedPtr<FJsonValue>>` (HTTP's array-of-objects response shape); the WS frame per D-02 is a single top-level `{"error": ...}` object. Use `UFRM_RequestLibrary::GenerateError()` + `JsonObjectToString()` instead — already exactly the right shape.
- **Allowing any registered endpoint (GET or POST) to be subscribable:** would perpetuate today's latent bug where a POST-only subscription silently receives 405-error frames forever instead of being rejected up front with a clear message — see Summary.
- **Closing the connection on invalid input:** explicitly rejected by D-02 — always `ws->send()` the error and return, never call `ws->close()` from this path.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| JSON field presence/type checking | A custom "field spec" struct or ad-hoc `if (Field->Type == ...)` scattered across the file | `TryGetStringField`/`TryGetArrayField` + `FJsonValue::Type == EJson::String` | Already Unreal's built-in, already used elsewhere in this codebase (`FRM_Request.cpp:50-68`); no need to invent a parallel mechanism. |
| Generic per-endpoint required-field/type schema | A `TMap<FString, EJson>` schema attached to `FAPIEndpoint` and a generic schema-walker | Nothing — explicitly out of scope (D-05); the envelope-level checks above are sufficient for VALD-01's stated scope. | Rejected by the user: largest blast radius across every endpoint registration, and conflicts with the no-schema-lib constraint. |
| Cross-thread-safe outbound WS send for the error frame | A hand-rolled thread-safe outbound queue drained by the loop thread | Direct `ws->send()` — no queue needed at all, because validation and the send both happen synchronously on the loop thread already | This isn't even a cross-thread problem for the D-02 path — see Pattern 1. Only `PushUpdatedData` (a genuinely different thread) needs `Loop::defer()`. |

**Key insight:** every piece of this fix reuses an existing, already-verified mechanism in the codebase — strict `TryGet*` JSON accessors (already used elsewhere), the existing `GenerateError`/`JsonObjectToString` pair, and the uWS open→close validity guarantee already relied upon by `wsBehavior.open`/`close`. No new synchronization primitive, no new JSON-handling code, no new external dependency.

## Common Pitfalls

### Pitfall 1: Assuming the D-02 error frame needs `Loop::defer()`
**What goes wrong:** A planner familiar with Phase 2's hard-won `Loop::defer()`/`TWeakObjectPtr` discipline for `PushUpdatedData` might reflexively wrap the new D-02 error send the same way, adding unnecessary complexity (a `TWeakObjectPtr` capture, a defer callback, a loop-thread-local liveness re-check) for a send that is already happening synchronously on the loop thread.
**Why it happens:** Phase 2's context notes explicitly flag "outbound sends are not issued raw from the game thread" as an established discipline — but that discipline applies to sends *originating on a different thread*, not to a send issued synchronously within the very callback uWS invoked on the loop thread.
**How to avoid:** Confirm the validation + send code path executes entirely within `ProcessClientRequest`'s synchronous prefix (before its own `AsyncTask(GameThread, ...)` call) — if so, a direct `ws->send()` is correct and simpler. Only sends that originate from *inside* the `AsyncTask` lambda (game thread) or from `PushUpdatedData` (push-pacing thread) need `Loop::defer()`.
**Warning signs:** Code review finds a `Loop::defer()` wrapping a send that's already inside a function running synchronously from `wsBehavior.message` — unnecessary indirection, though not incorrect (defer-ing from the loop thread onto itself is harmless, just wasted complexity and a one-tick delay).

### Pitfall 2: Silent coercion via `AsString()`/`GetStringField` reappearing elsewhere
**What goes wrong:** `AsString()` and `GetStringField()` (as opposed to `TryGetStringField()`) never fail — they silently coerce or default to `""`. If new code (or a future endpoint addition) reintroduces one of these instead of the strict `TryGet*` family, D-04's "reject wrong-typed fields" guarantee silently regresses for that new field.
**Why it happens:** Both APIs exist side-by-side in Unreal's Json module and look superficially similar; `GetStringField`/`AsString` are the more commonly reached-for API (no bool-return handling needed) precisely because they're forgiving.
**How to avoid:** Use `TryGetStringField`/`TryGetArrayField` and check `FJsonValue::Type` explicitly everywhere in the new validation code; do not reuse `GetStringField`/`AsString()` for anything the validator is responsible for rejecting.
**Warning signs:** A malformed field (wrong type) produces an empty-string/zero default deep inside validation logic instead of triggering the reject path — exactly the bug VALD-01 exists to close.

### Pitfall 3: Unbounded error-message size for a maliciously large `endpoints` array
**What goes wrong:** A client sends `"endpoints": [1,2,3,...,100000]` (all non-string) — `ValidateWSSubscriptionEnvelope`'s per-entry loop still runs, and the resulting combined error message (one line per bad entry) could become very large before being sent back.
**Why it happens:** D-03/D-04 as specified don't set an explicit cap on how many invalid entries get reported; a literal implementation reports every one.
**How to avoid:** Not explicitly required by CONTEXT.md, but worth the planner's consideration: cap the number of reported problems (e.g., first 20, with a "...and N more" suffix) to keep the error frame small. Note this is **partially mitigated already** by uWS's own default internal receive-buffer limit (per `.claude/CLAUDE.md`: "Request body size: Limited by uWebSockets' internal buffer (default 16KB)") — the incoming message itself is capped, which bounds how many array entries a single message can even contain.
**Warning signs:** Not a functional bug (no crash), but worth a deliberate planner decision rather than an accidental unbounded string; flagged in Open Questions.

### Pitfall 4: Treating `unsubscribe` of a never-subscribed (but validly-named and registered) endpoint as an error
**What goes wrong:** Today's code silently no-ops `unsubscribe` for a name not present in `EndpointSubscribers` (`else if (Action == "unsubscribe" && Self->EndpointSubscribers.Contains(Endpoint))` — the `Contains` check means a no-op unsubscribe is not even attempted, let alone erroring). If the new validator conflates "not currently subscribed" with "invalid/unknown endpoint," a legitimate client's `unsubscribe` of an already-unsubscribed (but real, registered) endpoint would incorrectly trigger a D-02 error frame — a regression against SC#3.
**Why it happens:** The validator's job (per this research's Pattern 2) is registry-existence/type checking only, not subscription-state checking — but it's an easy scope-creep mistake to also check `EndpointSubscribers.Contains(...)` inside the synchronous validator, which cannot safely read that game-thread-owned map from the loop thread anyway.
**How to avoid:** `ValidateWSSubscriptionEnvelope` must only check (a) is the entry a JSON string, (b) is it a registered GET endpoint — it must NOT touch `EndpointSubscribers` at all (that remains exclusively read/written inside the existing game-thread `AsyncTask`, unchanged). A validly-registered-but-not-currently-subscribed name is **valid** input for `unsubscribe` and passes through to the (harmless, existing) no-op mutation logic.
**Warning signs:** A test that unsubscribes twice from the same real endpoint gets an error frame on the second call — this would indicate the validator incorrectly reached into subscription state.

## Code Examples

Verified patterns derived directly from this repository's existing source, read this session:

### Existing "silent coercion" bug being fixed (current code, for contrast)
```cpp
// Source: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:615,622-634 (current, unmodified)
const FString Action = JsonRequest->GetStringField(TEXT("action"));   // never fails; "" on missing/wrong-type
// ...
if (JsonRequest->TryGetArrayField(TEXT("endpoints"), EndpointsArray))
{
    for (const TSharedPtr<FJsonValue>& EndpointValue : *EndpointsArray)
    {
        EndpointNames.Add(EndpointValue->AsString());   // silently stringifies numbers/bools; empty-string on Object/Array
    }
}
// ...
if (EndpointNames.Num() == 0) return;   // silent drop, no client feedback — the bug D-02 fixes
```

### Proof that `AsString()` silently coerces non-string JSON types
```cpp
// Source: /mnt/data/UE/Engine/Source/Runtime/Json/Private/Dom/JsonValue.cpp:446-451 (vendored engine, read directly)
bool FJsonValueNumber::TryGetString(FString& OutString) const
{
    OutString = FString::SanitizeFloat(Value, 0);   // e.g. 123 -> "123" — no failure signal
    return true;
}
// FJsonValueBoolean::TryGetString (line 488-492) does the same for true/false -> "true"/"false".
// Only Object/Array/Null types fail TryGetString (base FJsonValue::TryGetString returns false,
// line 197-200), at which point AsString() logs an error and returns "" — still no exception,
// still silently continues.
```

### `FRequestData`'s `Method` default — why the push loop can only ever deliver GET endpoints
```cpp
// Source: Source/FicsitRemoteMonitoring/Public/FRM_RequestData.h:17 (existing, unmodified)
FString Method = "GET";

// Source: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:718-722 (existing, unmodified)
FRequestData RequestData = FRequestData();
RequestData.bIsAuthorized = true;   // Method is never overridden — stays "GET"
Self->HandleEndpoint(Elem.Key, RequestData, bSuccess, ErrorCode, Json, EInterfaceType::Socket);
```

### `CallEndpoint`'s method-aware registry match (the existing HTTP-side pattern the new WS helper mirrors, but does not call into)
```cpp
// Source: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:1109-1117 (existing, unmodified)
for (FAPIEndpoint& EndpointInfo : APIEndpoints)
{
    if (EndpointInfo.APIName != InEndpoint) continue;
    if (RequestData.Method != EndpointInfo.Method)
    {
        AvailableMethods.Add(EndpointInfo.Method);   // -> eventually a 405, not a match
        continue;
    }
    // ... match found ...
}
```

### Reusable error-shape helpers already in the codebase (used, not modified, by the new WS validator)
```cpp
// Source: Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:37-43,89-104 (existing, unmodified)
TSharedPtr<FJsonObject> UFRM_RequestLibrary::GenerateError(const FString& Message)
{
    const TSharedPtr<FJsonObject> JError = MakeShared<FJsonObject>();
    JError->Values.Add("error", MakeShared<FJsonValueString>(*Message));
    return JError;
}
// JsonObjectToString(JsonObject, JSONDebugMode) serializes it to a condensed or pretty FString —
// exactly the {"error": "..."} shape D-02 asks for.
```

### `PushUpdatedData`'s send-encoding convention (mirrored by the new D-02 frame, minus the `Loop::defer()` wrapper — see Pattern 1)
```cpp
// Source: Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:766-767,788 (existing, unmodified)
FTCHARToUTF8 Converted(*Entry.Payload);
const std::string PayloadUtf8(Converted.Get(), Converted.Length());
// ...
Ws->send(PayloadUtf8, uWS::OpCode::TEXT);
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| WS `ProcessClientRequest` performs zero structural/registry validation; unknown `action` values are silently ignored, non-string `endpoints` entries are silently stringified, unregistered/non-GET names are silently added to `EndpointSubscribers` and error out forever on every push tick with no client feedback | Strict envelope validation (`action` ∈ {subscribe, unsubscribe}, `endpoints` type-checked per entry, registry-checked against GET-only entries) with a single descriptive `{"error": ...}` frame sent back per invalid request, connection kept open, valid entries in a mixed batch still processed (D-03) | This phase | Closes the "No Input Validation on JSON Payloads" gap already documented in `.planning/codebase/CONCERNS.md` (lines 91-99) for the WS path specifically; HTTP's `CallEndpoint` already had equivalent protection and is unchanged. |

**Deprecated/outdated:** N/A — no external API/library version changes; this is an internal validation-logic addition only, using JSON APIs the codebase already relies on elsewhere.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | D-04's "reject non-string entries" and D-03's "partial success — subscribe valid names, report only invalid ones" are meant to compose: a non-string array entry is treated as just another category of "invalid name" for D-03's batching purposes, not as a separate whole-request-reject trigger | Pattern 3 | If the user actually intended a non-string entry anywhere in the array to reject the *entire* `endpoints` field (more like the "wrong-typed `endpoints` field" whole-request case), the implementation would need an extra branch: treat any non-string array entry as a whole-request reject rather than a per-entry partial failure. This is a genuine reading ambiguity in CONTEXT.md — flagged for planner/user confirmation, not independently resolvable from the text alone. |
| A2 | `unsubscribe` of a registered-but-not-currently-subscribed endpoint name is valid input (not an error) — the validator checks registry existence only, never `EndpointSubscribers` membership | Common Pitfalls #4 | If wrong, a legitimate client's harmless double-unsubscribe would start erroring, a behavior regression against SC#3. Low risk: this matches today's existing no-op behavior for that exact case (`Contains` check silently no-ops), and CONTEXT.md's D-03 language is subscribe-oriented but doesn't distinguish the actions for this purpose. |
| A3 | `AFicsitRemoteMonitoring::ValidateWSSubscriptionEnvelope` as a private method on the subsystem class (Option B) is preferable to a free/static function on `UFRM_RequestLibrary` taking `const TArray<FAPIEndpoint>&` as a parameter (Option A) | Architecture Patterns (Pattern 1/2) | Low risk either way — this is explicitly left to Claude's Discretion per CONTEXT.md. Option A would require `FRM_Request.h` to forward-declare `struct FAPIEndpoint;` (no circular-include issue, verified: `FRM_Request.h` does not currently include `FicsitRemoteMonitoring.h`) and would be more unit-testable in isolation; Option B (recommended) needs zero new cross-file coupling and mirrors the existing placement of `AddErrorJson`/`IsClientCurrent` directly on the subsystem class. Either compiles cleanly; the planner may pick either without contradicting any locked decision. |

**If this table is empty:** N/A — see entries above; A1 is the one item genuinely worth a user/planner confirmation pass (it affects exact reject-vs-partial-success behavior for one edge case), A2/A3 are low-risk implementation-detail assumptions consistent with existing behavior and explicit discretion grants respectively.

## Open Questions

1. **Does a non-string entry inside `endpoints` reject the whole request, or just that one entry (per A1 above)?**
   - What we know: D-04 says "reject non-string entries in the `endpoints` array"; D-03 says "subscribe the valid names and return an error listing only the invalid ones" for a batch with some invalid names, using an example where all entries are strings (one just isn't registered).
   - What's unclear: Whether a *type* violation (not a string at all) should be treated identically to a *registry* violation (a string but unknown/wrong-method) for partial-success purposes, or whether a type violation is severe enough to reject the whole `endpoints` field.
   - Recommendation: This research recommends treating both as the same "invalid entry" category (Pattern 3) for implementation simplicity and consistency (one combined error-collection mechanism, one send call) — but flag this explicitly to the user/planner as a confirmable interpretation, not a hard-locked fact, given CONTEXT.md doesn't disambiguate it.

2. **Should the error-message cap (Pitfall 3) be implemented this phase, or deferred?**
   - What we know: uWS's default 16KB receive buffer already bounds the size of an incoming malicious `endpoints` array indirectly; VALD-01/CONTEXT.md do not mention an explicit cap requirement.
   - What's unclear: Whether the project wants defense-in-depth against a maximally-packed 16KB array of tiny invalid entries producing a large reflected error message, or whether this is acceptable given the existing buffer limit already provides a practical ceiling.
   - Recommendation: Treat as a nice-to-have, not a blocking requirement — the planner can include a small cap (e.g., first 20 problems + "...and N more") as a low-cost addition, or explicitly defer it, without affecting VALD-01's core acceptance criteria.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Node.js (built-in `WebSocket`/`fetch`) | Manual verification — extending/reusing `build/tools/ws-stress-harness.mjs` (or a sibling script) to send malformed payloads and assert on the `{"error":...}` response | ✓ | v24.15.0 [VERIFIED: `node --version`, this session] | — |
| `curl` | Manual HTTP-path smoke test (confirming `CallEndpoint`'s existing 404/400 behavior is unchanged, per SC#3) | ✓ | 8.18.0 [VERIFIED: `curl --version`, this session] | — |
| UE5/SML compile toolchain (`RunUBT.sh`/`RunUAT.sh`, `/mnt/data/UE`) | Compiling and packaging this phase's C++ changes | Established and verified working by Phase 1/2 (per `build/RUNBOOK.md`); not re-probed this session since no toolchain change is introduced | — | — |

**Missing dependencies with no fallback:** none.

**Missing dependencies with fallback:** none — everything needed for this phase's verification is already present and working.

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — project has no automated test framework (per `.claude/CLAUDE.md`: "No automated test framework exists — new code should favor null-safety and defensive checks over relying on test coverage to catch regressions") |
| Config file | none |
| Quick run command | `bash build/package.sh compile` (compile-time verification — catches type errors in the new validator, e.g. a typo'd `EJson::` value) |
| Full suite command | Manual WS probe script (extend `build/tools/ws-stress-harness.mjs` or add a sibling `ws-validation-probe.mjs`) run against a live deployed server, per `build/RUNBOOK.md`'s existing deploy steps |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| VALD-01 (SC#1) | Subscribing to an unregistered/unknown endpoint name returns a descriptive `{"error": ...}` frame instead of being silently added to `EndpointSubscribers` | manual WS probe | Send `{"action":"subscribe","endpoints":["definitelyNotARealEndpoint"]}` over a raw WS connection (Node built-in `WebSocket`) and assert the next received frame is JSON containing an `"error"` field mentioning the name | ❌ Wave 0 — script doesn't exist yet |
| VALD-01 (SC#1) | Subscribing to a real but POST-only endpoint name (e.g. `setSwitches`) is rejected at subscribe time with a descriptive error, not silently accepted and left to error on every push tick | manual WS probe | Same script, assert `{"action":"subscribe","endpoints":["setSwitches"]}` returns an immediate `{"error":...}` frame, and that no `{"endpoint":"setSwitches",...}` push frame ever subsequently arrives | ❌ Wave 0 |
| VALD-01 (SC#2) | Missing/wrong-typed `action`, missing/wrong-typed `endpoints`, and non-string `endpoints` entries are all rejected with a descriptive error before any mutation occurs | manual WS probe | Send a battery of malformed payloads (`{"endpoints":["x"]}` no action; `{"action":"frobnicate","endpoints":["getWorldInv"]}`; `{"action":"subscribe","endpoints":5}`; `{"action":"subscribe","endpoints":[123,"getWorldInv"]}`) and assert each produces an `{"error":...}` frame; for the last one, assert the client subsequently DOES receive `getWorldInv` push data (partial success, D-03) | ❌ Wave 0 |
| VALD-01 (SC#3) | A well-formed subscribe/unsubscribe request to a real GET endpoint continues to succeed exactly as before (no regression) | manual WS probe + existing `ws-stress-harness.mjs` | Re-run `node build/tools/ws-stress-harness.mjs --clients 25 --duration 60` (Phase 2's existing churn harness, subscribing to the default `getWorldInv` GET endpoint) and confirm it still exits `0` with `Remaining connections: 0` after churn, unchanged from Phase 2's baseline | ✅ exists (`build/tools/ws-stress-harness.mjs`, Phase 2) — reused as regression coverage, no new script needed for this specific check |

### Sampling Rate
- **Per task commit:** `bash build/package.sh compile` (fast — catches build breaks in the new validator)
- **Per wave merge:** deploy to the live dedicated server (`build/RUNBOOK.md` Steps 3-6) + run the malformed-payload probe battery above
- **Phase gate:** full malformed-payload probe battery green, plus a clean re-run of `ws-stress-harness.mjs` (SC#3 regression check), before `/gsd-verify-work`

### Wave 0 Gaps
- [ ] A malformed-payload WS probe script (new file, e.g. `build/tools/ws-validation-probe.mjs`, or an extension of `ws-stress-harness.mjs` with a `--validation-cases` mode) — implements the SC#1/SC#2 test-map rows above using Node's built-in `WebSocket` (zero new dependency, consistent with Phase 2's precedent).
- [ ] No pytest/gtest-equivalent framework install needed — project convention is manual/compile-time verification (per CLAUDE.md); do not introduce a test framework as part of this phase.

*(Consistent with Phase 2's RESEARCH.md: no existing automated test infrastructure covers WebSocket message handling — this is a genuine, pre-existing, documented gap, not something this phase is expected to fully close beyond its own manual verification artifact.)*

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | No | This phase does not touch authentication; WS `open` performs no auth check today and this phase does not add one (explicitly out of scope, deferred per REQUIREMENTS.md "Per-endpoint authorization / role-based access control"). |
| V3 Session Management | No | No session/token logic touched. |
| V4 Access Control | No — and the GET-only matching rule (Pattern 2) does not introduce a gap | All currently-registered **GET** endpoints are unauthenticated by design (verified: none of the `RegisterEndpoint(FAPIEndpoint("GET", ...))` calls in `InitAPIRegistry` chain `.RequiresAuthentication()`; only the five `POST` mutation endpoints do). Restricting WS subscriptions to GET-only names therefore cannot bypass an auth check that would otherwise apply — there is no auth-bypass risk introduced by this phase's matching rule. |
| V5 Input Validation | **Yes — this is the phase's core purpose** | Strict `TryGetStringField`/`TryGetArrayField` + explicit `FJsonValue::Type` checking (Unreal's built-in Json module, already used elsewhere in this codebase) replaces the current silent-coercion/silent-drop behavior. No new library — see Standard Stack. |
| V6 Cryptography | No | No crypto touched. |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Malformed/malicious JSON payload causing undefined behavior downstream (the exact concern named in this phase's goal) | Denial of Service / Tampering | This phase's strict envelope validation, rejecting before any endpoint-handler logic runs (VALD-01) |
| Registry-name confusion / subscribing to a name that can never be usefully served (the pre-existing GET/POST mismatch defect this research uncovered) | Denial of Service (client-observable: infinite stream of confusing 405-shaped error frames instead of data) | GET-only registry matching (Pattern 2) rejects this class of request at subscribe time instead of accepting it and failing silently forever |
| Large/adversarial `endpoints` array driving an oversized reflected error response | Denial of Service (minor — resource/bandwidth) | Already partially bounded by uWS's default 16KB receive-buffer limit (per `.claude/CLAUDE.md`); optional additional cap on reported problems noted in Pitfall 3 / Open Question 2 |

## Sources

### Primary (HIGH confidence)
- This repository's own source, read directly this session: `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (full file, especially lines 583-793, 1082-1225), `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (full file), `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp` and `Public/FRM_Request.h` (full files), `Source/FicsitRemoteMonitoring/Public/FRM_RequestData.h` (full file), `Source/FicsitRemoteMonitoring/Public/Libraries/Validation.h` and `Private/Libraries/Validation.cpp` (full files, ruled out as unrelated — port-availability checking, not JSON validation). [VERIFIED: local file reads]
- Vendored Unreal Engine Json module source, read directly this session: `/mnt/data/UE/Engine/Source/Runtime/Json/Public/Dom/JsonValue.h`, `Public/Dom/JsonObject.h`, `Public/Serialization/JsonTypes.h`, `Private/Dom/JsonValue.cpp` — confirmed `AsString()`/`GetStringField()` silent-coercion/default behavior, `TryGetStringField`/`TryGetArrayField` fail-closed behavior, `EJson::String` enum value, and `FJsonValue::Type` public member. [VERIFIED: local file reads against the exact UE tree this project compiles against]
- Vendored uWebSockets source, read directly this session: `Source/ThirdParty/uWebSockets/WebSocket.h:92` (`send()` signature). [VERIFIED: local file reads]
- `.planning/phases/02-thread-safe-websocket-request-handling/02-RESEARCH.md` — corroborates the uWS open→close validity guarantee and the `Loop::defer()`/direct-call distinction this phase's Pattern 1 depends on. [VERIFIED: local file read, cross-referenced this session]
- `.planning/codebase/CONCERNS.md` (lines 91-99) — pre-existing documented "No Input Validation on JSON Payloads" finding, confirming this phase closes a previously-known gap rather than discovering a new one. [VERIFIED: local file read]
- `.planning/REQUIREMENTS.md`, `.planning/STATE.md`, `.planning/phases/04-request-validation-hardening/04-CONTEXT.md` — locked decisions, requirement text, out-of-scope table. [VERIFIED: local file reads]
- Local environment probes: `node --version`, `curl --version`. [VERIFIED: local shell, this session]

### Secondary (MEDIUM confidence)
- None required — no external library/framework claims were needed for this phase (pure internal C++/Unreal-JSON-API research).

### Tertiary (LOW confidence)
- None — no WebSearch was performed this session; every claim traces to a directly-read source file (this repo or the vendored engine tree).

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — no new dependencies; every API used (`TryGetStringField`, `EJson::String`, `WebSocket::send`) directly verified against the vendored engine/library source in this exact project.
- Architecture: HIGH — the GET-only matching rule and the synchronous-send finding are both derived from direct reads of this repo's own existing control flow (`PushUpdatedData`'s hard-coded `Method="GET"` default, `wsBehavior.message`'s synchronous call stack), not external inference.
- Pitfalls: HIGH — cross-referenced against this project's own pre-existing `.planning/codebase/CONCERNS.md` finding and Phase 2's already-verified threading research, not just first-principles reasoning.

**Research date:** 2026-07-17
**Valid until:** No expiry driver identified — this is an internal-only change against static, vendored/first-party APIs (no external library upgrade path). Re-verify only if `APIEndpoints`' population timing (`InitAPIRegistry`/`BeginPlay` ordering) or `PushUpdatedData`'s `FRequestData` construction changes in a future phase, since both are load-bearing assumptions behind Pattern 1 and Pattern 2 respectively.
