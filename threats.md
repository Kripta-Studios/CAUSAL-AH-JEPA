# Living novelty threats

Updated: 2026-07-11
Evidence status: primary-source landscape review; no local result or novelty claim is verified.

## Recommended doctoral line

> **Mechanism-conditioned validity for safe action-support expansion in visual latent world models.**

The thesis should ask whether an action-conditioned visual JEPA can identify which transition and safety mechanisms remain invariant, then use that structure to decide when calibration evidence may be transported, when action support may be expanded, and when the controller must recalibrate, abstain or roll back.

This is a candidate research problem, not an established contribution. It survives the current literature review only in the narrow intersection of visual/action-conditioned latent models, intervention-derived modularity, endogenous support expansion and assumption-aware control.

## Why the broader formulations are occupied

| Broad formulation | Direct threat | Consequence |
|---|---|---|
| object-level or â€œcausalâ€ JEPA | [Causal-JEPA](https://arxiv.org/abs/2602.11389) | object masking and latent-intervention language are not novelty by themselves |
| action-sensitive latent deltas | [Delta-JEPA](https://arxiv.org/abs/2606.31232) | latent difference/action decoding is a baseline, not our contribution |
| online JEPA adaptation | [AdaJEPA](https://arxiv.org/abs/2606.32026) | planâ€“actâ€“adaptâ€“replan is occupied |
| hierarchical latent planning | [HWM](https://arxiv.org/abs/2604.03208) | fast/slow world models and hierarchical planning are occupied categories |
| adaptive context-smoothed exploration | [TMRL](https://arxiv.org/abs/2605.12236) | learning a smoothing/exploration timestep is occupied |
| conformal latent robust MPC | [SLSÂ²](https://arxiv.org/abs/2606.15594) | calibrated latent error/support/constraints plus robust SLS tubes are occupied |
| weighted CP + SLS under OOD drift | [OOD conformalized SLS](https://arxiv.org/abs/2602.12047) | generic state-action-dependent weighted conformal tubes under drift are occupied |
| OOD monitor + safe fallback | [SODA-MPC](https://arxiv.org/abs/2406.02436) | conformal OOD detection and reachability fallback are occupied |
| adaptive score geometry and threshold | [AdaptNC](https://arxiv.org/abs/2602.01629) | online score/threshold adaptation under policy, environment and sensor change is occupied |
| validity across policy updates | [Safe Planning via Iterative Policy Updates](https://arxiv.org/abs/2511.10586) | adversarially robust CP and policy-to-trajectory sensitivity for episodic planning are occupied |
| robust conformal CBF/CLF after policy updates | [Robust Conformal CBF/CLF](https://arxiv.org/abs/2606.15366) | the generic closed-loop policy-shift problem and shift budgets are occupied |
| risk-regulated behavior change from a safe policy | [Conformal Policy Control](https://arxiv.org/abs/2603.02196) | generic safe exploration under a declared risk tolerance is occupied |
| risk control under performative feedback | [Performative Risk Control](https://arxiv.org/abs/2505.24097) | iterative calibration when decisions alter future distributions is occupied |
| robust CP with observed environment parameter | [When Environments Shift](https://arxiv.org/abs/2602.12616) | generic conditional generative recalibration for observed shifts is occupied |
| feedback-selected test distribution | [Feedback Covariate Shift](https://arxiv.org/abs/2202.03613) | dependence created by model-selected test inputs is a known conformal setting |
| changepoint-aware online dynamics | [ARCADE](https://arxiv.org/abs/2512.14331) | Bayesian changepoint detection and rapid dynamics adaptation are occupied |
| intervention-based causal feature selection | [Causal-ACT](https://arxiv.org/abs/2507.22380) | intervention-derived observation selection is not sufficient novelty |

## Rejected novelty formulations

- â€œJEPA + conformal prediction + robust MPCâ€.
- â€œTMRL + SLSÂ²â€, with or without a hard timestep cap.
- â€œConformal prediction remains valid under policy-induced shiftâ€.
- Generic weighted, adaptive or online conformal calibration under drift.
- Adapting both the nonconformity score and its threshold.
- An OOD detector followed by abstention or a fallback controller.
- A scalar uncertainty penalty, generic attention mask or saliency mask called causal.
- Fast/slow dynamics, online JEPA adaptation or event fusion as standalone doctoral novelty.

## Narrow candidate contribution

> Under an explicitly delimited family of interventions and endogenous policy/model/sensor shifts, an intervention-trained mechanism-indexed latent world model will enable selective transport of calibration evidence and mechanism-preserving action-support expansion, improving the non-vacuous successâ€“risk frontier over non-causal and adaptive-conformal controls.

The claim is falsifiable and remains `proposed`. â€œSelective transportâ€ means reusing evidence only across regimes judged compatible for the relevant residual/safety mechanism. â€œMechanism-preserving expansionâ€ means perturbing context directions for which the admissible action set and declared safety-relevant mechanisms are assumed invariant. Both terms require formal definitions and intervention tests before use in a paper title.

## Required equivalence and red-team tests

1. Replace the learned mechanism partition with random, saliency, attention, oracle and generic learned clusters.
2. Give AdaptNC and weighted/online CP the same feedback, buffer, compute and update budget.
3. Compare against policy-sensitivity shift budgets and robust conformal CBF/CLF updates.
4. Compare global recalibration with per-module recalibration at matched sample count.
5. Test whether a generic TMRL+SLSÂ²/AdaptNC shield matches the proposed successâ€“risk frontier.
6. Hide intervention IDs at deployment; report an oracle-only ceiling separately.
7. Introduce abrupt, gradual, compound and unidentifiable shifts; measure silent failure and vacuous sets.
8. Test selective/censored feedback and delayed outcomes, rather than assuming every transition is labelled immediately.
9. Search adversarially for plans that exploit representation, transport or solver errors.
10. Report the exact validity object: marginal, group-conditional, simultaneous finite-horizon, time-average or anytime. Never substitute one for another.

## Kill criteria

The central line must be abandoned or narrowed if any of the following holds after the preregistered pilot:

- the mechanism representation does not outperform non-causal partitions on intervention localization and control;
- calibration transport does not reduce set/tube volume or labelled sample cost at matched empirical coverage versus AdaptNC/weighted CP;
- improvement disappears against a generic shield at fixed success or fixed risk;
- safety is achieved mainly through abstention/infeasibility;
- mechanism labels or privileged state are required online;
- shifts outside the proved/validated class fail silently;
- the formal target collapses to an existing feedback-covariate-shift or robust policy-update result.

## Current conclusion

No novelty is established. The highest-value next work is not to implement the joint architecture; it is to reproduce the nearest baselines, formalize the mechanism/transport assumptions, and run a small CausalWorld equivalence pilot that can kill the idea cheaply.
