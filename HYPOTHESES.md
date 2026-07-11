# Hypotheses and falsification criteria

Version: 0.3 â€” 2026-07-11
Evidence state: **all hypotheses are proposed; no implementation, run or empirical result exists in the audited workspace**.

## Central thesis hypothesis

> An intervention-trained, mechanism-indexed visual latent world model can make action-support expansion and calibration reuse more selective, yielding non-vacuous risk control and better closed-loop utility under a declared family of endogenous shifts than non-causal representations and generic adaptive-conformal safeguards.

This is not a claim that has been demonstrated. The terms â€œmechanismâ€, â€œtransportâ€, â€œvalidityâ€, â€œriskâ€ and â€œsupportâ€ must be formally defined per experiment.

## Common controls

Every comparison holds constant or explicitly sensitivity-tests data, observation history, encoder initialization, parameter count, training steps, augmentation, feedback/label budget, policy updates, planner/model-call budget, tuning budget and seed policy. Evaluation units are independent episodes/scenes, never correlated frames.

Every safety result reports both risk at fixed success and success at fixed risk, plus abstention, infeasibility and fallback use. Every validity result names whether it is marginal, group-conditional, simultaneous finite-horizon, time-average or anytime.

## H0 â€” Enabling invalidation phenomenon

**Claim under test, not a contribution.** Applying TMRL-like support expansion while retaining calibration from the base policy creates material finite-horizon undercoverage or false-valid behavior in at least two domains, potentially even when a global latent-support monitor still accepts the trajectory.

- Primary metrics: simultaneous trajectory coverage gap and false-valid rate as smoothing/policy changes.
- Controls: fixed model with policy-only shift; fixed policy with mechanism-only shift; joint shift; current versus deliberately stale calibration.
- Kill the central problem if: the effect appears only under extreme corruptions, cannot be reproduced in two domains, or weighted OOD SLS/AdaptNC/policy-update CP repairs it without material loss of utility.

## H1 â€” Mechanism-indexed latent dynamics

**Claim under test.** Compared with matched predictive JEPA, Causal-JEPA, Delta-JEPA and non-JEPA controls, intervention-trained latent effect modules better identify affected transition mechanisms and improve compositional-OOD closed-loop control.

- Independent variable: factorized mechanism/effect modules and intervention objective enabled versus matched alternatives.
- Primary metrics: intervention-target localization; compositional-OOD success.
- Secondary metrics: invariant-effect error, sparse module recovery, counterfactual consistency, controllable/exogenous separation, multi-step error, compute.
- First data: synthetic SCM with known graph, then CausalWorld and selected CausalVerse diagnostics.
- Reject if: the oracle mechanism partition is not useful; learned partitions match random/generic clusters; gains are probe-only; or they vanish under matched planner/capacity.
- Assumptions: intervention targets and family are known during training; deployment intervention IDs are hidden; identifiability is claimed only under the stated weak-supervision/SCM assumptions.

## H2 â€” Mechanism-conditioned calibration transport

**Claim under test.** When declared residual/safety mechanisms remain invariant, pooling or transporting calibration evidence by learned mechanism compatibility attains lower vacuity, tube volume or new-label cost at matched finite-horizon empirical coverage than global split CP, weighted CP, AdaptNC and policy-shift-aware robust conformal baselines.

- Independent variable: global, weighted, threshold-adaptive, score-and-threshold-adaptive, policy-sensitivity and mechanism-conditioned calibration.
- Primary metrics: simultaneous trajectory coverage by regime/horizon; set/tube volume or calibration labels required at matched coverage.
- Secondary metrics: empty/vacuous-set rate, coverage gap, detection delay, false-valid rate, score-distribution Wasserstein/quantile shift and runtime.
- Scope: an explicitly enumerated intervention/shift family; no arbitrary-OOD guarantee.
- Feedback audit: record delayed, missing and action-censored outcomes; do not assume all counterfactual outcomes are observed.
- Reject if: coverage fails silently; AdaptNC/weighted CP/global recalibration matches efficiency; privileged regime IDs are required; or the method is density weighting/changepoint detection in disguise.
- Theory target: derive a finite-horizon statement that exposes calibration miscoverage, mechanism-identification/compatibility error, transport/shift-budget error and controller/model error. No such theorem is currently claimed.

## H7 â€” Mechanism-preserving context smoothing

**Claim under test.** A context-smoothing kernel that preserves physical state, proprioception and parents of safety constraints while varying action-relevant intent/subgoal directions and marginalizing nuisance appearance expands useful action support with less score shift and fewer dangerous proposals than uniform TMRL smoothing.

- Primary metrics: optimal/successful action coverage and severity-weighted violations at matched proposal count.
- Secondary metrics: `Success@K`, score-distribution shift, calibration gap, support distance, proposal diversity and downstream successâ€“risk Pareto area.
- Required ablations: no smoothing, action noise, uniform TMRL, hard timestep cap, random mask, saliency/attention, learned without interventions, learned mechanism partition and privileged oracle partition.
- First kill experiment: if the oracle partition does not improve the coverageâ€“risk frontier over uniform TMRL, stop before learning the partition.
- Reject if: only nuisance smoothing is used but does not expand useful actions; intervention labels are needed online; or a non-causal partition/shield is equivalent.

## H5 â€” Joint validity-aware planning and support expansion

**Claim under test.** Jointly selecting an action chunk, smoothing level and applicable calibration regime improves risk at fixed success and success at fixed risk versus TMRL, SLSÂ², weighted OOD SLS, Conformal Policy Control, AdaptNC and generic compositions.

- Primary endpoint: preregistered successâ€“risk Pareto dominance or Pareto-area improvement, not a single weighted scalar.
- Secondary metrics: safe action coverage, empirical/nominal trajectory coverage, CVaR/severity, false-safe/false-unsafe rates, abstention, infeasible plans, fallback/emergency stops and latency.
- Mandatory stress test: adversarial planning for actions predicted safe/rewarding but poor in execution.
- Required baseline family: `{TMRL, TMRL+cap, SLSÂ², TMRL+SLSÂ², AdaptNC, weighted OOD SLS, robust policy-update CP, proposed}`.
- Reject if: benefit is explained by inaction; a generic shield matches it; assumptions fail without prompt revocation; or latency makes the controller unusable.

## H4 â€” Selective reversible adaptation

**Claim under test.** After a localized shift, updating only affected latent/predictive modules and all dependent calibration artifacts, with bounded updates and rollback, recovers utility with less forgetting and harm than no adaptation, full fine-tuning, AdaJEPA, score-only AdaptNC and changepoint-aware dynamics controls.

- Protocol: sealed `D1 â†’ D2 â†’ D3 â†’ D1`, with only deployment-available feedback.
- Primary metrics: area under recovery curve; backward transfer/forgetting; adaptation-harm rate.
- Secondary metrics: samples-to-recover, detection delay, rollback frequency, stale-certificate attempts, calibration labels, runtime and memory.
- Reject if: stale calibration survives a model/policy update; recovery requires hidden labels; rollback is frequent; or a generic predictor/adapter update is equivalent.

## Conditional H3 â€” Risk-aware temporal hierarchy

**Claim under test only after H1/H2/H5 gates.** Allocating prediction/risk budgets across fast and slow latent levels improves long-chain success and planning cost over flat and HWM-style planning at equal wall time/model calls.

- Promote to contribution only if a new cross-scale validity/adaptation mechanism is necessary.
- Reject as a contribution if multiscale prediction alone explains the gain, oracle boundaries are required or equal-budget HWM/flat planning matches it.

## Conditional H6 â€” Event-based shift observability

**Claim under test only after core gates.** Asynchronous event representations reduce mechanism/sensor-shift detection delay or closed-loop risk during fast motion/adverse lighting at matched end-to-end latency and bandwidth.

- EVIMO2/EvTTC can establish perception, timing and sensor-OOD diagnostics only.
- A closed-loop/HIL system with commanded and executed actions is required for a control/safety claim.
- Reject if improvements arise from unmatched sampling/preprocessing or do not affect a decision.

## Dependency and stop graph

```mermaid
flowchart TD
  O["Oracle partition kill test"] -->|passes| H1["H1 learned mechanisms"]
  O -->|fails| K["Kill/narrow central line"]
  H1 --> H2["H2 calibration transport"]
  H1 --> H7["H7 support expansion"]
  H2 --> H5["H5 joint controller"]
  H7 --> H5
  H5 --> H4["H4 reversible adaptation"]
  H4 --> H3["H3 hierarchy: conditional"]
  H4 --> H6["H6 events: conditional"]
```

## Promotion rule

Promotion from `proposed` requires a preregistration, sealed split and calibration hashes, complete seeds, uncertainty intervals, matched baselines, exact guarantee scope, negative-result disclosure and independent clean reproduction. Author-reported paper results remain literature evidence, not reproduced project evidence.
