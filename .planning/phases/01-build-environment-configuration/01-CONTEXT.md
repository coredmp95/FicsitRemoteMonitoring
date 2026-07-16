# Phase 1: Build Environment Configuration - Context

**Gathered:** 2026-07-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Stand up the Satisfactory Mod Loader / Unreal Engine 5 modding toolchain on this Linux dev machine so the FicsitRemoteMonitoring plugin **compiles and packages end-to-end**, producing artifacts that every later phase can be built and verified against.

**In scope:** figuring out and documenting the working build/package invocation for this plugin — the RunUAT/UBT commands, the `wwise-cli` step, and the `wine`-based path for the Windows client package — then producing both packaged artifacts and confirming the packaged mod runs (loads + an endpoint responds).

**Out of scope (already done / not this phase):**
- Engine + host-project bootstrap. `/mnt/data/UE` is confirmed to be the Satisfactory CSS Unreal fork, and the host uproject / SML Starter Project is already set up with this plugin in it. Do **not** re-derive engine install or project setup.
- Any code change to the plugin's C++ (threading, player endpoint, validation, packaging assets) — those are Phases 2–5. This phase changes build tooling / docs only, not runtime source.

</domain>

<decisions>
## Implementation Decisions

### "Done" build target
- **D-01:** Phase 1 is complete only when **both** packaged artifacts build: the **Windows game-client package (via `wine`)** and the **Linux dedicated-server package**, both via RunUAT. Editor-only compilation is a stepping stone, not the finish line.
- **D-02:** The Linux dedicated-server package is the primary deployment target (it's the plugin's real purpose and what Phase 5 packaging depends on); the Windows client package supports the in-editor / in-game test loop.

### Verification bar
- **D-03:** The strongest bar is required: a build "works" only when the **packaged mod loads into a running Satisfactory instance with no load errors AND an existing API endpoint answers over HTTP** (e.g. `curl` against the configured port, default `:8080`). Compile-success alone is not sufficient proof.
- **D-04:** Any existing read-only GET endpoint is an acceptable smoke test (planner/researcher may pick a simple one — e.g. a session/world endpoint). The point is proving the monitoring channel is live end-to-end, not testing a specific endpoint's data.

### Reproducibility form
- **D-05:** Capture the setup as **both** a committed **markdown runbook** (steps + exact commands: engine path, `wwise-cli`, `wine`, build/package invocations) **and a thin build/package script** wrapping the repeatable RunUAT/UBT command. The runbook explains; the script re-runs. (SC #1 requires the setup be reproducible.)

### Engine & project setup
- **D-06:** Treat the engine and host project as **already provisioned and correct** — `/mnt/data/UE` = Satisfactory CSS UE fork, host uproject / Starter Project wired up with this plugin. Research and planning start from "how do we build/package," not "how do we install the engine."

### Claude's Discretion
- Exact RunUAT/UBT command form, target configuration (Development vs Shipping), and where the runbook + script live in the repo (e.g. a `docs/` or repo-root `build/` location) are left to research/planning, guided by the SML Linux docs.
- Choice of which specific endpoint to use for the HTTP smoke test.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Satisfactory modding toolchain (Linux)
- `https://docs.ficsit.app/satisfactory-modding/latest/Development/Linux/LinuxSetup.html` — Official SML Linux dev-environment setup (referenced in `.planning/PROJECT.md` line 47). Primary source for the build/package toolchain on Linux.
- `https://docs.ficsit.app/satisfactory-modding/latest/index.html` — SML modding docs root (user-supplied entry point); use for packaging/RunUAT and Wwise/`wwise-cli` guidance beyond the Linux setup page.

### Project build configuration (in-repo)
- `FicsitRemoteMonitoring.uplugin` — Plugin manifest; declares EngineVersion (491125+) and the SML `^3.12.0` dependency the build must satisfy.
- `Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs` — Runtime module rules (C++20, module dependencies).
- `Source/FicsitRemoteMonitoringServer/FicsitRemoteMonitoringServer.build.cs` — Server-only module rules.
- `Config/FilterPlugin.ini` — Packaging file filter (currently empty; relevant later to Phase 5, noted here so the packaging step is understood).

### Planning context
- `.planning/codebase/STACK.md` — Confirms toolchain: Unreal Build Tool + RunUAT, UE5 491125+, SML ^3.12.0, vendored uWebSockets/libuv/zlib prebuilt for Win64 + Linux.
- `.planning/ROADMAP.md` (Phase 1) — Goal and success criteria this context serves.

### Local environment facts (from user, this session)
- Unreal Engine (Satisfactory CSS fork): `/mnt/data/UE`
- `wwise-cli`: available as a command on PATH
- `wine`: configured correctly (used for the Windows client package path)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- Vendored prebuilt third-party binaries under `Source/ThirdParty/uWebSockets/` (libuv `lib/libuv.a`/`lib/uv.lib`, zlib `lib/libz.a`/`lib/zlib.lib`) already ship for both Win64 and Linux — the build must link against these; no need to build them.
- Existing HTTP/WebSocket API on `:8080` (configurable via `uWS.Port`) provides ready-made GET endpoints usable as the end-to-end smoke test.

### Established Patterns
- Two-module layout: `FicsitRemoteMonitoring` (runtime) + `FicsitRemoteMonitoringServer` (dedicated-server only). Both must compile; the server module matters most for the Linux dedicated-server package.
- Project practice is compile-time / manual verification — no automated test framework. Consistent with the "endpoint responds" manual smoke test chosen here.

### Integration Points
- Build outputs feed every downstream phase: Phases 2–5 all note Phase 1 as a build prerequisite. The runbook + script produced here become the standard "how to build/verify" for the milestone.

</code_context>

<specifics>
## Specific Ideas

- User explicitly wants the *packaged* artifacts to be the deliverable, not just a green compile — reflecting the project's core value (a reliable monitoring channel, proven live).
- Both-target build (client via wine + Linux dedicated server) reflects a real dev loop: develop/test against the client, deploy to the dedicated server.

</specifics>

<deferred>
## Deferred Ideas

- `Config/FilterPlugin.ini` icon-asset bundling and the missing-web-UI fallback page — belong to **Phase 5 (Dedicated-Server Asset Packaging)**, not here. Phase 1 only needs the packaging pipeline to run, not to fix what it bundles.
- CI / automated packaging of these artifacts — not raised as in-scope; a possible future improvement once the manual runbook + script exist.

None beyond the above — discussion stayed within phase scope.

</deferred>

---

*Phase: 1-build-environment-configuration*
*Context gathered: 2026-07-16*
