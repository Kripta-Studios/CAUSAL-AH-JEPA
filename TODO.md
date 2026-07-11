# Next executable work

Updated: 2026-07-11
Active milestone: **M0 â€” bootstrap, source audit and novelty gate**

## P0 â€” unblock repository and governance

- [ ] Confirm this workspace is the intended project root and initialize a real Git repository.
- [x] Place and audit the supplied root `AGENTS.md`.
- [ ] Choose a project license; do not infer one.
- [ ] Supply or mark unavailable the five seed documents listed by `AGENTS.md`.
- [ ] Supply URLs/local copies and expected commits for E-JEPA-TTC and SoftNav-JEPA.
- [ ] Confirm the exact USC doctoral programme, supervisor/CAPD route, thesis language and expected enrolment year.

## P1 â€” close the novelty gate before method code

- [x] Record the scope pivot to mechanism-conditioned validity under endogenous support shift.
- [x] Mark TMRL+SLSÂ² and generic adaptive conformal policy-shift safety as non-novel formulations.
- [ ] Complete a ten-nearest-paper matrix including TMRL, SLSÂ², Causal-JEPA, Delta-JEPA, AdaptNC, weighted OOD SLS, Conformal Policy Control, both robust policy-update papers, Causal-ACT and relevant foundations.
- [ ] Pin/audit code, license and exact assumptions for TMRL, SLSÂ², AdaptNC and weighted OOD SLS.
- [ ] Audit code/port feasibility for robust conformal CBF/CLF policy updates, SODA-MPC and Conformal Policy Control.
- [ ] Write the formal setting: partial observability, mechanism family, support/overlap, feedback censoring, policy/model versions, risk event and fallback contract.
- [ ] Design the equivalence matrix `{oracle, random, saliency, attention/gradient, generic learned, intervention-learned partition}`.
- [ ] Obtain human/supervisor review of the narrowed one-sentence contribution.

## P2 â€” M0 engineering scaffold

- [ ] Add `pyproject.toml`, `uv.lock`, `src/cahjepa`, CLI and Makefile.
- [ ] Add a tiny causal POMDP/SCM with exact mechanisms, actions, safety cost and no-overlap cases.
- [ ] Add dataâ†’world-modelâ†’calibrationâ†’plannerâ†’report CPU smoke path.
- [ ] Add ruff, mypy, pytest, pre-commit and CI with versions verified from official compatibility sources.
- [ ] Add unit/property tests for shapes, seeds, leakage, quantile indexing, simultaneous trajectory coverage, abstention and solver failures.
- [ ] Add immutable model/policy/kernel/score/calibration lineage and stale-artifact rejection tests.
- [ ] Add feedback modes: full simulator oracle, executed-only, delayed and safety-filter-censored.
- [ ] Audit the real RTX 5070 Ti: driver, CUDA/PyTorch, BF16/FP16, peak VRAM and chunked CEM throughput.

## P3 â€” data and split prerequisites

- [ ] Create CausalWorld and CausalVerse registry, license, manifest, checksum and validation records before use.
- [ ] Define a small factorial CausalWorld pilot over physics, appearance, goal/intent and sensor/actuator factors.
- [ ] Seal IID, physical, visual, sensor, compositional, policy-OOD, counterfactual and `D1â†’D2â†’D3â†’D1` splits.
- [ ] Create a calibration-policy matrix with current and deliberately stale artifact versions.
- [ ] Create `research/protocols/test_access_log.csv` before any sealed partition exists.
- [ ] Register OGBench/Reacher only for faithful reduced reproductions.
- [ ] Defer BridgeData/DROID, CALVIN, LIBERO, EVIMO2 and EvTTC downloads until their admission gates pass.

## P4 â€” M1 reproductions and phenomenon H0

- [ ] Reproduce TMRL small policy on OGBench; do not attempt Ï€0/VLA locally.
- [ ] Reproduce SLSÂ² Reacher under the intended calibration regime.
- [ ] Reproduce/audit AdaptNC and weighted OOD conformalized SLS.
- [ ] Map and, if viable, port the nearest robust policy-update CP and Conformal Policy Control baselines.
- [ ] Build faithful and matched tables; audit frame skip, history, horizon, planner and feedback differences.
- [ ] Freeze dynamics/model and vary base, fixed-smoothing, TMRL-adaptive and adversarial-CEM policies.
- [ ] Freeze policy and vary physical/sensor mechanisms; then combine shifts.
- [ ] Continue only if undercoverage/false-valid behavior is material in two domains and not already solved by a baseline at matched utility.

## P5 â€” first scientific kill gate

- [ ] Run state-first CausalWorld with no smoothing, uniform TMRL, random partition and privileged oracle mechanism-preserving smoothing.
- [ ] Measure successful-action coverage, severity, score-distribution shift, simultaneous coverage, abstention and infeasibility.
- [ ] **Stop H1/H7 if the oracle partition does not improve the successâ€“risk/coverage frontier.**
- [ ] Only after a pass, preregister and implement learned mechanism modules.

## P6 â€” core programme after the kill gate

- [ ] H1: learn/evaluate mechanism-indexed latent dynamics versus Causal-JEPA, Delta-JEPA and non-causal partitions.
- [ ] H2: compare global, weighted, adaptive, policy-sensitivity and mechanism-conditioned calibration at matched feedback/coverage.
- [ ] H5/H7: compare TMRL, caps and generic shields with joint action/smoothing/calibration selection.
- [ ] H4: versioned selective adaptation with replay, update limits, degradation detector and rollback.
- [ ] Run one debug seed, then three preliminary seeds; run five/power-based final seeds only after gates.
- [ ] Retain all failed, null and negative results.

## Conditional work, not current scope

- [ ] LIBERO continual validation only after the joint core passes.
- [ ] CALVIN/HWM-style hierarchy only if cross-scale validity is a distinct unresolved mechanism.
- [ ] EVIMO2/EvTTC only for a preregistered sensor/latency question.
- [ ] Physical/HIL validation only with synchronized commanded/executed actions, external safety envelope, watchdog, e-stop and human authorization.

## Evidence state

- [x] No dataset has been downloaded or validated.
- [x] No baseline has been reproduced.
- [x] No training/evaluation run exists.
- [x] No causal, safety, SOTA or novelty claim is authorized.
- [x] TMRL/SLSÂ² metrics remain author-reported, not locally reproduced.

## Next action of highest value

Establish the locked CPU scaffold and tiny causal POMDP, while completing the nearest-code audits. Then reproduce the smallest TMRL/SLSÂ²/AdaptNC/weighted-SLS cases and run the state-first oracle-partition kill test. Do not implement the full CAUSAL-AH-JEPA architecture before those gates.
