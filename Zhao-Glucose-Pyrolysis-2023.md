---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1073/pnas.2305884120"
extends: "[[Zhao-Savoie-YARP-v2-2022]]"
tags: [application, reaction-networks, network-analysis, pyrolysis]
---

# Zhao & Savoie 2023 — Glucose Pyrolysis Deep Network

The flagship deep-network application: couples YARP reaction prediction with a modified Dijkstra graph traversal (cost function = overall free-energy barrier ΔG‡_max) to map the largest reaction network reported for biomass pyrolysis and connect all major experimental glucose-pyrolysis products back to glucose. Zhao & Savoie, *PNAS* 120(34) e2305884120 (2023). DOI [10.1073/pnas.2305884120](https://doi.org/10.1073/pnas.2305884120). PDF: `docs/references/05_GlucosePyrolysis_PNAS_2023.pdf`.

## Contribution

Demonstrates TS-guided deep network exploration + network analysis at scale, using the overall free-energy barrier as a strikingly simple Dijkstra cost function to steer exploration toward kinetically relevant intermediates.

## Method (as described here)

- Single-source (from β-D-glucose) then multi-source Dijkstra traversal; "backward" explorations to reach missing products (HMF, FF, 3FO).
- **Eight-layer** forward exploration; up to five lowest-cost nodes explored in parallel per step, ten seeding the next.
- Levels of theory: bulk network at semiempirical (GFN2-xTB); ~7,000 kinetically relevant reactions recomputed at **B3LYP-D3/TZVP**; thermochemistry at **G4**.

## Key results (as stated in the paper)

- **> 31,000 reactions/TSs** at the semiempirical level; **~7,000** characterized with DFT — "the largest reaction network reported for biomass pyrolysis."
- Common rate-limiting step: β-D-glucose → D-psicose isomerization, **ΔG‡_max = 30.98 kcal/mol** (shared by 32 intermediates after 8 steps).
- Five major products by ΔG‡_max: HMF, HAA, 3FO all at 30.98; DHA 34.05; FF 35.31 kcal/mol — consistent with experimental yields (HMF 20.0%, FF 15.0%, HAA 13.5% from Fang et al.).
- New low-barrier keto–enol tautomerization via a water+hydroxyl proton shuttle (ΔG‡ = 36.1 kcal/mol vs 73.4 uncatalyzed).
- Validated against a ¹³C isotope-labeling experiment: (1,2)-HAA and (5,6)-HAA (the two lowest barriers) account for 86.7% of HAA yield at 300 °C.

## Relevance to the codebase

The canonical `yarp/network/` use case: automated network growth with Dijkstra-based rate-limiting-step analysis and competing-pathway ranking (ΔG‡_max vs ΔG‡_abs). Extends [YARP v2.0](Zhao-Savoie-YARP-v2-2022); the modified-Dijkstra (MDA) exploration here is later superseded by kinetics-guided [YAKS](Woulfe-YAKS-2025). See [Package Architecture](Package-Architecture).

## Quote

> "The most surprising aspect of these results is the extreme simplicity of using the overall Gibbs free energy barrier as a cost function, contrasted with the subtlety of the pathways proposed by the algorithm." (Conclusions, p. 8)

See also: [Publications](Publications), [Package Architecture](Package-Architecture) · Extends [YARP v2.0](Zhao-Savoie-YARP-v2-2022) ([*extends*](Edge-Types#extends)) · Superseded exploration policy in [YAKS](Woulfe-YAKS-2025)
