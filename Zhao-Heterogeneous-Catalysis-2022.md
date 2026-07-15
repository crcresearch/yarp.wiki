---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1038/s41467-022-32514-7"
extends: "[[Zhao-Savoie-YARP-2021]]"
tags: [application, heterogeneous-catalysis, reaction-networks]
---

# Zhao, Xu, Greeley & Savoie 2022 — Heterogeneous Catalytic Interface

First extension of YARP from gas-phase molecules to a heterogeneous catalytic surface: automated network exploration of ethylene oligomerization on silica-supported single-site Ga³⁺, rediscovering the Cossee–Arlman mechanism and predicting new alkane/coke pathways. Zhao, Xu, Greeley & Savoie, *Nat. Commun.* 13, 4860 (2022). DOI [10.1038/s41467-022-32514-7](https://doi.org/10.1038/s41467-022-32514-7). PDF: `docs/references/04_HeterogeneousCatalysis_NatCommun_2022.pdf`. (Zhao and Xu contributed equally.)

## Contribution

Adapts graph-based reaction exploration to a **surface cluster model** (Si₈O₁₂(OH)₈ with a Ga³⁺ single site), showing YARP's ultra-low-cost TS pipeline scales to a full catalytic network.

## Method (as described here)

- ERS enumeration (b2f2 + selective b3f3) restricted to Ga, C, and C-bound H atoms; support atoms are spectators.
- **Surface-specific termination**: discard reactions not involving Ga; cap products at 5 carbons; include Ga-adsorbed species only if reached by an intended reaction with ΔG‡ < 3 eV (~70 kcal/mol); limit the Ga-bound moiety to butyl or smaller.
- TS pipeline: joint-optimization init → GSM (GFN2-xTB) → DFT Berny → IRC classification.

## Key results (as stated in the paper)

- Three reaction-type classes, all instances **ΔG‡ < 70 kcal/mol**: Type I olefin insertion, Type II β-hydride transfer, Type III α-hydride transfer.
- First-step barriers from Ga-ethyl + ethylene: Ga-n-butyl 44.1, Ga-vinyl 59.8, Ga-hydride 93.5 kcal/mol.
- **Cluster-vs-periodic DFT validation**: ethylene insertion 1.8 eV (cluster) vs 1.6 eV (periodic); Type I TSs agree within 0.1 eV; typical cluster/periodic difference ~0.3 eV.
- Claimed the **largest reaction network reported for a heterogeneous catalyst** built with an automated, quantum-chemically-characterized-TS algorithm (20 reactive atoms, branched alkyls up to C₆). Full network in ~1 week on one 128-core node.

## Relevance to the codebase

An application demonstrating YARP's generality beyond molecular chemistry; the paper stresses that the cluster-model and semi-empirical-init choices are conveniences, not intrinsic to YARP. Extends the [original YARP method](Zhao-Savoie-YARP-2021). See [YARP Overview](YARP-Overview).

## Quote

> "The algorithm (re)discovers the Ga-alkyl-centered Cossee-Arlman mechanism that is hypothesized to drive major product formation while also predicting several new pathways for producing alkanes and coke precursors." (Abstract)

See also: [Publications](Publications), [YARP Overview](YARP-Overview) · Extends [the original YARP 2021](Zhao-Savoie-YARP-2021) ([*extends*](Edge-Types#extends))
