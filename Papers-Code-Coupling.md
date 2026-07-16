---
type: synthesis
up: "[[Publications]]"
tags: [synthesis, literature, codebase, provenance]
related: "[[Package-Architecture]]"
---

# Papers ↔ Code Coupling

A map from the Savoie-group [publications](Publications) to the parts of the YARP codebase they underpin. The point: the literature is not just background — several papers *are* the modules and models this project runs, which directly shaped operational decisions (see [Lessons Learned](Lessons-Learned)) and points at concrete accelerations for later phases.

## The map

| Paper | Code it underpins | Coupling |
|---|---|---|
| [Zhao & Savoie 2021](Zhao-Savoie-YARP-2021) | `yarpecule/` (BEM graph), `reaction/enum.py` (b2f2 ERS), joint-opt + GSM→DFT→IRC pipeline, `network/` | **defines** the whole method |
| [Conformational Sampling 2022](Zhao-Conformational-Sampling-2022) | `yarp/reaction/conf_sampling/` (`indicator.py`, `joint_opt.py`, `select_pairs.py`) | **is implemented as** this subpackage |
| [YARP v2.0 2022](Zhao-Savoie-YARP-v2-2022) | `reaction/enum.py`, `generate_rxns.py` (generalized enumeration) | **is the engine** downstream work cites |
| [RGD1 Dataset 2023](RGD1-Dataset-2023) | `reaction/ml_barrier.py` (`egat_rgd1` model) | **trains** the barrier model |
| [Model Reactions 2025](Model-Reactions-2025) | graph-depth reaction classification; misc "model reactions" support | **formalizes**; a future acceleration lever |
| [Heterogeneous Catalysis 2022](Zhao-Heterogeneous-Catalysis-2022) | enumeration adapted to a surface cluster | **applies** the method |
| [Glucose Pyrolysis 2023](Zhao-Glucose-Pyrolysis-2023) | `network/` (`path.py`; ΔG‡_max Dijkstra cost) | **applies + exercises** network analysis |
| [YAKS 2025](Woulfe-YAKS-2025) | separate repo `Savoie-Research-Group/yaks` (kinetics-guided layer over YARP) | **sits on top of** YARP |

## The three couplings that mattered here

1. **RGD1 → `egat_rgd1`.** The [RGD1 dataset](RGD1-Dataset-2023) (176,992 DFT-characterized reactions) is the training corpus for the EGAT barrier model surfaced in the README and run in [M1](Phase1-M1-Local-EGAT)/[M3](Phase1-M3-CRC-EGAT). Dataset → model → the exact code path exercised. *(The RGD1 paper does not itself name "EGAT"; the link is via the codebase.)*
2. **Conformational sampling → `conf_sampling/` → the CRC env pin.** The [2022 sampling paper](Zhao-Conformational-Sampling-2022) is literally the `reaction/conf_sampling/` subpackage, and its random-forest conformer selector is a **scikit-learn 1.3.0 pickle**. Unpickling that model on the host is exactly why the CRC environment reproduces `environment.yml` faithfully rather than drifting to a newer sklearn — a direct paper → code → ops chain.
3. **Model reactions → a TS-search accelerant.** The [2025 model-reactions paper](Model-Reactions-2025) reports a ~5 kcal/mol-MAE direct activation-energy estimate and DFT-optimized TS-guess seeding claimed to cut TS-localization cost by up to ~80%. That targets the [xTB GSM TS search](Phase1-M4-CRC-xTB-Path) M4 performs, so it is a concrete lever for later phases.

## The throughline

Everything descends from the 2021 graphically-defined **b2f2 elementary-reaction-step** enumeration plus the **ultra-low-cost GFN2-xTB growing-string → DFT → IRC** TS pipeline, whose signature result is a ~100-fold cost reduction versus direct DFT TS search. v2.0 generalized the enumeration; conformational sampling added RF conformer down-selection; RGD1 turned the pipeline into a dataset and then a model; YAKS and model reactions extend it. See [Package Architecture](Package-Architecture) for the subpackage layout and [YARP Overview](YARP-Overview) for the workflow.

## Provenance

The 2025 papers (YAKS, model reactions) list Savoie at **Notre Dame** (`bsavoie2@nd.edu`), consistent with this ND-based `Savoie-Research-Group/yarp` v3.0.0 — the successor to the original Purdue-era `zhaoqy1996/YARP`.

See also: [Publications](Publications), [Package Architecture](Package-Architecture), [YARP Overview](YARP-Overview), [Lessons Learned](Lessons-Learned)
