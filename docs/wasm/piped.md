# Piped, NewPipe and Invidious

## The problem

A browser page cannot call YouTube's InnerTube endpoints directly. The browser enforces
CORS, and YouTube does not allow arbitrary origins. Cookies, PO tokens, signature
deciphering and IP-bound stream URLs add more blockers. The native app does not face
CORS, but the web build does.

## Who is who

| Name | What it is | Runs where | Role for us |
| :--- | :--- | :--- | :--- |
| **InnerTube** | YouTube's private web/API protocol, used by `src/innertube.rs` | YouTube servers | Native app only |
| **NewPipe** | Android YouTube client written in Kotlin | Android phone | Not used. It is an app, not a backend |
| **NewPipeExtractor** | JVM library that extracts YouTube data, used by NewPipe and Piped | JVM server or phone | Indirectly, through a Piped instance |
| **Piped** | YouTube frontend (Vue) plus backend API and media proxy | A server | We consume its JSON API |
| **Invidious** | Alternative YouTube frontend/backend written in Crystal | A server | Alternative API if Piped fails |
| **yt-dlp** | Native extractor/CLI | Desktop | Native app only |

Important: **NewPipe is not a backend we can embed.** It is a native Android app. Its
extractor is JVM code. Piped runs that extractor on a server and exposes an HTTP API. That
server tier is exactly what the browser can talk to.

## Why a Piped API fits the wasm build

- Plain HTTP + JSON. `reqwest` on wasm uses the browser `fetch` backend.
- The API is designed for a separate frontend origin, so it is expected to send permissive
  CORS headers. **M0 must verify this per endpoint.**
- The media proxy serves the stream with Range support, so `<video>` can seek. The proxy
  also solves the IP binding between the signed `googlevideo` URL and the requesting host.
- The instance handles PO tokens, signature deciphering and YouTube's current player
  challenges. None of that runs in our wasm.

## Costs and limits

- **Third-party dependency.** A public instance can die, rate-limit, run an old version, or
  be regionally slow.
- **Privacy.** The instance operator sees every request. We never send Google credentials,
  because the MVP has none.
- **No account.** Piped's API does not give us Google subscriptions, history or likes.
- **Extractor breakage.** When YouTube changes something, streams fail until the instance
  updates. The UI must show a clear error and allow switching instances.
- **Rate limits.** Cache responses, avoid aggressive prefetch, respect each instance's
  policy.
- **Not every endpoint has parity.** Live chat, transcripts, captions and Shorts data vary
  by instance and version.

Self-hosting Piped or Invidious is the escape hatch when public instances are too
unreliable. It is documented as an option, not part of the MVP.

## Expected API surface

Exact paths and response shapes are recorded in the M0 handoff. This table is the checklist,
not a contract.

| Need | Piped endpoint (expected) | Verified in M0 |
| :--- | :--- | :--- |
| Trending / Home | `/trending?region=...` | [ ] |
| Search | `/search?q=...&filter=...` | [ ] |
| Suggestions | `/suggestions?query=...` | [ ] |
| Channel | `/channel/{id}` | [ ] |
| Streams + metadata | `/streams/{videoId}` | [ ] |
| Comments | `/comments/{videoId}` | [ ] |
| Playlist | `/playlists/{id}` | [ ] |
| Media proxy | URLs returned by `/streams` | [ ] |

## Instance strategy

- The base URL is a setting, persisted in `localStorage`.
- Keep a small list of known-good instances with a health check and manual fallback.
- On failure (CORS, 404, 429, 5xx, dead stream), offer the next instance instead of showing a
  blank page.
- Document self-hosting in this file once a working recipe is tested.
- Never ship credentials or tokens for an instance.

## Diagram

```mermaid
flowchart LR
    subgraph Browser
        W["yt-web wasm<br/>egui + wasm-bindgen"]
        M["HTML video/audio"]
    end

    subgraph Server["Piped or Invidious instance"]
        A["JSON API"]
        X["Media proxy"]
        E["Extractor<br/>NewPipeExtractor / Crystal"]
    end

    Y["YouTube"]

    W -->|"JSON + CORS"| A
    M -->|"Range requests"| X
    A --> E
    E --> Y
    X --> Y
```

## Alternatives considered

- **Direct InnerTube from wasm.** Blocked by CORS, PO token and signed stream URLs.
- **Companion process on the user's machine.** Rejected for Android: no sideload and no
  desktop nearby. See ADR-002.
- **Embed the official YouTube iframe player.** Reliable playback, but little UI control
  and it is not really a client. Keep as a last-resort fallback if all extractors fail.
- **Self-hosted instance.** More reliable, but requires a server. Optional later.
