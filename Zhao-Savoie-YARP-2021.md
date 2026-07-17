---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1038/s43588-021-00101-3"
tags: [yarp, method, transition-states, enumeration]
---

# Zhao & Savoie 2021 — The Original YARP

The founding YARP paper: an automated reaction-prediction package that enumerates elementary reaction steps on a molecular graph and characterizes transition states at ~100× lower cost than prior DFT-level double-ended searches. Zhao & Savoie, *Nature Computational Science* 1, 479–490 (2021). DOI [10.1038/s43588-021-00101-3](https://doi.org/10.1038/s43588-021-00101-3). PDF: `docs/references/01_YARP_NatComputSci_2021.pdf`. DOI verified via Crossref.

## Contribution

Introduces **YARP (Yet Another Reaction Program)** and its three-stage workflow: graph-based product enumeration → transition-state characterization (network construction) → network analysis. Demonstrates ~100-fold cost reduction with improved TS convergence and reaction coverage versus published benchmarks.

## Method (as described here)

- **Elementary reaction step (ERS) enumeration** on the reactant molecular graph. The default non-trivial step for full-octet neutral organics is **b2f2** (break 2 bonds, form 2), with **b3f3 / b4f4** as more complex options. Comprehensive b2f2 scales as (N choose 2) over unique bonded atom pairs.
- **Bond-electron matrix formalism** (Ugi): Lewis structures as symmetric matrices; reaction matrix `R = B − A`. Canonicalization via a connectivity hash (depth 10) removes graph-isomorphic duplicates.
- **Joint reactant/product geometry optimization**: UFF (Open Babel) → GFN2-xTB, with COM alignment (ASE) to promote TS convergence.
- **TS search**: double-ended **growing string method (GSM)** at GFN2-xTB → DFT Berny optimization → **IRC** validation that the TS connects the intended reactant and product.
- **Network analysis**: rate-limiting pathway (ΔG‡_min) and heats of reaction via breadth-first search.

## Key results (as stated in the paper)

- **Zimmerman benchmark** (20 reactants, 533 distinct b2f2 reactions): average **86.2% success rate**, **57.9% intended rate**; average ~13 gradient calls per reaction vs Zimmerman's ~468 for robust GSM settings ("nearly 100-fold" reduction). 98.5% of b2f2 reactions had a single TS.
- **3-hydroperoxypropanal degradation** (γ-ketohydroperoxide): full network characterized in **8,364 DFT gradient calls** vs **756,227** for direct DFT GSM on a comparable prior study; discovered 77 products / 157 reactions not previously reported; recovered the Korcek mechanism.
- **Ketothioester Diels–Alder** (47 atoms): correctly ranked all 8 products; two lowest barriers ΔG‡ = 29.81 and 30.51 kcal/mol (B3LYP/6-31G), vs 27.9 and 30.4 prior.

## Relevance to the codebase

This is the conceptual foundation for the whole package: the bond-electron-matrix graph representation underlies [yarpecule](Package-Architecture) molecule objects; ERS enumeration is the `reaction/enum.py` engine; joint optimization + GSM→DFT→IRC is the TS-refinement pipeline; the network analysis is `network/`. Originally released as `zhaoqy1996/YARP` (Zenodo [10.5281/zenodo.4947195](https://doi.org/10.5281/zenodo.4947195)).

## Quote

> "…YARP (re)discovers both established and unreported reaction pathways and products while simultaneously reducing the cost of reaction characterization by nearly 100-fold and increasing convergence of transition states." (Abstract, p. 479)

See also: [Publications](Publications), [YARP Overview](YARP-Overview), [Package Architecture](Package-Architecture) · Built upon by [Conformational Sampling 2022](Zhao-Conformational-Sampling-2022), [YARP v2.0 2022](Zhao-Savoie-YARP-v2-2022), [Heterogeneous Catalysis 2022](Zhao-Heterogeneous-Catalysis-2022) · Reproduced by [KHP Fruitfly Regression](KHP-Fruitfly-Regression) (KHP cycle-1 on 3-hydroperoxypropanal)
