# Phase 1: Build Environment Configuration - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-07-16
**Phase:** 1-build-environment-configuration
**Areas discussed:** "Done" build target, Verification bar, Reproducibility form, Engine & project setup

---

## "Done" build target

| Option | Description | Selected |
|--------|-------------|----------|
| Dedicated-server package | Package the plugin for the Linux dedicated server via RunUAT — the real deployment target. | |
| Editor compile only | Just get the C++ modules compiling in a Development Editor build. Fastest, least proof. | |
| Both client + server | Package the Windows client (via wine) AND the Linux dedicated server. Most thorough. | ✓ |
| Windows client (wine) | Package/build for the Windows Satisfactory client via wine only. | |

**User's choice:** Both client + server
**Notes:** Deliverable is both packaged artifacts; Linux dedicated-server package treated as primary target, client package supports the test loop.

---

## Verification bar

| Option | Description | Selected |
|--------|-------------|----------|
| Clean build, no errors | RunUAT/UBT completes with no errors and produces the artifact. | |
| Loads on a server | Packaged mod loads into a running dedicated server with no startup errors. | |
| Endpoint responds | Mod loads AND an existing API endpoint answers over HTTP (curl :8080). | ✓ |

**User's choice:** Endpoint responds
**Notes:** Strongest bar — proves the monitoring channel is live end-to-end. Consistent with no-test-framework project practice (manual smoke test).

---

## Reproducibility form

| Option | Description | Selected |
|--------|-------------|----------|
| Markdown runbook | Committed doc with exact steps + commands. | |
| Shell script | Automated setup/build script. | |
| Runbook + script | Both: a runbook that explains plus a thin build script. | ✓ |
| Makefile wrapper | Makefile with build/package/clean targets. | |

**User's choice:** Runbook + script
**Notes:** Runbook explains, script re-runs the repeatable compile/package command.

---

## Engine & project setup

| Option | Description | Selected |
|--------|-------------|----------|
| CSS fork + project ready | /mnt/data/UE is the Satisfactory UE fork and host uproject/Starter Project is set up with this plugin. | ✓ |
| CSS fork, no project | Correct fork, but no host uproject wired up yet. | |
| Needs verification | Uncertain whether it's the CSS fork vs stock UE5; researcher should verify. | |

**User's choice:** CSS fork + project ready
**Notes:** Engine and host-project bootstrap are out of scope — phase starts from "how do we build/package," not "how do we install the engine."

---

## Claude's Discretion

- Exact RunUAT/UBT command form and target configuration (Development vs Shipping).
- Where the runbook + build script live in the repo.
- Which specific existing GET endpoint to use for the HTTP smoke test.

## Deferred Ideas

- `Config/FilterPlugin.ini` icon bundling + missing-web-UI fallback page → Phase 5 (Dedicated-Server Asset Packaging).
- CI / automated packaging of the build artifacts → possible future improvement, not in scope this phase.
