# Architecture

## The operating loop

```
ROLE → LIVE SOURCE → TOOL → ARTIFACT → EVIDENCE → APPROVAL → ROUTINE
```

Every unit of work — a work item — passes through these seven stages in order. The loop is a chain of custody: skipping a stage creates a named, predictable failure, and the TLA+ work-state machine (12 states, 21 transitions) makes skipping unreachable by construction. See [Doctoral Programme](Doctoral-Programme).

**Role.** Work begins as a role, not a prompt. A role is a named, durable job — the calendar office, the sports desk, the tax office. Each role owns its records, its sources, and its standards. Duties never cross between roles; context compounds inside each one instead of blurring across them.

**Live source.** Changing facts — scores, prices, schedules, account states — are re-read from the system that owns them, every run. Memory answers "how do we work"; live systems answer "what is true now." A fluent answer quoting a remembered number is not evidence.

**Tool.** The capability the role uses for the job: a connector, a script, the browser, a subagent. Tools are chosen per job; the usage router answers one question first — *is this the cheapest reliable path to the result?*

**Artifact.** Inspectable output: a file, a message draft, a figure, a decision record. Fluent text that has not been observed against its acceptance test is not an artifact.

**Evidence.** Observed proof of what happened — sources, changes, test results, approvals, and explicitly listed gaps. A fluent "done" is not proof. No proof, no done.

**Approval.** Human authority at the last safe moment: the point where every reversible preparation is complete and the next step becomes external, binding, or difficult to undo. Nothing is sent, spent, published, or deleted without the principal's explicit approval of the exact action.

**Routine.** A proven run becomes a reusable skill. Only skills that survive review become scheduled routines. Automation removes repeated preparation before it removes human control.

## Design rules

- **Roles, not a monolith.** One bot per job; minimum specialist teams for projects.
- **Evidence over status updates.** The unit of trust is the evidence packet, not the narration.
- **Approval at the last safe moment.** Prepare everything reversible; stop before anything consequential.
- **Fail closed, fail visible.** Unknown is rendered as unknown, never as operational; paused is a decision, never an outage.

← [Home](Home)

## Model routing and hot-swap

The architecture is model-agnostic. A routing layer decides, per task, which model executes; models are hot-swapped live — upgrade, replacement, per-task specialisation, side-by-side — with the estate's memory, evidence, doctrine, and authority invariant across the swap. The routing policy is implemented in the usage-router skill; its optimality is Phase 6 of the doctoral programme. Full page: [Model Hot-Swap](Model-Hot-Swap).