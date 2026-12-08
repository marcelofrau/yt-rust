# Handoff 0001 - M0 - Spike kickoff

- Date: 2026-12-08
- Agent/session: docs + plan session
- Milestone: M0
- Gate: none
- Status: ready to start

## Goal

Prove whether the yt-rust UI can run as browser wasm against a Piped/Invidious API and play a
proxied stream, before any refactor.

## Where we are

Documentation is complete: scope, architecture, Piped explanation, milestone plan, task
checklist, handoff protocol and ADRs. No code changed yet.

Environment checked on this machine:

- Git: `main`, clean, in sync with `origin/main`.
- `wasm32-unknown-unknown`: **not installed**.
- `trunk`, `wasm-bindgen`, `wasm-pack`: **not installed**.
- Native toolchain: `x86_64-pc-windows-msvc` present.

## Next step

Install the wasm target and `trunk`, then create the spike crate and make a minimal
`eframe::WebRunner` app render in Chrome.

## Key files

- `docs/wasm/plan.md` - milestone gates.
- `docs/wasm/tasks.md` - M0 checklist, start at M0-01.
- `docs/wasm/architecture.md` - constraints and proposed layout.
- `docs/wasm/piped.md` - instance model and endpoint checklist.
- `docs/wasm/decisions.md` - ADR-001 to ADR-008.

## Evidence

No technical spike run yet. This handoff records the starting state only.

## Open questions / blockers

- Which public Piped and Invidious instances are healthy and CORS-friendly?
- Does `eframe` with the `glow` renderer work on Chrome Android, or is the wgpu renderer
  needed?
- Are streams muxed, or separate DASH video/audio, which would need sync or MSE?
- Does `tokio` current-thread compile and run on wasm, or do we use `spawn_local`?
- Does `crossbeam-channel` compile on wasm?

## Context that would be lost

- The companion idea was rejected because the user wants the app on Android, where there is
  no sideload and no desktop nearby.
- NewPipe is not an embeddable backend: it is an Android app, and its extractor is JVM code.
  Piped runs that extractor server-side, which is why we consume its API.
- The user chose a configurable public API over self-hosting for now.
- Google account integration is intentionally deferred (ADR-005).
- SponsorBlock, DeArrow and RYD are in scope, subject to CORS (ADR-007).

## Suggested skills

- `browser-testing-with-devtools` for the Chrome and Android checks in M0.
- `planning-and-task-breakdown` if the M0 results force a replan.
