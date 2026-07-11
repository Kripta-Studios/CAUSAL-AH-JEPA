# Dataset strategy and split protocols

Version: 0.3 â€” 2026-07-11
Verification rule: pin the exact dataset revision and re-check its license before download or redistribution.

## Research-line consequence

Dataset priority now follows the mechanism/calibration question, not multimodal breadth. The first decisive experiment is state-first and intervention-controlled; pixels, large robot corpora, hierarchy and events enter only after the oracle and mechanism-transport gates pass. Passive datasets cannot establish the safety of counterfactual actions that were never executed.

## Dataset roles

These resources are complementary, not interchangeable. Only CausalWorld initially supplies controlled physical interventions and actions in one environment. Real-robot datasets are observational; event datasets do not contain a control-action channel suitable for action-conditioned planning claims.

| Dataset | Defensible initial role | Modalities/actions | Access/license state | Adoption |
|---|---|---|---|---:|
| Synthetic causal POMDP/SCM | exact graph, no-overlap counterexample and test plumbing | state/RGB proxy, actions, mechanisms and exact safety cost | generated locally; schema/license to define | 1 |
| CausalWorld | causal interventions, counterfactual pairs and closed-loop control | structured/RGB observations; joint/end-effector/torque actions; intervention API | public code, MIT; pin release/commit | 2 |
| CausalVerse | representation diagnostics and mechanism/factor holdouts | scenario-dependent images/videos and causal metadata; actions not assumed globally | code MIT; dataset cards Apache-2.0; pin per subset | 3 |
| OGBench/Reacher | faithful reduced TMRL/SLSÂ² reproduction and policy-shift plumbing | task-dependent state/RGB and continuous actions | pin exact upstream task/data revision | reproduction gate |
| LIBERO | continual task/object/spatial shifts after core simulation gates | language-conditioned manipulation, state and continuous actions | code MIT; datasets CC BY 4.0 | 4 |
| BridgeData V2 | offline external dynamics/representation transfer | multi-view RGB/RGB-D, state, robot actions, language | data CC BY 4.0 per project | 5 |
| DROID | diverse offline real scenes/tasks only after a small schema pilot | three RGB views in RLDS, robot state, commanded actions, language | data CC BY 4.0 per paper; very large full corpus | 6 |
| CALVIN | conditional long-horizon/HWM-style stress test | RGB-D, proprioception/touch, continuous actions, language | repository MIT; dataset redistribution scope `UNVERIFIED` | conditional |
| EVIMO2v2 | conditional event persistence/sensor-shift diagnosis | multi-event cameras, RGB, IMU, pose/depth/segmentation; no control actions | CC BY-SA 4.0 | conditional |
| EvTTC | conditional fast-event/TTC/latency diagnosis | stereo events/RGB, LiDAR, GNSS/INS/IMU, TTC/depth/boxes/segmentation; no control actions | BSD 3-Clause Clear per official site | conditional |
| Push-T | matched world-model/planner and latent-geodesic stress test | RGB, pusher state and continuous 2D actions | verify pinned implementation/dataset | reproduction-only |

## Primary sources and cautions

### CausalWorld

Sources: [official repository](https://github.com/rr-learning/CausalWorld), [environment API](https://causal-world.readthedocs.io/en/latest/modules/envs/envs.html), [OpenReview paper](https://openreview.net/forum?id=SK7A5pdrgov).

Use one task and factorial interventions over a small set of mass/friction/geometry/appearance factors. The upstream stack is old; faithful reproduction and a maintained port must be isolated.

### CausalVerse

Sources: [official repository](https://github.com/CausalVerse/CausalVerseBenchmark), [NeurIPS 2025 benchmark paper](https://papers.neurips.cc/paper_files/paper/2025/hash/05962abf920ebddac275d26f83fe118a-Abstract-Datasets_and_Benchmarks_Track.html), [official dataset organization](https://huggingface.co/CausalVerse).

`UNVERIFIED`: uniform availability of actions/proprioception. Official materials also expose a scale discrepancy (approximately 3 M versus >300 M frames across paper/repository/cards); record subset revision rather than repeating a global figure.

### BridgeData V2

Sources: [project](https://rail-berkeley.github.io/bridgedata/), [CoRL paper](https://proceedings.mlr.press/v229/walke23a.html), [official repository](https://github.com/rail-berkeley/bridge_data_v2).

Prefer it as the first real corpus because the embodiment is comparatively homogeneous. View availability may correlate with collection time/environment. Do not infer mass, friction or executed action if not present in the pinned schema.

### DROID

Sources: [project](https://droid-dataset.github.io/), [dataset/schema documentation](https://droid-dataset.github.io/droid/the-droid-dataset), [RSS paper](https://www.roboticsproceedings.org/rss20/p120.html).

Start with `droid_100` only, then a 2kâ€“5k episode stratified subset if justified. The full RLDS/raw corpus is far beyond current local storage. The observed next state is not automatically an â€œexecuted actionâ€. Pin the version because official descriptions differ on task count.

### CALVIN

Sources: [official repository](https://github.com/mees/calvin), [paper](https://arxiv.org/abs/2112.03227), [project](https://calvin.cs.uni-freiburg.de/).

Start with the debug split, then `D` or official `ABCâ†’D` evaluation. Treat `ABCâ†’D` as an environment shift, not automatically pure visual OOD. Confirm dataset-specific license terms before redistribution.

### LIBERO

Sources: [official repository](https://github.com/Lifelong-Robot-Learning/LIBERO), [NeurIPS paper](https://papers.neurips.cc/paper_files/paper/2023/file/8c3c666820ea055a77726d66fc7d447f-Paper-Datasets_and_Benchmarks.pdf), [documentation](https://lifelong-robot-learning.github.io/LIBERO/html/index.html).

Begin with one ten-task suite and the official task order. Its suites test spatial/object/goal and lifelong effects, not controlled mass/friction interventions. The pinned upstream environment is old and may require isolation from a current RTX stack.

### EVIMO2v2

Sources: [official download/composition](https://better-flow.github.io/evimo/download_evimo_2.html), [documentation](https://better-flow.github.io/evimo/), [paper](https://arxiv.org/abs/2205.03467).

Use v2 only, one event camera and selected dynamic/low-light sequences initially. The full material exceeds the present storage budget. Version matters because v2 corrected synchronization/jitter and earlier polarity issues.

### EvTTC

Sources: [benchmark](https://nail-hnu.github.io/EvTTC/), [download](https://nail-hnu.github.io/EvTTC/download/download/), [format](https://nail-hnu.github.io/EvTTC/download/data_format/), [paper](https://arxiv.org/abs/2412.05053).

Initial scope: `CCRs-1-low/medium/high-100%`, HDF5 plus TTC and segmentation only, as directed by the operational contract. Pin post-March-2025 annotations. `UNVERIFIED`: exact semantics of `low/medium/high` and `0/50/100%`; never label them as a physical condition by intuition.

### OGBench and Push-T justification

OGBench is added only because both [TMRL](https://arxiv.org/abs/2605.12236) and [SLSÂ²](https://arxiv.org/abs/2606.15594) use its tasks and expose official code paths. Start with PointMaze for TMRL plumbing or Reacher for SLSÂ²; Cube follows only after the reduced reproduction works. Push-T is retained as a difficult sequential/contact-rich diagnostic because SLSÂ² reports Euclidean latent-goal geometry as a bottleneck. These datasets do not replace CausalWorld as the causal core.

The SLSÂ² paper reports large author-collected datasets for Reacher, Cube, Push-T and rope; none is locally present or validated. The custom rope/KUKA setup is not a core dependency. Any author-reported size remains literature metadata until manifests/checksums are obtained.

## Calibration-, policy- and feedback-aware partitions

Every control dataset used for H2/H5 requires six disjoint roles:

1. `train`: model/policy fitting;
2. `validation`: hyperparameters and stopping;
3. `calibration_iid`: conformal scores/thresholds only;
4. `test_iid_sealed`: intended exchangeable regime;
5. `test_ood_sealed`: physical/visual/sensor/compositional regimes;
6. `recalibration_stream`: samples legally available online, never retroactively mixed into the sealed test;
7. `feedback_audit`: an evaluation-only oracle that records outcomes for rejected/counterfactual actions in simulation, kept separate from deployment-available executed-only feedback.

The calibration set is not validation data. Every rollout records policy, world-model, score, mechanism-partition and smoothing-kernel versions because any of them can change the distribution or invalidate a certificate. Simulation may reveal counterfactual outcomes for analysis; the deployed algorithm may consume only the feedback declared in its protocol.

## Common split invariants

1. The indivisible unit is episode, trajectory or sequenceâ€”never a frame/window.
2. Clips from one unit stay in one partition.
3. Train, validation, calibration and sealed test are disjoint by every available grouping key: episode, scene, session, object, collector and robot.
4. Test specifications are versioned, but training code cannot read test labels.
5. Synthetic corruptions record type, severity, seed and implementation and are named `synthetic_*_shift`.
6. A shift that changes several axes is reported as compound OOD, not relabeled as pure physics or visual OOD.
7. Report calibration-source overlap and policy provenance; no score is reused for tuning and final coverage evaluation.

## Required protocols

| Protocol | Construction | Scientific constraint |
|---|---|---|
| IID episode | independent units, same factor/task ranges | stratify without sharing source sequences |
| OOD physical | hold out values/ranges of verified physical variables | causal wording only with controlled interventions |
| OOD visual | hold out lighting/background/texture/color/viewpoint | keep physics/task matched where possible |
| OOD sensor | camera holdout or versioned loss/noise/latency/misalignment | distinguish natural from synthetic shifts |
| OOD compositional | all marginal values seen; combinations held out | audit graph coverage so no factor is accidentally unseen |
| continual shift | sealed `D1â†’D2â†’D3â†’D1` with pre/post evaluation | adaptation trigger never tuned on test |
| counterfactual pair | same initial state/action sequence, one intervention changed | simulator/metadata must support valid pairing |
| policy OOD | calibrate under base/BC policy, test fixed smoothing levels, TMRL-adaptive policy and adversarial CEM | separate policy shift from dynamics/sensor shift |
| calibration-policy matrix | evaluate every policy/model version against current and deliberately stale calibrations | detect false reuse and quantify transferability |
| feedback/censoring | compare full simulator outcomes, executed-only outcomes, delayed feedback and safety-filter rejection | never train on oracle feedback in the deployment condition |

## Dataset-specific split plan

- **Synthetic causal POMDP/SCM:** exact safety graph, controllable/exogenous/intent/nuisance partition, no-overlap construction and analytically checkable calibration cases.
- **CausalWorld:** state-first oracle partition before RGB; intervention spaces for physics, appearance, goal/intent and synthetic sensor/actuator shifts; paired simulator seeds/actions; held-out factor combinations.
- **CausalVerse:** split by complete simulation/video; hold out verified mechanisms/values/combinations from metadata.
- **BridgeData/DROID:** split by episode plus site/environment/collector where present; physical shift remains proxy/`UNVERIFIED`.
- **CALVIN:** preserve official protocols; use only if the core gate passes and compare with HWM-style hierarchy; non-official physics changes must be labelled extensions.
- **LIBERO:** retain official suites/orders and initial-state seeds; use for continual/task/object/spatial shifts.
- **EVIMO2:** official sequence isolation, low-light natural shift and cross-camera sensor shift only; no safe-exploration/control claim from this passive dataset.
- **EvTTC:** isolate by sequence/scenario; versioned modality drop/event corruption; no action-conditioned planning claim; do not split by ambiguous labels until semantics are confirmed.
- **OGBench/Push-T:** preserve official faithful splits first; build a separate matched protocol with identical frame skip, observation history, data, training horizon and planner. Do not attribute iLQR/SLS gains to representation when baselines use CEM.

## Required registry artifacts before use

For each pinned version create a registry YAML, source/license note, JSONL manifest, checksum file, split YAML and a validation report covering units, timestamps, coordinates, action/state meaning, anomalies, contamination risk and the exact hypothesis served.

## Admission gates for expensive datasets

- BridgeData/DROID: admit only after the mechanism survives state-first and pixel CausalWorld tests and the action schema supports the intended prediction claim.
- LIBERO: admit after joint calibration/support-expansion code passes synthetic/CausalWorld tests.
- CALVIN: admit only if hierarchy addresses cross-scale validity and not merely planning speed.
- EVIMO2/EvTTC: admit only for a preregistered detection/latency hypothesis; closed-loop claims require a separate interactive/HIL system.

## Current state

No dataset was present, downloaded, checksummed or validated during the initial audit. The table above is a source-based adoption plan, not a local data inventory.
