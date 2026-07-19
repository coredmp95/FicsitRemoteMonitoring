---
status: complete
phase: 05-dedicated-server-asset-packaging
source: [05-VERIFICATION.md]
started: 2026-07-18T19:30:53Z
updated: 2026-07-19T06:18:00Z
---

## Current Test

[testing complete]

## Tests

### 1. Packaged LinuxServer zip actually contains the Icons/ directory
expected: |
  bash build/package.sh package succeeds, and
  `unzip -l <out>/FicsitRemoteMonitoring-LinuxServer.zip | grep 'Icons/'`
  lists the Icons/ directory. (PKG-01 — Truth 2.) Optionally deploy the zip
  and curl `/Icons/<Class>_C.png` expecting HTTP 200 with an image body.
result: pass
note: |
  2026-07-19: first `package` run failed BEFORE staging on the Windows client
  target (FactoryGameEGS/Steam-Win64-Shipping) with MSVC C4459 — the
  SendFallbackPage `DocsURL` parameter shadowed the file-scope global in the
  unity build. Linux server compile passed, so `package.sh compile` never
  caught it. Fixed in commit 1dc89b8 (param renamed InDocsURL).
  After the fix, `bash build/package.sh package` -> BUILD SUCCESSFUL. Artifact:
  SatisfactoryModLoader/Saved/ArchivedPlugins/FicsitRemoteMonitoring/
  FicsitRemoteMonitoring-LinuxServer.zip. `unzip -l` shows the Icons/ directory
  staged verbatim (Icons/.gitignore). No PNGs because they are NOT source-
  committed — per the RUNBOOK PKG-01 release workflow they are generated on a
  client via /frm icon and copied into source Icons/ at release time. The
  PluginSettings.ini +AdditionalNonUSFDirectories=Icons staging mechanism is
  confirmed working against a real artifact. PASS (user-confirmed).

### 2. Missing web UI serves the branded 503 fallback page
expected: |
  On a running, deployed dedicated server, rename the deployed www/ folder
  aside, then:
    curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://<server>:<port>/index.html   # expect 503
    curl -s http://<server>:<port>/index.html | grep -q 'api'                         # branded body carries the /api/ note + DocsURL link
  Restore www/ and confirm /index.html returns 200 again. (PKG-02 — Truth 4.)
result: pass
note: |
  2026-07-19: run live against the freshly-deployed Jul 19 build on the Linux
  dedicated server (uWS :8091, FRMSmoke world loaded). Baseline /index.html=200;
  www/ renamed aside -> /index.html=503 text/html with the branded body
  ("FicsitRemoteMonitoring: Web UI files not found", <a href="/api/">, and the
  https://docs.ficsit.app/... DocsURL link); www/ restored -> /index.html=200.
  All four sub-checks green.

### 3. PKG-02 carve-out + bare-form regression battery (RUNBOOK)
expected: |
  With www/ renamed away, run the full RUNBOOK "PKG-02 fallback-page smoke
  test" six-case battery (build/RUNBOOK.md Step 6) and confirm every carve-out:
    - /index.html                       -> 503 branded HTML
    - /_next/static/nonexistent.js       -> 404 JSON (not HTML)
    - /Icons/Nonexistent_C.png           -> 404 (unchanged)
    - /api/nonexistentEndpoint           -> JSON (unchanged)
    - /getWorldInv and /getModList       -> 200 JSON, NOT the 503 fallback
      (CR-01 regression guard — bare-form API endpoints must keep their JSON
      contract even while www/ is missing)
    - after restoring www/, /index.html  -> 200
  (PKG-02 — Truth 10 + carve-outs 5/6/7.)
result: pass
note: |
  2026-07-19: full six-case battery run live (www/ renamed away for cases 1-5)
  against the Jul 19 build on the Linux dedicated server. Results:
    (1) /index.html                 -> 503 text/html (branded)      [OK]
    (2) /_next/static/nonexistent.js -> 404 application/json         [OK]
    (3) /Icons/Nonexistent_C.png     -> 404 application/json         [OK]
    (4) /api/nonexistentEndpoint     -> 404 application/json         [OK]
    (5) /getWorldInv                 -> 200 application/json         [OK]
        /getModList                  -> 200 application/json (real mod data)
        CR-01 regression guard confirmed: bare-form API endpoints keep their
        JSON contract while www/ is missing (not diverted to the 503 fallback).
    (6) www/ restored, /index.html   -> 200                          [OK]

## Summary

total: 3
passed: 3
issues: 0
pending: 0
skipped: 0
blocked: 0

## Gaps
