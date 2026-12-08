# Plan

This is the milestone plan. Live task status lives in [tasks.md](tasks.md). Evidence and
session state live in [handoffs/](handoffs/). Decisions live in [decisions.md](decisions.md).

## Rules

- Work in milestone order. A milestone starts only when the previous gate is approved or
  explicitly waived.
- Inside a milestone, the agent proceeds autonomously. Stop only at a real blocker or at the
  milestone gate.
- The user gives the go signal at each gate. The handoff records `gate: awaiting user`,
  `gate: approved` or `gate: rejected`.
- Every milestone ends with a handoff file and updated task checkboxes.

## Dependency graph

```mermaid
flowchart LR
    M0["M0 Spike"] --> M1["M1 Workspace"]
    M1 --> M2["M2 Abstractions"]
    M2 --> M3["M3 Web source"]
    M3 --> M4["M4 UI + player"]
    M4 --> M5["M5 PWA + mobile"]
    M5 --> M6["M6 Hardening"]
    M6 -. optional .-> M7["M7 Google OAuth"]
```

## Status

| Milestone | Status | Gate |
| :--- | :--- | :--- |
| M0 - Technical spike | Pending | Go/no-go on the Piped route |
| M1 - Workspace split | Pending | Native tests green, no behavior change |
| M2 - Abstractions | Pending | Native green, web crate compiles |
| M3 - Web data source | Pending | Live data in the browser |
| M4 - Web UI and player | Pending | Watch a video on Android Chrome |
| M5 - PWA and mobile | Pending | Installable PWA, state persists |
| M6 - Hardening | Pending | MVP acceptance criteria all green |
| M7 - Google OAuth | Not committed | Only if the user wants it |

## M0 - Technical spike

**Goal:** prove or disprove the core assumptions before any refactor.

**Depends on:** none.

**Tasks:** see [tasks.md#m0](tasks.md#m0).

**Gate - all required:**

- [ ] Minimal `eframe` WebRunner app renders on desktop Chrome and Chrome Android.
- [ ] At least one Piped/Invidious metadata endpoint works from wasm (CORS confirmed).
- [ ] A proxied stream plays and seeks in an HTML media element.
- [ ] CORS result recorded for SponsorBlock, RYD and DeArrow.
- [ ] Executor and channel strategy recorded (tokio current-thread, `spawn_local`, or other).
- [ ] `reqwest` timeout handling on wasm documented.
- [ ] Toolchain commands documented and reproducible.
- [ ] Go/no-go recommendation written in the handoff.

**Evidence:** `handoffs/0002-m0-spike-results.md`.

**Size:** S (one focused session).

**Risk:** if CORS or playback fails on every instance, stop and re-decide the data tier.

## M1 - Workspace split

**Goal:** introduce a workspace and move only platform-neutral leaf modules into
`yt-core`. No behavior change.

**Depends on:** M0 approved.

**Gate:**

- [ ] `cargo test --locked` passes.
- [ ] `cargo check --all-targets` passes with no new warnings.
- [ ] Native app starts and plays a video.
- [ ] `yt-core` builds for `wasm32-unknown-unknown`.
- [ ] No file moved outside the agreed subset.

**Size:** S-M.

## M2 - Abstractions

**Goal:** define the data source, player and storage boundaries. Add the `yt-web` skeleton
that compiles for wasm.

**Depends on:** M1.

**Gate:**

- [ ] ADR-003 accepted with the final interface shape.
- [ ] Native app uses the same UI-facing event API as before.
- [ ] `cargo test --locked` passes.
- [ ] `cargo check --target wasm32-unknown-unknown -p yt-web` passes.
- [ ] Stub web source renders an empty shell in the browser.

**Size:** M.

## M3 - Web data source

**Goal:** implement the Piped/Invidious source, map it to `model`, add instance
configuration, fallback and the integration clients.

**Depends on:** M2.

**Gate:**

- [ ] Home, search, channel, watch and comments load real data in the browser.
- [ ] Instance switch and fallback work on a simulated failure.
- [ ] SponsorBlock, RYD and DeArrow requests succeed or are explicitly disabled with a
      documented reason.
- [ ] Errors show retry and instance switch. No silent blank page.
- [ ] Unit tests cover the JSON mapping with recorded fixtures.

**Size:** L.

## M4 - Web UI and player

**Goal:** finish the core pages and the browser player end to end.

**Depends on:** M3.

**Gate:**

- [ ] Watch a video on Android Chrome: play, pause, seek, volume, fullscreen.
- [ ] SponsorBlock auto-skip works against the real player.
- [ ] Desktop Chrome behaves the same.
- [ ] Navigation between home, search, channel, watch and comments works.
- [ ] No native-only module is compiled into the wasm build.

**Size:** L.

## M5 - PWA, persistence and mobile layout

**Goal:** make it installable and usable on a phone.

**Depends on:** M4.

**Gate:**

- [ ] PWA manifest and icons are valid and installable on Android.
- [ ] Settings, instance and local history persist across reloads.
- [ ] Layout is usable at 360 px width with touch targets.
- [ ] Cold start and navigation are acceptable on a mid-range Android device.

**Size:** M.

## M6 - Hardening and MVP release

**Goal:** close gaps, verify the acceptance criteria and document the result.

**Depends on:** M5.

**Gate:**

- [ ] All MVP acceptance criteria in [scope.md](scope.md) are checked.
- [ ] Native CI is green and no native behavior changed.
- [ ] Error, offline and dead-instance paths are tested.
- [ ] wasm size and startup time are recorded.
- [ ] Docs updated and the closing handoff written.
- [ ] User approves the MVP gate.

**Size:** M.

## M7 - Google OAuth (optional, not committed)

OAuth 2.0 with PKCE against Google's APIs for account features, or a different account
model. Only if the user asks for it after the MVP. ADR-005 would be superseded.

## Risks

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| CORS blocks instance API or media | Medium | High | M0 tests Piped and Invidious. Fallback: self-host or official embed |
| Public instances die or rate-limit | High | High | Configurable list, health check, fallback, document self-hosting |
| YouTube extractor breakage | High | Medium | Switch instance. Clear error. Last resort embed |
| `eframe`/WebGL2 fails on Android | Low-Medium | High | M0 test. Try the wgpu renderer if glow fails |
| Executor/channel incompatibility | Medium | Medium | `spawn_local` + std channels as fallback |
| Desktop-dense UI unusable on phone | High | Medium | Responsive pass in M5, touch targets |
| PO token / stream signing | High | High | Instance handles it. If all fail, re-decide ADR-002 |
| Scope creep into account features | Medium | Medium | ADR-005, defer to M7 |
| wasm binary too large | Medium | Low | Release profile, strip, `wasm-opt`, measure in M6 |

## Overall exit criteria

- [ ] MVP acceptance criteria from [scope.md](scope.md) are all green.
- [ ] The user approves the M6 gate.
- [ ] Final handoff written with known limitations.
- [ ] Native app tests and behavior unchanged.
