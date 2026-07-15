---
type: source-summary
up: "[[Publications]]"
source: "https://doi.org/10.1021/acs.jctc.2c00081"
extends: "[[Zhao-Savoie-YARP-2021]]"
tags: [conformational-sampling, transition-states, random-forest, method]
---

# Zhao, Hsu & Savoie 2022 — Conformational Sampling for TS Searches

Shows that a cheap random-forest classifier over physically motivated geometric indicators can down-select which reactant/product conformer pairs are worth an expensive TS search, letting conformational sampling enter automated double-ended TS workflows without the cost of searching every conformer. Zhao, Hsu & Savoie, *J. Chem. Theory Comput.* 18, 3006–3016 (2022). DOI [10.1021/acs.jctc.2c00081](https://doi.org/10.1021/acs.jctc.2c00081). PDF: `docs/references/02_ConformationalSampling_JCTC_2022.pdf`.

## Contribution

Reaction conformational sampling (RCS): CREST conformers → alignment that reduces the M×N reactant×product pair space to M+N → six geometric **indicators** → random-forest ranking of "intended probability" → down-select up to `N_cont` pairs to seed GSM TS searches.

## Method (as described here)

- **Alignment**: gradient-descent biasing of one conformer under the partner's bonding matrix, then RMSD-minimized ASE alignment.
- **Indicators (Table 1, six features)**: RMSD, Dis_max / Dis_max^H (fragment roaming), Cross_min / Cross_min^H (steric clash), Path_min (new-bond approach).
- **Two RF models**: "conformation-rich" (1:1.5, penalizes false positives) vs "conformation-poor" (1.5:1); chosen by the ratio of generated conformers to `N_cont` (>3 → rich).

## Key results (as stated in the paper)

- **Simple-organics benchmark** (284 previously failed/unintended reactions from the Zimmerman + KHP sets): among the 270 that produced ≥1 predicted-intended conformer, YARP located a TS for 257 and an **intended** TS for 101 — **95.2% success, 37.4% intended**, where **0%** of that subset had converged to an intended TS before. Intended rates for the Zimmerman and KHP sets rose from 57.9%/54.8% to **73.4%/70.2%**. Trained on 1071 reactions (80:20 split).
- **Ireland–Claisen** (40 reactions): all localized a TS, 37 intended, in only **545 DFT gradient calls** (13.6 per reaction).
- **Ketothioester intramolecular Diels–Alder** (18 ring closures, up to 304 stereoisomers): intended TSs for all 18; pathways to 38 distinct stereoisomers; R1C1 is new.
- **Cyclic tetrapeptide formation** (`N_cont`=20): intended TSs for all four cyclizations, a first at the DFT level.

## Relevance to the codebase

Directly implements `yarp/reaction/conf_sampling/`: `indicator.py` computes the six Table-1 features, `joint_opt.py` performs the bonding-matrix-biased alignment, and `select_pairs.py` runs the RF tournament + down-selection that seeds the GSM search. See [Package Architecture](Package-Architecture).

## Quote

> "…if an indicator function could be developed that ranked conformers prior to performing a TS characterization, then the cost of incorporating conformational sampling into an automated DES workflow would be decimated." (Introduction, p. 3008)

See also: [Publications](Publications), [Package Architecture](Package-Architecture) · Extends [the original YARP 2021](Zhao-Savoie-YARP-2021) ([*extends*](Edge-Types#extends))
