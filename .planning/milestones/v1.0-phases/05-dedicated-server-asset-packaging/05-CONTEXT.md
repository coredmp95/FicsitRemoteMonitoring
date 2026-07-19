# Phase 5: Dedicated-Server Asset Packaging - Context

**Gathered:** 2026-07-17
**Status:** Ready for planning

<domain>
## Phase Boundary

Make a **packaged** (not run-from-source) dedicated-server build ship working web UI icons and serve a legible **inline** fallback page when web UI files are missing or unreadable — instead of silently breaking on deploy. Two locked requirements:

- **PKG-01** — Icon assets bundled via `Config/FilterPlugin.ini` so dedicated-server web UI icons render instead of being silently excluded from packaged builds. **Mechanism is locked to `FilterPlugin.ini`.**
- **PKG-02** — A fallback error page (**inline string, not a file read**) served when web UI files are missing/unreadable. **Mechanism is locked to an inline string.**

Scope is packaging-manifest + web-UI serving only. No changes to the runtime API logic, endpoints, or threading (Phases 2–4). No new external dependencies.

**Root-cause context (found while scouting):** raw folders at the plugin root (`www/`, `Icons/`) are NOT auto-included by UAT/Alpakit packaging — only `Content/`, `Binaries/`, `Resources/`, and whatever `FilterPlugin.ini` lists are included. `FilterPlugin.ini` is currently empty. Icons are runtime-generated on a **client** (extracted from `FGItemDescriptor` textures via `/frm icon` → `IconGenerator_BIE()`); that generation is **deliberately disabled on dedicated servers** because UE textures aren't present in server builds (README, `docs/.../icons.adoc`). The repo's top-level `Icons/` folder is empty (0-byte `.gitignore` only).

</domain>

<decisions>
## Implementation Decisions

### Icon source — what physically ships in `Icons/` (PKG-01)
- **D-01:** **Manifest-only + documented workflow.** Keep the repo's `Icons/` folder **empty** — do NOT commit a pre-generated icon set into the repo. Document a release step (in `build/RUNBOOK.md`) to *generate icons on a client (`/frm icon`) → copy the generated PNGs into the source `Icons/` folder → then package*. The packager controls the icon set (incl. modded items) and there is no repo bloat.
  - **Mechanism correction (see D-02):** the "add `/Icons/...` to `FilterPlugin.ini`" half of the original D-01 is **void** — `FilterPlugin.ini` is inert for this pipeline. The `Icons` directory is already bundled by `Config/PluginSettings.ini`'s existing `[StageSettings] +AdditionalNonUSFDirectories=Icons` line (no config edit needed). D-01's *documented-release-workflow* half is unchanged and remains the actual fix.
  - **Accepted consequence:** an out-of-box packaged build (fresh clone → package with nobody running the generation step) ships **no** icons — same broken-icon state as today for that path. Icons are *includable and already no longer silently excluded* (the folder ships, empty); they are *present* only if the release step runs. Explicit, informed choice over committing a vanilla baseline set (rejected: repo weight, stale-on-game-patch maintenance, vanilla-only).
  - **Note for planner (confirmed by research):** an empty source `Icons/` folder stages gracefully (no packaging error) — empirically observed staging an empty `Icons/.gitignore` with no error in a real package run.

### Bundle scope — which raw folders the packaging manifest lists (PKG-01)
- **D-02:** **RESOLVED by 05-RESEARCH.md (2026-07-18) — supersedes the original hypothesis below.** The D-02 verification was performed against real artifacts (a fresh `FicsitRemoteMonitoring-LinuxServer.zip`, the live deployed dedicated server, engine/Alpakit UAT source, and git history). Findings:
  - **`Config/FilterPlugin.ini` is a complete no-op for this project's packaging pipeline.** `build/package.sh` runs Alpakit's `PackagePlugin` UAT command (extends `BuildCookRun`), which **never reads `FilterPlugin.ini`** — only the unused vanilla `BuildPlugin` command does.
  - **The real bundling mechanism is `Config/PluginSettings.ini` → `[StageSettings] +AdditionalNonUSFDirectories=`, which ALREADY lists `Icons`, `www`, `JSON`, `Resources`, `Debug`** (added Dec 2023, commit `b89a643`). Empirically, `www/` and the (empty) `Icons/` folder **already ship** in every packaged build and the live deploy. D-02's original "`www/` is excluded" hypothesis was **wrong**.
  - **USER DECISION (2026-07-18): "Correct the record."** PKG-01's real, verifiable work is: (1) confirm `PluginSettings.ini` already bundles `Icons`/`www` (**no edit** — it is already correct); (2) document the D-01 generate→copy→package release step in `build/RUNBOOK.md`; (3) add a packaged-zip icon-presence verification step. Leave `Config/FilterPlugin.ini` **empty**, adding only a one-line comment noting it is inert for this pipeline. **Correct the PKG-01 requirement text and ROADMAP Success Criterion #1 wording** to name `Config/PluginSettings.ini` as the actual mechanism (currently they say `Config/FilterPlugin.ini`). Do NOT add inert `FilterPlugin.ini` entries.

> **ORIGINAL D-02 (superseded, kept for audit):** "Deferred to verification — do NOT assume. Before the `FilterPlugin.ini` lines are locked, inspect an actual packaged CI/dedicated-server artifact to confirm whether `www/` is reaching the package... Likely outcome: `FilterPlugin.ini` lists both `/www/...` and `/Icons/...`." — The likely-outcome guess was refuted by the research above; `FilterPlugin.ini` is not the lever at all.

### Fallback trigger — which requests get the inline HTML page (PKG-02)
- **D-03:** **Page/navigation requests only.** Fire the inline HTML fallback for *document* requests — root `/`, `/index.html`, and extensionless / `.html` page paths (e.g. `/power`, `/map`) — when the target file is **missing OR unreadable**. Preserve current behavior for everything else:
  - Missing sub-resources (`.js` / `.css` / `.avif` / `.woff2` under `www/`) → keep a **normal 404** (returning an HTML body for a missing script is worse than a 404 and masks asset-path bugs).
  - `/api/*` → keep **JSON** error responses (API clients depend on it).
  - `/Icons/*` → keep the **documented 404** (`icons.adoc` states hitting the Icons folder/missing icon returns 404 by design).
  - Rationale: the primary PKG-02 scenario is "the whole `www/` folder didn't get packaged" — a human opening the server root then always sees a legible page, while machine sub-requests behave correctly. Chosen over "root/index only" (leaves deep-linked pages returning JSON) and "any web-UI file" (returns wrong-content-type HTML for missing assets).

### Fallback content & status (PKG-02)
- **D-04:** **Branded + actionable page, served as HTTP `503 Service Unavailable`.** The inline HTML states the likely cause (web UI files not found in this build — common on dedicated servers, which need the web UI bundled/deployed), links to the setup docs (`DocsURL`: `https://docs.ficsit.app/ficsitremotemonitoring/latest/index.html`), and notes that the **API itself is still live at `/api/`**. `503` was chosen over `404` (doesn't distinguish "UI broken" from "wrong URL") and `200` (misreports an error to health checks).

### Claude's Discretion
- Exact HTML/copy of the fallback page (beyond the required elements in D-04) and where the inline string constant lives.
- Exact detection of "page/navigation vs sub-resource" in the `/*` handler (e.g. no-extension or `.html`/`.htm` extension test) — an implementation detail, provided it honors D-03's carve-outs.
- Whether "unreadable" (the current `HandleGetRequest` 500 "Failed to load file." path) and "missing" (the current `HandleApiRequest` → 404 JSON path) are unified behind one fallback helper or handled at their two existing sites — provided both page-request cases end up serving the D-04 page.
- Exact `FilterPlugin.ini` wildcard syntax/paths (subject to the D-02 verification outcome).

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Requirements & locked approach
- `.planning/ROADMAP.md` §"Phase 5: Dedicated-Server Asset Packaging" — goal + the 2 success criteria (SC#1 packaged build includes icons via `Config/FilterPlugin.ini`, UI renders icons; SC#2 inline fallback page — not a file read — when web UI files missing/unreadable).
- `.planning/REQUIREMENTS.md` — **PKG-01** (icons bundled via `Config/FilterPlugin.ini`) and **PKG-02** (inline fallback page, not a file read). Out-of-Scope rows relevant here: "Full JSON-schema validation library" (n/a) and the general no-new-external-dependencies constraint.
- `.planning/PROJECT.md` — Core Value: reliability of the monitoring channel over feature breadth; PKG-01/PKG-02 listed under Active requirements.

### Icon system (mechanism + why it fails on servers)
- `README.md` (~line 32) — the canonical statement: icon system does not work on dedicated servers; users must upload the `Icons` folder after running the game locally; root cause is UE assets not being present in server builds.
- `docs/modules/ROOT/pages/icons.adoc` — Icon System doc: icons extracted from `FGItemDescriptor`, served at `/Icons/<ClassName>.png`, stored under `<install>/FactoryGame/Mods/FicsitRemoteMonitoring/Icons`, and **accessing the folder itself returns a 404 by design** (constrains D-03's `/Icons/*` carve-out). Generation is gated OFF on dedicated servers.
- `.planning/codebase/CONCERNS.md` §"Icon System Fails on Dedicated Servers" and §(www missing) — documents both defects and the "include Icons in plugin bundle / add fallback error page" fix approaches.

### Code under change
- `Config/FilterPlugin.ini` — currently only comments (no active entries). The manifest to add `/Icons/...` (and, pending D-02, `/www/...`) to.
- `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`:
  - `IconsPath` / `UIPath` setup (~266–276) — `ModPath + "Icons"` and `ModPath + "www"` (or `uWS.Root` override).
  - `/Icons/*` handler (~370–392) — serves icon files; returns `SendErrorJson(res, "404 Not Found", "")` when absent (the documented-404 path to leave intact per D-03).
  - `/*` web-UI catch-all (~467–500) — **primary PKG-02 target.** Missing file → falls through to `HandleApiRequest` (→ 404 JSON); present file → `HandleGetRequest`. This is where the page/navigation fallback (D-03) is inserted before/around the `HandleApiRequest` fallthrough.
  - `HandleGetRequest` (~810–885) — MIME-type mapping + `FFileHelper::LoadFileToArray`/`LoadFileToString`; the **unreadable** path currently returns `SendErrorMessage(res, "500 Internal Server Error", "Failed to load file.")` (~883). D-03/D-04 change this for page requests.
  - `AddResponseHeaders` (`UFRM_RequestLibrary`) — used when writing responses; reuse for the fallback response headers.
- `Source/FicsitRemoteMonitoring/Private/FRM_Request.cpp` / `UFRM_RequestLibrary` — `SendErrorJson` / `SendErrorMessage` emitters (the existing error-response helpers the fallback sits alongside).

### Build / package / verify loop
- `build/RUNBOOK.md` — compile → package → deploy under `Mods/GameFeatures/FicsitRemoteMonitoring/` → smoke. **The D-01 icon-generation-then-package release step must be documented here.** Note the packaged-artifact inspection needed for D-02 (`www/` presence) — verify against a real packaged Linux-server artifact, not editor/run-from-source.
- `build/package.sh` — the compile/package stages (invoked `bash build/package.sh <stage>`).
- `.planning/codebase/STRUCTURE.md` — `www/` and `Icons/` layout; `IconSystem/` location.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `UFRM_RequestLibrary::SendErrorMessage` / `SendErrorJson` (`FRM_Request.cpp`) — existing error emitters; the inline fallback is a sibling response writer (write status `503`, `Content-Type: text/html`, `AddResponseHeaders`, `res->end(inlineHtml)`).
- `AddResponseHeaders(res, false)` — the shared header-writing helper used across all served responses; the fallback should use it for consistency (CORS headers etc.).
- `HandleGetRequest`'s existing extension→MIME mapping (~815–849) — the same extension inspection can classify "page vs sub-resource" for D-03 (no extension / `.html`/`.htm` ⇒ page).

### Established Patterns
- Two distinct failure sites already exist and must both route page requests to the D-04 page: the **missing-file** fallthrough in `/*` (~495–499, currently `HandleApiRequest` → 404 JSON) and the **unreadable-file** branch in `HandleGetRequest` (~881–884, currently 500 plaintext).
- `DocsURL` in `FicsitRemoteMonitoring.uplugin` (`https://docs.ficsit.app/ficsitremotemonitoring/latest/index.html`) is the canonical docs link to embed in the fallback page (D-04).
- Packaging includes raw folders ONLY via `FilterPlugin.ini` — this is the single lever for both `Icons/` and `www/` (D-01/D-02).

### Integration Points
- The `/*` catch-all is the single web-UI serving entry; the page/navigation fallback plugs in there (and in `HandleGetRequest` for the unreadable case).
- `FilterPlugin.ini` is consumed by the UAT/Alpakit packaging step invoked from `build/package.sh` — no code path reads it at runtime; it only affects what lands in the packaged artifact.

</code_context>

<specifics>
## Specific Ideas

- The user explicitly weighed committing a pre-generated vanilla icon set (self-sufficient out-of-box builds) against manifest-only, and chose **manifest-only** — accepting that out-of-box packaged builds ship no icons — to keep the repo lean and let the release builder control the icon set (including modded content). D-01.
- The user declined to lock the `www/`-vs-`Icons/` bundle scope until a real packaged artifact is inspected, rather than assuming `www/` already ships. D-02.
- On the fallback, the user chose the balanced page/navigation trigger (friendly page for humans, honest 404s for machine sub-requests) and a branded, docs-linking `503` page over minimal/generic. D-03/D-04.

</specifics>

<deferred>
## Deferred Ideas

- **Committing a pre-generated (vanilla) icon set into the repo** so packaged builds are icon-self-sufficient out-of-box — considered and declined for this phase (repo weight, stale-on-game-patch maintenance, vanilla-only). Revisit if a "zero-manual-steps working dedicated server" becomes a hard requirement.
- **Server-side icon generation** (making `IconGenerator_BIE()` work on dedicated servers) — out of scope and likely infeasible (UE textures absent in server builds); the bundle-then-serve approach sidesteps it entirely.
- **Startup validation of `www/`/`Icons/` presence with a logged warning** (vs. the per-request fallback) — not chosen; the per-request page/navigation fallback (D-03) is the agreed mechanism. Could be added later as a complementary diagnostic.

</deferred>

---

*Phase: 5-dedicated-server-asset-packaging*
*Context gathered: 2026-07-17*
