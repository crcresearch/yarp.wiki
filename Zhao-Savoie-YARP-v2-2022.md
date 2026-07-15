---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1002/anie.202210693"
extends: "[[Zhao-Savoie-YARP-2021]]"
tags: [yarp, enumeration, reaction-networks, method]
---

# Zhao & Savoie 2022 — YARP v2.0 (Unimolecular & Bimolecular Reaction Spaces)

The YARP v2.0 paper: an ultra-low-cost exploration algorithm that maps the unimolecular and bimolecular reactivity of a benchmark reactant set via transition-state searches, applied recursively to build multi-step networks. Zhao & Savoie, *Angew. Chem. Int. Ed.* 61, e202210693 (2022). DOI [10.1002/anie.202210693](https://doi.org/10.1002/anie.202210693). PDF: `docs/references/03_YARPv2_Angew_2022.pdf`.

> **⚠️ Source limitation:** the local PDF is a **single-page capture** (title + abstract + opening of the introduction), confirmed via `pdfinfo` (`Pages: 1`). The summary below is built from the abstract plus the codebase mapping; method details, full results, and figures were not available in the downloaded file. Re-download the full article to deepen this page.

## Contribution (from the abstract)

Generalizes YARP's enumeration to systematically explore both **unimolecular and bimolecular** reaction spaces, recovering all established pathways where comparison is possible while surfacing lower-barrier routes and a strong dependence of apparent barriers on reaction conformation. This is the "v2.0" engine that later work (RGD1, YAKS, model reactions) builds on.

## Key results (abstract-level, as stated)

- **581 reactions** explored across **51 distinct reactants**.
- Discovers all established reaction pathways where comparison is possible; reveals lower-barrier pathways and strong conformation-dependence of apparent barriers.

## Relevance to the codebase

v2.0 is the lineage the current `Savoie-Research-Group/yarp` v3.0.0 descends from. The generalized break-n/form-m ERS enumeration corresponds to `yarp/reaction/enum.py` and `generate_rxns.py`. Downstream work cites this version as the reaction-prediction engine: it generated [RGD1](RGD1-Dataset-2023), and is the engine driven by [YAKS](Woulfe-YAKS-2025) and the [model-reaction](Model-Reactions-2025) formalism. See [Package Architecture](Package-Architecture).

## Quote

> "Here an ultra-low cost exploration algorithm is implemented and used to explore the reactivity of unimolecular and bimolecular reactants, comprising a total of 581 reactions involving 51 distinct reactants." (Abstract)

See also: [Publications](Publications), [Package Architecture](Package-Architecture) · Extends [the original YARP 2021](Zhao-Savoie-YARP-2021) ([*extends*](Edge-Types#extends)) · Feeds [RGD1](RGD1-Dataset-2023), [YAKS](Woulfe-YAKS-2025), [Model Reactions](Model-Reactions-2025) · Applied in [Glucose Pyrolysis 2023](Zhao-Glucose-Pyrolysis-2023)
