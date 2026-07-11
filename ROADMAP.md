# Executable research roadmap

Version: 0.3 â€” 2026-07-11
Current milestone: **M0 â€” bootstrap, source audit and novelty gate**

## Programme logic

The thesis proceeds through killable claims, not architecture assembly. A milestone is complete only when its code, data version, protocol, runs and report are traceable. â€œWrittenâ€, â€œimplementedâ€, â€œauthor-reportedâ€, â€œreproducedâ€ and â€œverifiedâ€ are distinct states.

## Milestone overview

| Milestone | Scientific question | Depends on | Exit evidence |
|---|---|---|---|
| M0 | Is the project executable and is a novelty gap still plausible? | supplied materials | clean scaffold, living review, source/code audits, exact claim/assumptions |
| M1 | Does endogenous support expansion materially invalidate calibration, and do existing methods already solve it? | M0 | faithful/matched baselines + two-domain invalidation benchmark |
| M2 | Can interventions recover control-useful transition mechanisms? | M1 | oracle kill test + learned mechanism gains over causal/action-sensitive controls |
| M3 | Can mechanism structure transport calibration non-vacuously? | M2 | coverage/efficiency versus weighted/adaptive/policy-shift CP + formal review |
| M4 | Can exploration and adaptation improve utility without stale validity? | M2/M3 | joint successâ€“risk Pareto gain, certificate lineage, rollback/retention |
| M5 | Does the core survive long-horizon, sensor and real/HIL stress? | M4 | conditional CALVIN/LIBERO/event/closed-loop evidence |
| M6 | Do the studies form a defensible thesis? | verified core studies | claim matrix, negative results, independent reproductions, institutional gates |

## M0 â€” Bootstrap and novelty gate

| ID | Task | Dependencies | Success criterion | Main risk | State |
|---|---|---|---|---|---|
| M0.1 | Audit workspace and operational contract | none | dated evidence inventory | treating absence as evidence | complete |
| M0.2 | Establish actual Git root and project license | human confirmation | commit history and no unrelated files | initializing wrong project | blocked/partial |
| M0.3 | Build locked Python/CLI/test scaffold | M0.2 | `uv sync --frozen`; lint/type/test/smoke | incompatible stack | pending |
| M0.4 | Build tiny causal POMDP/SCM path | M0.3 | dataâ†’modelâ†’calibrationâ†’plannerâ†’report test | toy test gives false confidence | pending |
| M0.5 | Recover/audit seed notes and prior projects | artifacts supplied | commit/license/commands/results audit | unavailable/contaminated sources | blocked |
| M0.6 | Audit ten nearest papers and three codebases | ongoing literature | mechanism/assumption/equivalence matrix | fast-moving literature | in progress |
| M0.7 | Audit TMRL, SLSÂ², AdaptNC, weighted OOD SLS and policy-update CP code | M0.2 | pinned commits, licenses, faithful commands | paper mistaken for reproduction | pending |
| M0.8 | Confirm USC programme/CAPD requirements | programme/supervisor data | dated official programme record | institutional drift | partial |

### M0 novelty gate

- The proposed sentence is narrower than TMRL, SLSÂ², AdaptNC, weighted OOD SLS, Conformal Policy Control and robust policy-update CP.
- The formal setting specifies observations, actions, mechanisms, support/overlap, feedback censoring, policy/model versions, risk and fallback.
- An equivalence experiment can falsify causal value.
- No empirical claim exists without a run ID.

## M1 â€” Reproduction and invalidation benchmark

### M1-A: faithful reduced reproductions

1. TMRL small-policy path on OGBench PointMaze/Cube; no VLA reproduction on 12 GB.
2. SLSÂ² Reacher under its intended calibration regime.
3. AdaptNC score/threshold adaptation on a small dynamic-control stream.
4. weighted OOD conformalized SLS on a low-dimensional control case.
5. audit/port the closest robust conformal policy-update method and Conformal Policy Control where assumptions map.

Each has a faithful table and a separate matched table. Failure to reproduce is logged, not hidden.

### M1-B: matched baseline suite

- tiny causal POMDP with known graph and exact safety cost;
- state-first CausalWorld before pixels;
- frozen encoder + action dynamics, deterministic JEPA, LeWM/SIGReg, Causal-JEPA/Delta-JEPA-compatible controls and a stochastic non-JEPA model;
- one common CEM/MPC interface and a privileged-state oracle;
- separate train/validation/calibration/recalibration/IID-test/OOD-test roles.

### M1-C: phenomenon H0

Freeze the model and vary the deployed policy/smoothing; freeze the policy and vary physics/sensor mechanisms; then combine them. Measure whether calibration from the base policy undercovers TMRL/adversarial proposals even when a global support score appears nominal.

### M1 gate

- At least two domains show a material, preregistered invalidation phenomenon.
- The effect is not restricted to an extreme synthetic shift.
- weighted OOD SLS, AdaptNC, Conformal Policy Control or robust policy-update CP does not already restore useful coverage/utility.
- If existing methods solve the setting at matched compute/feedback, pivot or stop the central line.

## M2 â€” Mechanism-indexed latent dynamics

### Stage M2.0: oracle kill test

Use the known CausalWorld/SCM partition to compare no smoothing, uniform TMRL, random partition and oracle mechanism-preserving smoothing. Do not train a causal representation first.

**Kill rule:** if the oracle partition does not improve the coverageâ€“risk/success frontier, stop H1/H7.

### Stage M2.1: learn the partition

- persistent entity/effect modules;
- action-conditioned latent deltas;
- intervention-target sparsity;
- stability of unaffected mechanisms across contexts;
- controllable/intent/nuisance/safety-parent separation.

### Required comparisons

Causal-JEPA, Delta-JEPA, weakly supervised/interventional CRL, generic clustering, saliency/attention/gradient partitions, no-intervention learning and privileged oracle.

### M2 gate

- learned modules improve a preregistered intervention metric and compositional closed-loop control;
- effect survives matched data/capacity/planner/compute;
- deployment uses no intervention ID;
- equivalence tests reject the explanation â€œgeneric partition/regularizationâ€.

## M3 â€” Mechanism-conditioned calibration transport

### Stage M3.1: formalization

Define the admissible shift class, mechanism compatibility, support/overlap, outcome feedback and certificate version. Seek a finite-horizon risk/coverage result with explicit terms for calibration, mechanism identification, transport/shift budget and control/model error. A mathematical reviewer must attempt to refute the proof.

### Stage M3.2: empirical calibration matrix

Cross every policy/model/smoothing version with current, stale, global, weighted, adaptive and mechanism-conditioned calibrations. Include executed-only, delayed and censored feedback.

### M3 gate

- empirical simultaneous trajectory coverage is reported by horizon and regime;
- mechanism-conditioned transport reduces volume/vacuity or new-label cost at matched coverage;
- false-valid rate and worst-window gap improve versus AdaptNC, weighted CP and robust policy-update controls;
- outside-assumption behavior revokes the claim and triggers abstention/fallback;
- no generic arbitrary-OOD safety language appears.

## M4 â€” Joint exploration, planning and reversible adaptation

### Stage M4.1: support expansion

Compare `{BC/no smoothing, TMRL, TMRL+cap, random/saliency/learned/oracle partitions}` under identical proposal and compute budgets.

### Stage M4.2: joint controller

The controller co-selects action chunks, smoothing level and applicable calibration regime, with explicit task, risk, support and fallback terms. Compare against `{SLSÂ², weighted OOD SLS, AdaptNC, Conformal Policy Control, TMRL+SLSÂ², TMRL+AdaptNC, robust policy-update CP}`.

### Stage M4.3: adaptation

Run `D1â†’D2â†’D3â†’D1`. Version every model, policy, score, kernel and calibration artifact; update only affected modules; limit updates; retain protected replay; detect degradation and roll back.

### M4 gate

- successâ€“risk Pareto improvement versus the strongest generic composition;
- no improvement solely from inaction/fallback;
- lower false-safe and adaptation-harm rates;
- recovery/retention benefit over AdaJEPA, ARCADE/full and score-only adaptation;
- latency and memory meet the declared deployment budget.

## M5 â€” Conditional extensions

### M5-A: long horizon

Use CALVIN or a verified alternative only if M4 passes. Compare flat and HWM-style multiscale planning at equal model calls/wall time. Promote hierarchy only if cross-scale risk/validity allocation adds a new mechanism.

### M5-B: continual real-robot distribution

Use one LIBERO suite first. BridgeData V2 or a small DROID subset supports offline external validation, not causal safe-exploration claims.

### M5-C: events and physical/HIL validation

EVIMO2 diagnoses persistence/sensor shift; EvTTC diagnoses fast perception/latency. Control claims require commanded/executed actions, synchronized sensors, a conservative external envelope, watchdog, rollback, emergency stop and human authorization.

## M6 â€” Thesis integration

- map every conclusion to hypothesis â†’ protocol â†’ code/data version â†’ runs â†’ metric/figure â†’ limitation;
- retain failed reproductions, null effects and killed branches;
- obtain two clean independent reproductions of central results;
- complete internal conference-style and tribunal-style red-team reviews;
- verify current USC/CAPD requirements and thesis route;
- compile thesis, supplements, papers, slides and release without manual edits.

## Cross-cutting risks and pivot triggers

| Risk | Early warning | Mitigation | Pivot trigger |
|---|---|---|---|
| novelty is integration | generic composition matches | equivalence matrix and direct baselines | no mechanism-specific effect |
| causal identifiability is unsupported | partitions unstable/privileged | explicit SCM assumptions and oracle gap | learned partition adds no value |
| missing overlap makes safety unknowable | extreme weights/rejections | no-free-lunch analysis + fallback | candidate action lacks support |
| conformal claim is laundered | validity type/assumptions omitted | mandatory guarantee-scope block | silent undercoverage |
| safety by inaction | success/fallback collapses | fixed-success/fixed-risk frontiers | no non-trivial operating region |
| selective feedback biases monitor | rejected actions have no outcomes | propensities/censoring audit and HIL oracle | ratios/feedback unavailable |
| stale certificate after update | calibration version mismatch | immutable lineage and hard invalidation | any stale artifact used |
| planner exploits model | predicted/real divergence | adversarial CEM and support tests | exploitation persists |
| 12 GB/storage limits | OOM/dataset accumulation | state-first, 96â€“128 px, streaming/chunking | minimal falsification cannot run |
| conditional extensions dilute thesis | core gates unfinished | hierarchy/events remain optional | no direct central-question evidence |
