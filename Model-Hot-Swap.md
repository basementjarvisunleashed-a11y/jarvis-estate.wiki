# Model Hot-Swap

**J.A.R.V.I.S. hot-swaps all of its models. No single model is the system.**

A routing layer — implemented as the usage-router skill — sits between the principal's intent and execution and decides, per task, which model does the work. Models are then swapped live: upgraded, replaced, specialised per task, or run side-by-side — without rebuilding the estate and without losing memory, evidence, doctrine, or authority.

## Why it matters

- **Upgrade without migration.** When a better model ships, the estate adopts it at the router — the same day — not after a rebuild. Roles, memory, evidence, and authority are untouched by the swap.
- **Specialise per task.** Different work can ride different models at the same time: the router sends each job to the model that fits it.
- **Continuity is the invariant.** What makes Jarvis *Jarvis* — the doctrine, the memory, the ledger, the principal's authority — lives above the model layer. Engines change underneath; the estate persists.

## The routing policy

Local policy by default — no external calls: a retry budget of 2, a loop guard at 3, cache preferred, and irreversible actions always escalate to the principal. Shadow mode logs every recommendation before the router acts on it.

## Formal work

Phase 6 of the [Doctoral Programme](Doctoral-Programme) — router optimality — puts the router itself under proof.

See also: [Architecture](Architecture) · [The Papers](The-Papers) · [Home](Home)