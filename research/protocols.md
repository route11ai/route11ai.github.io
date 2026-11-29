# Initial applied research protocols — November 2026

Status: proposed experiments, not completed research. No partner data or external validation is claimed.

## R11-C01: Intervention selection under confounding

Application: manufacturing process improvement. Can an estimator distinguish a useful intervention from a correlation driven by operating conditions?

Design: generate synthetic structural causal models with observed confounders, treatment and continuous outcome. Vary overlap, sample size, nonlinear effects and unobserved confounding. Compare naive difference in means, regression adjustment and propensity-weighted estimates. Use known interventional ground truth to measure absolute effect error, interval coverage and policy regret. Report failures under violated identification assumptions separately. Do not infer causal effects from observational data without stating assumptions.

## R11-V01: Constraint-checked autonomous purchasing

Application: enterprise purchasing workflows. Can a deterministic pre-execution gate enforce spending limits and supplier authorization on proposed agent actions?

Design: model integer-cent budgets, supplier allowlists and approval state. Compare ungated proposals with a deterministic checker; later compare a bounded formal model against implementation traces. Measure unsafe acceptance, valid-action rejection and latency. Include malformed requests, stale state and concurrent actions in subsequent tests. A checker does not verify the entire agent; guarantees depend on model, state freshness and enforcement boundary.

## Reproducibility

Publish source, seed, configurations, expected behavior, raw outputs and limitations. Separate synthetic tests from real-world evaluation. Require independent replication before claiming a scientific finding. Seek domain partners only after baseline experiments are documented.

## First milestones

1. Implement and run baseline simulations.
2. Publish reproducible results, including negative findings.
3. Review assumptions with domain scientists.
4. Evaluate against representative, appropriately authorized data.
