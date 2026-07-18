# Phase 5: Dedicated-Server Asset Packaging - Research

**Researched:** 2026-07-18
**Domain:** Unreal Engine 5 / Alpakit (SML) plugin packaging pipeline; uWebSockets static-file serving
**Confidence:** HIGH (the central D-02 question was resolved by inspecting a real, freshly-built packaged artifact, the live deployed dedicated-server tree, the engine's own UAT source, and this repo's git history — not by inference)

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

- **D-01: Icon source — Manifest-only + documented workflow.** Add `/Icons/...` to `FilterPlugin.ini`, but keep the repo's `Icons/` folder empty — do NOT commit a pre-generated icon set into the repo. Document a release step (in `build/RUNBOOK.md`) to *generate icons on a client (`/frm icon`) → copy the generated PNGs into the source `Icons/` folder → then package*. Accepted consequence: an out-of-box packaged build (fresh clone → package with nobody running the generation step) ships **no** icons — same broken-icon state as today for that path. Note for planner: verify an empty `Icons/` folder with a `/Icons/...` wildcard degrades gracefully (no packaging error).
- **D-02: Bundle scope — Deferred to verification.** Before `FilterPlugin.ini` lines are locked, inspect an actual packaged CI/dedicated-server artifact to confirm whether `www/` reaches the package. Likely outcome (per CONTEXT.md's hypothesis): `FilterPlugin.ini` lists both `/www/...` and `/Icons/...`. **This research resolves D-02 — see "CRITICAL FINDING" in the Summary below; the resolution differs from the hypothesis.**
- **D-03: Fallback trigger — Page/navigation requests only.** Fire the inline HTML fallback for document requests (root `/`, `/index.html`, extensionless/`.html` page paths e.g. `/power`, `/map`) when the target file is missing OR unreadable. Preserve current behavior for: missing sub-resources (`.js`/`.css`/`.avif`/`.woff2`) → normal 404; `/api/*` → JSON errors; `/Icons/*` → documented 404.
- **D-04: Fallback content & status — Branded + actionable page, served as HTTP `503 Service Unavailable`.** States web UI files not found (common on dedicated servers), links `DocsURL` (`https://docs.ficsit.app/ficsitremotemonitoring/latest/index.html`), notes the API is still live at `/api/`. `503` chosen over `404`/`200`.

### Claude's Discretion

- Exact HTML/copy of the fallback page (beyond D-04's required elements) and where the inline string constant lives.
- Exact detection of "page/navigation vs sub-resource" in the `/*` handler (e.g. no-extension or `.html`/`.htm` extension test) — provided it honors D-03's carve-outs.
- Whether "unreadable" and "missing" are unified behind one fallback helper or handled at their two existing sites — provided both page-request cases end up serving the D-04 page.
- Exact `FilterPlugin.ini` wildcard syntax/paths (subject to the D-02 verification outcome).

### Deferred Ideas (OUT OF SCOPE)

- Committing a pre-generated (vanilla) icon set into the repo — declined (repo weight, stale-on-patch maintenance, vanilla-only).
- Server-side icon generation (making `IconGenerator_BIE()` work on dedicated servers) — out of scope, likely infeasible (UE textures absent in server builds).
- Startup validation of `www/`/`Icons/` presence with a logged warning — not chosen; per-request fallback (D-03) is the agreed mechanism.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| PKG-01 | Icon assets bundled with the plugin (via `Config/FilterPlugin.ini`) so dedicated-server web UI icons render instead of being silently excluded | **CRITICAL FINDING below**: the packaging pipeline actually used by `build/package.sh` (Alpakit's `PackagePlugin` UAT command) does not read `Config/FilterPlugin.ini` at all. The functioning mechanism is `Config/PluginSettings.ini`'s `[StageSettings] +AdditionalNonUSFDirectories=`, which **already lists `Icons`** (added in commit `b89a643`, "Added Icons Exporting Support", Dec 2023). Icons are not "silently excluded from packaged builds" today — the packaged `Icons/` folder already ships; it just ships empty because no PNGs exist in the source folder. D-01's release-workflow fix is still exactly right; the manifest-mechanism half of PKG-01 as literally worded needs planner attention (see Open Questions). |
| PKG-02 | Fallback error page (inline string, not a file read) served when web UI files are missing or unreadable | Two exact code sites identified with current line numbers: the missing-file branch in the `/*` catch-all (`FicsitRemoteMonitoring.cpp` ~495-499) and the unreadable-file branch in `HandleGetRequest` (~881-884). Response-writing pattern (`writeStatus`/`writeHeader`/`AddResponseHeaders`/`end`) and a page-vs-sub-resource discriminator are documented below with working code. |
</phase_requirements>

## Summary

This phase touches two independent, narrow surfaces: (a) what a UAT/Alpakit package run puts inside the packaged plugin (PKG-01), and (b) what the uWS HTTP server returns when a requested web-UI file is missing or unreadable (PKG-02). Both were investigated by reading the actual engine/Alpakit automation source that runs `build/package.sh`, and by inspecting a real, freshly-produced packaged artifact and the live deployed dedicated-server tree on this machine — not by inference from documentation alone.

**CRITICAL FINDING (resolves D-02 with HIGH confidence):** The project's `build/package.sh package` stage invokes `RunUAT.sh ... PackagePlugin ...`. `PackagePlugin` is Alpakit's own UAT command (`Mods/Alpakit/Source/Alpakit.Automation/PackagePlugin.cs` in the SML host project), and it **extends `BuildCookRun`**, not the vanilla UE `BuildPlugin` command. `Config/FilterPlugin.ini` is read by exactly one place in the entire engine source tree: `Engine/Source/Programs/AutomationTool/Scripts/BuildPluginCommand.Automation.cs`'s `FilterPluginFiles()` method, which belongs to the generic `BuildPlugin` UAT command — a completely different, unused-here code path. Alpakit's `PackagePlugin` never calls it. Instead, the actual staging logic (`CopyBuildToStagingDirectory.Automation.cs`, invoked by `BuildCookRun`) contains Coffee Stain Studios' own `<CSS>`-tagged extension: it reads `Config/PluginSettings.ini`'s `[StageSettings]` section for an `AdditionalNonUSFDirectories` key and stages each named directory verbatim as loose (non-cooked) files (`CopyBuildToStagingDirectory.Automation.cs` lines ~1513-1543). **This project's `Config/PluginSettings.ini` already contains:**
```ini
[StageSettings]
+AdditionalNonUSFDirectories=Resources
+AdditionalNonUSFDirectories=www
+AdditionalNonUSFDirectories=JSON
+AdditionalNonUSFDirectories=Icons
+AdditionalNonUSFDirectories=Debug
```
This was added in `git log` commit `b89a6436` ("Added Icons Exporting Support", Dec 4 2023) — this exact packaging problem was already solved once, years ago, via the correct mechanism for this pipeline. Live verification on this machine confirms it works today: a fresh `build/package.sh package` run's output zip (`FicsitRemoteMonitoring-LinuxServer.zip`) contains the full `www/` tree (`index.html`, all pages, `_next/`, `map/`, 150+ files) **and** `Icons/.gitignore` (the empty placeholder) at the plugin root — with `Config/FilterPlugin.ini` completely empty (comments only). The live dedicated-server deploy tree at `/mnt/data/satisfactory-server/.../Mods/GameFeatures/FicsitRemoteMonitoring/` shows the identical structure. **`Config/FilterPlugin.ini` is currently a complete no-op for this project's packaging pipeline.**

**Consequence for PKG-01/D-02:** `www/` already reaches every packaged build, unconditionally, today — it does not need any new manifest entry. `Icons/` also already reaches every packaged build (as an empty folder, harmlessly) — the only unresolved gap is that the folder is empty in a fresh clone (D-01's documented release-workflow fix addresses exactly this, and remains correct and necessary). Adding `/Icons/...` (or `/www/...`) entries to `Config/FilterPlugin.ini` per D-02's literal text will not error and will not hurt anything, but it will have **zero functional effect** on the packaged artifact produced by `build/package.sh` — it is inert dead configuration for this pipeline (it would only matter if this project ever switched to the vanilla `RunUAT.sh BuildPlugin -Plugin=...` command, which it does not use and has no reason to use). This is flagged as an Open Question for the planner/user rather than silently overridden, since PKG-01's own requirement text names `FilterPlugin.ini` as the mechanism.

**Primary recommendation:** For PKG-01, treat `Config/PluginSettings.ini` as the load-bearing artifact (already correct — no code change needed there) and focus the phase's actual PKG-01 work on: (1) documenting the icon-generation → copy → package release workflow in `build/RUNBOOK.md` per D-01, and (2) deciding with the user whether to still add the (inert-but-harmless) `FilterPlugin.ini` entries for documentation/future-proofing purposes, or to correct the record instead. For PKG-02, add a single new response-writing helper (recommended: `UFRM_RequestLibrary::SendFallbackPage`, sibling to the existing `SendErrorJson`/`SendErrorMessage`) and call it from the two exact sites identified below, using a simple extension-based discriminator that requires no change to the `/Icons/*` call site.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Icon asset bundling (which files land in the packaged .zip) | Build/Packaging (UAT/Alpakit, offline) | — | Purely a build-time staging decision; no runtime code is involved. Governed by `Config/PluginSettings.ini` (this pipeline), not by any C++ module. |
| Icon file serving (`/Icons/*.png`) | API / Backend (uWS HTTP server, in-process C++) | — | Runtime request handling inside `AFicsitRemoteMonitoring`; reads from the packaged/deployed `Icons/` folder on disk. |
| Web UI static file serving (`/*` catch-all) | API / Backend (uWS HTTP server) | CDN/Static (conceptually — `www/` is pre-built static output) | The uWS server acts as its own tiny static file host; there is no separate CDN/reverse-proxy tier in this project's architecture. |
| Fallback/error page for missing web UI (PKG-02) | API / Backend | — | Same request-handling layer as static file serving; the fallback is a response-writing branch inside the existing HTTP handlers, not a new tier. |

## Standard Stack

No new external dependencies are introduced by this phase (consistent with the project's no-new-dependencies constraint). Both PKG-01 and PKG-02 are implemented entirely with:
- Existing UE5/Alpakit build tooling (`Config/PluginSettings.ini`, optionally `Config/FilterPlugin.ini`) — no packages.
- Existing vendored uWebSockets APIs already used throughout `FicsitRemoteMonitoring.cpp` (`res->writeStatus`, `res->writeHeader`, `res->end`) — no packages.
- Plain `FString`/C++ string literals for the inline HTML — no packages, no templating library.

**Version verification:** N/A — no packages to verify.

## Package Legitimacy Audit

**Not applicable.** This phase installs no new external packages (npm, PyPI, crates, or otherwise). No packages to run through the legitimacy gate.

## Architecture Patterns

### System Architecture Diagram (packaging path — PKG-01)

```
Developer runs: bash build/package.sh package
        │
        ▼
RunUAT.sh PackagePlugin -DLCName=FicsitRemoteMonitoring ...   (Alpakit.Automation/PackagePlugin.cs)
        │  extends BuildCookRun
        ▼
DoBuildCookRun(projectParams)
        │
        ├─► Cook (Content/, Blueprints → .pak/.ucas/.utoc)
        │
        └─► CopyBuildToStagingDirectory  (engine, <CSS>-patched)
                │
                ├─ stages compiled Binaries/, cooked Content/Paks/, Config/*.ini
                │
                └─ reads Config/PluginSettings.ini → [StageSettings] → AdditionalNonUSFDirectories=<dir>
                          for each named <dir> (Resources, www, JSON, Icons, Debug):
                          stage DirectoryReference.Combine(PluginRoot, <dir>) verbatim, loose files
        │
        ▼
ArchiveStagedPlugin → zip written to Saved/ArchivedPlugins/FicsitRemoteMonitoring/*-LinuxServer.zip
        │
        ▼
Deploy (unzip) → SatisfactoryDedicatedServer/FactoryGame/Mods/GameFeatures/FicsitRemoteMonitoring/
                  (www/, Icons/, JSON/, Resources/, Debug/, Content/Paks/, Binaries/, .uplugin — all present)

Config/FilterPlugin.ini is READ ONLY by BuildPluginCommand.Automation.cs's FilterPluginFiles(),
which belongs to the separate "BuildPlugin" UAT command — never invoked by build/package.sh.
It has NO effect on the diagram above.
```

### System Architecture Diagram (request path — PKG-02)

```
HTTP GET /power  (browser navigation)
        │
        ▼
uWS App routes:  app.get("/Icons/*", ...)  — no match
                 app.get("/api/:APIEndpoint", ...) — no match
                 app.get("/*", ...)  — MATCH (catch-all, registered last, most general)
        │
        ▼
RelativePath = "power"   (Mid(1) strips leading '/')
FilePath = UIPath + "/power"
        │
        ├─ FPaths::FileExists(FilePath)?  NO
        ├─ FPaths::FileExists(FilePath + ".html")?  ── if YES → FilePath = ".../power.html", bFileExists = true
        │                                              ── if NO  → bFileExists stays false
        ▼
   bFileExists == true                         bFileExists == false  (www/ missing or power.html absent)
        │                                              │
        ▼                                              ▼
HandleGetRequest(res, req, FilePath)          [NEW, PKG-02] — classify RelativePath:
        │                                       extensionless OR .html/.htm  →  SendFallbackPage (503 HTML)
        ├─ file reads OK → 200 + Content-Type + body   other extension (.js/.css/...) → existing HandleApiRequest
        │                                                                                 → 404 JSON (unchanged, D-03)
        └─ file read FAILS (exists but unreadable)
                 │
                 ▼
           [NEW, PKG-02] — classify FilePath's extension:
             html/htm  →  SendFallbackPage (503 HTML)
             anything else (incl. .png from /Icons/*) → existing 500 "Failed to load file." (unchanged)
```

### Recommended file-level changes

```
Config/PluginSettings.ini                 # No change needed — already correct (Icons already listed)
Config/FilterPlugin.ini                   # Open question — see below; possibly add documented entries anyway
build/RUNBOOK.md                          # Add D-01's release workflow: generate icons on client → copy → package
Source/FicsitRemoteMonitoring/
  Public/FRM_Request.h                    # Add: static void SendFallbackPage(uWS::HttpResponse<false>* res,
                                           #                                  const FString& DocsURL);
  Private/FRM_Request.cpp                 # Implement SendFallbackPage: build inline HTML string, write
                                           #   status 503, Content-Type text/html, AddResponseHeaders(res, false),
                                           #   res->end(...)
  Private/FicsitRemoteMonitoring.cpp      # Two call sites:
                                           #  1. "/*" catch-all's missing-file else-branch (~line 495-499)
                                           #  2. HandleGetRequest's unreadable-file branch (~line 881-884)
```

### Pattern 1: uWS response-writing convention (already established in this codebase)
**What:** Every response in this file follows: `writeStatus` → optional `writeHeader("Content-Type", ...)` → `AddResponseHeaders(res, bIncludeContentType)` → `end(...)`.
**When to use:** Any new response-writing code, including the PKG-02 fallback, must follow this exact order so CORS/`Connection: close` headers are always present.
**Example (existing code, `HandleGetRequest`, `FicsitRemoteMonitoring.cpp` lines 862-864 and `FRM_Request.cpp` lines 4-16):**
```cpp
// Source: this repo, Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:862-864
res->writeHeader("Content-Type", TCHAR_TO_UTF8(*ContentType));
UFRM_RequestLibrary::AddResponseHeaders(res, false);   // false: don't overwrite Content-Type we just set
res->write(std::string_view((char*)BinaryContent.GetData(), BinaryContent.Num()));
res->end();

// Source: this repo, Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp:4-16
void UFRM_RequestLibrary::SendErrorJson(uWS::HttpResponse<false>* res, const FString& Status, const FString& Json)
{
    res->writeStatus(std::string_view(TCHAR_TO_UTF8(*Status)).data());
    AddResponseHeaders(res, true);   // true: sets Content-Type: application/json
    if (Json.Len() == 0) { res->end(); return; }
    res->end(TCHAR_TO_UTF8(*Json));
}
```
**Recommended PKG-02 emitter, following the identical pattern:**
```cpp
// New: Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp
void UFRM_RequestLibrary::SendFallbackPage(uWS::HttpResponse<false>* res, const FString& DocsURL)
{
    static const FString Html = FString::Printf(TEXT(
        "<!DOCTYPE html><html><head><title>FRM - Web UI Unavailable</title></head><body>"
        "<h1>FicsitRemoteMonitoring: Web UI files not found</h1>"
        "<p>This is common on dedicated servers when the web UI bundle was not deployed alongside "
        "the mod. The monitoring API itself is still live at <a href=\"/api/\">/api/</a>.</p>"
        "<p>See the <a href=\"%s\">setup documentation</a> for how to deploy the web UI.</p>"
        "</body></html>"), *DocsURL);

    res->writeStatus("503 Service Unavailable");
    res->writeHeader("Content-Type", "text/html");
    AddResponseHeaders(res, false);   // false: Content-Type already set above
    res->end(TCHAR_TO_UTF8(*Html));
}
```

### Pattern 2: Page-vs-sub-resource discriminator (D-03), derivable from existing code with no new call-site parameters
**What:** Both fallback call sites can determine "is this a page/navigation request" purely from a file extension check on data already computed at that point in the existing code — no new parameter needs to be threaded through `HandleGetRequest` or the `/Icons/*` handler.
**Site 1 — the `/*` catch-all's missing-file branch** (`FicsitRemoteMonitoring.cpp` ~495-499): at this point `RelativePath` is the raw requested path (e.g. `"power"`, `"power.html"`, `"missing.js"`). Test:
```cpp
FString ReqExt = FPaths::GetExtension(RelativePath).ToLower();
bool bIsPageRequest = ReqExt.IsEmpty() || ReqExt == "html" || ReqExt == "htm";
if (bIsPageRequest) {
    UFRM_RequestLibrary::SendFallbackPage(res, DocsURL);
} else {
    FRequestData RequestData;
    RequestData.bIsAuthorized = IsAuthorizedRequest(req, AuthToken);
    HandleApiRequest(World, res, req, RelativePath, RequestData);   // unchanged: 404 JSON for missing sub-resources
}
```
**Site 2 — `HandleGetRequest`'s unreadable-file branch** (`FicsitRemoteMonitoring.cpp` ~881-884): `Extension` is already computed at the top of the function (line 815) for MIME-type selection. Re-use it — no new variable needed:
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
This automatically excludes `/Icons/*` (whose `FilePath` always ends in `.png`, so `Extension` is never `html`/`htm`) — satisfying D-03's "Icons keep documented 404/500 behavior" carve-out **without touching the `/Icons/*` call site at all**. `HandleGetRequest` would need `DocsURL` available (either a class member/constant already read from `.uplugin`/config, or passed as an extra parameter — see Open Questions).

### Anti-Patterns to Avoid
- **Assuming `FilterPlugin.ini` controls this project's packaging.** Confirmed false for `build/package.sh`'s pipeline (see Summary). Do not write a PKG-01 verification step that "confirms icons ship because FilterPlugin.ini was edited" — that edit alone changes nothing observable.
- **Duplicating the fallback HTML string at both call sites.** Use one shared emitter (`SendFallbackPage`) so D-04's required copy/links stay in sync if ever edited.
- **Threading a new bool parameter through every call site of `HandleGetRequest`** when the existing `Extension` variable already discriminates correctly (see Pattern 2) — avoid unnecessary signature churn on a function with two call sites, one of which (`/Icons/*`) must NOT change behavior.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| CORS/Connection headers on the new fallback response | A bespoke header-writing block | `UFRM_RequestLibrary::AddResponseHeaders(res, false)` | Already used by every other response path in this file; keeps the fallback consistent with existing CORS/keep-alive behavior. |
| HTML escaping of `DocsURL` in the fallback page | Manual string concatenation with user input | N/A — `DocsURL` is a fixed compile-time/constant string from `.uplugin`, not user input; no escaping library needed. Do not accept `DocsURL` from a request parameter. | Avoids introducing an injection surface for a value that has no reason to vary per-request. |
| Packaging-file inclusion logic | A custom pre-package script that copies `www/`/`Icons/` into a staging dir | `Config/PluginSettings.ini`'s existing `AdditionalNonUSFDirectories` list | Already correct, already tested by 2+ years of production packaging; do not reinvent it. |

**Key insight:** Nearly everything this phase needs already exists in the codebase in a directly-reusable form (`AddResponseHeaders`, the `SendErrorJson`/`SendErrorMessage` sibling pattern, the existing extension-mapping code in `HandleGetRequest`, and the already-correct `PluginSettings.ini`). The phase is almost entirely "wire in one more branch using established patterns," not new architecture.

## Common Pitfalls

### Pitfall 1: Trusting `FilterPlugin.ini` edits as the PKG-01 fix
**What goes wrong:** A plan that adds `/Icons/...`/`/www/...` to `Config/FilterPlugin.ini` and verifies "packaging now includes Icons/www" will pass verification for the wrong reason — those folders were already being included via `PluginSettings.ini` before the edit, so the verification would have passed identically without the change.
**Why it happens:** `FilterPlugin.ini`'s comment block (the UE-standard placeholder text) reads exactly like it should be the relevant lever, and it's what PKG-01's requirement text names.
**How to avoid:** Verify against the *actual mechanism* — confirm `Config/PluginSettings.ini` already lists `Icons` (it does), and design any verification step around actual packaged-zip contents (`unzip -l ... | grep Icons`) rather than around which `.ini` file was edited.
**Warning signs:** A verification step that checks the *presence of an ini edit* rather than *presence of files in the packaged zip*.

### Pitfall 2: Icons folder degrading gracefully is a non-issue in this pipeline, but don't assume it generalizes
**What goes wrong:** D-01's note ("verify an empty Icons/ folder with a wildcard degrades gracefully") was written assuming the `FilterPlugin.ini`/`BuildPlugin`-style `FileFilter` wildcard-matching path. That code path (`EpicGames.Core/FileFilter.cs`) does handle zero-match wildcards without throwing (confirmed by reading its source — the only `throw` is for malformed rule syntax). Separately, the actual pipeline used here (`PluginSettings.ini` → `SC.StageFiles(..., "*.*", StageFilesSearch.AllDirectories)`) was *empirically observed* to stage an empty `Icons/.gitignore` with no error, in a real package run.
**Why it happens:** Two different degrade-gracefully questions exist (one per mechanism); only one of them (`PluginSettings.ini`'s) is actually exercised by this project.
**How to avoid:** If the plan adds `FilterPlugin.ini` entries anyway (see Open Questions), don't rely on a live-package test alone to prove the empty-wildcard case is safe for FilterPlugin.ini specifically, since that code path isn't invoked by `build/package.sh` at all — a `BuildPlugin`-command test would be needed to actually exercise it, which is out of scope.

### Pitfall 3: Response-writing order matters for Content-Type
**What goes wrong:** Calling `AddResponseHeaders(res, true)` after already calling `res->writeHeader("Content-Type", ...)` for the HTML fallback would silently double-write/override the Content-Type header (the `true` variant sets it to `application/json`), corrupting the HTML response's declared type.
**Why it happens:** `AddResponseHeaders`'s two-argument signature is easy to call with the wrong bool by copy-paste from `SendErrorJson` (which uses `true`).
**How to avoid:** For the HTML fallback, always call `AddResponseHeaders(res, false)` — mirroring `HandleGetRequest`'s existing binary/text-file pattern, not `SendErrorJson`'s JSON pattern.
**Warning signs:** Browser DevTools showing `Content-Type: application/json` on a response containing an HTML `<!DOCTYPE html>` body.

### Pitfall 4 (pre-existing, out of scope, flag only): No path-traversal sanitization on `RelativePath`
**What goes wrong:** Both the `/*` catch-all and `/Icons/*` handlers build `FPaths::Combine(UIPath/IconsPath, RelativePath)` directly from the raw request URL with no `..`/absolute-path rejection (confirmed: no `Normalize`/`CollapseRelativeDirectories`/`IsUnderDirectory` guard anywhere in `FicsitRemoteMonitoring.cpp`'s request-handling code). A request like `GET /../../../etc/passwd` is not defended against by this code today.
**Why it happens:** Pre-existing gap, unrelated to this phase's introduced code — Phase 4 (VALD-01) scoped input validation to JSON payload structure, not static-file path validation.
**How to avoid (for THIS phase):** Do not introduce this phase's new fallback logic in a way that makes traversal worse (it does not — the fallback only fires on the existing missing/unreadable branches, using the same `RelativePath`/`FilePath` values already computed). Flag this as a known, pre-existing, out-of-scope gap for a future security-focused phase; do not silently expand PKG-02's scope to fix it, but do not let a code reviewer mistake the *existing* gap for something newly introduced by this phase's diff.

## Code Examples

### Verified: current icon/web-UI path setup (`FicsitRemoteMonitoring.cpp` lines 266-276)
```cpp
// Source: this repo, Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:266-276
FString ModPath = FPaths::ProjectModsDir() + "GameFeatures/FicsitRemoteMonitoring/";
FString IconsPath = ModPath + "Icons";
FString UIPath;

if (Root.IsEmpty()) {
    UIPath = ModPath + "www";
}
else
{
    UIPath = Root;
};
```

### Verified: `/*` catch-all, current missing-file fallthrough (`FicsitRemoteMonitoring.cpp` lines 467-500)
```cpp
// Source: this repo, Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp:467-500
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
Note: root `/` itself is handled by a separate, earlier `app.get("/", ...)` (lines 365-367) that unconditionally 301-redirects to `/index.html` — it never reaches this catch-all directly. The missing-file page-fallback therefore actually fires for the *redirected* `/index.html` request (and any other extensionless/`.html` path), which is exactly D-03's intent, just via one extra redirect hop for the root case.

### Verified: `Config/PluginSettings.ini` (current, full file — this repo)
```ini
[StageSettings]
+AdditionalNonUSFDirectories=Resources
+AdditionalNonUSFDirectories=www
+AdditionalNonUSFDirectories=JSON
+AdditionalNonUSFDirectories=Icons
+AdditionalNonUSFDirectories=Debug
```

### Verified: engine staging logic that reads `PluginSettings.ini` (CSS Unreal Engine fork)
```csharp
// Source: /mnt/data/UE/Engine/Source/Programs/AutomationTool/Scripts/CopyBuildToStagingDirectory.Automation.cs:1513-1543
FileReference PluginSettingsFile = FileReference.Combine(Params.DLCFile.Directory, "Config", "PluginSettings.ini");
if (FileReference.Exists(PluginSettingsFile))
{
    ConfigFile File = new ConfigFile(PluginSettingsFile);
    ConfigFileSection StageSettings;
    if (File.TryGetSection("StageSettings", out StageSettings))
    {
        foreach (ConfigLine Line in StageSettings.Lines)
        {
            if (Line.Key == "AdditionalNonUSFDirectories")
            {
                SC.StageFiles(StagedFileType.NonUFS, DirectoryReference.Combine(Params.DLCFile.Directory, Line.Value), "*.*", StageFilesSearch.AllDirectories);
            }
        }
    }
    // ...StageSettingsServer section handled identically, dedicated-server-only, for SC.DedicatedServer
}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| (Assumed in CONTEXT.md) `Config/FilterPlugin.ini` wildcard entries as the mechanism for bundling raw plugin folders | `Config/PluginSettings.ini`'s `[StageSettings] AdditionalNonUSFDirectories` (Alpakit/CSS-specific staging extension) | Already the case since this project's Dec 2023 commit `b89a643`; not a new discovery, just newly surfaced for this phase | The phase's PKG-01 scope should center on the release-workflow documentation (D-01), not a manifest edit that has no effect |

**Deprecated/outdated:** None — this isn't a version-drift issue, it's that CONTEXT.md's "found while scouting" root-cause hypothesis assumed generic UE plugin-packaging behavior (`FilterPlugin.ini`) instead of this project's CSS/Alpakit-specific pipeline (`PluginSettings.ini`). Both files exist in this repo; only one is functionally wired into `build/package.sh`.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | The exact HTML/copy of the fallback page beyond D-04's required elements (title, exact wording) is at Claude's discretion, so the example in Code Examples is illustrative, not final copy. | Architecture Patterns / Code Examples | Low — D-04 already specifies the required elements (cause statement, docs link, "API still live at /api/" note); wording is discretionary by CONTEXT.md itself. |
| A2 | `HandleGetRequest` will need access to `DocsURL` (currently not a member of `AFicsitRemoteMonitoring` or read anywhere in the class) — recommending either a class-level `FString` constant/member populated once (e.g. from `.uplugin` via `IPluginManager`, or simply hardcoded to match the `.uplugin` value) rather than plumbing it through every call. This exact wiring choice was not locked by CONTEXT.md (falls under "where the inline string constant lives"). | Architecture Patterns Pattern 2 | Low — either approach works; hardcoding risks drift if `.uplugin`'s `DocsURL` is ever edited without a matching code update. |

**If this table is empty:** N/A — see above; both entries are low-risk implementation-detail assumptions, not compliance/security/performance claims.

## Open Questions

1. **PKG-01's literal requirement text names `Config/FilterPlugin.ini` as the mechanism, but this research shows it is functionally inert for this project's packaging pipeline. Should the plan still add entries there?**
   - What we know: `Config/PluginSettings.ini` already correctly bundles `Icons` (and `www`, `JSON`, `Resources`, `Debug`) into every packaged build; `Config/FilterPlugin.ini` is read by a UAT command (`BuildPlugin`) that this project never invokes.
   - What's unclear: Whether the user/planner wants (a) `FilterPlugin.ini` entries added anyway as inert, defensive/documentation-only config (harmless, matches D-02's literal text, costs nothing), (b) the phase's actual fix scoped to `PluginSettings.ini` + the RUNBOOK release-workflow documentation (which is what will actually be verifiable on a real package/deploy cycle), or (c) both.
   - Recommendation: Bring this back to the user as a quick confirmation before finalizing PLAN.md — it doesn't change the phase's user-facing goal (icons render correctly once generated+copied+packaged) but it does change what the packaging-manifest task actually edits and how its verification step should be worded. Given D-02 was explicitly left open pending real-artifact inspection, this is exactly the kind of finding that inspection was meant to surface.

2. **Where should `DocsURL` live for `HandleGetRequest`'s call site?**
   - What we know: The `/*` catch-all lambda already has natural access to add a captured constant (like `UIPath`/`World` are captured today); `HandleGetRequest` is a class member function and could read a class-level constant instead of taking a new parameter.
   - What's unclear: Whether to add a `static const FString DocsURL` constant near `SendFallbackPage`'s declaration (in `FRM_RequestLibrary`, e.g. as a `static const FString FRM_DOCS_URL`) or fetch it dynamically via `IPluginManager::Get().FindPlugin(...)->GetDescriptor().DocsURL` at call time.
   - Recommendation: Hardcode the constant (matches locked D-04 wording, avoids a new `IPluginManager` dependency for one string, and is trivially kept in sync since it changes only if the plugin's own `.uplugin` DocsURL ever changes — a rare, deliberate edit).

3. **Should `www/404.html` (the existing Next.js-built client-side 404 page already shipped inside `www/`) be referenced or reused for the server-level 503 fallback?**
   - What we know: `www/404.html` exists in the packaged `www/` bundle and is a client-side SPA route for in-app 404s (e.g., unknown `/foo` sub-route within a loaded page) — it is itself a static file, so if `www/` is entirely missing, `www/404.html` is unreadable too and cannot be relied upon as the fallback content source (that would defeat the "inline string, not a file read" locked mechanism for PKG-02).
   - What's unclear: Nothing blocking — this only matters if a future contributor considers "just serve 404.html instead."
   - Recommendation: Do not reuse `www/404.html`; the whole point of D-04's inline-string mechanism is independence from the potentially-missing `www/` tree.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| UE5 (CSS/Satisfactory fork) + RunUAT/RunUBT toolchain | PKG-01 packaging verification | ✓ | at `/mnt/data/UE` (per Phase 1 RESEARCH/RUNBOOK) | — |
| A real packaged Linux-server artifact (`build/package.sh package`) | PKG-01 verification (packaging behavior is invisible in-editor) | ✓ | Fresh artifact confirmed present and current (`.uplugin` VersionName 1.5.2, dated 2026-07-17) at `Saved/ArchivedPlugins/FicsitRemoteMonitoring/` | — |
| Live deployed dedicated server | PKG-01/PKG-02 live verification | ✓ | Deployed at `/mnt/data/satisfactory-server/SatisfactoryDedicatedServer/FactoryGame/Mods/GameFeatures/FicsitRemoteMonitoring/` | — |
| `curl` | PKG-02 smoke test (503 page, headers) | ✓ | system | — |

**Missing dependencies with no fallback:** None.
**Missing dependencies with fallback:** None.

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | None — project has no automated test framework (per `.claude/CLAUDE.md`: "No automated test framework exists — new code should favor null-safety and defensive checks"). Consistent with Phases 1-4's manual/live-verification approach documented in `build/RUNBOOK.md`. |
| Config file | none — see Wave 0 |
| Quick run command | `bash build/package.sh compile` (compile-time verification: new code must compile cleanly) |
| Full suite command | `bash build/package.sh package` then unzip+deploy+curl smoke test (see below) |

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| PKG-01 | Packaged dedicated-server build's zip contains the `Icons/` directory contents (whatever PNGs exist in source `Icons/` at package time) | manual/smoke | `unzip -l Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip \| grep '^.*Icons/'` (before/after populating source `Icons/` per D-01's release workflow) | ❌ Wave 0 — no automated harness exists; this is a manual RUNBOOK-driven check, matching the project's existing verification convention |
| PKG-01 | Web UI actually renders icons (not broken-image) once `Icons/` is populated and deployed | manual | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/Icons/<KnownClassName>_C.png` → expect 200 (vs. today's 404) | ❌ Wave 0 |
| PKG-02 | `GET /index.html` (or `/`) returns the branded 503 HTML page when `www/index.html` is missing/renamed | manual/smoke | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/index.html` → expect `503`; `curl -s http://<server>:<port>/index.html \| grep -q 'Web UI'` → expect match | ❌ Wave 0 |
| PKG-02 | Missing sub-resource (e.g. `/_next/static/nonexistent.js`) still returns plain 404 JSON, not the HTML page | manual/smoke | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/_next/static/nonexistent.js` → expect `404`; verify body is JSON (`{"error":...}`), not HTML | ❌ Wave 0 |
| PKG-02 | `/Icons/*` (missing icon) still returns the documented 404, unchanged | manual/smoke | `curl -s -o /dev/null -w '%{http_code}\n' http://<server>:<port>/Icons/Nonexistent_C.png` → expect `404` | ❌ Wave 0 |
| PKG-02 | `/api/*` (missing endpoint or otherwise erroring) still returns JSON, unchanged | manual/smoke | `curl -s http://<server>:<port>/api/nonexistentEndpoint` → expect JSON body, not HTML | ❌ Wave 0 |

### Sampling Rate
- **Per task commit:** `bash build/package.sh compile` (compile-time verification only — no runtime test framework exists)
- **Per wave merge:** Full manual curl-based smoke pass above, against a real packaged + deployed dedicated server (matching this project's established live-verification convention from Phases 1-4)
- **Phase gate:** All manual checks above green, run against an actual packaged (not run-from-source) build, before `/gsd-verify-work`

### Wave 0 Gaps
- No automated test files exist or are expected (project convention, per CLAUDE.md). All Wave 0 gap items below are manual-verification-harness gaps, not missing test files:
- [ ] A documented `curl`-based smoke sequence for PKG-01/PKG-02 in `build/RUNBOOK.md` (extending the existing Step 6 smoke test) — currently RUNBOOK only checks `/api/getWorldInv`; it needs new lines for `/Icons/*`, missing-page (`/index.html` renamed away), and missing-sub-resource cases.
- [ ] A throwaway verification script (optional, mirroring `build/tools/ws-stress-harness.mjs`'s convention) that renames `www/` temporarily, curls the five cases above, and restores `www/` — would reduce manual toil but is not required; Node built-ins only, no new dependency, per this project's established zero-dependency harness convention.

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-------------------|
| V2 Authentication | no | Unaffected — the fallback page and icon serving are unauthenticated static-file paths today, unchanged by this phase. |
| V3 Session Management | no | N/A — no sessions involved. |
| V4 Access Control | no | N/A — no new access-control surface introduced. |
| V5 Input Validation | partially — **pre-existing gap, out of scope** | The `/*` and `/Icons/*` handlers build file paths directly from request URLs (`FPaths::Combine(UIPath/IconsPath, RelativePath)`) with no `..`/absolute-path rejection anywhere in this file. This phase's new code reuses the same `RelativePath`/`FilePath`/`Extension` values already computed by the existing (unfixed) code — it does not add a new instance of this gap, but it also does not fix the pre-existing one. Flag for a future phase; do not silently expand this phase's scope. |
| V6 Cryptography | no | N/A — no cryptographic operations in this phase. |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|----------------------|
| Path traversal via `RelativePath` in `/*` and `/Icons/*` handlers (pre-existing, not introduced by this phase) | Information Disclosure | `FPaths::CollapseRelativeDirectories()` + `FPaths::IsUnderDirectory(FilePath, UIPath)` (or equivalent) before any file read. Out of scope for PKG-01/PKG-02; recommend as a follow-up phase item, not a blocking finding here. |
| Denial of service via the new fallback branch inadvertently swallowing legitimate sub-resource 404s as HTML (functional bug, not a security bug per se, but breaks API client contracts if a client naively expects JSON everywhere) | Tampering (of expected content-type contract) | The extension-based discriminator in Pattern 2 above is deliberately conservative (`.js`/`.css`/etc. never match `html`/`htm`/empty), so this is mitigated by design; verify with the Wave 0 sub-resource test case above. |

## Sources

### Primary (HIGH confidence — read directly this session)
- `Engine/Source/Programs/AutomationTool/Scripts/BuildPluginCommand.Automation.cs` (local UE5 install at `/mnt/data/UE`) — confirmed `FilterPlugin.ini` is read only here, by the `BuildPlugin` UAT command.
- `Engine/Source/Programs/AutomationTool/Scripts/CopyBuildToStagingDirectory.Automation.cs` (same install) — confirmed the `PluginSettings.ini`/`AdditionalNonUSFDirectories` staging logic (CSS engine-fork addition), lines ~1513-1543.
- `SatisfactoryModLoader/Mods/Alpakit/Source/Alpakit.Automation/PackagePlugin.cs` (local SML host project checkout) — confirmed Alpakit's `PackagePlugin` extends `BuildCookRun`, not `BuildPlugin`.
- This repo's `Config/FilterPlugin.ini`, `Config/PluginSettings.ini`, and `git log`/`git show b89a643` — confirmed current empty/populated states and the historical commit that added Icons to `PluginSettings.ini`.
- Actual packaged artifact `Saved/ArchivedPlugins/FicsitRemoteMonitoring/FicsitRemoteMonitoring-LinuxServer.zip` (`unzip -l`) and the live deployed dedicated-server tree at `/mnt/data/satisfactory-server/.../Mods/GameFeatures/FicsitRemoteMonitoring/` (`find`) — confirmed `www/` and `Icons/` both already present in a real, current build/deploy.
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp` and `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp` / `Public/FRM_Request.h` (this repo) — confirmed exact current line numbers and behavior of all PKG-02 insertion points.
- `Engine/Source/Programs/Shared/EpicGames.Core/FileFilter.cs` (local UE5 install) — confirmed zero-match wildcards don't throw (only malformed-rule-syntax does).

### Secondary (MEDIUM confidence — WebSearch, cross-checked against official docs domain)
- [Adding an In-Game Mod Icon :: Satisfactory Modding Documentation](https://docs.ficsit.app/satisfactory-modding/latest/Development/BeginnersGuide/Adding_Ingame_Mod_Icon.html) — WebSearch summary confirms `PluginSettings.ini`'s `[StageSettings] +AdditionalNonUSFDirectories=` pattern is the documented, sanctioned way to bundle extra folders (e.g. `Resources`) with an Alpakit-packaged mod, corroborating the engine-source finding above.
- [Setting Up For Using ContentLib :: Satisfactory Modding Documentation](https://docs.ficsit.app/contentlib/latest/Tutorials/Setup.html) — WebSearch summary shows an example `PluginSettings.ini` with multiple `AdditionalNonUSFDirectories` entries, same syntax as this repo's file.

### Tertiary (LOW confidence)
- None — all load-bearing claims in this research were verified against engine source, this repo's own files/history, or a live artifact/deployment.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — no new dependencies; all APIs used are already present and verified in this codebase.
- Architecture (packaging mechanism, D-02): HIGH — resolved via engine source + live artifact + live deployment + git blame, not inference.
- Architecture (PKG-02 insertion points): HIGH — exact current line numbers read directly from the live file this session.
- Pitfalls: HIGH for Pitfalls 1-3 (derived directly from the above verified findings); MEDIUM for Pitfall 4 (path traversal — real and verified as present, but its remediation is out of scope so severity/exploitability wasn't independently penetration-tested).

**Research date:** 2026-07-18
**Valid until:** Effectively indefinite for the packaging-mechanism finding (governed by this project's own committed `Config/PluginSettings.ini` and the vendored UE5 engine checkout, neither of which changes without a deliberate commit/engine upgrade) — reverify only if `build/package.sh` is ever changed to use a different UAT command, or the engine checkout at `/mnt/data/UE` is upgraded to a version with different Alpakit/staging behavior. 30 days for the PKG-02 code-line-number references (normal churn risk on an actively-developed file).
