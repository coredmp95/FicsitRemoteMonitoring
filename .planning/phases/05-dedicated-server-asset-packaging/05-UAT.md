---
status: testing
phase: 05-dedicated-server-asset-packaging
source: [05-VERIFICATION.md]
started: 2026-07-18T19:30:53Z
updated: 2026-07-19T00:00:00Z
---

## Current Test

number: 1
name: Packaged LinuxServer zip actually contains the Icons/ directory
expected: |
  Run a full package cycle and inspect the produced Linux server zip:
    bash build/package.sh package
    unzip -l <out>/FicsitRemoteMonitoring-LinuxServer.zip | grep 'Icons/'
  The Icons/ directory (with the generated icon PNGs) is present in the zip.
  This proves PKG-01's real mechanism (Config/PluginSettings.ini
  [StageSettings] +AdditionalNonUSFDirectories=Icons) actually stages the
  assets into a packaged dedicated-server build — the packaging gap is
  invisible in-editor, so it must be checked against a real artifact.
awaiting: user response

## Tests

### 1. Packaged LinuxServer zip actually contains the Icons/ directory
expected: |
  bash build/package.sh package succeeds, and
  `unzip -l <out>/FicsitRemoteMonitoring-LinuxServer.zip | grep 'Icons/'`
  lists the Icons/ directory. (PKG-01 — Truth 2.) Optionally deploy the zip
  and curl `/Icons/<Class>_C.png` expecting HTTP 200 with an image body.
result: [pending]
note: |
  2026-07-19: first `package` run failed BEFORE staging on the Windows client
  target (FactoryGameEGS/Steam-Win64-Shipping) with MSVC C4459 — the
  SendFallbackPage `DocsURL` parameter shadowed the file-scope global in the
  unity build. Linux server compile passed, so `package.sh compile` never
  caught it. Fixed in commit 1dc89b8 (param renamed InDocsURL). Test still
  pending: re-run `bash build/package.sh package` to verify Icons/ staging.

### 2. Missing web UI serves the branded 503 fallback page
expected: |
  On a running, deployed dedicated server, rename the deployed www/ folder
  aside, then:
    curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://<server>:<port>/index.html   # expect 503
    curl -s http://<server>:<port>/index.html | grep -q 'api'                         # branded body carries the /api/ note + DocsURL link
  Restore www/ and confirm /index.html returns 200 again. (PKG-02 — Truth 4.)
result: [pending]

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
result: [pending]

## Summary

total: 3
passed: 0
issues: 0
pending: 3
skipped: 0
blocked: 0

## Gaps
