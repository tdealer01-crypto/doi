# Formal verification erratum — 2026-12-10

Historical record: [Zenodo 18225586](https://doi.org/10.5281/zenodo.18225586), published 2026-01-12; provider metadata lists Apache-2.0. The historical artifact remains unchanged.

## Defect and scope

In the published SMT-LIB text, taking both source and target to be FORBIDDEN forces BLOCK and delta to preserve the source, while the unconditional safety assertion forbids that result. These assertions are inconsistent. The self-equality assertion is tautological, and the delta2 axiom does not establish implementation time complexity. Do not cite the old proof as a valid certification. The full original byte stream was not hashed or rerun in this review.

The replacement below is a deliberately small, public reference model, not proprietary DSG runtime source. It defines four distinct states, allows only IDLE→AUTH and AUTH→EXEC, and blocks a forbidden source or target. Safety is conditional on a safe initial state. A forbidden initial state remains blocked and is not automatically repaired. Defined functions are deterministic by construction; implementation conformance and O(1) performance are not established.

## Reproduction

Save the SMT-LIB block verbatim (including final newline) as `dsg_gate_erratum.smt2`, then run `z3 dsg_gate_erratum.smt2`. Local execution using libz3 4.13.3.0 returned:

```text
sat
unsat
unsat
unsat
unsat
unsat
sat
sat
```

The first SAT checks model consistency; the five UNSAT results reject counterexamples; the last two SAT results check non-vacuity and the bypass negative control. SHA-256 of the locally tested SMT-LIB text: `e9d885ae584f211b25f278804fb8b1ca48cd4f4766c2a170226affc4addbcbc5`. No external organization has certified the result. No claim about a particular sold engine binary, implementation equivalence, production, or CMR is made.

```smt2
; Reference model correction for Zenodo 18225586 (not runtime code).
(set-logic ALL)
(declare-datatypes () ((State IDLE AUTH EXEC FORBIDDEN)))
(declare-datatypes () ((Decision ALLOW BLOCK STAY)))
(define-fun gate ((s State) (t State)) Decision
  (ite (or (= s FORBIDDEN) (= t FORBIDDEN)) BLOCK
    (ite (or (and (= s IDLE) (= t AUTH))
             (and (= s AUTH) (= t EXEC))) ALLOW STAY)))
(define-fun delta ((s State) (t State)) State
  (ite (= (gate s t) ALLOW) t s))
(declare-const s State)
(declare-const t State)
; Base consistency: SAT
(check-sat)
; Counterexample to safe-state closure: UNSAT
(push)
(assert (not (= s FORBIDDEN)))
(assert (= (delta s t) FORBIDDEN))
(check-sat)
(pop)
; Counterexample to forbidden target denial: UNSAT
(push)
(assert (= t FORBIDDEN))
(assert (not (= (gate s t) BLOCK)))
(check-sat)
(pop)
; Counterexample to fail-closed handling of invalid initial state: UNSAT
(push)
(assert (= s FORBIDDEN))
(assert (not (= (gate s t) BLOCK)))
(check-sat)
(pop)
; Counterexample to exact allowlist: UNSAT
(push)
(assert (not (= (= (gate s t) ALLOW)
  (or (and (= s IDLE) (= t AUTH)) (and (= s AUTH) (= t EXEC))))))
(check-sat)
(pop)
; Counterexample to no transition on non-ALLOW: UNSAT
(push)
(assert (not (= (gate s t) ALLOW)))
(assert (not (= (delta s t) s)))
(check-sat)
(pop)
; Non-vacuity: allowed transition exists: SAT
(push)
(assert (= (gate s t) ALLOW))
(assert (not (= s t)))
(check-sat)
(pop)
; Negative control: bypassing gate permits unsafe transition: SAT
(push)
(assert (not (= s FORBIDDEN)))
(assert (= t FORBIDDEN))
(check-sat)
(pop)
```

## Sale and evaluation boundary

The public RC1 evaluator and documentation are evaluation material, not the private runtime. The reported internal DSG arm is not independently reproduced by the downloadable reference adapter. A separately identified standalone engine artifact and agreed acceptance scope are required for engine-specific attestation. Production/customer workflows are not part of the standalone technology sale review; CMR inclusion is not assumed. This note does not grant or alter commercial rights.
