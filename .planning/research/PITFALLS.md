# Pitfalls Research

**Domain:** UE5 C++ plugin (Satisfactory Mod Loader) exposing a WebSocket/HTTP remote monitoring API — thread-safety retrofit, JSON schema evolution, player-disconnect handling, dedicated-server asset packaging
**Researched:** 2026-07-15
**Confidence:** MEDIUM (general UE5/uWebSockets/API-design findings are web-sourced and cross-checked across multiple independent sources; codebase-specific findings below are HIGH confidence — verified directly by reading this repo's source)

## Critical Pitfalls

### Pitfall 1: AsyncTask marshaling that captures raw pointers instead of weak/validated ones

**What goes wrong:**
The fix moves `EndpointSubscribers`/`ConnectedClients`/`bHasRunningPushDataLoop` access onto the game thread via `AsyncTask(ENamedThreads::GameThread, ...)`. If the lambda captures `this` (the `AFicsitRemoteMonitoring*` actor/subsystem), a raw `uWS::WebSocket*`, or a raw `UObject*` by value, and the object is destroyed between the WebSocket thread scheduling the task and the game thread executing it (server shutdown, actor GC, PIE end, or the socket closing mid-flight), the game thread dereferences a dangling pointer. This crashes intermittently — not on every run — which makes it look "fixed" during dev testing and then crash in production under real disconnect timing.

**Why it happens:**
`AsyncTask` decouples "when this code was scheduled" from "when this code runs." The existing code already captures `this` and raw `ws` pointers by value in the uWebSockets `open`/`close`/`message` behaviors (`FicsitRemoteMonitoring.cpp` lines 227-242). Naively wrapping the existing bodies in `AsyncTask(ENamedThreads::GameThread, [this, ws]() {...})` preserves the same raw-pointer capture pattern, just delayed — which is worse, because the delay widens the window for the pointer to go stale. This is the single most common mistake when retrofitting `AsyncTask` marshaling onto legacy callback code: developers move the *call site* to the game thread but don't change *what's captured*.

**How to avoid:**
- Capture `TWeakObjectPtr<AFicsitRemoteMonitoring>` for `this` (it's a UObject-derived actor/subsystem) and re-validate with `.Get()` inside the lambda on the game thread before touching any member.
- For the raw `uWS::WebSocket<false, true, FWebSocketUserData>*`, uWebSockets sockets are not UObjects and have no weak-pointer equivalent — instead, pass only plain-old-data (the client's identifying info, message content, `int code`) into the `AsyncTask` lambda and reconcile against `ConnectedClients`/`EndpointSubscribers` *on the game thread* rather than dereferencing the socket pointer directly after the hop. Treat "the socket may already be closed by the time this runs" as the default assumption, not the exception.
- Never assume `bHasRunningPushDataLoop`, `EndpointSubscribers`, or `ConnectedClients` are safe to read without the marshal — all reads and writes to these three fields must happen on the game thread after this change, with zero exceptions (including the ones in `StopWebSocketServer`/shutdown paths, which are easy to overlook because they "obviously" run on shutdown).

**Warning signs:**
- Any lambda passed to `AsyncTask` that captures `[this]`, `[ws]`, or `[this, ws]` by value without a `TWeakObjectPtr` or without re-fetching state on the game-thread side.
- Crashes only reproducible under load (many rapid connect/disconnects) or only on dedicated servers, never in PIE with a single test client.
- Any code path that still reads/writes `EndpointSubscribers`, `ConnectedClients`, or `bHasRunningPushDataLoop` directly inside the uWebSockets thread's lambda body instead of only inside the marshaled game-thread lambda.

**Phase to address:**
Threading/AsyncTask marshaling phase (the WebSocket callback fix). Verification: grep the diff for every `AsyncTask(ENamedThreads::GameThread, [` call and manually confirm no raw `ws` or `this`-without-TWeakObjectPtr survives into the lambda body; stress-test with rapid connect/disconnect cycles under a debug build with the UE thread sanitizer or at minimum repeated manual reconnect spam.

---

### Pitfall 2: AsyncTask marshaling breaks WebSocket message ordering or introduces new deadlocks against uWebSockets' own single-threaded loop

**What goes wrong:**
uWebSockets is single-threaded per event loop — a socket created on the uWS thread must only be written back to via `Loop::defer()`, which posts a callback *back onto the uWS thread*. If the fix marshals *inbound* callbacks (`onData`/`onOpen`/`onClose`) to the game thread but the *outbound* path (writing responses, pushing subscription updates via `res->write()`/`ws->send()`) is left calling uWS socket methods directly from the game thread, that's a second, symmetric threading bug: game-thread code touching a uWS socket that only the uWS thread should touch. This can produce corrupted frames, crashes in uWS's internals, or an effective deadlock if the game thread blocks waiting for a response from the uWS thread while the uWS thread is itself waiting on the game thread's `AsyncTask` queue to drain (mutual wait with no forward progress). Additionally, moving processing off the low-latency uWS thread onto the (potentially busier, frame-rate-gated) game thread changes the existing latency/ordering assumptions of the push-data loop and subscription flow — messages that used to be handled immediately on the network thread now queue behind the game thread's frame budget, and if two `AsyncTask`s for the same client race (e.g., a `subscribe` message and a `close` event both queued), they must execute in the order they were fired, or a client can be re-added to `EndpointSubscribers` after its `close` handler already cleaned it up.

**Why it happens:**
uWebSockets' own documentation is explicit that the *only* thread-safe function is `Loop::defer()` — everything else on a given socket must run on the loop's own thread. When retrofitting thread safety piecemeal, it's common to fix the read side (`AsyncTask` to game thread for `EndpointSubscribers` mutation) while leaving the write side (pushing data back to the client) untouched, because the write side "already worked" before the fix and isn't the reported bug. Root-causing "the flag/maps aren't synchronized" without also auditing every place the code writes to a `uWS::WebSocket*` misses half the problem.

**How to avoid:**
- Audit every call that writes to a socket (`ws->send(...)`, `res->write(...)`, `res->end(...)`) and confirm which thread it executes on after the fix. If it's meant to run from the game thread (e.g., the 5-second push loop already runs on the game thread via a timer/tick), the write must be marshaled back onto the uWS thread via `uWS::Loop::defer()` (or the app's own loop reference), not called directly.
- Never block one thread waiting synchronously on a result computed by an `AsyncTask` dispatched to the other thread (game thread blocking on uWS thread, or vice versa) — this is a two-line recipe for deadlock. Structure the fix so that both directions are fire-and-forget/queue-based, not request/response.
- Preserve per-client ordering: if a single client can have multiple in-flight `AsyncTask`s (subscribe, then immediately disconnect), ensure they're processed in FIFO order relative to that client — e.g., by having the game-thread side always re-check "is this client still in `ConnectedClients`" before acting on a queued subscribe, rather than trusting that queuing preserved correctness.

**Warning signs:**
- Any `ws->send(...)` or `res->write(...)`/`res->end(...)` call reachable from game-thread code (the push-data loop, or a marshaled `AsyncTask` lambda) without going through `Loop::defer()`.
- Push updates arriving out of order, duplicated, or a client receiving data after it disconnected (visible as uWS internal errors/crashes in logs, or silently corrupted frames).
- Any new `FEvent`/`FScopedEvent`/blocking wait introduced on either the game thread or the uWS thread as part of the fix — this is a deadlock smell in an AsyncTask-based design, which should be async/fire-and-forget by nature.

**Phase to address:**
Threading/AsyncTask marshaling phase. Verification: trace every write path from the push-data loop and `ProcessClientRequest`/`HandleApiRequest` response path through to the final `ws->send`/`res->end`, confirming it's on the correct thread; manually test subscribe-then-immediately-disconnect and disconnect-then-immediately-reconnect sequences with several clients concurrently.

---

### Pitfall 3: New `Pitch` field on `getPlayer` uses a different angle convention than the existing `rotation` field, silently breaking client expectations

**What goes wrong:**
The existing `rotation` field in `getActorJSON` (used by `getPlayer`'s `location` object, and ~10 other endpoint types) is **not** raw UE degrees — it takes `GetActorRotation().Yaw` (UE range -180..180, 0 = east) and remaps it to a custom 0 ≤ x < 360 range with 0 = north (`RemoteMonitoringLibrary.cpp` lines 41-46: `rotation += 450; rotation = fmod(rotation, 360);`). If the new camera/look `Pitch` field is added as the raw, unmodified `ControlRotation.Pitch` (UE native range, roughly -90..90, positive/negative sign conventions specific to UE's coordinate system) without documenting that it uses a *different* convention than the sibling `rotation` field in the same JSON object, external tools/dashboards that assume "all rotation-ish fields in FRM use the same 0-360-north-relative convention" will misinterpret it — e.g., treating `-45` as "meaningless" or trying to `fmod(pitch, 360)` and getting nonsense.

**Why it happens:**
The project's own key decision explicitly chose camera/look pitch (control rotation) over actor body pitch precisely because it's the "meaningful" value — but nothing in that decision addresses *units and sign*, and the existing sibling field already set a precedent of transforming raw UE degrees into a bespoke convention. Adding a second angle field with a different, undocumented convention inside the same `location`-adjacent object is an easy inconsistency to introduce because pitch was never touched anywhere in the codebase before (per PROJECT.md: "Pitch and Roll are never read from `FRotator` anywhere in the codebase").

**How to avoid:**
- Decide and document explicitly whether `Pitch` is raw signed UE degrees (-90..90-ish, clamped) or transformed to match the existing convention family, and state this in the field's inline comment/docs, not just in code.
- Do not silently clamp or wrap pitch the way yaw is wrapped (`fmod(..., 360)`) — pitch is not a full rotation; clamping to UE's native ~[-89.99, 89.99] gimbal-limited range (or whatever SML/FGCharacterPlayer's control rotation actually returns) is the correct treatment, and applying yaw-style modulo math to pitch produces wrong values for negative inputs.
- Add the new field as a sibling to the existing `location.rotation` (e.g., `location.pitch` or a top-level `LookPitch`), not by repurposing or overloading the existing `rotation` field — this keeps it additive per the JSON backward-compatibility rule below.

**Warning signs:**
- Pitch values that "wrap" (e.g., jump from 89 to -180) instead of clamping near vertical look angles — a sign a modulo/wrap operation was copy-pasted from the yaw normalization code.
- No inline comment near the new field explaining the sign/range convention, mirroring the comment that already exists for `rotation` (lines 41-43 of `RemoteMonitoringLibrary.cpp`).
- Web UI (`www/`) or any bundled client rendering the new pitch value incorrectly (upside-down camera indicator, or a value that never changes) during manual verification.

**Phase to address:**
`getPlayer` pitch-field phase. Verification: manually look straight up and straight down in-game while polling `getPlayer`, confirm the returned value changes smoothly and doesn't wrap/discontinue near the extremes, and confirm the field is documented with its exact range/sign in the endpoint's inline comments or docs.

---

### Pitfall 4: New JSON field breaks existing clients because it's added as required, replaces a field, or clients choke on an unrecognized key

**What goes wrong:**
FRM already has external consumers beyond the bundled web UI — "Arduino integrations, custom dashboards" per PROJECT.md. Two classes of compatibility break are common when adding a field to an established endpoint like `getPlayer`: (1) a naive client-side parser (especially on constrained hardware like Arduino/ESP32 JSON parsers, or statically-typed dashboard clients) that deserializes into a fixed struct and either crashes or silently drops the whole message on an unexpected key, and (2) the *server* side accidentally omitting the new field under some condition (e.g., pitch is only present when a valid controller exists) — which is fine for forward-compatible clients that treat fields as optional, but breaks any client that assumes the field is *always* present once it starts appearing in some responses.

**Why it happens:**
Small, resource-constrained JSON parsers (common on Arduino-class integrations this project explicitly targets) are frequently written to expect an exact, fixed schema rather than tolerating unknown/missing keys, because that's simpler to write in embedded C++. Server-side, it's tempting to only emit a field "when there's data" (e.g., skip `Pitch` for a fully-offline player with no valid controller) without realizing that inconsistent presence is itself a compatibility hazard for naive clients.

**How to avoid:**
- Add the pitch field, don't rename or repurpose any existing key.
- Emit the field with a defined, consistent value (e.g., `0` or `null`) even when a real camera pitch can't be computed (offline player, missing controller), rather than omitting the key entirely — consistent presence is safer for simple/embedded JSON consumers than conditional presence.
- Do not change the type or semantics of any existing field (`rotation`, `Name`, `Online`, etc.) while making this change — additive only.

**Warning signs:**
- Any code path where the new field is added to the JSON object conditionally (`if (bHasValidController) JPlayer->Values.Add("Pitch", ...)`), meaning the key sometimes exists and sometimes doesn't in the same endpoint's responses.
- Community bug reports of "getPlayer endpoint stopped working" or "field missing" after this milestone ships, from integrations using strict/fixed-schema parsers.

**Phase to address:**
`getPlayer` pitch-field phase. Verification: call `getPlayer` for an online player, an offline (disconnected) player, and (if reachable) a player with no valid camera/controller, and confirm the `Pitch` key is present with a sane default in all three cases.

---

### Pitfall 5: Reading player data through a stale/invalid pointer after disconnect (the "player just left" race)

**What goes wrong:**
`getPlayer` (`PlayerLibrary.cpp`) finds player actors via `GetAllActorsOfClass(..., AFGCharacterPlayer::StaticClass(), ...)` and then does `Cast<AFGCharacterPlayer>(Player)` **without a null check** (line 18) before immediately calling `PlayerCharacter->GetInventory()->GetInventoryStacks(...)`, `PlayerCharacter->GetHealthComponent()->GetCurrentHealth()`, etc. Two disconnect-related races compound this: (a) between `GetAllActorsOfClass` returning the actor list and the loop body executing, a player could disconnect and the engine could tear down associated components (inventory/health component becoming null or pending-kill) mid-request, especially since these calls all happen on whichever thread `ProcessClientRequest` runs on relative to the game thread; (b) `GetPlayerName` already has a documented workaround (`GetCachedPlayerName()` fallback, `RemoteMonitoringLibrary.cpp` line 654) precisely because `Character->GetPlayerState()` can be null after logout — but nothing else in `getPlayer` has an equivalent fallback, so `GetInventory()` or `GetHealthComponent()` returning null on the very next line after a disconnect crashes the whole endpoint (and potentially the whole push cycle, since this executes inside the same request-handling context as other subscribers' data).

**Why it happens:**
Satisfactory/SML player character actors persist in the world after logout (so buildings/inventory owned by that player still exist) — but the actor's *composed state* (which components remain populated, whether `PlayerState`/controller links stay valid) is not guaranteed intact across the disconnect event. The prior TODO in this exact code ("Find way to get player's name when they are offline") shows this fragility was already known for one field but never audited for the others in the same function.

**How to avoid:**
- Add a null check immediately after `Cast<AFGCharacterPlayer>(Player)` and `continue`/skip that entry if the cast fails, rather than assuming `GetAllActorsOfClass` with `AFGCharacterPlayer::StaticClass()` guarantees a successful cast (defensive even though it should always succeed by construction — cheap insurance against future engine/SML changes).
- Null-check the return of `GetInventory()`, `GetHealthComponent()`, and any other component getter before dereferencing, providing safe defaults (empty inventory array, `0` HP, `Dead: true` or similar) rather than crashing.
- Treat `PlayerCharacter->IsPlayerOnline()` as the signal to branch: for offline players, skip fields that require a live controller/session (this dovetails with the Pitch field, which also can't be computed without a valid controller) and use the cached name path that already exists.
- Do not rely on `fgcheck()` (asserts/crashes in Shipping-adjacent builds per SML convention) for anything that can legitimately be null due to a disconnect — reserve `fgcheck` for true invariant violations, not "player left mid-request," which is an expected runtime condition on a multiplayer dedicated server.

**Warning signs:**
- Any `Cast<...>` in `PlayerLibrary.cpp` (or similar endpoint files) immediately followed by a `->` dereference with no intervening null check.
- Server crash logs correlating with a player disconnecting while the 5-second push loop or an active `getPlayer` WebSocket subscription is in flight.
- `fgcheck(ModSubsystem)` or similar hard-assert calls on any pointer whose nullness is a normal consequence of a player leaving, not a programming error.

**Phase to address:**
Player Library null-safety hardening phase. Verification: manually disconnect a player while another client has an active `getPlayer` subscription (and/or is polling the REST endpoint in a tight loop), confirm no crash and a sane JSON response (with `Online: false` and cached name) is returned instead.

---

### Pitfall 6: Non-`.uasset` folders (Icons, www) silently excluded from the packaged dedicated-server plugin build

**What goes wrong:**
`Config/FilterPlugin.ini` in this repo currently contains **no active entries** — only the template's comment block. `Icons/` and `www/` are top-level folders outside `/Content`, referenced at runtime via a hardcoded `FPaths::ProjectModsDir() + "GameFeatures/FicsitRemoteMonitoring/" + "Icons"` / `"www"` path (`FicsitRemoteMonitoring.cpp` lines 209-219). This runtime path resolution is *correct* and identical in editor and packaged builds — the bug is upstream of that, in packaging: Unreal's `RunUAT ... PackagePlugin` step (used in this project's own CI, `.github/workflows/build.yml`) only stages `/Content` plus whatever `FilterPlugin.ini` explicitly whitelists. Because `Icons/` and `www/` aren't listed, they never make it into `Saved/ArchivedPlugins/.../FicsitRemoteMonitoring.zip`, so the zips shipped in GitHub Releases (`Windows`, `WindowsServer`, `LinuxServer` archives) are missing both folders even though they exist in the source repo and "work" for anyone building/running directly from source (which is exactly why this bug historically only shows up for end users installing a released dedicated-server build, matching the documented workaround in CONCERNS.md: "Manually copy Icons folder after running locally").

**Why it happens:**
UE plugin packaging treats anything outside `/Content` as "not part of the plugin" by default unless the developer explicitly opts folders into staging via `FilterPlugin.ini`. This is easy to miss because the editor and any locally-built/run configuration never goes through the packaging/staging step at all — the files are just read straight off disk from the source tree, so the bug is invisible until someone installs a *released* build.

**How to avoid:**
- Add explicit entries to `Config/FilterPlugin.ini` for both folders, e.g. `/Icons/...` and `/www/...`, so `RunUAT PackagePlugin` stages them into the archive.
- After making this change, verify by inspecting the actual CI-produced zip (or running the packaging step locally) and confirming `Icons/` and `www/` are present in the extracted output — do not just verify the change compiles, since this bug is invisible in editor/dev builds by construction.
- Consider whether `www/` truly needs `DirectoriesToAlwaysStageAsUFS` treatment (loose files served directly off disk, as this project already does via `FPaths::FileExists`/custom HTTP handlers) versus pak-file inclusion — since `HandleGetRequest` reads these as raw files from disk at runtime (not via UE's asset/pak system), they must remain as loose, unencrypted files in the shipped archive, which `FilterPlugin.ini` staging does support.

**Warning signs:**
- CI packaging step succeeds with no errors (it will — missing loose files aren't a build error, just a staging omission) while the resulting archive is silently smaller/missing folders.
- Any user report of broken icons or a blank/404 web UI specifically on a server built from a downloaded release zip, but not reproducible when building from source.
- `Config/FilterPlugin.ini` containing only the default template comments with no real `[FilterPlugin]` entries (this is the current state of this repo as of this research).

**Phase to address:**
Icon/asset packaging fix phase. Verification: run (or trigger) the actual `PackagePlugin` CI step, extract the produced zip, and confirm `Icons/` and `www/` are present with their expected contents — do not consider this pitfall closed based on editor testing alone.

---

### Pitfall 7: "Fallback error page" implemented with an editor-only or dev-machine-only file path

**What goes wrong:**
When adding a fallback page for missing/unreadable web UI files (`HandleGetRequest`/the `www` serving path around `FicsitRemoteMonitoring.cpp` lines 375-390), a common mistake is embedding the fallback HTML as a file read from a path that only resolves correctly relative to the editor's working directory or the source tree (e.g., a path built with `FPaths::ProjectDir()` assumptions that don't match the dedicated-server layout, or a fallback file placed under `/Content` that then needs its own cook/staging consideration, or under a loose folder that hits the exact same `FilterPlugin.ini` omission as Pitfall 6). The result: the "fallback for missing files" feature itself silently fails to load specifically in the scenario it exists to handle (packaged dedicated server, `www/` folder absent) — because the fallback's own asset has the same packaging gap as the thing it's meant to cover for.

**Why it happens:**
It's natural to reach for "just read another file from disk" to implement a fallback, but that inherits every packaging/path pitfall the primary feature already has (Pitfalls 6). It's also easy to test only in-editor, where all loose files are trivially present regardless of `FilterPlugin.ini`.

**How to avoid:**
- Prefer an inline C++ string literal (embedded HTML) for the fallback error page over a separate file on disk — this sidesteps packaging/path issues entirely and guarantees the fallback always renders, including in the exact failure mode (missing `www/`) it exists to cover.
- If a file-based fallback is used anyway, it must also be added to `FilterPlugin.ini` and verified against a real packaged build, not just in-editor.
- Test the fallback specifically by simulating the packaged-server failure condition: rename/remove the `www/` directory in a built (not source-tree) install and confirm the fallback still renders.

**Warning signs:**
- Fallback error page implementation that calls `FPaths::FileExists`/reads a file rather than returning a hardcoded string.
- Fallback verified only by testing in the editor with the source tree intact (i.e., never actually exercising "the `www` folder is truly gone" on a packaged build).

**Phase to address:**
Web UI fallback error page phase. Verification: on a packaged (or CI-produced) build, delete/rename the `www` folder and confirm requests to `/` or any UI path return the fallback page rather than a raw 404/connection reset.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|--------------------|-----------------|------------------|
| Marshal only the three known-racy fields (`EndpointSubscribers`, `ConnectedClients`, `bHasRunningPushDataLoop`) to the game thread, leaving outbound `ws->send`/`res->end` calls unaudited | Smaller, faster-to-review diff; directly matches the documented bug list | Leaves a second, symmetric class of threading bug (game thread touching uWS sockets directly) that will resurface as a "random" crash later, harder to diagnose because the "known" threading issue was declared fixed | Never — audit both directions of the marshal in the same phase, since they're two halves of one root cause |
| Add `Pitch` to `getPlayer` only, skip the shared `getActorJSON` helper (already an explicit project decision) | Limits blast radius to one endpoint; avoids redesigning rotation semantics for vehicles/drones | Two parallel, slightly different "angle information" code paths now exist (`getActorJSON`'s yaw normalization vs. `getPlayer`'s raw/clamped pitch) that future contributors must learn separately | Acceptable for this milestone per PROJECT.md's own scoping decision — but should be revisited explicitly (not silently) if/when pitch is later wanted for other actor types |
| Fix "player name missing offline" by caching only the name field | Directly resolves the reported bug with minimal surface area | Other fields in `getPlayer` (inventory, HP, location) remain equally fragile for offline players but look "handled" because the most visible symptom (blank name) is gone | Acceptable only if paired with the null-safety hardening pitfall (Pitfall 5) in the same milestone, which this milestone's scope does include |
| Add JSON input validation only to `ProcessClientRequest`'s top-level dispatch, not to each endpoint's own field access | Centralizes the fix, matches the documented gap in CONCERNS.md | Endpoint-specific malformed input (e.g., a `getPlayer` request with unexpected query params) can still reach endpoint code with no validation if that endpoint reads request fields directly | Acceptable for this milestone since it directly targets the documented "no input validation" gap; deeper per-endpoint validation is legitimately a larger, separate effort |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|------------------|--------------------|
| uWebSockets (vendored ThirdParty) | Calling any uWS socket/response method from a thread other than the one that created it, including "just this once" from a marshaled game-thread lambda | Route all cross-thread socket writes through `uWS::Loop::defer()`; treat the uWS loop as owning its sockets exclusively |
| SML / `AFGCharacterPlayer` | Assuming `GetPlayerState()`, `GetController()`, or component getters are non-null just because the actor itself passed `GetAllActorsOfClass` | Null-check every getter downstream of a disconnect-sensitive actor; use `IsPlayerOnline()` as the branch point before accessing session-dependent data |
| UE plugin packaging (RunUAT `PackagePlugin`) | Assuming any file present in the plugin's source folder ships in the packaged/distributed archive | Explicitly whitelist non-`/Content` folders in `Config/FilterPlugin.ini`; verify against the actual packaged zip, not the editor |
| Existing/external FRM clients (web UI, Arduino, dashboards) | Treating a JSON field as always-present once introduced, or writing a fixed-schema parser that chokes on unknown keys | Emit new fields with a consistent default even when data is unavailable; never repurpose or remove existing field names/types |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|-----------------|
| Marshaling every single uWS callback (`onData`/`onOpen`/`onClose`) to the game thread as a discrete `AsyncTask`, including high-frequency subscribe/unsubscribe churn | Game thread frame-time spikes correlating with WebSocket client churn (many connect/disconnects in a short window) | Batch or coalesce marshaled work where possible (e.g., process a burst of pending subscription changes once per game-thread tick instead of one `AsyncTask` per message); keep the marshal minimal (just the shared-state mutation, not the whole message-processing pipeline) | Becomes visible once concurrent client count or message rate is high enough that per-message `AsyncTask` scheduling overhead competes with the existing 5-second push loop's own actor-query cost (already flagged as a bottleneck in CONCERNS.md) |
| Null-safety hardening added as scattered per-line checks inside already-expensive `GetAllActorsOfClass` loops | No new symptom by itself, but stacks on top of the existing documented "expensive actor queries on every request" bottleneck | Keep null checks cheap (pointer comparisons only); don't introduce additional per-actor engine queries while hardening — this phase should not regress the known scaling limit already documented in CONCERNS.md | Same threshold as the existing scaling limit: large factories / many actors per push cycle |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Treating JSON input validation as "validate the endpoint name only" | Malformed `RequestData`/nested fields still reach endpoint code unvalidated, matching the documented gap ("Validate RequestData structure" in CONCERNS.md) | Validate structure (expected keys/types) before dispatch, not just that the endpoint name exists in the registry, per this milestone's own stated scope |
| Fallback error page echoing raw request/path data into the HTML response without escaping | Reflected content in an error page is a classic XSS vector if the fallback ever includes user-controlled input (e.g., the requested path) | Keep the fallback page static/generic, or HTML-escape any dynamic content (e.g., requested path) before embedding it |

## "Looks Done But Isn't" Checklist

- [ ] **AsyncTask marshaling:** Often "done" for the read/mutation side but not audited for the write side (`ws->send`/`res->end` calls) — verify every outbound socket write's thread context, not just the three flagged shared-state fields.
- [ ] **`getPlayer` Pitch field:** Often "done" once it compiles and returns a number — verify the field's presence is consistent (not conditional), its range/sign convention is documented, and it doesn't wrap at ±90 the way yaw wraps at 360.
- [ ] **Player null-safety hardening:** Often "done" for the specific crash that was reported (e.g., name-when-offline) — verify every other getter in the same function (`GetInventory()`, `GetHealthComponent()`) that's equally reachable via the same disconnect race.
- [ ] **Icon/asset packaging fix:** Often "done" once it works in the editor — verify against an actual packaged/CI-built archive, since the editor never exercises `FilterPlugin.ini` staging at all.
- [ ] **Fallback error page:** Often "done" when tested with the `www` folder present — verify it still renders when `www` is genuinely absent on a packaged build, not just simulated via a 404 in-editor.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|-----------------|------------------|
| Dangling pointer capture in AsyncTask lambda (Pitfall 1) | MEDIUM | Audit every `AsyncTask(ENamedThreads::GameThread, ...)` call site added in this phase; replace raw captures with `TWeakObjectPtr`/re-validated lookups; add repro test via rapid connect/disconnect scripting |
| Broken message ordering / deadlock from partial marshal (Pitfall 2) | HIGH | Requires re-tracing the full request/response and push-update data flow end-to-end across both threads; likely needs a small design note documenting which thread owns which data before re-fixing |
| Inconsistent angle convention for Pitch (Pitfall 3) | LOW (if caught before release) / MEDIUM (if already shipped, since it's now a public API contract) | If unshipped: fix the convention and document it. If shipped: this becomes a breaking change requiring a new field name or a documented version bump, since changing the meaning of an existing field silently is exactly the compatibility mistake this phase should avoid |
| Missing null checks in `getPlayer` (Pitfall 5) | LOW | Add guard clauses; no architectural change needed, purely additive defensive code |
| Icons/www missing from packaged build (Pitfall 6) | LOW | One-line `FilterPlugin.ini` addition; re-run packaging CI to confirm |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|--------------------|----------------|
| Dangling pointer capture in AsyncTask marshaling | Threading/AsyncTask marshaling phase | Diff review for raw captures; stress test rapid connect/disconnect with multiple clients |
| Broken ordering/deadlock from partial (read-only) marshal | Threading/AsyncTask marshaling phase | Trace all outbound socket writes for correct thread; test subscribe-then-disconnect race manually |
| Pitch field angle-convention inconsistency | `getPlayer` pitch-field phase | Manual look-up/look-down test while polling `getPlayer`; confirm documented range/sign, no wraparound |
| New field breaks strict/embedded JSON clients | `getPlayer` pitch-field phase | Verify field always present with sane default across online/offline/no-controller cases |
| Stale pointer access on player disconnect | Player Library null-safety hardening phase | Disconnect a player mid-subscription/mid-poll; confirm no crash, sane `Online: false` response |
| Icons/www excluded from packaged dedicated-server build | Icon/asset packaging fix phase | Extract actual CI-built package zip; confirm folders present, not just editor testing |
| Fallback page inherits the same packaging gap it's meant to cover | Web UI fallback error page phase | Remove `www` folder from a packaged (not source-tree) build; confirm fallback still renders |
| JSON input validation limited to endpoint-name check only | JSON input validation phase | Send malformed/missing-field `RequestData` payloads and confirm graceful, structured error responses instead of crashes or silent failures |

## Sources

- [How to execute code on game thread, using AsyncTask or something like that? - Epic Developer Community Forums](https://forums.unrealengine.com/t/how-to-execute-code-on-game-thread-using-asynctask-or-something-like-that/381762)
- [Creating UObjects From Async Threads | voithos.io](https://voithos.io/articles/creating-uobjects-from-async-threads/)
- [Long Running Async Lambdas, lock-free (UE4) - GitHub Gist](https://gist.github.com/getnamo/c9ca2095d449381bdeaa)
- [Subscription and Publish in a multi-threaded ws server - uNetworking/uWebSockets Discussion #1050](https://github.com/uNetworking/uWebSockets/discussions/1050)
- [multithread safe uWS::Loop::defaultLoop() · Issue #844 · uNetworking/uWebSockets](https://github.com/uNetworking/uWebSockets/issues/844)
- [uWebSockets misc/READMORE.md](https://github.com/uNetworking/uWebSockets/blob/master/misc/READMORE.md)
- [PlayerState is pending kill in event OnLogout of GameMode - Epic Developer Community Forums](https://forums.unrealengine.com/t/playerstate-is-pending-kill-in-event-onlogout-of-gamemode/377097)
- [Character and Pawn is null on logout? - Epic Developer Community Forums](https://forums.unrealengine.com/t/character-and-pawn-is-null-on-logout/1614448)
- [What happens when Player exits a multiplayer game - The Knights of U](https://theknightsofu.com/what-happens-when-player-exits-a-multiplayer-game/)
- [How To Package Extra NonUASSET Files With Your Game - UE Wiki](https://michaeljcole.github.io/wiki.unrealengine.com/How_To_Package_Extra_NonUASSET_Files_With_Your_Game/)
- [Additional Non-Asset Directories to Package vs to Copy - Epic Developer Community Forums](https://forums.unrealengine.com/t/additional-non-asset-directories-to-package-vs-to-copy/2413714)
- [restful-api-guidelines/chapters/compatibility.adoc - zalando](https://github.com/zalando/restful-api-guidelines/blob/main/chapters/compatibility.adoc)
- [API Versioning & Backward Compatibility: Best Practices - Zuplo](https://zuplo.com/learning-center/api-versioning-backward-compatibility-best-practices)
- Direct codebase inspection (HIGH confidence, this repo at commit `453ad8d`): `Source/FicsitRemoteMonitoring/Private/FicsitRemoteMonitoring.cpp`, `Source/FicsitRemoteMonitoring/Private/Endpoints/World/PlayerLibrary.cpp`, `Source/FicsitRemoteMonitoring/Private/RemoteMonitoringLibrary.cpp`, `Config/FilterPlugin.ini`, `.github/workflows/build.yml`, `.planning/codebase/CONCERNS.md`, `.planning/codebase/TESTING.md`

---
*Pitfalls research for: UE5 Satisfactory mod remote-monitoring API — thread-safety retrofit, JSON schema evolution, player-disconnect handling, dedicated-server packaging*
*Researched: 2026-07-15*
