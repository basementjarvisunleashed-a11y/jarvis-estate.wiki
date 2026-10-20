# Glossary — canonical, v1.0.0

The full glossary defines 69 terms once and resolves 25 cross-paper vocabulary conflicts. What follows are the terms that matter most; the complete file is `contracts/glossary.md` in the repository.

## The people

- **Principal.** The person the estate serves. Referred to publicly only as @hgxengineering.
- **Operator.** The role the principal plays when exercising authority — granting approvals, pausing services, ratifying contracts. Principal and operator are distinct terms: one is who, the other is what they are doing.
- **Role.** A named, durable job in the estate (calendar office, sports desk). Roles are federated; duties never cross.
- **Worker.** The executing agent instance. Bare "agent" always means worker in the spec — "bot" is reserved for a role instance's proper name.

## The work

- **Brief.** The structured submission that creates a work item: objective, audience, success criteria (stated as acceptance tests), tools, constraints, deadline.
- **Work item.** One bounded unit of requested estate work: one `work_id`, one revision counter, one current machine state.
- **Plan.** The bounded decomposition of an accepted brief into real jobs, with parallelism and approval stops identified before execution.
- **Artifact.** Inspectable output bound to a work-item revision — never unobserved fluent text.
- **Routine.** A scheduled skill that has earned repetition.
- **Skill.** A reproducible playbook: Purpose, Workflow, Output Contract, Operating Rules.

## Truth and memory

- **Live source.** The authoritative current-state system for a fact class, re-read every run.
- **Durable memory.** Identity, preferences, principles, commitments — how we work, never what is true now.
- **Evidence.** Observed proof of what happened, as opposed to fluent narration.
- **Evidence packet.** The structured proof bundle: artifact digests, live-source observations with freshness stamps, test results, approval references, and explicitly listed gaps. The unit of verification.

## Acceptance

- **Acceptance.** A bounded check with a stated test, applied against observed output — never against fluent text.
- **Accepted work.** Work items that reached `completed` with the acceptance test passed and the evidence packet attached. The programme's north-star metric: not work attempted, work accepted.

## Approval

- **Approval intent.** The exact consequential action awaiting the operator: action, target, effect, scope, revision, expiry — bound together by the intent digest. An intent is never a request for general permission.
- **Intent digest.** The cryptographic digest over the canonical serialisation of an approval intent (SHA-256 over canonical JSON, ratified 2026-10-19). Any change to the action's details changes the digest and invalidates prior approval.
- **Approval decision.** The operator's recorded verdict — granted or denied — authoritative only when recorded by the server.
- **Approval boundary.** The declared line between free preparation and gated consequence.
- **Last safe moment.** The point where reversible preparation is complete and the system must pause, immediately before an action becomes external, binding, or hard to undo.
- **Consequential action.** Anything that moves effects outside the estate's observation boundary: sending, publishing, purchasing, deleting, transferring, changing shared state.

## States and failure

- **Chain of custody.** The guarantee that a work item advances through the loop's stages in order — enforced by construction in the TLA+ model.
- **Unknown.** Insufficient observation — not failure, and never rendered as operational.
- **Paused.** The operator stopped it by intent — a decision, not an outage.
- **Failed.** Cannot proceed and recovery is not plausible; terminal, recorded, escalated with the next safe option.
- **Invariant.** Doctrine made falsifiable: a property that must hold in every reachable machine state.

## Headline conflict resolutions

- Bare "agent" → **worker**; "bot" only as a role instance's proper name; **role**, **worker**, and **subagent** kept distinct.
- **Operator** vs **principal** kept distinct.
- **Tool** vs **capability** kept distinct.
- "Done / approved / stuck" retired → **completed**, **awaiting_approval**, **blocked**.
- **Approval card** = the front-end rendering of the approval intent, not a separate concept.
- Intent digest = **SHA-256 over canonical JSON** (2026-10-19).
- Clock-skew bound Δ = **60 seconds** (2026-10-19).
- Papers I–III stand as historical; **the glossary governs** where they conflict (2026-10-19).

← [Home](Home)