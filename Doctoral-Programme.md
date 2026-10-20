# Doctoral Programme

The white papers describe a strong architecture. This programme makes it *provable*. The end goal is not more complexity; it is a formally specified, empirically validated, human-governed agent control plane — the doctrine, proven.

The roadmap (Paper IV, *From Doctrine to Proof*) targets six formal gaps:

1. Formal state machine proof
2. Invariant verification
3. Consistency model
4. Idempotency guarantees
5. Security boundary formalism
6. Router optimality

## The eight phases

| Phase | Objective | Main output | Exit criterion |
|---|---|---|---|
| 0 | Freeze contracts | Canonical specification repository | All papers reconciled into one normative spec |
| 1 | Formalize state machine | State machine model and proof obligations | Illegal transitions provably unreachable |
| 2 | Verify invariants | Invariant test suite and property tests | Core invariants pass in CI and chaos tests |
| 3 | Define consistency model | Multi-device consistency contract | Approval and status conflicts resolve deterministically |
| 4 | Specify idempotency | Transaction and retry semantics | Duplicate taps and retries cannot create double consequences |
| 5 | Formalize security boundaries | Threat model and capability matrix | Each consequential path has named controls and tests |
| 6 | Evaluate router optimality | Routing experiment report | Router policy justified by measured outcomes |
| 7 | Integrate into doctoral evidence | PhD validation package | Architecture, proofs, tests, and metrics form one defensible thesis |

Law: no phase advances without the principal's explicit consent. Each phase opens and closes on his word.

## Current status

**Phase 0 — closed.** Contracts frozen and ratified: canonical glossary v1.0.0 (69 terms, 25 conflicts resolved), work-state machine in TLA+ (12 states, 21 transitions), canonical event vocabulary (19 events), contract governance. Decisions ratified 2026-10-19: TLA+ as the primary proof language; intent digest = SHA-256 over canonical JSON; clock-skew bound Δ = 60s; Papers I–III stand as historical with the glossary normative.

**Phase 1 — proven.** TLC 2.19 model-checked the state machine: **3,266,929 distinct states explored, zero invariant violations** after six spec fixes — each found by a TLC counterexample, each fix principled. Chain-of-custody holds on all reachable states; failure semantics (fail closed, fail visible) verified. Honest caveat: the full state space was not exhausted (~2M states still queued); an exhaustive run remains desirable for the doctoral evidence package and is ongoing.

**Phases 2–7 — not started.** They open only on the principal's word.

← [Home](Home)