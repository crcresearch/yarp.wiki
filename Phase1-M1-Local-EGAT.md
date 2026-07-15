---
type: project
up: "[[Project-Objective]]"
tags: [phase1, milestone, egat, local, result]
related: "[[Agentic-YARP-Test-Cases]]"
---

# Phase 1 · M1 — Local EGAT Run (validated)

First milestone toward the [Project Objective](Project-Objective): an agent drove the YARP workflow end-to-end on the `local`/Docker path and got valid EGAT barrier predictions. Purpose was to **validate the orchestration loop cheaply**, not to be the production compute path. Run on 2026-07-15.

## Configuration

- Basis: `tutorials/v3.0.0/reaction_characterization/1_ml_rxn_prop`, reactant HAA / glycolaldehyde (`[O:0]=[C:1]([C:2]([O:3][H:7])([H:5])[H:6])[H:4]`, i.e. `O=CCO`).
- Changed for local: `scheduler: sge → local`, `container: apptainer → docker`. `mode: concerted`, `n_break/n_form = 2`, `react_atoms: [0,1,2,3]`.
- Stage: `egat` (`method: ml_rxn_prop`, `model: egat_rgd1`, `n_cpus: 8`).
- Env: local venv (Python 3.10) + pip wheels; container image `erm42/yarp:egat` (2.37 GB) auto-pulled from Docker Hub as `linux/amd64`.

## Result (real `yarp-read` output)

2 products enumerated → 2 reactions characterized by EGAT (barriers in kcal/mol):

| Reactant | Product | egat_rgd1 fwd ΔG‡ | egat_rgd1 rev ΔG‡ | ΔG_rxn |
|---|---|---|---|---|
| O=CCO | C=COO | 96.844 | 33.81 | −63.034 |
| O=CCO | O[C@H]1CO1 | 74.98 | 57.418 | −17.562 |
| flow | `yarp-init` → enumerate → `yarp-progress` (submit) → poll → quiescent → `yarp-read` | | | |

The pipeline completed and produced chemically plausible barriers. **Honest caveat:** the `1_ml_rxn_prop` tutorial ships no reference `yarp_read.out` (only the `2_`/`3_` levels do), so this was validated by pipeline completion + sanity, **not** by exact match to a bundled reference.

## Runtime reality (re CRC)

EGAT is lightweight ML inference: actual compute finished in **~30 s** locally. Local was never the fast path — its value was zero-setup validation of the agent loop. CRC's speed/scale is for the heavy stages (xTB GSM, DFT/ORCA) and for running many reactions in parallel; those are the next milestones.

## Findings worth keeping

- **`environment.yml` is missing runtime deps:** `pandas` (imported by `reaction/ml_barrier.py`) and `psutil` (by `reaction/external/job_manager.py`) both cause `ModuleNotFoundError` on a clean install. `ipython` is listed; `matplotlib` was also installed to be safe. **This will bite CRC provisioning too** — install them explicitly.
- **EGAT hard-requires `n_cpus: 8`** — a `config.py` guard raises `ValueError` for anything less.
- **Driver terminal state = `terminated_normally`** (not `completed`/`done`); the completion signal in `yarp-progress` output is "No active or pending tasks remain … quiescent state." A naive driver polling for `completed` will loop forever on a finished job (observed here).
- On Apple Silicon the containers run under `linux/amd64` emulation (works for EGAT; will be slow for heavy QC, and the ORCA container isn't available locally anyway).

## Next

M2 (local xTB `ll_path`) is optional; the higher-value path is **M3 — provision CRC** and rerun this job under `scheduler: sge`, then escalate to xTB/DFT. See [Project Objective](Project-Objective).

See also: [Project Objective](Project-Objective), [Agentic YARP Test Cases](Agentic-YARP-Test-Cases), [Package Architecture](Package-Architecture)
