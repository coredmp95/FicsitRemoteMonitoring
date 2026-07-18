# Phase 5: Dedicated-Server Asset Packaging - Pattern Map

**Mapped:** 2026-07-18
**Files analyzed:** 6 (2 new/modified C++ pair, 1 modified C++ handler file with 2 call sites, 1 doc, 2 verify-only config)
**Analogs found:** 5 / 5 (all analogs are in-repo, same module — no cross-project search needed; PKG-01's real mechanism required no new C++ analog)

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|--------------------|------|-----------|-----------------|---------------|
| `Source/FicsitRemoteMonitoring/Public/FRM_Request.h` | utility (declaration) | request-response | `SendErrorJson`/`SendErrorMessage` declarations, same file, lines 23-24 | exact — sibling static method on the same class |
| `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp` | utility (implementation) | request-response | `SendErrorJson` body, same file, lines 4-16 | exact — same response-writing convention (`writeStatus`→`AddResponseHeaders`→`end`) |
| `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (site 1: `/*` catch-all ~467-500) | controller (route handler branch) | request-response | Same function's `if (bFileExists) HandleGetRequest(...) else HandleApiRequest(...)` branch, lines 310-317 | exact — inserting a third branch beside an existing if/else |
| `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (site 2: `HandleGetRequest` unreadable-file ~881-884) | controller (route handler branch) | request-response | Same function's binary/text success branches, lines 862-864 / 875-877, and the existing `if (!FileLoaded)` error branch, lines 881-884 | exact — extending the existing error branch with an extension check |
| `build/RUNBOOK.md` (new packaging-workflow + smoke-test additions) | config/doc | batch (manual runbook steps) | Existing "Step 6 — Smoke test" section, lines 222-260, and the client-package validation subsection, lines 262-284 | exact — same doc, same step-by-step curl convention |
| `Config/PluginSettings.ini` | config | file-I/O (build-time staging manifest) | itself (verify-only, no edit) | n/a — already correct, no analog needed |
| `Config/FilterPlugin.ini` | config | file-I/O (build-time staging manifest, confirmed inert for this pipeline) | itself (leave empty + comment) | n/a — no functional change |

## Pattern Assignments

### `Source/FicsitRemoteMonitoring/Public/FRM_Request.h` (utility declaration, request-response)

**Analog:** same file, lines 17-34 (class `UFRM_RequestLibrary`)

**Existing declarations to sit beside** (lines 22-26):
```cpp
public:
	static void SendErrorJson(uWS::HttpResponse<false>* res, const FString& Status, const FString& Json);
	static void SendErrorMessage(uWS::HttpResponse<false>* res, const FString& Status, const FString& Message);

	static void AddResponseHeaders(uWS::HttpResponse<false>* res, const bool bIncludeContentType);
```

**New declaration to add** (matches existing signature style — `uWS::HttpResponse<false>*` first param, `const FString&` for message-like data):
```cpp
	static void SendFallbackPage(uWS::HttpResponse<false>* res, const FString& DocsURL);
```

No new includes needed — `ThirdParty/uWebSockets/App.h` (already included, line 4) provides `uWS::HttpResponse`.

---

### `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp` (utility implementation, request-response)

**Analog:** `SendErrorJson` (lines 4-16) and `AddResponseHeaders` (lines 25-35), same file.

**Imports pattern** (lines 1-2 — no new imports required for the fallback; it uses only `FString`/`TCHAR_TO_UTF8` already available via `FRM_Request.h`):
```cpp
#include "FRM_Request.h"
#include "Dom/JsonValue.h"
```

**Core response-writing pattern to copy** (`SendErrorJson`, lines 4-16):
```cpp
void UFRM_RequestLibrary::SendErrorJson(uWS::HttpResponse<false>* res, const FString& Status, const FString& Json)
{
	res->writeStatus(std::string_view(TCHAR_TO_UTF8(*Status)).data());
	AddResponseHeaders(res, true);

	if (Json.Len() == 0)
	{
		res->end();
		return;
	}

	res->end(TCHAR_TO_UTF8(*Json));
}
```

**Shared header helper being reused** (lines 25-35 — note the `bIncludeContentType` bool controls whether `Content-Type: application/json` gets force-set; the fallback MUST pass `false` since it sets its own `text/html` Content-Type first — this is the exact bug called out in RESEARCH.md Pitfall 3):
```cpp
void UFRM_RequestLibrary::AddResponseHeaders(uWS::HttpResponse<false>* res, const bool bIncludeContentType)
{
	res
		->writeHeader("Access-Control-Allow-Origin", "*")
		// uWebSockets does not automatically handle the closing of HTTP connections.
		// Therefore, we instruct the client to close the connection by setting the "Connection" header to "close"
		// instead of using "keep-alive" (default).
		->writeHeader("Connection", "close");

	if (bIncludeContentType) res->writeHeader("Content-Type", "application/json");
}
```

**Recommended new implementation** (follows the `SendErrorJson` shape but sets `text/html` Content-Type manually before calling `AddResponseHeaders(res, false)`, matching the binary/text success-path convention at `FicsitRemoteMonitoring.cpp:862-864`):
```cpp
void UFRM_RequestLibrary::SendFallbackPage(uWS::HttpResponse<false>* res, const FString& DocsURL)
{
	const FString Html = FString::Printf(TEXT(
		"<!DOCTYPE html><html><head><title>FRM - Web UI Unavailable</title></head><body>"
		"<h1>FicsitRemoteMonitoring: Web UI files not found</h1>"
		"<p>This is common on dedicated servers when the web UI bundle was not deployed alongside "
		"the mod. The monitoring API itself is still live at <a href=\"/api/\">/api/</a>.</p>"
		"<p>See the <a href=\"%s\">setup documentation</a> for how to deploy the web UI.</p>"
		"</body></html>"), *DocsURL);

	res->writeStatus("503 Service Unavailable");
	res->writeHeader("Content-Type", "text/html");
	AddResponseHeaders(res, false);   // false: Content-Type already set above — do NOT pass true (see Pitfall 3)
	res->end(TCHAR_TO_UTF8(*Html));
}
```

Note: exact HTML copy is Claude's discretion per CONTEXT.md D-04 discretion note — the above is illustrative, not mandated text. Required elements per D-04: states web UI files not found (common on dedicated servers), links `DocsURL`, notes API still live at `/api/`, status `503`.

---

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — Site 1: `/*` catch-all missing-file branch (controller, request-response)

**Analog:** the function's own existing `if (bFileExists) {...} else {...}` branch (lines ~310-317 in the read excerpt; ~495-499 in RESEARCH.md's cited numbering — file has shifted slightly, re-locate via grep on `HandleApiRequest(World, res, req, RelativePath, RequestData)` before editing).

**Current code (verbatim, to be extended):**
```cpp
app.get("/*", [this, UIPath, World](auto* res, uWS::HttpRequest* req) {
    if (!res) return;
    std::string url(req->getUrl().begin(), req->getUrl().end());
    const FString AuthToken = UFRMConfigManager::GetConfigOrDefault<FString>(TEXT("uWS.AuthenticationToken"), "");
    bool bFileExists = false;
    FString RelativePath = FString(url.c_str()).Mid(1);
    FString FilePath = FPaths::Combine(UIPath, RelativePath);
    FString FileContent;

    if (FPaths::FileExists(FilePath)) {
        bFileExists = true;
    }
    else if (FPaths::FileExists(FilePath + ".html")) {
        FilePath = FilePath + ".html";
        bFileExists = true;
    }

    if (bFileExists) {
        HandleGetRequest(res, req, FilePath);
    }
    else {
        FRequestData RequestData;
        RequestData.bIsAuthorized = IsAuthorizedRequest(req, AuthToken);
        HandleApiRequest(World, res, req, RelativePath, RequestData);   // <-- PKG-02 inserts the page-vs-not check here
    }
});
```

**Pattern to apply (D-03 discriminator):** classify `RelativePath`'s extension before falling through to `HandleApiRequest`; extensionless or `.html`/`.htm` → `SendFallbackPage`; everything else → unchanged existing `HandleApiRequest` call (preserves `/api/*`-style JSON 404 for missing sub-resources, per D-03):
```cpp
    if (bFileExists) {
        HandleGetRequest(res, req, FilePath);
    }
    else {
        FString ReqExt = FPaths::GetExtension(RelativePath).ToLower();
        bool bIsPageRequest = ReqExt.IsEmpty() || ReqExt == "html" || ReqExt == "htm";
        if (bIsPageRequest) {
            UFRM_RequestLibrary::SendFallbackPage(res, DocsURL);
        } else {
            FRequestData RequestData;
            RequestData.bIsAuthorized = IsAuthorizedRequest(req, AuthToken);
            HandleApiRequest(World, res, req, RelativePath, RequestData);
        }
    }
```
`DocsURL` must be captured into this lambda (alongside `UIPath`/`World`, which are already captured by value) — see Shared Patterns below for where to source it.

---

### `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` — Site 2: `HandleGetRequest` unreadable-file branch (controller, request-response)

**Analog:** the function's own extension-mapping block (lines 815-849) and existing error branch (lines 881-884), same file.

**Current code (verbatim, lines 810-885):**
```cpp
void AFicsitRemoteMonitoring::HandleGetRequest(uWS::HttpResponse<false>* res, uWS::HttpRequest* req, FString FilePath)
{
    bool IsBinary = false; // to flag non-text files (e.g., images)

    // Determine the MIME type based on file extension
    FString Extension = FPaths::GetExtension(FilePath).ToLower();
    FString ContentType;

    if (Extension == "js") { ContentType = "application/javascript"; }
    else if (Extension == "css") { ContentType = "text/css"; }
    else if (Extension == "html" || Extension == "htm") { ContentType = "text/html"; }
    else if (Extension == "png") { ContentType = "image/png"; IsBinary = true; }
    else if (Extension == "jpg" || Extension == "jpeg") { ContentType = "image/jpeg"; IsBinary = true; }
    else if (Extension == "gif") { ContentType = "image/gif"; IsBinary = true; }
    else if (Extension == "avif") { ContentType = "image/avif"; IsBinary = true; }
    else if (Extension == "woff2") { ContentType = "font/woff2"; IsBinary = true; }
    else { ContentType = "text/plain"; }

    bool FileLoaded;
    if (IsBinary) {
        TArray<uint8> BinaryContent;
        FileLoaded = FFileHelper::LoadFileToArray(BinaryContent, *FilePath);
        if (FileLoaded) {
            res->writeHeader("Content-Type", TCHAR_TO_UTF8(*ContentType));
            UFRM_RequestLibrary::AddResponseHeaders(res, false);
            res->write(std::string_view((char*)BinaryContent.GetData(), BinaryContent.Num()));
            res->end();
        }
    }
    else {
        FString FileContent;
        FileLoaded = FFileHelper::LoadFileToString(FileContent, *FilePath);
        if (FileLoaded) {
            res->writeHeader("Content-Type", TCHAR_TO_UTF8(*ContentType));
            UFRM_RequestLibrary::AddResponseHeaders(res, false);
            res->end(TCHAR_TO_UTF8(*FileContent));
        }
    }

    if (!FileLoaded) {
        UE_LOG(LogHttpServer, Error, TEXT("Failed to load file: %s"), *FilePath);
    	UFRM_RequestLibrary::SendErrorMessage(res, "500 Internal Server Error", "Failed to load file.");
    }
}
```

**Pattern to apply (D-03 discriminator, reusing the already-computed `Extension` variable — no new parameter needed):**
```cpp
    if (!FileLoaded) {
        UE_LOG(LogHttpServer, Error, TEXT("Failed to load file: %s"), *FilePath);
        if (Extension == "html" || Extension == "htm") {
            UFRM_RequestLibrary::SendFallbackPage(res, DocsURL);
        } else {
            UFRM_RequestLibrary::SendErrorMessage(res, "500 Internal Server Error", "Failed to load file.");
        }
    }
```
This automatically excludes `/Icons/*.png` requests (their `Extension` is always `png`, never `html`/`htm`), satisfying D-03's Icons-404-unchanged carve-out without touching the `/Icons/*` handler at all. `HandleGetRequest` needs `DocsURL` in scope — it is a class member function, not a lambda, so it must read a class-level constant (see Shared Patterns) rather than capture a lambda variable.

---

### `build/RUNBOOK.md` (doc, batch/manual-runbook data flow)

**Analog:** "Step 6 — Smoke test" section (lines 222-260) and the Windows-client validation subsection (lines 262-284), same file.

**Existing smoke-test structure to extend** (lines 250-260 — the pattern: launch, confirm listener, curl with `-w 'HTTP %{http_code}\n'`, state the expected code):
```bash
ss -tlnp | grep ':8091'                         # expect a FactoryServer LISTEN
curl -s http://localhost:8091/getModList         # expect JSON incl. "Ficsit Remote Monitoring" 1.5.2
curl -s -o /dev/null -w 'HTTP %{http_code}\n' \
     http://localhost:8091/getWorldInv           # expect HTTP 200
```

**New content to add, following the identical style** (per RESEARCH.md's Wave 0 gap and Test Map):
1. A new step/subsection documenting the D-01 release workflow: run `/frm icon` on a client → copy generated PNGs from the client's `Icons/` folder into the source repo's `Icons/` folder → run `bash build/package.sh package` → verify via `unzip -l Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip | grep '^.*Icons/'`.
2. Extended curl smoke sequence (same `-w 'HTTP %{http_code}\n'` convention) covering:
   - `/Icons/<KnownClassName>_C.png` → expect `200` (after populating Icons) vs `404` (before/if missing icon)
   - `/index.html` (or `/`) with `www/index.html` renamed away → expect `503` and `grep -q 'Web UI'` on body
   - `/_next/static/nonexistent.js` (missing sub-resource) → expect `404` with JSON body (not HTML)
   - `/api/nonexistentEndpoint` → expect JSON body (unchanged)

**Existing curl-with-expectation-comment idiom to reuse verbatim** (from line 233 and 280):
```bash
curl -sf http://localhost:8080/api/getWorldInv
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost:8080/getWorldInv
```

---

## Shared Patterns

### Response-writing order (`writeStatus`/`writeHeader` → `AddResponseHeaders` → `end`)
**Source:** `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:4-16` and `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:862-864, 875-877`
**Apply to:** `SendFallbackPage` and both call sites — no site writes headers itself; they all delegate to the `UFRM_RequestLibrary` helper.
```cpp
res->writeStatus("503 Service Unavailable");
res->writeHeader("Content-Type", "text/html");
UFRM_RequestLibrary::AddResponseHeaders(res, false);   // false = Content-Type already set manually
res->end(TCHAR_TO_UTF8(*Html));
```
**Critical ordering rule:** `AddResponseHeaders(res, true)` force-sets `Content-Type: application/json` — never call it with `true` after already writing an HTML `Content-Type` header (RESEARCH.md Pitfall 3).

### `DocsURL` constant placement (open per RESEARCH.md Open Question 2)
**Recommendation (per RESEARCH.md, low-risk):** add a hardcoded `static const FString` constant (e.g. `FRM_DOCS_URL` near `SendFallbackPage`'s declaration in `FRM_Request.h`/`.cpp`, or as a private static member on `AFicsitRemoteMonitoring`) with value `TEXT("https://docs.ficsit.app/ficsitremotemonitoring/latest/index.html")` (matches `FicsitRemoteMonitoring.uplugin`'s `DocsURL` field). Avoids adding a new `IPluginManager` dependency for one string. Must be readable from both the `/*` lambda (site 1, capture by value) and the `HandleGetRequest` member function (site 2, no lambda capture — read the class-level/static constant directly).

### Page-vs-sub-resource discriminator (D-03)
**Source:** `FPaths::GetExtension(...).ToLower()` — already used at `FicsitRemoteMonitoring.cpp:815` for MIME mapping.
**Apply to:** both site 1 (`RelativePath`) and site 2 (already-computed `Extension` variable — reuse, don't recompute).
```cpp
bool bIsPageRequest = ReqExt.IsEmpty() || ReqExt == "html" || ReqExt == "htm";
```
This single rule, applied at both sites, is what keeps `/Icons/*` (`.png`), `/api/*` (routed separately, never reaches these branches), and other static sub-resources (`.js`/`.css`/`.avif`/`.woff2`) on their existing unchanged code paths.

### Config files — no code pattern needed
`Config/PluginSettings.ini` is verify-only: confirm the existing `[StageSettings]` block (already contains `+AdditionalNonUSFDirectories=Icons` and `=www`) is unchanged. `Config/FilterPlugin.ini` should remain its current comments-only content, with one added line noting it is inert for this project's Alpakit/`PackagePlugin` pipeline (per RESEARCH.md's CRITICAL FINDING) — do not add `/Icons/...`/`/www/...` entries there, as they would have zero functional effect and could mislead future maintainers into thinking that file matters for packaging.

## No Analog Found

None — all in-scope files have a strong, same-module, same-file analog. PKG-01's config files require no C++ analog since they involve no runtime code change (verify-only / comment-only).

## Metadata

**Analog search scope:** `Source/FicsitRemoteMonitoring/Public/FRM_Request.h`, `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp`, `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` (lines ~266-500, ~800-890), `build/RUNBOOK.md` (lines 195-284), `Config/PluginSettings.ini`, `Config/FilterPlugin.ini`.
**Files scanned:** 6 (all files already identified as in-scope by CONTEXT.md/RESEARCH.md — no broader codebase search was needed since RESEARCH.md already pinpointed exact line numbers for every insertion site).
**Pattern extraction date:** 2026-07-18
