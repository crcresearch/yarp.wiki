---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1021/acs.jctc.5c00279"
extends: "[[Zhao-Savoie-YARP-v2-2022]]"
related: "[[RGD1-Dataset-2023]]"
tags: [model-reactions, activation-energy, transition-states, method, notre-dame]
---

# Zhao, Singla, Hsu & Savoie 2025 — Graphically Defined Model Reactions

Formalizes the "model reaction" (MR): a fixed graphical-depth condensed reaction graph that serves as a heuristic-free, extensible tool for predicting activation energies (~5 kcal/mol MAE) and generating TS initial guesses, with accuracy systematically improvable via BEP corrections. Zhao, Singla, Hsu & Savoie, *J. Chem. Theory Comput.* 21(13), 6572–6583 (2025). DOI [10.1021/acs.jctc.5c00279](https://doi.org/10.1021/acs.jctc.5c00279). PDF: `docs/references/10_ModelReactions_JCTC_2025.pdf`. (Savoie affiliation: **University of Notre Dame**.)

## Contribution

Turns YARP's graph-based reaction definition into a formal classification: a reaction's reactive center plus its environment out to a user-set graph depth `d_g` defines a **reaction class**; all reactions sharing an MR are one class. The three title properties — extensible (no heuristics), accurate (one simplest MR per reaction), systematically improvable (add BEP corrections).

## Method (as described here)

- MR = core reaction center + extended reactive environment out to `d_g`, termini hydrogenated to preserve hybridization; reactive atoms found from atom-mapped adjacency differences; typed via TAFFI.
- MRs characterized with **YARP v2.0** (GFN2-xTB → DFT). A DFT-optimized MR TS is aligned onto a larger target reaction to seed its TS search.
- **Four sampling schemes SSI–SSIV** trade cost for thoroughness (input-geometry sampling × constrained TS conformational sampling).

## Key results (as stated in the paper)

- Direct MR activation-energy estimation on the 420-reaction YARP dataset: **MAE ≈ 5.54, RMSE ≈ 7.68 kcal/mol** (253 reactions); 255 of 258 within 20 kcal/mol.
- Errors grow with topology change: ΔTopology MAE 7.85 vs 4.82–5.99 kcal/mol for heavy-atom reductions.
- SSIV reaches chemical accuracy on complex stereochemical transformations while **cutting cost ~80%** vs direct TS localization (e.g., 4 vs 20 conformations for a cyclic tetrapeptide).
- **Alkane pyrolysis case study**: 45 MRs (radical decomposition) + 14 (H-abstraction); 2,644 TS guesses (SSIII) → >96% intended rate; after BEP correction, all but 3 of 55 MRs have MAE <1 kcal/mol.

## Relevance to the codebase

Provides YARP's fast direct barrier estimate and high-quality TS initial guesses (graph-based, replacing heuristic reaction families). Builds on [YARP v2.0](Zhao-Savoie-YARP-v2-2022) and shares the graph-depth-1 formalism with the [RGD1 dataset](RGD1-Dataset-2023) (RGD1 = model reactions at depth 1). Relevant to `yarp/reaction/` enumeration and barrier prediction. See [Package Architecture](Package-Architecture).

## Quote

> "…we formalize the concept of model reaction (MR) with a fixed graph-specificity and benchmark its use in practical activation energy and transition state localization activities." (Introduction, p. 6574)

See also: [Publications](Publications), [Package Architecture](Package-Architecture) · Extends [YARP v2.0](Zhao-Savoie-YARP-v2-2022) ([*extends*](Edge-Types#extends)) · Shares the depth-1 graph formalism with [RGD1](RGD1-Dataset-2023) ([*related*](Edge-Types#related))
