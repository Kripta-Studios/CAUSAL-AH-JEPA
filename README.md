# CAUSAL-AH-JEPA

**Causal, Adaptive and Hierarchical Joint-Embedding Predictive Architectures for Uncertainty-Aware Safe Long-Horizon Control**

CAUSAL-AH-JEPA is a doctoral research programme on action-conditioned visual latent world models. The intended observations are RGB, event streams, proprioception and actions. This repository is currently an audited research plan, not evidence that the proposed architecture works.

## Status on 2026-07-11

- **Active milestone:** M0 â€” bootstrap, source audit and novelty gate.
- **Repository evidence:** the supplied workspace contained the operational contract but no source package, tests, configurations, datasets, Git history, experiment logs or scientific results.
- **Verified scientific results:** none.
- **Reproduced baselines:** none.
- **Approved claims:** none; every research hypothesis is `proposed`.
- **Next empirical objective:** a small, matched baseline and equivalence suite before implementing an original method.

## Central doctoral line after the 2026 literature update

> **Mechanism-conditioned validity for safe action-support expansion in visual latent world models.**

The central question is:

> Can an action-conditioned visual JEPA identify which transition and safety mechanisms remain invariant well enough to decide when calibration evidence may be transported, when action support may be expanded, and when the controller must recalibrate, abstain or roll back under policy, model, dynamics and sensor shifts?

This formulation is deliberately narrower than the project title. It connects causal representation, uncertainty and safe adaptation through one failure mode: the agent changes the distribution on which its own world model and risk certificate were validated.

## Why the scope changed

[TMRL](https://arxiv.org/abs/2605.12236) already learns a context-smoothing level that broadens action support. [SLSÂ²](https://arxiv.org/abs/2606.15594) already combines LeWorldModel-style JEPA dynamics, conformal latent error/support/constraint sets and robust SLS MPC. Their direct composition is a baseline, not a thesis contribution.

The generic follow-up â€œmake conformal safety valid after policy shiftâ€ is also occupied or strongly threatened by [feedback-covariate-shift conformal prediction](https://arxiv.org/abs/2202.03613), [iterative adversarially robust conformal planning](https://arxiv.org/abs/2511.10586), [robust conformal CBF/CLF policy updates](https://arxiv.org/abs/2606.15366), [AdaptNC](https://arxiv.org/abs/2602.01629) and [weighted OOD conformalized SLS](https://arxiv.org/abs/2602.12047). Broad claims about causal, action-sensitive, adaptive and hierarchical JEPA are further narrowed by [Causal-JEPA](https://arxiv.org/abs/2602.11389), [Delta-JEPA](https://arxiv.org/abs/2606.31232), [AdaJEPA](https://arxiv.org/abs/2606.32026) and [HWM](https://arxiv.org/abs/2604.03208).

The prospective originality is therefore not â€œadaptive conformal JEPAâ€. It is the still-unverified use of intervention-derived mechanism structure to:

1. learn controllable, exogenous and safety-relevant transition modules;
2. decide which calibration evidence can be reused across compatible mechanisms;
3. expand action support only along declared mechanism-preserving context directions;
4. localize model adaptation and invalidate stale calibration artifacts;
5. abstain, fall back or roll back when the assumptions cannot be supported.

## Core hypotheses and conditional extensions

- **Core H1:** mechanism-indexed latent dynamics improve intervention localization and compositional closed-loop transfer over matched Causal-JEPA, Delta-JEPA, predictive JEPA and non-JEPA controls.
- **Core H2:** mechanism-conditioned calibration transport is less vacuous or sample-hungry at matched empirical coverage than global, weighted and adaptive conformal baselines for a declared shift family.
- **Core H7/H5:** mechanism-preserving context smoothing improves the successâ€“risk frontier over TMRL, caps, non-causal masks and generic safety shields.
- **Core H4:** selective module adaptation with calibration invalidation and rollback recovers from continual shifts with less harm and forgetting than AdaJEPA/full/score-only adaptation.
- **Conditional H3:** hierarchy is promoted only if it adds risk allocation or equal-budget long-horizon value beyond HWM-style planning.
- **Conditional H6:** events are promoted only if they improve a closed-loop decision at matched latency/bandwidth; EVIMO2 or EvTTC perception alone is not control evidence.

## Evidence and kill policy

- No novelty label is authorized before the ten-nearest-paper audit and equivalence ablations.
- No safety claim is authorized without the exact mathematical event, horizon, assumptions, feedback availability and failure behavior.
- A method that achieves low risk mainly by refusing to act fails the thesis gate.
- The central line is killed or narrowed if causal structure does not improve control, calibration efficiency or the fixed-success/fixed-risk frontier against AdaptNC, robust policy-update methods and generic shields.
- Claims move from `proposed` only through preregistered experiments, sealed split hashes, registered runs, all seeds and an independent clean reproduction.

## Milestone sequence

1. **M0:** installable scaffold, living review and source/code audits.
2. **M1:** faithful and matched reproduction suite on synthetic dynamics, CausalWorld and reduced upstream tasks.
3. **M2:** mechanism-indexed causal latent dynamics.
4. **M3:** mechanism-conditioned calibration transport and assumption monitoring.
5. **M4:** validity-aware support expansion and reversible adaptation.
6. **M5:** conditional long-horizon/event/real-system stress tests.
7. **M6:** thesis synthesis and independent reproduction.

## Documentation map

| File | Purpose |
|---|---|
| `ROADMAP.md` | dependencies, gates, risks and kill criteria |
| `RESEARCH_GAPS.md` | surviving research gap and occupied formulations |
| `HYPOTHESES.md` | operational hypotheses and rejection criteria |
| `EXPERIMENT_REGISTRY.md` | planned/executed experiment ledger |
| `DATASETS.md` | dataset roles and IID/OOD/continual split protocols |
| `BASELINES.md` | faithful, matched and novelty-threatening baselines |
| `REPRODUCIBILITY.md` | provenance, calibration lineage and clean-room rules |
| `THESIS_PLAN.md` | tribunal-facing contribution and chapter/publication plan |
| `TODO.md` | next executable tasks in dependency order |
| `research/literature/doctoral_line_2026_07_11.md` | literature-backed scope decision |
| `research/novelty/threats.md` | living threat map and rejected novelty formulations |

## Hardware policy

The declared local target is an RTX 5070 Ti with 12 GB VRAM, not visible in this environment. Tier-1 work targets small models, mixed precision, accumulation, activation checkpointing, streaming and short falsification runs. No large-scale experiment begins until the mechanism wins under a controlled small protocol.
