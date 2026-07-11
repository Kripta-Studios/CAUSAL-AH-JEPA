# Doctoral thesis plan

Version: 0.3 â€” 2026-07-11
Institutional state: **programme-specific requirements still require confirmation with the supervisor/CAPD**.

## Recommended thesis line

> **Mechanism-conditioned validity for safe action-support expansion in visual latent world models.**

The dissertation should answer one coherent question:

> How can a visual latent world-model controller expand its action support and adapt online while preservingâ€”or explicitly revokingâ€”the validity of its uncertainty calibration under shifts induced by its own policy, model, environment and sensors?

No research line guarantees a successful tribunal decision. This line is recommended because it can support a formal contribution, a new algorithmic mechanism and a rigorous experimental benchmark without presenting a collection of modules as novelty.

## Tribunal-facing contribution structure

### Contribution 1 â€” Mechanism-indexed causal state

An intervention-trained action-conditioned latent model that represents persistent entities/effects by transition mechanism, with explicit identifiability assumptions and evidence that the structure improves control rather than only probes.

### Contribution 2 â€” Mechanism-conditioned calibration transport

A formal decision rule for reusing, weighting, invalidating or locally rebuilding calibration evidence across compatible/incompatible mechanisms. The target is a finite-horizon statement whose assumptions and failure terms are visible, not a claim of arbitrary-OOD physical safety.

### Contribution 3 â€” Validity-aware exploration and adaptation

A controller that co-selects actions, TMRL-like context smoothing and calibration regime, then abstains/falls back or rolls back when support/validity cannot be justified. It must improve a non-vacuous successâ€“risk frontier over generic compositions.

### Integrating validation â€” long horizon and events

Hierarchy and event sensing are stress tests, not guaranteed contributions. Promote them only if they reveal and solve a distinct limitation of the core mechanism. EVIMO2/EvTTC perception results cannot support a closed-loop safety claim without actions.

## Candidate publication sequence

1. **Paper A â€” Mechanism-Indexed Visual Latent Dynamics.** Synthetic SCM, CausalWorld/CausalVerse, Causal-JEPA/Delta-JEPA equivalence tests and closed-loop utility.
2. **Paper B â€” Causal Transport of Calibration.** Formal problem, mechanism-conditioned scores/evidence, comparison with SLSÂ², weighted OOD SLS, AdaptNC and robust policy-update CP.
3. **Paper C â€” Mechanism-Preserving Safe Support Expansion.** TMRL-style exploration plus joint validity monitor/adaptation; successâ€“risk frontier and continual shifts.
4. **Optional integration paper.** LIBERO/CALVIN and event/HIL validation only after Papers Aâ€“C survive their gates.

This plan may be merged or reduced to avoid salami slicing. A paper is not promised until its novelty, empirical and internal red-team gates pass.

## Monograph outline

1. Research problem, thesis claim and scope
2. Visual latent world models, causal mechanisms and feedback-induced shift
3. Conformal/risk control assumptions and failure taxonomy
4. Datasets, interventions, sealed splits and reproducibility
5. Mechanism-indexed latent dynamics
6. Mechanism-conditioned calibration transport
7. Validity-aware action-support expansion and robust planning
8. Selective reversible adaptation
9. Conditional long-horizon/event/real-system validation
10. Cross-study synthesis and ablations
11. Negative evidence, limitations, safety and ethics
12. Conclusions bounded by verified claims

## Evidence matrix

| Doctoral question | Hypothesis | Minimum evidence | Kill condition | State |
|---|---|---|---|---|
| Can latent modules identify affected mechanisms? | H1 | interventions + matched causal/action-sensitive baselines + control | oracle/learned structure adds no control value | proposed |
| Can calibration be transported selectively? | H2 | finite-horizon coverage and efficiency versus AdaptNC/weighted/policy-shift CP | no gain at matched coverage or silent failures | proposed |
| Can support expand without invalidating protection? | H7/H5 | TMRL/generic-shield comparisons; fixed-success/fixed-risk frontier | generic cap/shield matches or safety by inaction | proposed |
| Can adaptation remain local and reversible? | H4 | continual cycle, certificate lineage, recovery/retention/harm | stale calibration or generic adaptation matches | blocked by H1/H2 |
| Does hierarchy add a new validity mechanism? | H3 | equal-budget HWM/flat comparison | multiscale prediction alone explains effect | conditional |
| Do events add decision value? | H6 | matched-latency closed-loop/HIL evidence | perception-only or unmatched timing | conditional |

## Minimum evidence before thesis synthesis

- faithful or justified reproductions of the closest executable baselines;
- five seeds or a documented power/cost decision for central claims;
- sealed IID, physical, visual, sensor, compositional and continual protocols;
- full successâ€“risk and coverageâ€“volume frontiers, including abstention/infeasibility;
- intervention and equivalence ablations capable of refuting causal interpretation;
- adversarial planner-exploitation tests;
- exact claim-to-run-to-figure lineage and retained negative results;
- at least two clean reproductions of central thesis results, per the project contract;
- human novelty, supervisor and institutional review.

## USC institutional gate

The university-wide baseline remains the [USC Doctoral Studies Regulation published in DOG 167 on 30 August 2024](https://www.xunta.gal/dog/Publicados/2024/20240830/AnuncioG2018-060824-0004_es.html). It provides the general framework for annual evaluation, duration and publication-compendium requirements. The exact doctoral programme, current CAPD criteria, compulsory activities, thesis language, compendium eligibility and any later amendments remain `UNVERIFIED` until confirmed with official programme sources and the supervisor.

## Writing rule

Background may be written from verified primary sources; methods from committed code/protocols; results from approved run IDs; figures/tables from scripts; conclusions only from verified claim-registry entries. No manuscript may imply that a proposed hypothesis is an observed result.
