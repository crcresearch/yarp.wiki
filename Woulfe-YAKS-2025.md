---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1021/acs.jctc.4c01401"
extends: "[[Zhao-Savoie-YARP-v2-2022]]"
tags: [yaks, kinetics, reaction-networks, extension, notre-dame]
---

# Woulfe & Savoie 2025 — YAKS (Kinetics-Guided Exploration)

YAKS ("Yet Another Kinetic Strategy") is a network-level exploration policy that runs microkinetic simulations of the partially built network to steer YARP toward kinetically relevant intermediates, producing the first unified reaction network connecting all major experimental glucose-pyrolysis products to glucose. Woulfe & Savoie, *J. Chem. Theory Comput.* 21(3), 1276–1291 (2025). DOI [10.1021/acs.jctc.4c01401](https://doi.org/10.1021/acs.jctc.4c01401). PDF: `docs/references/06_YAKS_JCTC_2025.pdf`. (Savoie affiliation: **University of Notre Dame**.)

## Contribution

A kinetics-guided policy that sits **on top of** YARP: it decides which nodes YARP explores next, incorporating rate uncertainty and reaching short-lived species and bimolecular reactions that breadth-first exploration misses.

## Method (as described here)

Three-stage recurrent cycle:
1. **Microkinetic simulation** of the current network (Cantera) → pseudo-steady-state concentrations, with uncertainty via resampling activation energies from distributions until rank-ordering converges (Spearman ρ threshold 0.7; ~3 kcal/mol perturbation).
2. **Node selection**: rank species by steady-state concentration `c_ss`; pick top `n_uni` for unimolecular and up to `n_bi` for bimolecular exploration. A graphical-distance parameter `n_d` excludes reverse reactions so endergonic-but-relevant intermediates can accumulate.
3. **Characterize** selected species with **YARP v2.0** (the reaction-prediction engine), add returned nodes/edges, repeat.

## Key results (as stated in the paper)

- On D-glucose pyrolysis (623 K, 101.3 kPa), the **full unified CRN = 4,733 species with 5,395 unique reactions** under 65 kcal/mol — "the first unified reaction network connecting all major experimental products."
- Individual CRNs ranged ~797–1,521 species / ~947–1,424 reactions across rule sets (Cb3f3, b3f3; uni/bimolecular).
- Reached pathways to 5/6 major products within 9 steps and explored ~3× deeper than the prior modified-Dijkstra (MDA) approach without selection issues.
- Microkinetic modeling was <1% of total cost; DFT exploration with YARP dominates.

## Relevance to the codebase

YAKS is the kinetics-steered exploration layer above YARP, superseding the modified-Dijkstra policy of the [glucose-pyrolysis paper](Zhao-Glucose-Pyrolysis-2023). Same group lineage but a **separate repository** (`Savoie-Research-Group/yaks`), engine-agnostic but "developed with YARP in mind" and using [YARP v2.0](Zhao-Savoie-YARP-v2-2022) for reaction prediction. Relevant to `yarp/network/` and the job-scheduling layer. See [YARP Overview](YARP-Overview).

## Quote

> "…an exploration algorithm, which we name yet another kinetic strategy (YAKS), is demonstrated that uses microkinetic simulations of the nascent network to achieve cost-effective, deep network exploration." (Abstract, p. 1276)

See also: [Publications](Publications), [YARP Overview](YARP-Overview) · Uses [YARP v2.0](Zhao-Savoie-YARP-v2-2022) as its engine ([*extends*](Edge-Types#extends)) · Supersedes the exploration policy of [Glucose Pyrolysis 2023](Zhao-Glucose-Pyrolysis-2023)
