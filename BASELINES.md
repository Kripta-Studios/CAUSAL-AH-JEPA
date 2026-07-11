# Baseline and reproduction plan

Version: 0.3 â€” 2026-07-11
Local reproduction state: **none executed**.

## Selection principle

M1 needs two tables, not one:

1. **Faithful reproductions** use the authorsâ€™ task, environment, planner and reported setup as closely as feasible.
2. **Matched comparisons** use a common data/split, observation history, action space, encoder/predictor capacity, training/tuning budget and MPC/CEM budget.

Strong external agents that change reward learning, online data or planner are reported as anchors, not misrepresented as matched ablations.

TMRL and SLSÂ² now require three separate tables: faithful pipeline reproduction, world-model comparison with a fixed planner, and planner/safety comparison with a fixed world model. This prevents iLQR/SLS-versus-CEM or frame-skip differences from being attributed to representation learning.

The central novelty test additionally separates four axes: representation/partition, calibration/validity method, support-expansion policy and fallback/controller. A joint method cannot be credited for a gain until fixed-axis ablations identify the cause.

## Mandatory nearest-threat set

| Baseline | Occupied idea | Required use |
|---|---|---|
| [TMRL](https://arxiv.org/abs/2605.12236) | context-smoothed adaptive action-support expansion | faithful reduced reproduction + fixed/uniform smoothing control |
| [SLSÂ²](https://arxiv.org/abs/2606.15594) | conformal latent error/support/constraints + robust SLS MPC | faithful Reacher reproduction + matched planner/safety control |
| [AdaptNC](https://arxiv.org/abs/2602.01629) | joint online score-geometry/threshold adaptation | matched feedback and buffer baseline for H2/H4 |
| [OOD conformalized SLS](https://arxiv.org/abs/2602.12047) | state-action weighted CP + SLS under drift | direct OOD calibration/control baseline |
| [Safe Planning via Iterative Policy Updates](https://arxiv.org/abs/2511.10586) | adversarial robust CP across interaction-induced policy shifts | assumption/theory comparison and matched port where viable |
| [Robust Conformal CBF/CLF](https://arxiv.org/abs/2606.15366) | sensitivity-derived shift budget across closed-loop policy updates | direct threat to generic policy-shift validity claim |
| [Conformal Policy Control](https://arxiv.org/abs/2603.02196) | risk-regulated exploration from a safe reference policy | direct safe-exploration theory/algorithm comparison |
| [SODA-MPC](https://arxiv.org/abs/2406.02436) | conformal OOD monitor + reachability fallback | generic monitor/fallback control |
| [Causal-JEPA](https://arxiv.org/abs/2602.11389) | object-level latent interventions/masking | representation equivalence baseline |
| [Delta-JEPA](https://arxiv.org/abs/2606.31232) | action-sensitive latent differences | action-effect representation baseline |
| [AdaJEPA](https://arxiv.org/abs/2606.32026) | online planâ€“actâ€“adaptâ€“replan | model-adaptation baseline |
| [ARCADE](https://arxiv.org/abs/2512.14331) | changepoint-aware Bayesian dynamics adaptation | mechanism-shift/adaptation control |

Feedback Covariate Shift, ACI/SAOCP/Conformal PID, risk-controlling prediction sets and performative risk control are foundational statistical controls. They are not automatically executable robot baselines; their assumptions and validity object must still appear in the comparison matrix.

## Tier P0 â€” first faithful and matched baselines

### DINO-WM â€” frozen strong representation

- Role: frozen DINOv2 patch features, action-conditioned predictor and goal-image CEM/MPC.
- Why: provides the â€œencoder frozen + learned dynamicsâ€ baseline and a concrete CEM implementation.
- Local strategy: pre-extract/cache features; train the approximately 19 M predictor; chunk CEM rollouts.
- Sources: [paper](https://arxiv.org/html/2411.04983v2), [official repository](https://github.com/gaoyuezhou/dino_wm).
- Reproduction state: `UNVERIFIED`; no code/checkpoint was present or executed.

### LeWorldModel (LeWM) + SIGReg â€” end-to-end JEPA

- Role: principal small end-to-end JEPA world-model baseline and architecture for controlled loss ablations.
- Why: authors describe a roughly 15 M parameter model with public code/data/checkpoints.
- Matched variants: full LeWM; no regularizer; same architecture with VISReg.
- Sources: [paper](https://arxiv.org/abs/2603.19312), [official repository](https://github.com/lucas-maes/le-wm), [LeJEPA/SIGReg paper](https://arxiv.org/abs/2511.08544), [SIGReg repository](https://github.com/galilai-group/lejepa).
- Reproduction state: `UNVERIFIED`.

### Deterministic bare action-conditioned latent predictor

- Role: minimal in-house control establishing what the architecture learns without causal/probabilistic/hierarchical additions.
- Design: same encoder/predictor/data as the selected matched JEPA; deterministic multi-horizon latent loss; no intervention-aware loss.
- Status: planned implementation, **not** an external reproduction.

### Common random-shooting and CEM/MPC planner

- Role: prevent planner differences from explaining model comparisons.
- Fixed matched fields: horizon, population, elites, iterations, action bounds, cost, warm start and number of model calls.
- Tests: bounds, elite updates, deterministic seed, horizon one, NaN/Inf costs, batch/chunk equivalence and execute-first-action receding horizon.
- Status: planned implementation.

## Tier P1 â€” uncertainty and non-JEPA controls

### SLSÂ² / Pixels to Proofs â€” mandatory safe-planning baseline

- Role: strongest direct threat to H2/H5; LeWM-style JEPA with Markov latent differences, multistep loss, SIGReg/temporal straightening, state-action error ellipsoids, conformal latent support/constraint calibration and GPU SLS robust MPC.
- Sources: [paper](https://arxiv.org/abs/2606.15594), [project](https://trustworthyrobotics.github.io/SLS-squared/), [official code](https://github.com/trustworthyrobotics/SLS-squared).
- Faithful variants: full SLSÂ², constrained iLQR without tubes, without latent-ID constraint, nominal iLQR, HJ-filtered and Latent Policy Barrier.
- Guarantee scope: probabilistic latent tube containment conditional on exchangeable residual scores, error-set containment and robust correctness of the linearized SLS controller; not unconditional physical safety.
- Reproduction risk: no release, lockfile/checkpoints/datasets verified locally; many task-specific scripts/default paths and editable third-party dependencies. The paper uses RTX 4090/64 GB; 12 GB Reacher feasibility is plausible but unverified.
- Fairness audit: verify code-level frame skip. The paper describes frame skip 1 for its model while several baseline configurations use frame skip 5. Produce faithful and matched tables.

### TMRL â€” mandatory action-support adaptation baseline

- Role: context-smoothed policy pretraining and RL selection of a diffusion timestep/exploration level; direct threat to generic â€œadaptive explorationâ€ claims.
- Sources: [paper](https://arxiv.org/abs/2605.12236), [project](https://weirdlabuw.github.io/tmrl/), [official code](https://github.com/matthewh6/tmrl).
- Faithful variants: BC/base policy, fixed smoothing levels, TMRL, DSRL, RLPD/PostBC where compatible, and TMRL with the paperâ€™s manual maximum-timestep cap.
- Safety baseline: TMRL+generic SLSÂ² shield. Beating TMRL or SLSÂ² separately is insufficient.
- Reproduction risk: Python 3.11, CUDA 12.x, JAX/PyTorch/openpi and patched Transformers; VLA experiments require resources beyond 12 GB. Begin with OGBench PointMaze/Cube small policies, not Ï€0.

### AdaptNC â€” mandatory adaptive-calibration baseline

- Role: direct threat to any claim about jointly adapting nonconformity geometry and threshold under environment, policy or sensor change.
- Source: [paper](https://arxiv.org/abs/2602.01629); official-code availability and license remain to be audited.
- Matched fields: same residual features, feedback timing/censoring, replay size, update frequency, target level and compute.
- Required report: coverage by regime/worst window, volume, empty/vacuous sets, transition instability and label/sample cost.

### Weighted OOD conformalized SLS

- Role: direct threat to state-action-conditioned error sets and robust SLS under distributional drift.
- Source: [paper](https://arxiv.org/abs/2602.12047); code/reproduction status unverified locally.
- Matched fields: same learned dynamics, state/action inputs, density/covariance information, calibration count, SLS horizon and solver budget.
- Scope audit: distinguish reported drift assumptions from arbitrary physical/sensor concept shift and from visual latent representation drift.

### Robust policy-update and safe-exploration controls

- **Iterative adversarially robust conformal planning:** [arXiv:2511.10586](https://arxiv.org/abs/2511.10586).
- **Robust conformal CBF/CLF policy updates:** [arXiv:2606.15366](https://arxiv.org/abs/2606.15366).
- **Conformal Policy Control:** [arXiv:2603.02196](https://arxiv.org/abs/2603.02196).
- **SODA-MPC:** [arXiv:2406.02436](https://arxiv.org/abs/2406.02436).

For each, first map assumptions: safe reference policy, observed state versus pixels, likelihood ratios/shift budgets, episodic versus intra-episode updates, bounded losses, external-agent reactivity, fallback guarantees and available labels. A port is called matched, never faithful, unless the original setting is reproduced.

### VISReg loss swap

- Role: anti-collapse regularizer comparison under identical model/data/compute.
- Sources: [paper](https://arxiv.org/html/2606.02572v1), [official repository](https://github.com/HaiyuWu/visreg).
- Constraint: do not reproduce large H100/ImageNet pretraining; evaluate the published loss in the small world-model architecture and label it adapted.

### PlaNet/RSSM

- Role: stochastic generative non-JEPA world model with latent planning and CEM.
- Sources: [ICML paper](https://proceedings.mlr.press/v97/hafner19a/hafner19a.pdf), [official repository](https://github.com/google-research/planet).
- Matched strategy: same observations, goal cost and CEM budget; retain a faithful report separately because adaptation changes the original task.

### PETS ensemble â€” privileged-state uncertainty anchor

- Role: probabilistic ensemble + trajectory sampling + MPC/CEM.
- Sources: [NeurIPS paper](https://papers.neurips.cc/paper/7725-deep-reinforcement-learning-in-a-handful-of-trials-using-probabilistic-dynamics-models.pdf), [authorsâ€™ repository](https://github.com/kchua/handful-of-trials).
- Constraint: label as `oracle/state` when it uses privileged state; never compare directly with an RGB model as if inputs were equal.

### Probabilistic JEPA candidates

- VJEPA has a paper and an official but minimal repository; execute upstream toy code before any matched reimplementation: [paper](https://arxiv.org/abs/2601.14354), [repository](https://github.com/YongchaoHuang/VJEPA).
- Var-JEPA provides a variational formulation but no verified official code was located: [paper](https://arxiv.org/abs/2603.20111).
- Initial matched baseline: diagonal Gaussian latent predictor plus a 3-member preliminary/5-member claim ensemble, trained sequentially.
- Constraint: the matched implementation is ours, not a faithful reproduction of a method without equivalent sequential action-conditioned code.

## Tier P2/P3 â€” strong external anchors

| Baseline | Role | Why not matched initially | Source |
|---|---|---|---|
| TD-MPC2 | strong decoder-free model-based RL | reward/value/policy, online data and trajectory optimizer differ | [paper](https://openreview.net/forum?id=Oxh5CstDJU), [repo](https://github.com/nicklashansen/tdmpc2) |
| DreamerV3 | strong imagination-trained agent | actor-critic policy, no decision-time CEM equivalence | [paper](https://www.nature.com/articles/s41586-025-08744-2), [repo](https://github.com/danijar/dreamerv3) |
| V-JEPA 2-AC | action-conditioned JEPA reference | reported encoder/predictor scale is unsuitable for 12 GB training | [paper](https://arxiv.org/html/2506.09985v1), [repo](https://github.com/facebookresearch/vjepa2) |

## Required causal and novelty controls

The original mechanism must compare directly, when code/protocol permit, against:

- **Causal-JEPA:** object slots, intervention-like masking, auxiliary actions/proprioception and control; [paper](https://arxiv.org/html/2602.11389v1), [code](https://github.com/galilai-group/cjepa).
- **Delta-JEPA:** action-sensitive latent differences; [paper](https://arxiv.org/html/2606.31232v1).
- **Weakly supervised causal representation learning:** identifiability assumptions and intervention-pair recovery; [paper/code](https://github.com/Qualcomm-AI-research/weakly-supervised-causal-representation-learning).
- **Interventional CRL:** identifiable causal representation methods; [official code](https://github.com/facebookresearch/CausalRepID).
- **TMRL + uniform/random/saliency smoothing:** required to show an intervention-derived kernel adds more than generic augmentation.
- **SLSÂ² IID/global CP + weighted/online CP alternatives:** required to isolate any claimed validity under shift.
- **Causal-ACT-style observation selection:** intervention-based causal-confusion control in imitation learning; [paper](https://arxiv.org/abs/2507.22380). It tests whether the proposed partition is only causal feature selection.
- **Oracle/random/generic learned mechanism partitions:** the oracle is the first kill test; if it gives no decision benefit, do not train a causal partition.
- **AdaJEPA and ARCADE:** model adaptation and changepoint-aware dynamics controls; compare full, predictor-only, module-only and score-only updates.

These comparisons may begin as conceptual/equivalence audits. Their published metrics are not reproduced merely by citing them.

## Reproduction sequence

1. Pin commit, license and environment; record expected upstream command/metric.
2. Run an official checkpoint smoke on one small task.
3. Reproduce one faithful result or document why it fails.
4. Implement the shared synthetic integration dataset for plumbing only.
5. Use CausalWorld reaching for plumbing and pushing/manipulation for control.
6. Reproduce reduced TMRL on OGBench PointMaze/Cube and reduced SLSÂ² on Reacher before their combination.
7. Reproduce or faithfully audit AdaptNC and weighted OOD SLS; port the closest policy-update/safe-exploration control only after its assumptions map.
8. Run the state-first oracle-partition kill test before training causal visual modules.
9. Run one debug seed for DINO-WM, LeWM, Causal-JEPA/Delta-JEPA controls, bare deterministic, LeWM+VISReg and PlaNet.
10. Inspect collapse, action sensitivity, mechanism localization, multi-step drift, closed-loop success, coverage/vacuity, stale-certificate reuse and adversarial planner exploitation.
11. Only then run three preliminary seeds; five/power-based seeds follow a preregistered gate.

## 12 GB feasibility

- Plausible Tier 1: LeWM-scale model, small PlaNet, frozen/precomputed DINO-WM predictor, loss swaps and sequential ensembles at 96â€“128 px.
- Main VRAM/latency risk: CEM population Ã— horizon Ã— tokens; evaluate in chunks without autograd.
- Do not attempt full V-JEPA 2-AC training locally.
- Do not attempt TMRL Ï€0/VLA reproduction locally; use its small flow-policy path.
- SLSÂ² Reacher is the first robust-planning target; chunk MPPI/SLS computations and rebenchmark every reduction because it changes the faithful protocol.
- Upstream published training times or VRAM are not extrapolated to the userâ€™s GPU; benchmark them on the actual RTX 5070 Ti.

## Baseline gate

No original component enters a main experiment until the minimal deterministic JEPA, frozen-encoder dynamics, non-JEPA stochastic model and common planner pass clean smoke/reproduction reports; the reduced TMRL/SLSÂ² path is understood; and the oracle-partition kill test passes. The strongest validation baselineâ€”not the easiest oneâ€”sets the comparison.
