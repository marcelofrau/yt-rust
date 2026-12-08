# Architecture

Status: proposed. M0 validates the uncertain parts. Accepted decisions live in
[decisions.md](decisions.md).

## Constraints

| Constraint | Consequence |
| :--- | :--- |
| `wasm32-unknown-unknown`, single thread | No tokio multi-thread runtime. Use `spawn_local` or a current-thread executor. |
| No raw TCP sockets | The local `StreamProxy` cannot exist in the browser. Use the instance media proxy. |
| No dynamic libraries | `libmpv-2.dll` cannot load. Use an HTML media element or MSE. |
| No process spawning | No `yt-dlp`, `ffmpeg`, WebView2 child, or `--login`/`--potoken` child. |
| Browser CORS | `youtubei` and `googlevideo` cannot be called directly. The instance is the middle tier. |
| Browser storage | `localStorage` instead of `directories` and `keyring`. |
| No Google cookies | Anonymous MVP. OAuth is a later option. |

## Crate layout

```mermaid
flowchart TB
    subgraph Workspace
        Core["yt-core<br/>model, shared parsers,<br/>traits, SponsorBlock"]
        Native["yt-rust (bin)<br/>eframe + glow, mpv, proxy,<br/>login, potoken, ytdlp"]
        Web["yt-web (cdylib)<br/>eframe WebRunner,<br/>Piped source, HTML player"]
    end

    Native --> Core
    Web --> Core
    Native --> NativePlatform["Windows / Linux / macOS APIs"]
    Web --> Browser["Browser APIs: fetch, WebGL2,<br/>HTMLMediaElement, localStorage"]
    Web -.-> Instance["Piped / Invidious instance"]
```

Planned filesystem layout:

```text
Cargo.toml            # workspace + native package
src/                  # native binary, unchanged paths
crates/yt-core/       # platform-neutral library
crates/yt-web/        # wasm cdylib + index.html + PWA assets
docs/wasm/            # this plan
```

Keeping the native binary at the root avoids a risky move of ~60k lines. New crates are
additive.

## Module disposition

| Module | Native | Web MVP | Action |
| :--- | :--- | :--- | :--- |
| `model` | Yes | Yes | Move to `yt-core` in M1 |
| `sponsorblock` | Yes | Yes | Move to `yt-core` in M1. Plain HTTP + JSON |
| `theme` | Yes | Yes | Move when the web UI needs it |
| `innertube` | Yes | No | Stays native. The web source maps instance JSON to `model` |
| `backend` | Yes | No | New web backend with the same UI-facing event shape |
| `mpv` | Yes | No | Native `Player` implementation |
| `proxy` | Yes | No | Instance proxy replaces it |
| `login`, `potoken` | Yes | No | Out of MVP |
| `ytdlp` | Yes | No | Out of MVP |
| `jsc` | Yes | No | Browser JS evaluation if ever needed |
| `win_shell`, `os_media` | Yes | No | Not compiled on wasm |
| `audio_viz` | Yes | No | Possible WebAudio follow-up |
| `ui` | Yes | Yes | Compiled on both, with `cfg` gates and responsive fixes |

The exact split inside `innertube` and `backend` is decided in M2/M3. M1 only moves leaf
modules that are already platform-neutral.

## Interfaces (provisional)

The final shape is an M2 deliverable (ADR-003). The intent:

```rust
// yt-core
pub trait VideoSource {
    async fn feed(&self, request: FeedRequest) -> Result<FeedPage>;
    async fn search(&self, request: SearchRequest) -> Result<SearchPage>;
    async fn channel(&self, request: ChannelRequest) -> Result<ChannelPage>;
    async fn watch(&self, video_id: &str) -> Result<WatchData>;
    async fn comments(&self, video_id: &str, page: Option<String>) -> Result<CommentsPage>;
}

pub trait Player {
    fn load(&mut self, stream: StreamSelection);
    fn play(&mut self);
    fn pause(&mut self);
    fn seek(&mut self, seconds: f64);
    fn state(&self) -> PlaybackState;
}

pub trait Storage {
    fn get(&self, key: &str) -> Option<String>;
    fn set(&mut self, key: &str, value: &str);
}
```

Async trait support and the executor choice are validated in M0. If `async fn` in traits
adds friction on the native side, keep the existing request/response channel pattern and
put the trait boundary around the channel endpoints instead.

## Runtime and threading

- wasm has one thread. The native tokio multi-thread runtime cannot be reused as-is.
- M0 tests whether a current-thread tokio runtime compiles and runs; fallback is
  `wasm-bindgen-futures::spawn_local` plus a small channel.
- `crossbeam-channel` support on wasm is unverified. Fallbacks: `std::sync::mpsc`,
  `futures-channel` or a single-threaded queue.
- The UI must stay non-blocking. Network work runs as wasm futures and wakes egui via
  `Context::request_repaint`.

## Player strategy

Two candidates, decided in M0 (ADR-004):

1. **HTMLMediaElement overlay (preferred).** Position a `<video>`/`<audio>` element over
   the egui canvas. egui draws controls and overlays. The browser decodes, plays and
   fullscreens. YouTube DASH often has separate video and audio, so either use a muxed
   stream or keep two elements in sync.
2. **MSE.** Fetch segments and feed a `MediaSource`. More control, much more code.

Seeking, SponsorBlock skipping and quality changes must go through the chosen player
adapter, never through native mpv calls.

## Data flow

### Browse

```mermaid
sequenceDiagram
    participant U as User
    participant W as yt-web wasm
    participant P as Piped/Invidious API
    participant Y as YouTube

    U->>W: Open Home
    W->>P: GET feed / trending
    P->>Y: Extract and normalize
    Y-->>P: YouTube response
    P-->>W: JSON (CORS)
    W->>W: Map JSON to model
    W-->>U: Render egui page
```

### Watch and playback

```mermaid
sequenceDiagram
    participant U as User
    participant W as yt-web wasm
    participant P as Instance API
    participant M as HTML video/audio
    participant X as Instance media proxy
    participant Y as YouTube CDN

    U->>W: Click a video
    W->>P: GET streams/{id}
    P-->>W: Metadata + proxied stream URLs
    W->>W: Build WatchData
    W->>M: Set src and poster
    M->>X: Range requests
    X->>Y: Range requests
    Y-->>X: Media bytes
    X-->>M: Media bytes
    W->>P: GET SponsorBlock / RYD / DeArrow (parallel)
    W->>M: Seek on sponsor segment
```

## Persistence

- Namespace: `yt-rust.web.*` in `localStorage`.
- Stored: selected instance, quality preference, integration toggles and categories, theme,
  local watch history.
- Never store Google credentials or PO tokens.

## Logging and errors

- `eframe::WebLogger` routes `log` to the browser console.
- Network failures (CORS, dead instance, HTTP 429) surface in the UI with a retry and an
  instance switch. No silent empty page.

## Build and deploy

```powershell
rustup target add wasm32-unknown-unknown
cargo install trunk
trunk serve                        # dev
trunk build --release              # static assets in dist/
```

`trunk`, `wasm-bindgen` and `wasm-pack` are not installed on this machine as of the M0
kickoff. Static hosting is enough; no server runtime.

## Native preservation

- Use `cfg(target_arch = "wasm32")` or Cargo features. Never change native default
  behavior to make the web build pass.
- Run `cargo test --locked` and `cargo check --all-targets` after every milestone.
- Do not rewrite published history on `main`.
