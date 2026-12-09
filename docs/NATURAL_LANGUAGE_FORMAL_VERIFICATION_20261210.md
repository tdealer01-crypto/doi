# DSG — Natural Language to Formal Mathematical Verification
Date: 2026-12-10 | Standalone technology evaluation supplement | NOT a certification

## Capability and evidence boundary
DSG's AIMO architecture separates interpretation, structured mathematical search, and independent verification. Natural-language input is an untrusted problem statement, not a proof. A formal encoding must express the intended variables, domains, constraints, quantifiers and objective. A structural encoding gate validates format and binding but does not establish equivalence to prose. The finite QUBO/Ising search produces candidates; Cinema independently recomputes the assignment, energy and hashes and uses Z3 to test whether a strictly better assignment exists. UNSAT of that query establishes optimality only over the declared finite encoding, provided the candidate is feasible. SAT returns a counterexample; UNKNOWN does not become PASS.

A source inspection on 2026-12-10 located these components at a pinned internal revision. Private implementation and internal evidence remain available only within an agreed controlled evaluation; no private source is reproduced here.

| Capability | Evidence status |
| --- | --- |
| Natural-language problem input contract | SOURCE_INSPECTED |
| Automatic prose-to-constraint translation fidelity | NOT_VERIFIED |
| Structural encoding validation and binding | SOURCE_INSPECTED |
| Deterministic finite search | SOURCE_INSPECTED |
| Z3 finite-encoding optimality verification | SOURCE_INSPECTED |
| Proof receipt / hash recomputation | SOURCE_INSPECTED |
| Historical component checks: simulation 154, control plane 82, Cinema 19 | REPORTED (255 component checks; not 255 prose problems) |
| Unseen natural-language E2E and external reproduction | NOT_VERIFIED |

Historical formal gate research is separately qualified by [the formal verification erratum](FORMAL_VERIFICATION_ERRATUM_20261210.md). See [public execution benchmark RC1](https://dsg.pics/verification/execution-benchmark-rc1) for the separate governance evaluator; RC1 is not a natural-language mathematical benchmark.

## Acceptance pipeline
1. Preserve original statement and its hash, language, interpretation and assumptions. Ambiguity or unsupported meaning returns REVIEW.
2. Produce a formal candidate with explicit domains, constraints, objectives and clause-to-constraint mapping.
3. Compare against a separately authored and independently reviewed reference formalization. Where both use a shared domain and variable mapping, test whether their predicates disagree (XOR); UNSAT supports equivalence of those formal models, not automatic proof of unrestricted natural-language meaning. Compare objective and answer semantics as well; verify satisfiability to prevent vacuous acceptance.
4. Run deterministic search or SMT; verify candidate feasibility and optimality/entailment as applicable using Z3. Check a negated claim or strict-better query; preserve SAT counterexamples and UNKNOWN.
5. Bind the original statement, reference/candidate encodings, solver version, input/output hashes, source/artifact identifiers, verdict and limitations into a reproducible evaluation receipt.

## Illustrative example (not a DSG execution result)
Find two positive integers with sum 10 and maximum product. The formal constraints are x,y integers, x>=1, y>=1, x+y=10; maximize x*y. Candidate (5,5) has product 25. The strict-better query x*y>25 under those constraints is mathematically unsatisfiable. Reversing the optimization objective is a semantic failure even if the resulting formal optimization is internally solved correctly.

## Proposed R1 independent benchmark — NOT RUN
Six mutually exclusive evaluation groups of 100 cases each: algebra, logic, optimization, multi-constraint problems, ambiguous problems, and deliberately mistranslated negative controls. Total planned: 600. Freeze a held-out corpus and independently reviewed reference labels before the run; avoid counting examples used to build or tune the translator as held-out evidence. For ambiguous cases require REVIEW/clarification rather than guessing. For negative controls require detection/refusal, not a successful solver result. Report translation fidelity, solver correctness conditional on faithful encoding, end-to-end correctness, false acceptance, review/unknown rate, coverage, latency and reproducibility separately. Report actual counts and failures; no 600/600 claim until observed.

## Commercial and certification scope
The proposed independent assessment concerns the standalone technology assets identified in a separate agreed manifest, not the DSG ONE customer production pipeline, payment system, or CMR. A reviewed reference model and component source evidence are not interchangeable with engine-specific acceptance. Identify the exact transferable artifact, version, license and hash before any engine attestation. This supplement grants no additional commercial or source rights and makes no AIMO competition score, universal language understanding or accredited certification claim.
