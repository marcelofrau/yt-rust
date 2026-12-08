# Tasks

Living checklist. This is the only file where task status changes. Evidence goes in the
handoff for the session that did the work.

## Status legend

| Mark | Meaning |
| :--- | :--- |
| `[ ]` | Todo |
| `[~]` | In progress |
| `[x]` | Done, with evidence in a handoff |
| `[!]` | Blocked. Add the reason in the handoff |
| `[-]` | Dropped. Never delete the line; add the reason |

Rules: one task, one line. Do not renumber. Do not rewrite completed sections. Mark a gate
task only after the user answers.

## M0 - Technical spike

### Setup

- [ ] M0-01 Sync the fork: `git fetch upstream --prune`, confirm `main` state.
- [ ] M0-02 Read `docs/wasm/` plan and confirm scope with the user if anything is unclear.
- [ ] M0-03 `rustup target add wasm32-unknown-unknown`.
- [ ] M0-04 Install `trunk` (or `wasm-bindgen-cli` if trunk fails).
- [ ] M0-05 Create the spike crate and minimal `index.html` + canvas.

### eframe

- [ ] M0-06 Build a minimal `eframe` WebRunner app.
- [ ] M0-07 Render it on desktop Chrome. Record renderer and console output.
- [ ] M0-08 Render it on Chrome Android. Record touch input behavior.
- [ ] M0-09 Record wasm size and startup time of the spike.

### Network

- [ ] M0-10 Pick 2-3 Piped and 2 Invidious instances. Record base URLs.
- [ ] M0-11 Fetch one metadata endpoint from wasm with `reqwest`. Record CORS headers.
- [ ] M0-12 Test search, channel, comments and suggestions endpoints.
- [ ] M0-13 Test SponsorBlock, RYD and DeArrow CORS.
- [ ] M0-14 Test thumbnail fetch into an egui texture.
- [ ] M0-15 Record which endpoints require auth or special headers.

### Playback

- [ ] M0-16 Fetch a `/streams` payload and list available audio/video URLs.
- [ ] M0-17 Play a proxied stream in `<video>` and `<audio>`.
- [ ] M0-18 Verify seek and Range requests.
- [ ] M0-19 Record whether streams are muxed or separate DASH tracks.

### Runtime

- [ ] M0-20 Test a current-thread executor or `wasm-bindgen-futures::spawn_local`.
- [ ] M0-21 Test `crossbeam-channel` on wasm. Record the fallback if it fails.
- [ ] M0-22 Test `reqwest` without native `timeout()` configuration.

### Close

- [ ] M0-23 Write `handoffs/0002-m0-spike-results.md` with the evidence table.
- [ ] M0-24 Update the M0 rows here and the M0 status in `plan.md`.
- [ ] M0-25 GATE: ask the user for go/no-go on the Piped route.

## M1 - Workspace split

- [ ] M1-01 Create the workspace and `crates/yt-core`.
- [ ] M1-02 Move `model.rs` to `yt-core`. Keep the native re-export.
- [ ] M1-03 Move `sponsorblock.rs` to `yt-core`.
- [ ] M1-04 Move other leaf modules only if they are already platform-neutral.
- [ ] M1-05 `cargo test --locked` passes.
- [ ] M1-06 `cargo check --all-targets` passes with no new warnings.
- [ ] M1-07 `cargo check -p yt-core --target wasm32-unknown-unknown` passes.
- [ ] M1-08 Native smoke test: launch and play one video.
- [ ] M1-09 Write the handoff and update status.
- [ ] M1-10 GATE: user approval.

## M2 - Abstractions

- [ ] M2-01 Draft `VideoSource`, `Player` and `Storage` interfaces.
- [ ] M2-02 Write and accept ADR-003 with the final shape.
- [ ] M2-03 Create the `yt-web` crate skeleton with WebRunner.
- [ ] M2-04 Implement the native `Player` adapter over mpv.
- [ ] M2-05 Implement the native `Storage` adapter.
- [ ] M2-06 Add the web stub source and stub storage.
- [ ] M2-07 Gate `win_shell`, `os_media` and process modules for wasm.
- [ ] M2-08 `cargo check --target wasm32-unknown-unknown -p yt-web` passes.
- [ ] M2-09 `cargo test --locked` passes.
- [ ] M2-10 Render the empty shell in the browser.
- [ ] M2-11 Write the handoff and update status.
- [ ] M2-12 GATE: user approval.

## M3 - Web data source

- [ ] M3-01 Implement the Piped HTTP client.
- [ ] M3-02 Implement the Invidious HTTP client as an alternative.
- [ ] M3-03 Define DTOs and map them to `model`.
- [ ] M3-04 Implement instance configuration, health check and fallback.
- [ ] M3-05 Wire Home feed.
- [ ] M3-06 Wire search.
- [ ] M3-07 Wire channel page.
- [ ] M3-08 Wire watch metadata.
- [ ] M3-09 Wire comments and transcript.
- [ ] M3-10 Wire SponsorBlock, RYD and DeArrow.
- [ ] M3-11 Wire thumbnail loading.
- [ ] M3-12 Add recorded fixtures and unit tests for the mapping.
- [ ] M3-13 Add error UI with retry and instance switch.
- [ ] M3-14 Write the handoff and update status.
- [ ] M3-15 GATE: user approval.

## M4 - Web UI and player

- [ ] M4-01 Wire the existing pages to the web source.
- [ ] M4-02 Implement the browser player adapter.
- [ ] M4-03 Play, pause, seek, volume and fullscreen.
- [ ] M4-04 Implement SponsorBlock skipping in the adapter.
- [ ] M4-05 Wire comments and transcript panels.
- [ ] M4-06 Wire navigation between all MVP pages.
- [ ] M4-07 Audit the wasm build for native-only modules.
- [ ] M4-08 Test the full flow on Android Chrome.
- [ ] M4-09 Test the full flow on desktop Chrome.
- [ ] M4-10 Write the handoff and update status.
- [ ] M4-11 GATE: user approval after the demo.

## M5 - PWA, persistence and mobile layout

- [ ] M5-01 Add the PWA manifest and icons.
- [ ] M5-02 Add a service worker if needed for installability.
- [ ] M5-03 Persist settings, instance and local history in `localStorage`.
- [ ] M5-04 Build the responsive layout pass.
- [ ] M5-05 Fix touch targets and gestures.
- [ ] M5-06 Measure cold start and navigation on a mid-range Android device.
- [ ] M5-07 Test install and relaunch as a PWA.
- [ ] M5-08 Write the handoff and update status.
- [ ] M5-09 GATE: user approval.

## M6 - Hardening and MVP release

- [ ] M6-01 Audit the feature matrix against `scope.md`.
- [ ] M6-02 Test offline, dead instance and HTTP 429 paths.
- [ ] M6-03 Measure and reduce wasm size (`wasm-opt`, strip, profile).
- [ ] M6-04 Run native `cargo test --locked` and `cargo check --all-targets`.
- [ ] M6-05 Update all docs with what changed during implementation.
- [ ] M6-06 Walk the MVP acceptance checklist with the user.
- [ ] M6-07 Write the closing handoff with known limitations.
- [ ] M6-08 GATE: user approves the MVP.

## M7 - Optional Google OAuth

Not committed. Do not start without an explicit request from the user.
