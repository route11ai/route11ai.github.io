# Initial applied AI research protocols — November 2026

Status: proposed research and engineering work, not completed or validated research. No industry-specific use cases are in scope.

## R11-C01 — Causal AI and Causal Intelligence
Research questions: How reliably can methods discover causal structure, estimate interventions and reason about counterfactuals under explicit assumptions?

Framework objective: modular synthetic structural causal model generators, reference estimators, experiment configuration, evaluation and reproducibility tooling.

Initial experiment: vary sample size, overlap, nonlinear effects and observed/unobserved confounding in synthetic models with known ground truth. Compare naive difference in means, regression adjustment and propensity weighting. Measure effect estimation error and interval coverage; report failures when identification assumptions are violated. Extend later to graph recovery and counterfactual benchmarks where ground truth is available.

## R11-V01 — Mathematically Verifiable AI
Research questions: How can specified properties of AI outputs or reasoning be checked using mathematical and computational methods?

Framework objective: modular property specifications, deterministic validators, synthetic test generators, formal verification interfaces and evaluation tooling.

Initial experiment: generate bounded synthetic outputs and explicit logical or arithmetic constraints with known validity labels. Compare unchecked outputs with deterministic checks. Measure false acceptance, false rejection and runtime. Later explore bounded formal models and solver-backed checks. Test results are not proofs; formal guarantees apply only to specified properties, models and assumptions.

## Shared engineering milestones
1. Define interfaces, hypotheses and baseline tests.
2. Implement minimal framework modules and runnable examples.
3. Publish reproducible tests, configurations, seeds, results and limitations.
4. Invite independent replication, code review and extensions.
5. Release reusable tools after responsible AI and licensing review.

No industry-specific deployment or data collection is planned at this stage. All experiments should follow the Responsible AI Research Policy.
