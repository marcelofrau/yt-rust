# yt-rust WebAssembly Port

Status: **planning complete, M0 pending**.

Goal: run the yt-rust egui UI in a browser as WebAssembly (`wasm32-unknown-unknown`), on
desktop and on Android as a PWA, **without a companion process**. Data and streams come
from a configurable public Piped or Invidious instance. Google account features are out of
the MVP.

## Documents

| Doc | Purpose |
| :--- | :--- |
| [scope.md](scope.md) | What the web build does, what it does not, and the MVP acceptance criteria |
| [architecture.md](architecture.md) | Crate layout, module gating, interfaces, data flow |
| [piped.md](piped.md) | What Piped, NewPipe and Invidious are, and why we consume a Piped API |
| [plan.md](plan.md) | Milestones M0-M6, gates, risks and exit criteria |
| [tasks.md](tasks.md) | Living checklist. The only place where task status changes |
| [handoff.md](handoff.md) | Handoff protocol between agent sessions, template and index |
| [decisions.md](decisions.md) | ADR log with the reasoning behind each decision |
| [handoffs/](handoffs/) | Immutable per-session handoff records |

## Non-negotiable rules

1. The native app stays the primary product. No regression in `cargo test --locked` or in
   native behavior.
2. No companion server in the MVP. The browser talks to the instance directly.
3. The instance is configurable. Never hardcode a single public instance.
4. Google account integration is out of the MVP (ADR-005).
5. Each milestone closes only after the user gives a terse go signal. The handoff records
   the gate state.
6. Handoff files are append-only. Never edit an old handoff; write a new one.

## How to resume work in a new session

1. Read this file.
2. Read [plan.md](plan.md) and the latest handoff in [handoffs/](handoffs/).
3. Read the matching section of [tasks.md](tasks.md).
4. Check `git status` and run the verification command listed in the handoff.
5. Continue from **Next step**. Do not re-decide accepted ADRs.

## Current state

- [x] Feasibility analysis and architecture direction
- [x] Scope and milestone plan
- [x] Handoff protocol and ADR log
- [ ] M0 - technical spike (see [handoffs/0001-m0-spike-kickoff.md](handoffs/0001-m0-spike-kickoff.md))
- [ ] M1 - workspace split
- [ ] M2 - abstractions
- [ ] M3 - web data source
- [ ] M4 - web UI and player
- [ ] M5 - PWA, persistence and mobile layout
- [ ] M6 - hardening and MVP release
