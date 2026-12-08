# Decision Log

Architecture Decision Records for the WebAssembly port. New decisions get the next number.
Never delete an old ADR. Supersede it with a new one.

Format: Status, Date, Context, Decision, Alternatives, Consequences.

---

## ADR-001: Target browser WebAssembly, not WASI

**Status:** Accepted
**Date:** 2026-12-08

**Context:** The goal is to run yt-rust on Android without sideload, plus desktop. WASI has no
GUI, DOM, media element, browser network stack or touch input.

**Decision:** Target `wasm32-unknown-unknown` in a browser, rendered by `eframe`'s web
runner (canvas + WebGL).

**Alternatives:** WASI/wasmtime (rejected: no UI or media), native Android port (different
product, more platform work), desktop only (rejected by the user's goal).

**Consequences:** Browser APIs replace the native platform layer. Packaging is a PWA.

---

## ADR-002: No companion process; consume a configurable Piped/Invidious API

**Status:** Accepted
**Date:** 2026-12-08

**Context:** A local companion could reuse the native backend, but Android has no companion
without sideload, which the user rejects. A browser cannot call InnerTube directly because of
CORS, PO tokens and signed stream URLs.

**Decision:** The wasm app talks to a user-configurable public Piped or Invidious instance
for JSON data and proxied media. No companion in the MVP.

**Alternatives:** Local companion (rejected), public CORS proxy plus direct InnerTube
(rejected: fragile and still blocked by PO tokens), official YouTube iframe embed (kept as
last resort).

**Consequences:** Third-party availability risk, no account features, privacy depends on the
instance. Self-hosting remains an option. Revisit only if M0 proves every instance unusable.

---

## ADR-003: Incremental workspace split, native binary stays at the root

**Status:** Proposed (accepted in M2)
**Date:** 2026-12-08

**Context:** The app is a single binary crate with ~60k lines. Moving everything at once
would risk working native features.

**Decision:** Add `crates/yt-core` and `crates/yt-web` as workspace members. Keep `src/` and
the native package where they are. Move only platform-neutral modules, starting with
`model` and `sponsorblock`.

**Alternatives:** Single crate with `cfg` everywhere (harder to isolate dependencies), full
rewrite in a new repo (rejected: loses working code).

**Consequences:** Some modules are duplicated or gated during the transition. Native tests
must stay green after every milestone.

---

## ADR-004: Browser player via HTMLMediaElement overlay first, MSE only if needed

**Status:** Proposed (decided in M0)
**Date:** 2026-12-08

**Context:** `libmpv` cannot run in the browser. YouTube streams are often separate DASH
video and audio tracks. egui draws to a canvas and cannot decode video by itself.

**Decision:** Prefer a DOM `<video>`/`<audio>` overlay positioned over the egui canvas, with
egui controls. Evaluate MSE only if the overlay cannot meet seek/quality needs.

**Alternatives:** MSE (more control, much more code), WebCodecs (not portable enough),
official embed (no control).

**Consequences:** The player adapter owns seeking, volume, fullscreen and SponsorBlock
skipping. M0 records which approach works on Chrome Android.

---

## ADR-005: Google account integration is out of the MVP

**Status:** Accepted
**Date:** 2026-12-08

**Context:** The browser cannot read Google cookies. OAuth adds client registration, quota
and a different API surface. The user left Google integration out for now.

**Decision:** The MVP is anonymous. Local history only. Account features are M7, only on an
explicit request.

**Alternatives:** OAuth PKCE now (deferred), Invidious login (instance dependent), cookie
paste (rejected: insecure).

**Consequences:** No subscriptions, remote history, likes or private playlists in the MVP.

---

## ADR-006: Handoffs are persisted in the repository, not the OS temp directory

**Status:** Accepted
**Date:** 2026-12-08

**Context:** The user wants continuity across different agent sessions and milestones. The
generic handoff skill defaults to a temp file, which would be lost.

**Decision:** Store immutable handoffs in `docs/wasm/handoffs/NNNN-<milestone>-<slug>.md`,
indexed from `handoff.md`.

**Consequences:** Handoffs are part of the repo history and survive sessions. They must be
redacted and kept compact.

---

## ADR-007: Keep SponsorBlock, DeArrow and Return YouTube Dislike

**Status:** Accepted, pending CORS verification
**Date:** 2026-12-08

**Context:** The fork already implements all three against plain HTTPS/JSON APIs. They need
no native code.

**Decision:** Keep them in the web MVP where the browser allows the request.

**Alternatives:** Drop them (unnecessary, they are cheap), proxy them (no companion).

**Consequences:** M0 verifies CORS. If an endpoint is blocked, the toggle is hidden and the
reason documented. Thumbnails may need the instance proxy or a DOM fallback.

---

## ADR-008: Native behavior is frozen during the port

**Status:** Accepted
**Date:** 2026-12-08

**Context:** The native app works and its playback path is delicate. The user requires
backward compatibility.

**Decision:** All port changes are additive or gated by `cfg`/features. Native defaults do
not change. `cargo test --locked` and `cargo check --all-targets` run at every milestone.

**Consequences:** Some temporary duplication is accepted to avoid regressions.
