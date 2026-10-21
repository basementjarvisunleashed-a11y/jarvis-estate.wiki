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

**Phase 1 — proven.** TLC 2.19 model-checked the state machine: **3,266,929 distinct states explored, zero invariant violations** after six spec fixes — each found by a TLC counterexample, each fix principled. Chain-of-custody holds on all reachable states; failure semantics (fail closed, fail visible) verified. Honest caveat: the full state space was not exhausted. A retest resumed from the checkpoint and reached **12,524,558 distinct states, zero violations**, before HgX's 2026-10-19 23:43 ET pause order stopped it; the checkpoint is intact and resumable on his word.

**Phase 2 — open** (2026-10-20, on the principal's word). Invariant verification: 27 invariants (C1–C5, A1–A7, E1–E5, S1–S5, R1–R5) in three layers. Evidence filed: Layer 1 contract suite **39/39**; Layer 2 property suite **10/10** (53,079 rejections logged); Layer 3 chaos suite **10/10**; cross-artifact audit **12/12**; roadmap test **37/58**; Phase 0+1 backtrace **18/18 artifacts, 12/12 claims**. Full reports in `formal-spec/tests/`; the Phase 2 milestone carries six closed deliverable issues (#11–#16) with #10 tracking. Pacing: Layers 1–3 across Months 2–4, each layer gated — go hard, do not hurry.

**Phases 3–7 — not started.** They open only on the principal's word.

← [Home](Home)
