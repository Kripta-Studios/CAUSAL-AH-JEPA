# Experiment registry

Version: 0.3 â€” 2026-07-11

## Status vocabulary

- `proposed`: design only; cannot support a claim.
- `preregistered`: protocol frozen before sealed-test access.
- `running`: at least one traceable run exists.
- `preliminary`: incomplete seeds or independent reproduction.
- `verified`: full protocol plus clean independent reproduction.
- `rejected`: hypothesis failed under the registered protocol.
- `blocked`: prerequisite unavailable.

## Literature and audit registry

| ID | Purpose | Evidence | Status |
|---|---|---|---|
| AUDIT-M0-001 | initial repository audit | `research/audits/initial_repository_audit.md` | verified as audit only |
| LIT-TMRL-001 | TMRL mechanism/evidence audit | `research/literature/tmrl_2605_12236.md` | literature audit; execution absent |
| LIT-SLS2-001 | SLSÂ² mechanism/guarantee audit | `research/literature/sls2_2606_15594.md` | literature audit; execution absent |
| LIT-LINE-001 | doctoral-line synthesis and scope correction | `research/literature/doctoral_line_2026_07_11.md` | literature decision only |
| LIT-NEAR10-001 | ten-nearest-work assumption/mechanism matrix | TMRL, SLSÂ², AdaptNC, OOD SLS, CPC, policy-update CP, Causal-JEPA/Delta-JEPA and foundations | in progress |

## Planned experiment registry

| Experiment ID | Hypothesis | Purpose | Dataset/protocol | Primary endpoint | Seeds | Status | Dependency/evidence |
|---|---|---|---|---|---:|---|---|
| M0-SMOKE-001 | engineering | dataâ†’modelâ†’calibrationâ†’plannerâ†’report | tiny causal POMDP v0 | tests pass | 1 | blocked | package absent |
| R-TMRL-001 | H0/H7 | faithful reduced TMRL | OGBench PointMaze/Cube | upstream task metric + `Success@K` | 1â†’3 | blocked | source/code audit |
| R-SLS2-001 | H0/H2/H5 | faithful reduced SLSÂ² | Reacher official protocol | coverage + robust success | 1â†’3 | blocked | source/code audit |
| R-ADAPTNC-001 | H2/H4 | adapt score geometry/threshold | minimal dynamic-control stream | coverageâ€“volume | 1â†’3 | blocked | source/code audit |
| R-OODSLS-001 | H2/H5 | weighted CP + SLS under drift | low-dimensional official/matched case | coverage + safety | 1â†’3 | blocked | source/code audit |
| R-POLSHIFT-001 | H2/H5 | robust CP across policy updates | matched controlled system | declared risk/coverage | 1â†’3 | blocked | assumptions/port audit |
| R-CPC-001 | H5 | safe-reference policy regulation | matched policy setting | utility at risk tolerance | 1â†’3 | blocked | mapping audit |
| M1-BL-001 | H1 | frozen encoder + action dynamics | synthetic + CausalWorld | OOD control | 3 prelim. | proposed | M0 scaffold |
| M1-BL-002 | H1 | deterministic JEPA/LeWM | same sealed split | OOD control | 3 prelim. | proposed | M0 scaffold |
| M1-BL-003 | H1 | Causal-JEPA/Delta-JEPA controls | same split/planner | localization + control | 3 prelim. | blocked | code audit |
| M1-BL-004 | H1/H2 | stochastic non-JEPA/ensemble | same split/planner | proper score + control | 3 prelim. | proposed | M0 scaffold |
| M1-PLAN-001 | H5 | common random/CEM/MPC planner | synthetic + CausalWorld | success at fixed calls | 3 prelim. | proposed | M0 scaffold |
| H0-POLICY-001 | H0 | vary policy/smoothing with frozen model/dynamics | CausalWorld state-first | trajectory coverage gap | 5 | blocked | R-TMRL/R-SLS2 + M1 |
| H0-MECHSHIFT-001 | H0 | vary physics/sensor with frozen policy | CausalWorld | trajectory coverage gap | 5 | blocked | M1 |
| H0-JOINT-001 | H0 | policy-induced + mechanism shift | â‰¥2 domains | false-valid rate + utility | 5 | blocked | previous H0 tests |
| KILL-ORACLE-001 | H7 | oracle mechanism-preserving smoothing | CausalWorld privileged partition | coverageâ€“risk Pareto | 5 | blocked | R-TMRL + M1 |
| P1-MECH-001 | H1 | learn mechanism-indexed modules | CausalWorld causal/compositional v1 | localization + OOD success | 3â†’5 | blocked | oracle gate passes |
| P1-EXTERNAL-001 | H1 | mechanism external diagnostic | selected CausalVerse scenario | factor/effect recovery | 5 | blocked | dataset audit |
| P2-CAL-MATRIX-001 | H2 | cross policy/model/calibration versions | CausalWorld shifts | simultaneous coverage + volume | 5 | blocked | H0 + H1 |
| P2-TRANSPORT-001 | H2 | mechanism-conditioned evidence transport | physical/sensor/compositional | volume/labels at matched coverage | 5 | blocked | formal/preregister gate |
| P2-FEEDBACK-001 | H2 | full vs delayed/executed-only feedback | sequential stream | false-valid + worst-window gap | 5 | blocked | P2 design |
| P2-THEORY-001 | H2 | finite-horizon validity/failure statement | formal + synthetic cases | proof/red-team + tests | n/a | proposed | exact setting pending |
| P3-SMOOTH-001 | H7 | learned vs non-causal smoothing | CausalWorld | safe action coverage | 5 | blocked | H1 + oracle gate |
| P3-JOINT-001 | H5 | action/smoothing/calibration co-design | OOD/continual suite | successâ€“risk Pareto | 5 | blocked | H2/H7 gates |
| P3-ADAPT-001 | H4 | selective reversible module adaptation | `D1â†’D2â†’D3â†’D1` | recovery AUC + harm/forgetting | 5 | blocked | P3 joint |
| P4-LIBERO-001 | H4 | external continual validation | one LIBERO suite | recovery/retention/risk | 5 | blocked | P3 gate |
| P4-HIER-001 | H3 | flat vs HWM-style hierarchy | CALVIN/verified substitute | success/cost at fixed budget | 5 | conditional | core gate |
| P4-EVENT-001 | H6 | event/RGB/fusion shift observability | EVIMO2/EvTTC | detection/decision at fixed latency | 5 | conditional | loader/sync audit |
| P4-CLOSEDLOOP-001 | H5/H6 | HIL/physical integrated validation | approved system | success, risk, latency | power-based | blocked | lab/safety/core gates |

## H0 phenomenon gate

H0 is enabling evidence, not a contribution: TMRL-like support expansion must cause material undercoverage or false-valid behavior when calibration comes from the base policy. Continue only if the effect appears in two domains and is not resolved, at matched utility/feedback, by an existing method.

## Executed run ledger

No training or evaluation run existed at audit time. The empty ledger is intentional.

| Run ID | Experiment | Commit | Config hash | Split hash | Calibration lineage | Seed | Hardware | Result | Evidence |
|---|---|---|---|---|---|---:|---|---|---|
| â€” | â€” | â€” | â€” | â€” | â€” | â€” | â€” | **none executed** | â€” |

## Required fields before `running`

Each preregistration records hypothesis, independent variable, datasets/revisions, split and calibration hashes, policy/model/kernel versions, feedback availability, primary/secondary metrics, baselines, seeds/sample rationale, tuning budget, exclusions, statistical test, minimum practical effect, stopping rule, permitted validation decisions and sealed data.

Each run records commit/dirty state, resolved config, lockfile, manifests/checksums, seed, hardware/precision, effective batch, UTC timestamps, stdout/stderr, raw episode predictions, failures and artifact hashes.

Conformal/risk-control runs additionally record validity type, calibration size, score/covariance version, quantile/update rule, target level/horizon, propensities/weights and effective sample size where used, feedback delay/censoring, empirical coverage by regime, set/tube volume, abstention/fallback, false-valid events and every recalibration/invalidation.

TMRL/support-expansion runs record context partition, corruption kernel/schedule, timestep cap/distribution, action proposals, executed/rejected actions, policy version, online samples, rewards, resets and safety interventions.

## Test access

Every sealed-test access is appended to `research/protocols/test_access_log.csv`. If feedback changes any model, hypothesis, partition, score, threshold, planner or stopping rule, that partition becomes validation and a new final test is sealed.
