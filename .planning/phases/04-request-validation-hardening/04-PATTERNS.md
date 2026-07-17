# Phase 4: Request Validation Hardening - Pattern Map

**Mapped:** 2026-07-17
**Files analyzed:** 3 (2 modified, 1 new)
**Analogs found:** 3 / 3

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|--------------------|------|-----------|-----------------|----------------|
| `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (`ProcessClientRequest` rewrite + new `ValidateWSSubscriptionEnvelope` method) | controller (WS dispatch entry) | event-driven / request-response | `CallEndpoint` (same file, lines 1090-1181) — the HTTP dispatch entry's registry-walk + error-shape conventions | exact (same file, same class, sibling dispatch path) |
| `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` (new private method decl) | controller (method declaration) | n/a | `AddErrorJson` decl at line 230 (same access-specifier block as `OnMessageReceived`/`ProcessClientRequest`) | exact |
| `build/tools/ws-validation-probe.mjs` (new Wave-0 script) | test (manual verification probe) | request-response (WS) | `build/tools/ws-stress-harness.mjs` (Phase 2) — Node built-in `WebSocket`, arg-parsing, exit-code contract | exact (explicitly named as the probe-script pattern in Phase 2, same directory/convention) |

## Pattern Assignments

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — `ProcessClientRequest` + new `ValidateWSSubscriptionEnvelope` (controller, request-response)

**Analog:** `CallEndpoint` (same file, lines 1090-1181) for the registry-walk/error-shape conventions; `OnMessageReceived`/`ProcessClientRequest` (lines 591-673) is the file being directly modified — treat as "before" state, not a separate analog.

**Current (unmodified) code being replaced — the silent-coercion bug** (lines 609-634):
```cpp
void AFicsitRemoteMonitoring::ProcessClientRequest(uWS::WebSocket<false, true, FWebSocketUserData>* ws, const TSharedPtr<FJsonObject>& JsonRequest)
{
    const FString Action = JsonRequest->GetStringField(TEXT("action"));   // never fails; "" on missing/wrong-type
    const int32 RequestClientID = ws->getUserData()->ClientID;

    TArray<FString> EndpointNames;
    const TArray<TSharedPtr<FJsonValue>>* EndpointsArray;
    FString SingleEndpoint;

    if (JsonRequest->TryGetArrayField(TEXT("endpoints"), EndpointsArray))
    {
        for (const TSharedPtr<FJsonValue>& EndpointValue : *EndpointsArray)
        {
            EndpointNames.Add(EndpointValue->AsString());   // silently stringifies numbers/bools
        }
    }
    else if (JsonRequest->TryGetStringField(TEXT("endpoints"), SingleEndpoint))
    {
        EndpointNames.Add(SingleEndpoint);
    }

    if (EndpointNames.Num() == 0) return;   // silent drop, no client feedback
    // ... AsyncTask(GameThread, ...) mutation, unchanged by this phase ...
}
```

**Registry-walk pattern to mirror (read-only, do not call into)** — `CallEndpoint`, lines 1109-1117:
```cpp
for (FAPIEndpoint& EndpointInfo : APIEndpoints)
{
    if (EndpointInfo.APIName != InEndpoint) continue;

    if (RequestData.Method != EndpointInfo.Method)
    {
        AvailableMethods.Add(EndpointInfo.Method);
        continue;
    }
    // ... match found ...
}
```
For the new WS validator, the equivalent existence check must additionally hard-code `Method == TEXT("GET")` (WS subscriptions are never delivered for non-GET names — `PushUpdatedData` always builds `FRequestData()` with its default `Method = "GET"`, `FRM_RequestData.h:17`, never overridden — confirmed at `FicsitRemoteMonitoring.cpp:718-722`). Use `APIEndpoints.ContainsByPredicate(...)`, not a manual loop with `break`, since only a single boolean existence result is needed (no `AvailableMethods`/`bEndpointFound`/auth branching to replicate — auth is explicitly out of scope for the WS path, D-05/REQUIREMENTS "Per-endpoint authorization" out-of-scope row).

**Error-shape pattern to reuse** — `AddErrorJson`, lines 1184-1189 (HTTP shape — array-append, NOT the shape to reuse verbatim for WS):
```cpp
void AFicsitRemoteMonitoring::AddErrorJson(TArray<TSharedPtr<FJsonValue>>& JsonArray, const FString& ErrorMessage)
{
    TSharedPtr<FJsonObject> JsonObject = MakeShared<FJsonObject>();
    JsonObject->SetStringField("error", ErrorMessage);
    JsonArray.Add(MakeShared<FJsonValueObject>(JsonObject));
}
```
Do **not** reuse this directly for WS — it appends into an existing array (HTTP's shape). The WS D-02 frame is a single top-level `{"error": "..."}` object; use `UFRM_RequestLibrary::GenerateError` + `JsonObjectToString` instead (see next section) — same `{"error": ...}` field name/convention, correct top-level shape.

**Strict JSON field extraction pattern to reuse** — `FRM_Request.cpp` lines 37-58 (`GenerateError`, `TryGetStringField` wrapper):
```cpp
// Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:37-43
TSharedPtr<FJsonObject> UFRM_RequestLibrary::GenerateError(const FString& Message)
{
    const TSharedPtr<FJsonObject> JError = MakeShared<FJsonObject>();
    JError->Values.Add("error", MakeShared<FJsonValueString>(*Message));
    return JError;
}

// Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:50-58 — the strict-vs-silent pattern to follow:
// JsonObject->TryGetStringField(FieldName, OutString) returns bool and fails closed
// on missing/wrong-typed fields, unlike GetStringField()/AsString() which silently
// default/coerce. Use TryGetStringField/TryGetArrayField + explicit
// FJsonValue::Type == EJson::String checks throughout the new validator — never
// GetStringField/AsString for anything the validator must reject.
```

**Serialization pattern to reuse for sending the WS error frame** — `JsonObjectToString`, `FRM_Request.cpp` lines 96-107 combined with the WS send-encoding convention already used by `PushUpdatedData` (`FicsitRemoteMonitoring.cpp:766-767,788`, mirrored here without the `Loop::defer()` wrapper since this send is synchronous on the loop thread — see Shared Patterns):
```cpp
const FString ErrorJson = UFRM_RequestLibrary::JsonObjectToString(
    UFRM_RequestLibrary::GenerateError(ErrorMessage), /*JSONDebugMode=*/false);
FTCHARToUTF8 Converted(*ErrorJson);
ws->send(std::string_view(Converted.Get(), Converted.Length()), uWS::OpCode::TEXT);
```

**Current line anchors in the live file** (verified this session, matches RESEARCH.md's cited numbers exactly):
- `OnMessageReceived`: lines 591-607
- `ProcessClientRequest`: lines 609-673 (silent `GetStringField`/`AsString()` at 615/626; silent early-return at 634; unchanged `AsyncTask(GameThread, ...)` mutation at 636-672 — do not touch the mutation body, only what feeds `EndpointNames`)
- `CallEndpoint`: lines 1090-1181
- `AddErrorJson`: lines 1184-1189

---

### `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h` — new `ValidateWSSubscriptionEnvelope` declaration (controller, declaration-only)

**Analog:** `AddErrorJson` declaration, line 230, in the same private-method block as `OnMessageReceived`/`ProcessClientRequest`:
```cpp
// Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h:218-230
void OnMessageReceived(uWS::WebSocket<false, true, FWebSocketUserData>* ws, std::string_view message, uWS::OpCode opCode);
void ProcessClientRequest(uWS::WebSocket<false, true, FWebSocketUserData>* ws, const TSharedPtr<FJsonObject>& JsonRequest);
// ...
void AddErrorJson(TArray<TSharedPtr<FJsonValue>>& JsonArray, const FString& ErrorMessage);
```
Add the new method's declaration in this same block (co-located, same private access specifier, same signature style — `const TSharedPtr<FJsonObject>&` input, `TArray<FString>&`/`FString&` out-params matching the codebase's established out-param convention per CLAUDE.md "Out parameters passed by reference for multiple returns").

---

### `build/tools/ws-validation-probe.mjs` (new file) — test/probe script (request-response, WS)

**Analog:** `build/tools/ws-stress-harness.mjs` (Phase 2), full file — reuse its structural conventions wholesale: shebang, header comment block explaining purpose/non-shipped status, `DEFAULTS` object, `printUsage()`, `parseArgs(argv)` switch-based arg parser, Node built-in `WebSocket`/`fetch` only (zero new dependency — explicitly audited/rejected `npm install ws` in Phase 2's research), non-zero exit code on failure.

**Header/purpose-comment pattern to copy** (`build/tools/ws-stress-harness.mjs` lines 1-27):
```javascript
#!/usr/bin/env node
/**
 * ws-stress-harness.mjs
 *
 * Throwaway D-01 verification instrument for Phase 2 (thread-safe-websocket-request-handling).
 * Not shipped plugin code, not wired into build/package.sh — run manually per build/RUNBOOK.md.
 * ...
 * Zero new dependencies: uses Node's built-in global `WebSocket` (available
 * since Node 21+, confirmed present on this machine's Node v24.15.0 ...) and
 * the built-in global `fetch`. Do NOT `npm install ws` ...
 *
 * Usage:
 *   node build/tools/ws-stress-harness.mjs --help
 *   node build/tools/ws-stress-harness.mjs --clients 25 --duration 60
 */
'use strict';
```
For `ws-validation-probe.mjs`, adapt this header to identify it as the Wave-0 VALD-01/SC#1/SC#2/SC#3 malformed-payload probe for Phase 4, referencing `.planning/phases/04-request-validation-hardening/04-RESEARCH.md`'s "Validation Architecture" test-map table (rows: unknown endpoint name, POST-only endpoint name, missing/wrong-typed `action`, wrong-typed `endpoints`, mixed-valid/invalid array, well-formed regression check).

**Arg-parsing pattern to copy** (`ws-stress-harness.mjs` lines 46-51, 78-116):
```javascript
const DEFAULTS = {
  host: '127.0.0.1',
  port: 8080,
  // ... probe-specific defaults (e.g. endpoint names to test, timeoutMs) ...
};

function parseArgs(argv) {
  const opts = { ...DEFAULTS };
  for (let i = 0; i < argv.length; i++) {
    const arg = argv[i];
    switch (arg) {
      case '--help': case '-h': opts.help = true; break;
      case '--host': opts.host = argv[++i]; break;
      case '--port': opts.port = parseInt(argv[++i], 10); break;
      default:
        console.error(`Unknown argument: ${arg} (see --help)`);
        process.exit(2);
    }
  }
  return opts;
}
```

**Exit-code contract to reuse** (documented in `ws-stress-harness.mjs` lines 30-33, adapt semantics for validation assertions instead of churn):
```
0   All malformed-payload cases produced the expected {"error":...} frame AND
    the well-formed regression case still succeeded.
1   A malformed-payload case did not produce an error frame (validation regressed),
    or the well-formed case failed (SC#3 regression).
2   Unexpected connection/protocol error occurred during the probe run.
```

## Shared Patterns

### Strict JSON field extraction (fail-closed, not silent-coerce)
**Source:** `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:50-68` (`TryGetStringField`/`TryGetBoolField` wrappers); Unreal's own `TryGetStringField`/`TryGetArrayField` + `FJsonValue::Type == EJson::String`
**Apply to:** `ValidateWSSubscriptionEnvelope` exclusively — every field read in the new validator must use `TryGet*` + explicit type checks, never `GetStringField`/`AsString()` (the exact bug being fixed).
```cpp
if (!JsonRequest->TryGetStringField(TEXT("action"), OutAction)
    || (OutAction != TEXT("subscribe") && OutAction != TEXT("unsubscribe")))
{
    OutErrorMessage = FString::Printf(
        TEXT("Invalid or missing 'action' field (got '%s'); expected 'subscribe' or 'unsubscribe'."),
        *OutAction);
    return false;
}
```

### `{"error": "..."}` top-level JSON error frame
**Source:** `UFRM_RequestLibrary::GenerateError` + `JsonObjectToString` (`Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:37-43,96-107`)
**Apply to:** The new WS D-02 error send in `ProcessClientRequest`/`ValidateWSSubscriptionEnvelope`. Do NOT use `AddErrorJson` (array-append shape, HTTP-only). Do NOT invent a new JSON-building helper.

### Synchronous loop-thread `ws->send()` (no `Loop::defer()` needed here)
**Source:** Phase 2's established `Loop::defer()`/`TWeakObjectPtr` discipline (`PushUpdatedData`, `FicsitRemoteMonitoring.cpp:766-788`) — that pattern applies only to sends originating on a *different* thread (game thread / push-pacing thread) reaching back onto the loop thread. `ProcessClientRequest`'s synchronous prefix (before its own `AsyncTask(GameThread, ...)` hop) already executes on the uWS loop thread (inside `wsBehavior.message`'s call stack, same guarantee `wsBehavior.open`/`close` rely on) — so the D-02 error send here is a **direct** `ws->send()`, not deferred.
**Apply to:** The new validator's error-frame send only. Do NOT wrap it in `Loop::defer()` — that would be unnecessary indirection (harmless but wasted complexity, per RESEARCH.md Pitfall 1).
```cpp
FTCHARToUTF8 Converted(*ErrorJson);
ws->send(std::string_view(Converted.Get(), Converted.Length()), uWS::OpCode::TEXT);
```

### GET-only registry existence check
**Source:** `CallEndpoint`'s method-aware registry loop (`FicsitRemoteMonitoring.cpp:1109-1117`) combined with `PushUpdatedData`'s hard-coded `FRequestData()` default `Method="GET"` (`FRM_RequestData.h:17`; `FicsitRemoteMonitoring.cpp:718-722`)
**Apply to:** `ValidateWSSubscriptionEnvelope`'s per-name existence check — match `APIName == Name && Method == TEXT("GET")`, not just `APIName == Name`. This is a **new** rule (not previously enforced anywhere), justified because the WS push loop can never deliver a non-GET endpoint's data regardless of subscription success.

### Out-parameter convention (bool return + reference out-params)
**Source:** Project-wide convention (CLAUDE.md "Function Design"), exemplified by `CallEndpoint`'s `bool& bSuccess, int32& ErrorCode` and `UFRM_RequestLibrary::TryGetStringField`'s `TSharedPtr<FJsonObject> [return] / FString& OutString` shape (`FRM_Request.cpp:50-58`)
**Apply to:** `ValidateWSSubscriptionEnvelope`'s signature — `bool` return for "whole envelope structurally valid", `FString& OutAction`, `TArray<FString>& OutValidNames`, `FString& OutErrorMessage` out-params (mirrors `RESEARCH.md`'s recommended signature exactly).

## No Analog Found

None — all three files have a strong, directly-cited analog in the existing codebase (`CallEndpoint`/`AddErrorJson`/`FRM_Request.cpp` for the C++ changes; `ws-stress-harness.mjs` for the probe script). No RESEARCH.md fallback patterns needed.

## Metadata

**Analog search scope:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`, `Source/FicsitRemoteMonitoring/Public/FicsitRemoteMonitoring.h`, `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp`, `Source/FicsitRemoteMonitoring/Public/FRM_Request.h`, `build/tools/ws-stress-harness.mjs`
**Files scanned:** 5 (all read directly this session; line numbers verified against the live working tree, matching RESEARCH.md's citations exactly)
**Pattern extraction date:** 2026-07-17
```
