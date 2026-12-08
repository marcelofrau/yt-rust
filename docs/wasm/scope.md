# Scope

## Goal

Ship a browser build of yt-rust that browses YouTube through a configurable Piped or
Invidious instance, plays video with the browser media stack, and installs as a PWA on
Android. No companion process, no sideload.

## Targets

| Target | Priority | Notes |
| :--- | :--- | :--- |
| Chrome / Edge on Android | Required | Primary target. PWA install. Touch layout. |
| Chrome / Edge on desktop | Required | Main development target |
| Firefox on desktop | Should have | Verify in M0, fix before M6 |
| Safari (macOS/iOS) | Best effort | Not a gate. Note limitations if it fails |

## MVP - must have

- Home feed, search, channel page, watch page, comments and transcript (when the instance
  provides it).
- Playback with play/pause, seek, volume and fullscreen via browser media controls.
- SponsorBlock skip, Return YouTube Dislike and DeArrow toggles, if CORS allows.
- Instance configuration with fallback to another instance on failure.
- Subset of settings persisted in `localStorage`.
- Responsive layout usable on a phone.
- Anonymous use. No Google sign-in.

## Out of MVP

| Feature | Reason |
| :--- | :--- |
| Google sign-in, subscriptions, history sync, likes, private playlists | Requires Google cookies or OAuth. Planned only as optional M7. |
| Downloads | No `yt-dlp`/`ffmpeg` in the browser. Only muxed stream blobs would be possible. |
| Multi-tab player | Browser tabs already do this. Revisit after MVP. |
| Native PiP, tray, SMTC, Windows shell effects | Platform-specific, meaningless in the browser. Browser PiP may be added later. |
| PO Token minting, WebView2 login, local stream proxy | Server-side concerns now handled by the instance. |
| Audio visualizer | Possible with WebAudio later. Not MVP. |
| Live chat | Depends on what the instance exposes. TBD in M3. |

## Feature matrix

| Area | Native today | Web MVP | Notes |
| :--- | :--- | :--- | :--- |
| Home / Trending | Yes | Yes | Instance endpoint |
| Search + filters | Yes | Partially | Filter set depends on instance |
| Channel pages | Yes | Yes | Tabs and continuations may differ |
| Watch metadata | Yes | Yes | Piped `streams` payload |
| Playback | libmpv | HTML media | Overlay or MSE, decided in M0 |
| Quality selection | Yes | Best effort | Whatever the instance exposes |
| Captions | Yes | Best effort | Only if instance returns caption tracks |
| Comments | Yes | Yes | Paging support depends on instance |
| Transcript | Yes | Best effort | Instance dependent |
| Shorts | Yes | Later | Playback works by ID; the reel UI is not MVP |
| Public playlists | Yes | Yes | Instance dependent |
| SponsorBlock / DeArrow / RYD | Yes | Yes, if CORS | Third-party HTTP APIs |
| Account features | Yes | No | M7 optional |
| Downloads | Yes | No | Out of scope |
| Settings | Full | Subset | Instance, quality, integrations, theme |

## MVP acceptance criteria

- [ ] On Chrome Android, the PWA installs and opens without the native app.
- [ ] Home, search, channel and watch pages render real data from a configured instance.
- [ ] A video plays, pauses, seeks and changes volume on Android and desktop.
- [ ] SponsorBlock segments are fetched and skipped; RYD and DeArrow render when enabled.
- [ ] The user can change the instance and recover from a dead instance.
- [ ] No Google login is required for any MVP flow.
- [ ] `cargo test --locked` still passes for the native app.

## Assumptions to verify in M0

- The Piped/Invidious API and media proxy send permissive CORS headers.
- `eframe` runs with the `glow`/WebGL2 renderer on Chrome Android.
- SponsorBlock, RYD and DeArrow APIs allow browser fetches.
- `reqwest` on wasm works without the native `timeout()` configuration.
- A usable executor and channel replacement exist for the single-threaded wasm runtime.

If an assumption fails, record it in the M0 handoff and adjust the plan before M1.
