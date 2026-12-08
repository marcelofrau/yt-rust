# Handoff Protocol

Handoffs are how work survives between agent sessions. A handoff is a short, factual
snapshot: state, evidence, next action and context that would otherwise be lost.

## Rules

1. One handoff per session or per milestone close, stored as
   `docs/wasm/handoffs/NNNN-<milestone>-<slug>.md`.
2. Handoffs are **immutable**. Never edit an old handoff. If something was wrong, write a
   new handoff that corrects it.
3. `tasks.md` is the living status. The handoff records evidence, not duplicated checkboxes.
4. The handoff must be specific enough that a new agent can act without reading the old
   conversation.
5. Redact secrets, tokens, cookies and personal data.
6. At a milestone gate the handoff records `gate: awaiting user`, `gate: approved` or
   `gate: rejected`.

## When to write one

- End of any working session that changed files.
- A milestone is complete and needs the user gate.
- Work is blocked and cannot continue.
- Context is about to be handed to another agent or model.

## Template

```markdown
# Handoff NNNN - <milestone> - <short title>

- Date: YYYY-MM-DD
- Agent/session: <model or agent name>
- Milestone: M0
- Gate: none | awaiting user | approved | rejected
- Status: in progress | blocked | complete

## Goal

One sentence: what this stretch of work is trying to achieve.

## Where we are

What is done, what is in progress, what was ruled out. Reference task IDs.

## Next step

Start with a verb. One concrete action, specific enough to execute immediately.

## Key files

- `path` - one line purpose.

## Evidence

Commands run and their decisive output, endpoint URLs tested, CORS results,
screenshots or logs, browser versions.

## Open questions / blockers

Decisions not made, unknowns, failures.

## Context that would be lost

Decisions made, alternatives rejected and why, gotchas. Anything not in code or git.

## Suggested skills

Skills the next session should load, and why.
```

## Reading protocol for the next agent

1. Read [README.md](README.md).
2. Read [plan.md](plan.md) and the latest handoff in [handoffs/](handoffs/).
3. Read the matching section of [tasks.md](tasks.md).
4. Read the ADRs referenced by the handoff.
5. Run the verification command listed in the handoff before changing code.
6. Continue from **Next step**. Do not re-decide accepted ADRs.

## Definition of done for a handoff

- [ ] Goal, state and next step are concrete.
- [ ] Every claimed result has evidence.
- [ ] Task IDs updated in `tasks.md`.
- [ ] Blockers and open questions are explicit.
- [ ] Gate state is recorded.
- [ ] No secrets or personal data.
- [ ] The next agent can start without the old conversation.

## Index

| Handoff | Milestone | Status | Gate |
| :--- | :--- | :--- | :--- |
| [0001](handoffs/0001-m0-spike-kickoff.md) | M0 kickoff | Ready to start | none |
