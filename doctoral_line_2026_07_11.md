# Doctoral-line synthesis after the TMRL and SLSÂ² discoveries

Date: 2026-07-11
Status: literature-backed research decision; no empirical result.

## Decision

The dissertation should not be organized around a checklist of causal, probabilistic, hierarchical, adaptive and event-based modules. The most coherent candidate line is:

> **Mechanism-conditioned validity for safe action-support expansion in visual latent world models.**

The central question is whether intervention-derived modularity in an action-conditioned visual JEPA can support three decisions during deployment:

1. which calibration evidence remains relevant after a policy, model, dynamics or sensor change;
2. which context directions may be smoothed to expand useful action support without changing the declared safety mechanisms;
3. when evidence is insufficient and the controller must abstain, use a conservative fallback, recalibrate or roll back.

## Evidence that forces this narrowing

- [TMRL](https://arxiv.org/abs/2605.12236) occupies adaptive context smoothing and a learned action-support exploration dial.
- [SLSÂ²](https://arxiv.org/abs/2606.15594) occupies LeWorldModel-style latent dynamics, conformal latent error/support/constraint sets and robust SLS MPC.
- [OOD conformalized SLS](https://arxiv.org/abs/2602.12047) occupies weighted state-control-dependent CP for SLS under distributional drift.
- [AdaptNC](https://arxiv.org/abs/2602.01629) occupies online adaptation of both score geometry and threshold under policy, environment and sensor shifts.
- [Conformal Policy Control](https://arxiv.org/abs/2603.02196) occupies risk-regulated behavior change from a safe reference policy.
- [Safe Planning via Iterative Policy Updates](https://arxiv.org/abs/2511.10586) and [Robust Conformal CBF/CLF](https://arxiv.org/abs/2606.15366) explicitly address policy-induced distribution shift with adversarially robust CP and sensitivity-derived shift budgets.
- [Feedback Covariate Shift](https://arxiv.org/abs/2202.03613) already establishes finite-sample uncertainty methods when a fitted model selects the test distribution.
- [Causal-JEPA](https://arxiv.org/abs/2602.11389), [Delta-JEPA](https://arxiv.org/abs/2606.31232), [AdaJEPA](https://arxiv.org/abs/2606.32026) and [HWM](https://arxiv.org/abs/2604.03208) occupy broad claims about object-level latent interventions, action-sensitive deltas, online JEPA adaptation and hierarchical planning. [Causal-ACT](https://arxiv.org/abs/2507.22380) further prevents treating intervention-based observation selection as sufficient causal novelty.

Therefore the phrases â€œpolicy-shift-valid conformal safetyâ€, â€œadaptive conformal world modelâ€, â€œcausal JEPAâ€, â€œhierarchical JEPAâ€ and â€œsafe TMRLâ€ are not sufficient novelty claims.

## Formal research target

Define a family of environments with observed regimes and latent mechanisms, actions that may change the visited distribution, and safety costs. The method must estimate a mechanism index or compatibility relation from intervention data and bind every calibration artifact to the model, policy, score, support kernel and regime versions that produced it.

The theory target is a finite-horizon risk/coverage statement for a clearly delimited shift class. A prospective bound should expose, rather than hide, contributions from conformal miscoverage, mechanism-identification error, transport/shift-budget error, model/tube error and controller/solver failure. No such bound is claimed to exist yet.

## Three connected prospective contributions

1. **Mechanism-indexed latent dynamics.** Learn persistent entity/effect modules whose intervention responses are stable across irrelevant contexts and useful for closed-loop control.
2. **Mechanism-conditioned calibration transport.** Decide which residual/calibration evidence can be pooled or transported, quantify when it cannot, and prefer local recalibration or abstention over global silent reuse.
3. **Validity-aware support expansion and adaptation.** Jointly select actions, TMRL-like smoothing and calibration regime; update only affected modules with rollback and measure utility at fixed risk.

Hierarchy and event sensing are stress tests. They become contributions only if they reveal and solve a new failure of the central mechanism.

## Experimental chain

1. Reproduce small TMRL and SLSÂ² cases and audit AdaptNC, weighted OOD SLS and the two robust policy-update papers.
2. Demonstrate H0: a material unsolved calibration failure caused by support expansion in two domains.
3. Run the state-first oracle-partition kill test before learning any causal representation.
4. Establish matched JEPA/non-JEPA and Causal-JEPA/Delta-JEPA baselines in a tiny synthetic SCM and CausalWorld.
5. Seal intervention, policy, physical, visual, sensor, compositional, feedback-censoring and continual splits with separate train/validation/calibration/test/recalibration roles.
6. Test whether the latent modules identify affected mechanisms and improve compositional control.
7. Freeze the world model and compare global, weighted, adaptive, policy-shift-aware and mechanism-conditioned calibration under controlled shifts.
8. Freeze the calibration method and compare TMRL, caps, random/saliency/oracle masks and generic shields.
9. Only after both effects survive, test joint support expansion, selective adaptation and rollback.
10. Validate on LIBERO or another continual-control setting; add EVIMO2/EvTTC only for sensor/latency diagnosis and require a closed-loop system for control claims.

## Tribunal-facing success condition

A defensible thesis needs a formal problem/assumption contribution, an algorithmic mechanism and a sealed experimental benchmark showing non-vacuous decision value over the nearest methods. It must also include negative results, clean independent reproduction, exact guarantee scope and failure cases. No research line can guarantee a degree or tribunal decision.
