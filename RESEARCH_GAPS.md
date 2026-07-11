# Research gaps and novelty threats

Version: 0.3 â€” 2026-07-11
Evidence state: **literature-backed problem formulation only; no novelty claim or empirical result is verified**.

## Priority gap â€” causal transport of validity under endogenous support shift

Existing methods separately cover important parts of the original proposal:

- TMRL expands action support through learned context smoothing.
- SLSÂ² calibrates latent error, support and safety constraints for robust latent MPC.
- weighted OOD conformalized SLS treats distributional drift;
- AdaptNC adapts score geometry and threshold online;
- adversarially robust conformal planning and conformal CBF/CLF methods treat policy-induced shift;
- Causal-JEPA, Delta-JEPA, AdaJEPA and HWM occupy broad causal/action-sensitive/adaptive/hierarchical JEPA formulations.

The surviving candidate gap is narrower:

> Current methods do not yet establish, for visual action-conditioned latent world models, whether intervention-derived mechanism structure can justify selective reuse of calibration evidence and selective expansion of action support when the policy, model, dynamics or sensor changes endogenously.

This gap is provisional. The full novelty audit and direct equivalence experiments may close it.

## G1 â€” Mechanism-indexed latent state

Action-conditioned prediction is not enough to identify which persistent entity or transition mechanism an action changes. Object masking, latent deltas and action decoders are already covered by Causal-JEPA and Delta-JEPA.

- **Falsifiable opportunity:** intervention-trained modules localize affected mechanisms, preserve invariant mechanisms across nuisance contexts and improve compositional closed-loop transfer at matched compute.
- **Decisive failure:** improvements are probe-only, disappear with matched planner/capacity, require intervention labels online, or are matched by random/generic learned partitions.
- **Required threats:** Causal-JEPA, Delta-JEPA, weakly supervised/interventional causal representation learning, object-centric dynamics and a privileged-state oracle.

## G2 â€” Mechanism-conditioned calibration transport

Generic IID, weighted, adaptive and policy-shift-aware conformal methods are not open novelty. The possible gap is whether causal modularity can identify when a residual distribution remains relevant and pool data only across compatible mechanisms.

- **Falsifiable opportunity:** at matched empirical finite-horizon coverage, mechanism-conditioned transport reduces set/tube volume, vacuity or newly labelled calibration samples under a predeclared intervention family.
- **Decisive failure:** coverage fails silently, the method merely reimplements density weighting/changepoint detection, labels unavailable online are used, or AdaptNC/weighted CP/policy-shift budgets match it.
- **Required scope:** exact validity object, feedback timing, censoring, shift family, mechanism-identification error and behavior outside assumptions.

## G7 â€” Mechanism-preserving support expansion

TMRL intentionally broadens the visited stateâ€“action distribution. A generic shield may either erase that benefit or accept proposals outside the evidence used to calibrate it.

- **Falsifiable opportunity:** context corruption restricted to directions that preserve declared safety mechanisms/admissible actions expands useful support with fewer dangerous proposals and less calibration invalidation.
- **Decisive failure:** a hard timestep cap, uniform/random/saliency mask or TMRL plus SLSÂ²/AdaptNC gives the same successâ€“risk frontier.
- **Required evidence:** intervention-derived versus oracle/random/saliency partitions; safe action coverage; risk at fixed success; success at fixed risk; abstention and infeasibility; adversarial model-exploitation tests.

## G4 â€” Local, reversible adaptation with valid lineage

AdaJEPA covers online latent-world-model adaptation and ARCADE covers changepoint-aware Bayesian dynamics. AdaptNC covers score adaptation. The candidate gap is coordinated localization: update only mechanisms judged changed, invalidate every dependent certificate, and roll back on degradation.

- **Falsifiable opportunity:** faster recovery and lower forgetting/harm with fewer samples than full, predictor-only, score-only and generic adapter updates.
- **Decisive failure:** the detector confuses transient noise with mechanism change; stale calibration is reused; rollback is frequent; or gains use unavailable supervision.

## Conditional G3 â€” Hierarchy

Hierarchical planning with multiscale world models is already strongly occupied by HWM and related temporal abstraction.

- Promote only if risk/validity must be allocated across scales and the mechanism beats flat and HWM-style planning at equal wall time/model calls.
- Otherwise hierarchy is an engineering option or validation axis, not a doctoral contribution.

## Conditional G6 â€” Events

Event cameras may expose fast or sensor-specific shifts, but event fusion is not novelty and EVIMO2/EvTTC do not provide the action channel needed for closed-loop causal control claims.

- Promote only if asynchronous events reduce detection delay or decision risk at matched sensing latency/bandwidth in a closed-loop/HIL system.
- Otherwise events remain an external sensor-shift diagnostic.

## Dataset coherence risk

CausalWorld/CausalVerse, DROID/BridgeData, CALVIN/LIBERO and EVIMO2/EvTTC do not share action, sensor or causal semantics. A common software interface cannot manufacture a common scientific population. Each dataset must serve one hypothesis, with dataset-specific claims and heads.

## Priority matrix

| Gap | Doctoral role | First test | Priority |
|---|---|---|---:|
| G1 mechanism state | enabling scientific mechanism | synthetic SCM + CausalWorld/CausalVerse | 1 |
| G2 calibration transport | central formal/statistical contribution | frozen model, controlled mechanism shifts | 1 |
| G7 support expansion | central decision/control contribution | reduced TMRL + CausalWorld | 1 |
| G4 reversible adaptation | integration after G1/G2 | `D1â†’D2â†’D3â†’D1` | 2 |
| G3 hierarchy | conditional extension | CALVIN/long-horizon simulation | 4 |
| G6 events | conditional external validation | EVIMO2/EvTTC then HIL/closed loop | 4 |

## Mandatory novelty gate

Before a contribution is called original:

1. state the mechanism and assumptions in a falsifiable sentence;
2. audit the ten nearest primary papers and three nearest codebases;
3. reproduce the strongest executable representatives;
4. create an assumption/mechanism/data/compute comparison table;
5. implement an equivalence ablation capable of proving the method is an existing technique in disguise;
6. preregister the minimum practical effect and kill criterion;
7. obtain human novelty review;
8. retain the claim as `proposed` until clean reproduction.

See `research/novelty/threats.md` for the current threat matrix. The present conclusion is not that a novelty gap exists, but that this is the narrowest worthwhile gap to test next.
