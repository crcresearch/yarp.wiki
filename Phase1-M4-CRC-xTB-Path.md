---
type: project
up: "[[Project-Objective]]"
tags: [phase1, milestone, ll_path, crest, xtb, gsm, crc, result]
related: "[[Phase1-M3-CRC-EGAT]]"
---

# Phase 1 · M4 — CRC xTB Path (ll_path, validated)

Extended the CRC pipeline from EGAT-only to the heavier **`ll_path`** stage (CREST conformers + growing-string TS guess at xTB), driven autonomously by an agent. All tasks completed and produced real TS-guess structures. Run 2026-07-15.

## What ran

Same HAA/glycolaldehyde system (`O=CCO`, 2 enumerated reactions) as [M3](Phase1-M3-CRC-EGAT), stages `[egat, ll_path]`. `ll_path` config: `conf_gen` = CREST at gfn2; `ts_guess` = pysisyphus GSM at xTB, `n_conf: 3`, `joint_opt: dual`, `bias_lot: uff`. All on the SGE `long` queue via apptainer.

## Result — all tasks succeeded, real artifacts

Per-reaction task states (both reactions): `ll_path.reactant_conformer`, `ll_path.product_conformer`, `ll_path.ts_guess` all **`terminated_normally`** (plus the global `egat.ml_predict`).

Concrete output in `SCRATCH/`:
- **CREST**: `crest_conformers.xyz` for reactant and product (3 conformers/species).
- **GSM at xTB**: 3 runs per reaction (`gsm_run1/2/3`), each with `reactant_N.xyz`, `product_N.xyz`, and **`splined_hei.xyz`** — the highest-energy string image = the TS guess. 3 TS guesses/reaction, 8-atom structures (C₂H₄O₂ ✓).

`yarp-read -ia` still shows only the EGAT barrier table (unchanged from M3) — the `ll_path` product is TS-guess *geometries*, not a new barrier column; those live in `SCRATCH/*_ll_path.ts_guess/gsm_run*/splined_hei.xyz`.

## Infrastructure added

- Pre-pulled two apptainer images on the frontend (CRC compute nodes can't reach Docker Hub): `erm42_yarp_crest.sif` (480 MB), `erm42_yarp_pysis_xtb.sif` (714 MB), alongside the existing `erm42_yarp_egat.sif`. All under `/users/csweet1/yarp_sif`.

## Findings worth keeping

- The `ll_path` DAG per reaction is: `egat` → `reactant_conformer` + `product_conformer` (CREST, parallel) → `ts_guess` (GSM). `max_active_jobs` lets these run concurrently across the queue; the autonomous drive submitted 2–3 SGE jobs per pass and converged in ~5 analysis passes.
- **Pre-pull images on the frontend** — don't rely on YARP's in-job auto-pull, since compute nodes are offline.
- The **autonomous tmux drive** (`m4_drive.sh`: submit → poll `yarp-progress` → quiescent → read) was essential: the laptop slept and dropped area-52 several times mid-run, and the cluster job was unaffected each time. This is now the standard pattern (see [M3](Phase1-M3-CRC-EGAT) gotchas).
- A `yarp-progress` analysis pass over GSM output on NFS can take several minutes — a slow pass looked "stuck" but wasn't.

## Next

M5 — DFT refinement (`refine_rxn_path`): needs the **ORCA apptainer container** built from the EULA-licensed ORCA tarball (`containers/orca`), which cannot be pulled from Docker Hub. After that, the full reactant–TS–product characterization is demonstrated on CRC and Phase 2 (the [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)) can begin.

See also: [Project Objective](Project-Objective), [Phase 1 · M3 (CRC EGAT)](Phase1-M3-CRC-EGAT), [Phase 1 · M1 (local)](Phase1-M1-Local-EGAT), [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)
