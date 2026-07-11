# Reproducibility specification

Version: 0.3 â€” 2026-07-11

## Current audit result

The supplied workspace was not a Git repository and contained no package, lockfile, tests, experiment configurations, data manifests or runs. Therefore no model result is currently reproducible.

Observed host capabilities are diagnostic only, not project dependencies:

| Item | Observed |
|---|---|
| OS | Ubuntu 24.04.3, Linux kernel 6.12.47/KVM |
| CPU/RAM | 9 vCPU AMD EPYC 9V74; 15 GiB RAM; no swap |
| Storage | approximately 55 GiB free |
| Python/uv/Git | Python 3.12.13; uv 0.9.25; Git 2.51.1 |
| GPU | none exposed; `nvidia-smi`, `nvcc` and `/dev/nvidia*` absent |
| ML stack | PyTorch/Hydra/pytest/ruff/mypy not installed as project dependencies |
| LaTeX | TeX Live 2023, pdfTeX and latexmk visible |

The user-declared target RTX 5070 Ti 12 GB must be audited on the actual machine; compatibility has not been tested here.

## Required reproducibility envelope

1. Git commit plus explicit dirty-tree state.
2. `pyproject.toml` and `uv.lock`; install with `uv sync --frozen`.
3. Declarative configs with a saved resolved copy per run.
4. Dataset registry, manifest, checksum and split hash.
5. UTC timestamps and explicit local-time metadata; the audited shell timezone did not match Europe/Madrid.
6. Seed policy and deterministic settings with documented exceptions.
7. Hardware, driver, CUDA/PyTorch, precision, model parameters, peak VRAM, wall time and energy where measurable.
8. Raw per-episode predictions, not only aggregate metrics.
9. Generated tables/figures from approved metrics.
10. Failure logs and negative results retained.

For the central thesis line, reproducibility also requires immutable **deployment lineage**. A calibration artifact is valid only for the declared tuple:

```text
(world_model_version, encoder_version, policy_version,
 mechanism_partition_version, smoothing_kernel_version,
 nonconformity_score_version, data_regime, calibration_hash)
```

Any update to a dependency invalidates the artifact by default. Reuse requires an explicit, logged transport decision and protocol; never silently inherit a threshold or tube.

## Environment tiers

| Tier | Purpose | Constraint |
|---|---|---|
| 0 CPU/CI | unit, property, integration, tiny backward, docs | no dataset download; minutes |
| 1 local 12 GB | pilots and short ablations | small models, mixed precision, accumulation, streaming |
| 2 24â€“48 GB | main seeds and moderate ensembles | only after Tier-1 falsification |
| 3 HPC | final scaling/cross-dataset | explicit budget and human approval |

## Commands to make real during M0

```bash
uv sync --frozen
uv run cahjepa --help
make lint
make typecheck
make test
make smoke
make docs-check
```

These are target interfaces, not commands that passed in the initial audit.

## Baseline reproduction rule

Each external baseline gets a pinned upstream commit, source/license notes, original environment, faithful config, matched config, patch series and report separating author-cited, faithfully reproduced and protocol-adapted results. A failed reproduction remains visible.

### TMRL-specific provenance

Record the exact context variable corrupted, kernel and diffusion schedule, policy/action-chunk version, timestep cap and sampled timestep distribution, offline/online replay ratio, reward, resets, intervention/abort events and every action rejected by a safety layer. The Ï€0/VLA pipeline and small OGBench pipeline are different reproduction targets.

### SLSÂ²/conformal provenance

Record train/validation/calibration/test hashes, effective calibration size, nonconformity score, covariance/error-model version, quantile index, target \(\delta\), horizon correction, classifier labels/threshold, in-domain ellipsoid, solver tolerances, tube volume and empirical marginal/trajectory coverage by regime. Every model, policy or calibration update creates a new deployment version.

Every report contains a **guarantee scope** block:

- mathematical event guaranteed;
- confidence/miscoverage and horizon;
- exchangeability/drift/adaptivity assumptions;
- learned components and required task-specific labels;
- what is not guaranteed (physical safety, OOD validity, conditional coverage, etc.);
- empirical diagnostics and abort/abstention behavior when assumptions appear violated.

### Mechanism-transport provenance

Record intervention family/targets, causal graph or factorization assumptions, privileged variables used during training/evaluation, learned module assignment, compatibility decision, affected/unaffected mechanism prediction, transport weights/budget, oracle-versus-learned partition and every calibration pool admitted or rejected. Deployment conditions must hide intervention IDs unless the protocol explicitly supplies an observable regime variable.

### Sequential feedback and policy provenance

Record the information filtration available before each decision, policy/smoothing parameters, proposal and execution propensities where used, every proposed/executed/rejected action, feedback delay, missing/censored outcomes, fallback action and whether a counterfactual outcome came from a simulation-only oracle. Online validity cannot be evaluated as if rejected actions had deployment-observable labels.

### Validity-object reporting

Every table labels the object actually evaluated: one-step marginal coverage, group/regime conditional coverage, simultaneous trajectory coverage, worst-window coverage, time-average coverage, anytime/pathwise risk or an empirical diagnostic without a theorem. These labels are not interchangeable. Report empty/vacuous-set rate, abstention/fallback and false-valid events beside coverage.

SLSÂ² author-reported results are not reproduced. Its hardware evidence is nominal rope planning, not a robust hardware safety validation.

## Statistical reproducibility

- Debug: one seed, never used for a claim.
- Preliminary: at least three seeds.
- Central claim: normally five seeds or a documented power/cost argument.
- Bootstrap and pairing are performed by independent episode/scene.
- Report CI 95%, effect size, every seed and sensitivity to planner/tuning budget.
- Hyperparameters are chosen on train/validation only.

## Clean-room protocol

For a central result, a fresh environment must execute download/validation of allowed data, split creation from committed specification, training, evaluation and report generation without manual file editing. At least one clean reproduction must be performed by an auditor who did not implement the method; two are required before thesis integration.

## Reduced reproduction ladder

1. Unit-test conformal quantiles, Bonferroni horizon allocation, ellipsoid propagation and abstention on synthetic linear dynamics.
2. Unit-test lineage invalidation, stale-calibration rejection, feedback censoring and abstention on the tiny causal POMDP.
3. Run TMRL small-policy smoke on OGBench PointMaze/Cube.
4. Run SLSÂ² Reacher with authorsâ€™ settings; then a 12 GB-adapted setting, clearly separated.
5. Audit/reproduce AdaptNC and weighted OOD SLS; map policy-update robust CP and Conformal Policy Control assumptions before porting.
6. Re-run fixed-world-model planner comparison `{CEM, iLQR, constrained iLQR, SLSÂ²}`.
7. Re-run fixed-planner world-model comparison with identical frame skip, history, training horizon, data and model-call budget.
8. Run the privileged oracle-partition kill test state-first.
9. Only then test learned mechanisms, policy-induced/physical/sensor shift and joint methods.

## Independent theory and equivalence reproduction

Any theorem or finite-horizon validity statement receives a separate proof audit by a reviewer who did not derive it, plus simulation tests for boundary cases: zero overlap, mechanism misclassification, delayed/censored feedback, abrupt concept shift, stale versions, solver failure and vacuous sets. Any claimed causal benefit receives a random/generic-partition equivalence test maintained as a regression test.

## Storage policy

With roughly 55 GiB visible, raw DROID/BridgeData/CALVIN/LIBERO/EVIMO2/EvTTC collections cannot be accumulated indiscriminately. Use one hypothesis-driven subset at a time, streaming where supported, manifests/checksums rather than raw data in Git, and an external artifact store only after access and license review.
