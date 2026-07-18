---
phase: 05-dedicated-server-asset-packaging
reviewed: 2026-07-18T19:12:43Z
depth: standard
files_reviewed: 5
files_reviewed_list:
  - Source/FicsitRemoteMonitoring/Public/FRM_Request.h
  - Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp
  - Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp
  - Config/FilterPlugin.ini
  - build/RUNBOOK.md
findings:
  critical: 0
  warning: 3
  info: 2
  total: 5
status: issues_found
resolved:
  - "CR-01 (critical) — fixed in b8cdfe8: registry check gates the catch-all page discriminator"
---

# Phase 05: Code Review Report

> **Resolution note (orchestrator):** CR-01 (critical) was fixed in commit `b8cdfe8`
> during the phase 05 code-review gate — `AFicsitRemoteMonitoring::IsRegisteredEndpointName`
> now gates the catch-all page discriminator, so bare-form API endpoints keep their JSON
> contract and a regression-guard case was added to the RUNBOOK PKG-02 battery. The compile
> passes. Remaining warnings/info (WR-01 partial-404 status semantics, WR-02 pre-existing
> path traversal — accepted in the plan threat model as T-05B-01, WR-03 `res` null-check,
> IN-01/IN-02) are unaddressed and carried forward as non-blocking.

**Reviewed:** 2026-07-18T19:12:43Z
**Depth:** standard
**Files Reviewed:** 5
**Status:** issues_found

## Summary

This phase adds `UFRM_RequestLibrary::SendFallbackPage` (a static 503 HTML page) and wires
it into two call sites in `FicsitRemoteMonitoring.cpp`: the `HandleGetRequest` "file exists
but failed to load" branch, and the generic `app.get("/*", ...)` catch-all's "file doesn't
exist" branch. The new page-vs-sub-resource discriminator in the catch-all
(`ReqExt.IsEmpty() || ReqExt == "html" || ReqExt == "htm"`) is the central piece of new
logic, and it has a serious correctness bug: it reclassifies **all** bare, extensionless GET
paths — including the plugin's own documented unprefixed API access form
(`GET /getWorldInv`, `GET /getModList`, etc.) — as "page requests," permanently diverting
them to the branded 503 fallback page instead of `HandleApiRequest`. This happens
unconditionally, regardless of whether the web UI (`www/`) is actually present and healthy,
which means it is not gated on the failure mode the feature is supposed to detect. This
directly contradicts (and would break) this same `build/RUNBOOK.md`'s pre-existing Step 6
smoke test, which curls exactly that bare form and asserts HTTP 200/JSON. See CR-01.

The manual PKG-02 verification procedure added in this phase (RUNBOOK lines 307–357)
does not exercise the bare-endpoint-name form, which is why this regression was not caught
by the phase's own smoke test — it only curls `/api/nonexistentEndpoint`, not
`/getSomeRealEndpoint`.

`SendFallbackPage` itself (`FRM_Request.cpp`) is otherwise well-formed: `DocsURL` is a
compile-time constant so there is no injection risk in the `FString::Printf`-built HTML,
`writeStatus`/`writeHeader`/`AddResponseHeaders(false)` ordering is correct and does not
double-write `Content-Type`, and neither call site double-responds on `res`. See the
Warnings/Info sections for secondary issues (misleading fallback copy/status semantics for
partial-404s, a pre-existing adjacent path-traversal concern in the same handler, and minor
hardening/duplication notes).

## Critical Issues

### CR-01: Bare (unprefixed) extensionless API paths now always return the 503 fallback page instead of JSON, breaking documented functionality

**File:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:498-508`

**Issue:**

```cpp
else {
    FString ReqExt = FPaths::GetExtension(RelativePath).ToLower();
    bool bIsPageRequest = ReqExt.IsEmpty() || ReqExt == "html" || ReqExt == "htm";
    if (bIsPageRequest) {
        UFRM_RequestLibrary::SendFallbackPage(res, DocsURL);
    }
    else {
        FRequestData RequestData;
        RequestData.bIsAuthorized = IsAuthorizedRequest(req, AuthToken);
        HandleApiRequest(World, res, req, RelativePath, RequestData);
    }
}
```

Registered API endpoints are all bare names with no extension (see
`RegisterEndpoint(FAPIEndpoint("GET", "getArtifacts", ...))`,
`RegisterEndpoint(FAPIEndpoint("GET", "getWorldInv", ...))`, etc. — grep confirms none of the
~90 registered endpoint names contain a `.`). There is no route registered for bare endpoint
names other than falling through to this generic `app.get("/*", ...)` catch-all (the only
other API route is `/api/:APIEndpoint`, which only matches a single path segment after
`/api/`). Consequently, any bare-form request — e.g. `GET /getWorldInv`, `GET /getModList`,
`GET /getArtifacts` — resolves to a `RelativePath` with **no file extension**. Since no
static web-UI file with that exact name exists (`FPaths::FileExists(FilePath)` and
`FilePath + ".html"` both fail, because it's a JSON API name, not a web UI file), execution
always reaches the `else` branch. `ReqExt.IsEmpty()` is then always true, so
`bIsPageRequest` is always true, and `HandleApiRequest` is **never reached** for this
request shape — regardless of whether `www/` is present, missing, or corrupted.

This is not gated on the actual failure condition (web UI files missing/unreadable) that the
feature is supposed to detect; it fires on ordinary, successful operation too. It silently
breaks a documented, previously-working access pattern. `build/RUNBOOK.md`'s own Step 6
("Smoke test", predates this phase and is unmodified by it) states:

> Both `/getWorldInv` and `/api/getWorldInv` are served by the uWS router; either path form
> works against the same port.

and its canonical smoke-test commands are:

```bash
curl -s http://localhost:8091/getModList         # expect JSON incl. "Ficsit Remote Monitoring" 1.5.2
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8091/getWorldInv  # expect HTTP 200
```

After this phase's change, both of these documented commands now return the 503 branded
HTML fallback page instead of the expected JSON/200 — even on a fully healthy dedicated
server with `www/` correctly deployed. The phase's own new PKG-02 manual test (RUNBOOK
lines 307-357) does not catch this because it only exercises `/index.html` and
`/api/nonexistentEndpoint`, never the bare unprefixed endpoint form that Step 6 relies on.

**Fix:** Don't use "has no extension" as a proxy for "this is a page navigation, not an API
call." At minimum, attempt the API lookup first and only fall back to the branded page when
it is not a registered endpoint, e.g.:

```cpp
else {
    FString ReqExt = FPaths::GetExtension(RelativePath).ToLower();
    bool bLooksLikePage = ReqExt.IsEmpty() || ReqExt == "html" || ReqExt == "htm";

    FRequestData RequestData;
    RequestData.bIsAuthorized = IsAuthorizedRequest(req, AuthToken);

    bool bSuccess = false;
    int32 ErrorCode = 404;
    FString OutJson;
    HandleEndpoint(RelativePath, RequestData, bSuccess, ErrorCode, OutJson, EInterfaceType::Web);

    if (bSuccess) {
        UFRM_RequestLibrary::AddResponseHeaders(res, true);
        res->end(TCHAR_TO_UTF8(*OutJson));
    }
    else if (bLooksLikePage && ErrorCode == 404) {
        // Not a registered endpoint and shaped like a page/navigation request.
        UFRM_RequestLibrary::SendFallbackPage(res, DocsURL);
    }
    else {
        // preserve existing error-code dispatch (401/404/etc.) as JSON
        HandleApiRequest(World, res, req, RelativePath, RequestData);
    }
}
```

(Adjust to avoid calling `HandleEndpoint` twice — the sketch above is illustrative; the key
fix is that the endpoint registry must be consulted before extension alone is used to decide
"page vs. API".) At minimum, add a regression check to the PKG-02 RUNBOOK section that curls
a real bare-form endpoint (e.g. `/getWorldInv`) with `www/` **present** and asserts HTTP 200
JSON, so this exact regression would have been caught.

## Warnings

### WR-01: Fallback page fires (with misleading copy and status) for any single missing page, not just "web UI absent"

**File:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:487-503`, `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:25-39`

**Issue:** The discriminator only checks whether the specific requested file (or
`file + ".html"`) exists — it never checks whether the web UI root (`UIPath`/`www/`) exists
at all. So a client-side SPA route that simply isn't part of the static export (e.g. a
typo'd URL, or a route added to the web UI's client router but not present in this build's
static export) on an otherwise fully-deployed, healthy web UI will also get the 503 page,
whose copy asserts:

> "This is common on dedicated servers when the web UI bundle was not deployed alongside the
> mod."

That claim is false in this scenario (the bundle *is* deployed) and returning `503 Service
Unavailable` for what is really a `404 Not Found` misrepresents server health to monitoring
tools/clients that treat 503 as "service down."

**Fix:** Distinguish "web UI root missing entirely" (real deploy problem → 503 + this copy)
from "specific page not present in an existing deployment" (→ plain 404, or at least
different copy/status). E.g. check `FPaths::DirectoryExists(UIPath)` once per request (or
once at server start and cache it) and only use `SendFallbackPage` when the root itself is
absent/empty; otherwise fall through to a plain 404.

### WR-02: Pre-existing, unbounded path traversal via the static file handlers (adjacent to code touched by this phase)

**File:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:373-395, 470-510, 820-900`

**Issue:** Not introduced by this phase, but directly adjacent to (and now exercised more
often by) the code this phase modified: `RelativePath` is derived straight from the raw
request URL (`FString(url.c_str()).Mid(1)` / `.Mid(7)` for `/Icons/*`) and combined into a
filesystem path via `FPaths::Combine(UIPath, RelativePath)` / `FPaths::Combine(IconsPath,
RelativePath)`, then read with `FFileHelper::LoadFileToString`/`LoadFileToArray` — with no
rejection of `..` segments and no verification that the resolved path stays under `UIPath`/
`IconsPath`. If uWS does not already normalize `..`/percent-encoded traversal sequences
before dispatch, a request such as `GET /../../../../etc/passwd` (or an encoded variant)
could read arbitrary files reachable by the server process. This deserves a follow-up
hardening pass (not blocking this phase's specific PKG-02 change, since it's pre-existing),
but is called out here because it sits in the exact handler this phase's discriminator logic
lives in.

**Fix:** Reject requests whose decoded path contains `..` path segments, or resolve the
combined path with `IFileManager::Get().ConvertToAbsolutePathForExternalAppForRead(...)` and
verify it is still prefixed by `UIPath`/`IconsPath` before reading.

### WR-03: `SendFallbackPage` has no null-check on `res`, unlike some sibling call sites

**File:** `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:25-39`

**Issue:** `SendFallbackPage` (and the pre-existing `SendErrorJson`/`SendErrorMessage`)
dereference `res` unconditionally. Both current call sites happen to already guard `res`
before calling it (`if (!res) return;` in the `/*` GET handler at line 471; the `/Icons/*`
and `HandleGetRequest` paths are only reached once `res` is known non-null), so this is not
currently reachable as a live bug. Given CLAUDE.md's explicit "no test framework — favor
null-safety over test coverage" guidance, and that this is a brand-new function, it would be
worth adding a defensive guard directly in the function so a future call site that forgets
to pre-check `res` doesn't crash the uWS loop thread.

**Fix:**
```cpp
void UFRM_RequestLibrary::SendFallbackPage(uWS::HttpResponse<false>* res, const FString& DocsURL)
{
    if (!res) return;
    ...
}
```

## Info

### IN-01: `DocsURL` is duplicated as a literal in two places

**File:** `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:41`

**Issue:** The comment at line 41 states the URL "matches `FicsitRemoteMonitoring.uplugin`'s
`DocsURL` field," meaning the same URL string now exists as two independently-maintained
literals (the `.uplugin` manifest and this `.cpp` constant). They can silently drift out of
sync on a future docs URL change since nothing enforces they stay identical.

**Fix:** Consider deriving this constant from the `.uplugin` field at load time (e.g. via the
plugin descriptor API) instead of hardcoding a second copy, or at minimum add a note in the
`.uplugin` file cross-referencing this constant so a future edit updates both.

### IN-02: `SendFallbackPage` builds the entire HTML document via `FString::Printf` inline in the .cpp rather than as a named/templated resource

**File:** `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:25-39`

**Issue:** Minor maintainability note: the branded HTML is a large inline string literal
inside a small utility function. Not a bug, but future edits to the copy require touching
C++ source and recompiling rather than editing a static asset. Given the project's existing
convention of raw folders staged via `PluginSettings.ini` (`Icons`, `www`, ...), a
`Resources/`-staged static HTML fallback template would be more maintainable, though the
inline approach is defensible for a single small page and avoids adding a new packaging
dependency for such a small feature.

**Fix:** No action required; flagged for awareness only.

---

_Reviewed: 2026-07-18T19:12:43Z_
_Reviewer: Claude (gsd-code-reviewer)_
_Depth: standard_
