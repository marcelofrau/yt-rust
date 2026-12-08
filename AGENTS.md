# AGENTS.md

Guidance for coding agents working in this repository.

## Project

`yt-rust` is a native desktop YouTube client written in Rust (edition 2024).
UI is `egui` / `eframe` with the OpenGL (`glow`) renderer. Playback uses
`libmpv`. Google sign-in and PO Token minting use embedded WebView2
(`wry` + `tao`). Windows is the primary platform; Linux is experimental and
macOS builds are produced in CI.

This checkout is a fork:

- `origin` - `git@github.com:marcelofrau/yt-rust.git`
- `upstream` - `https://github.com/Genesfi/yt-rust.git`

Keep the fork in sync with upstream before starting new work:

```powershell
git fetch upstream --prune
git merge --ff-only upstream/main   # use a normal merge if local main has diverged
```

Do not rewrite published history on `main`.

## Build and test

```powershell
cargo test --locked            # unit tests (CI runs this on Windows and Linux)
cargo check --all-targets      # type-check every target
cargo build                   # debug binary
cargo build --release         # optimized binary
```

Use `--offline` only when crates are already cached.

Runtime prerequisites:

- Windows WebView2 Runtime (pre-installed on Windows 10/11).
- `libmpv-2.dll`: downloaded by the app (Settings > Downloads & Engine) or
  placed next to the binary / in `%LOCALAPPDATA%\yt-rust\yt-rust\`.
- Optional: `ffmpeg` on `PATH` for merging high-resolution downloads.

## Architecture

| Path | Purpose |
| :--- | :--- |
| `src/main.rs` | Entry point, crash/SEH diagnostics, `eframe` Glow setup, `--login` / `--potoken` child-process dispatch |
| `src/ui/mod.rs` | `YtApp` state, multi-tab player (up to 8 tabs), shortcuts, stream health/recovery, backend event drain, OS media sync |
| `src/ui/watch.rs` | Player surface and overlays, settings submenus, heatmap, DVR seekbar, PiP, Shorts reel, comments, queue, live chat |
| `src/ui/pages.rs`, `cards.rs` | Pages (Home, Subscriptions, Trending, Channel, Playlists, History, Downloads, Settings) and reusable widgets |
| `src/innertube.rs` | InnerTube requests and JSON parsers (feeds, watch/HLS, Shorts, channels, comments, transcripts, live chat, notifications) |
| `src/backend.rs` | Tokio actor for network/disk work, prefetch caches, PO Token lifecycle, downloads, watchtime reporting |
| `src/mpv.rs` | Async `libmpv-2.dll` loader, FBO renderers, filters, aspect modes, keep-awake |
| `src/proxy.rs` | Localhost range-prefetch proxy, HLS filtering, IPv4/IPv6 pinning |
| `src/potoken.rs`, `src/login.rs`, `src/auth.rs` | BotGuard PO Token minter, WebView2 sign-in, cookie/SAPISIDHASH auth |
| `src/win_shell.rs`, `src/os_media.rs` | Tray, taskbar buttons, audio device watcher, multi-monitor PiP recovery, DWM materials; SMTC media keys |
| `src/theme.rs`, `src/model.rs` | Theme/icons/fonts and shared data models |
| `docs/` | Design notes (e.g. `potoken-botguard.md`) |

## Conventions

- **No Unicode emojis in app UI.** Use bundled Lucide glyphs
  (`theme::icon::*`) or vector painters in `src/theme.rs`, centered with
  `theme::draw_icon_centered`.
- **Keep the UI thread non-blocking.** HTTP, `yt-dlp`, and disk I/O belong in
  `src/backend.rs` or background Tokio tasks that send `Response` variants and
  call `wake()`.
- **Reuse helpers** from `src/theme.rs`, `src/ui/cards.rs`, and
  `src/innertube.rs` instead of duplicating widgets or JSON walkers.
- **Tests:** add unit tests for new parsers, range logic, or pure state
  helpers. Keep `cargo test --locked` passing and introduce no new compiler
  warnings.
- **Commits:** use area-prefixed messages, not generic `feat:` / `fix:`:
  `Playback:`, `Video:`, `Shorts:`, `Memory:`, `UI:`, `Feed:`, `Search:`,
  `Channel:`, `Auth:`, `Docs:`. Combine two related areas as
  `Playback & Shorts:`.
- **Pull requests:** one PR = one focused change. Branch names follow the area
  (`playback/...`, `shorts/...`, `ui/...`, `docs/...`). UI changes include a
  before/after screenshot.

## References

- `README.md` - feature overview and architecture table.
- `CONTRIBUTING.md` - setup, conventions, PR checklist.
- `ROADMAP.md` - planned phases and scoped work.
- `docs/wasm/README.md` - WebAssembly port plan, task checklist, ADRs and handoff protocol.
  Before working on the wasm port, read that file and the latest handoff in
  `docs/wasm/handoffs/`.
