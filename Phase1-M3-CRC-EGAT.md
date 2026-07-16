---
type: project
up: "[[Project-Objective]]"
tags: [phase1, milestone, egat, crc, sge, apptainer, result]
related: "[[Phase1-M1-Local-EGAT]]"
---

# Phase 1 · M3 — CRC EGAT Run (validated)

An agent drove the YARP workflow end-to-end on the **Notre Dame CRC cluster** (SGE + apptainer), reproducing the local [M1](Phase1-M1-Local-EGAT) result exactly. This is the core [Project Objective](Project-Objective) demonstrated on real HPC. Run 2026-07-15.

## Result — identical to local M1 (real `yarp-read` output)

| Reactant | Product | egat_rgd1 fwd ΔG‡ | egat_rgd1 rev ΔG‡ | ΔG_rxn |
|---|---|---|---|---|
| O=CCO | C=COO | 96.844 | 33.81 | −63.034 |
| O=CCO | O[C@H]1CO1 | 74.98 | 57.418 | −17.562 |

Same reaction hashes and barriers as M1, now computed by EGAT inside the apptainer container on an SGE compute node. Flow: `yarp-init` → `yarp-progress` (`qsub` to `long` queue) → SGE runs `erm42_yarp_egat.sif` → analyze → `yarp-read`. Job submitted and completed in ~3 min wall (short queue wait).

## CRC environment established (persistent, under `/users/csweet1`)

- **Source:** `git clone https://github.com/Savoie-Research-Group/yarp` (public; HEAD `99e9b9d`).
- **Python env:** Miniforge (`/users/csweet1/miniforge3`) + `conda env create -f environment.yml` (env `yarp`, Python 3.10) + `pip install pandas psutil` + `pip install -e .`. CRC has **no conda** natively (login python 3.9; modules only offer python 3.12/3.14), and later stages need the exact env (the RF conformer selector unpickles a scikit-learn 1.3.0 model), so faithfully reproducing `environment.yml` was the right call.
- **Container:** `apptainer pull docker://erm42/yarp:egat` → `/users/csweet1/yarp_sif/erm42_yarp_egat.sif` (729 MB). apptainer 1.5.0 is at `/usr/bin`.
- **Access:** laptop → `area-52.campus.nd.edu` (VPN) → `crcfe01` ControlMaster. `qstat`/`qsub` work; `long`, `gpu`, `hpc`, `largemem` queues exist.

## Gotchas worth keeping (these cost real time)

- **`mamba env create` prompts interactively** ("Confirm changes: [Y/n]") reading from `/dev/tty`, so it hangs in a detached tmux session and **ignores a piped `yes`**. Use **`conda env create`** (no prompt) instead.
- **Don't run two conda/mamba installs concurrently** — a leftover process from a killed session deadlocked the second on NFS package-cache locks (`D` state, empty env). Kill stragglers before retrying.
- **conda linking over NetFile NFS is slow** — ~34.5k files took ~20 min (but works; watch file-count growth, not `du`).
- **`yarp-init`/`yarp-progress` first import is slow over NFS** (~2–5 min cold) and **Python buffers stdout when redirected to a file**, so logs look empty. Run with **`PYTHONUNBUFFERED=1`** and inside **tmux** (don't tie long CRC work to the laptop's ssh).
- **apptainer image naming:** YARP maps `erm42/yarp:egat` → `erm42_yarp_egat.sif` under `job_manager.sif_location` (a directory). Name the file exactly that or YARP re-pulls it.
- **Queue:** EGAT is CPU-only (`n_cpus: 8`, no GPU) → `queue: long` is correct.
- **area-52 auth flaps when the laptop sleeps** (agent/network drops → `Permission denied`). The robust pattern is an **autonomous tmux drive script** (submit → poll → analyze → read) launched once, so cluster work survives the laptop dropping off. Used here as `m3_drive.sh`.

## Next

M4 — escalate on CRC to the heavier stages: `ll_path` (CREST + GSM at xTB) then `refine_rxn_path` (DFT/ORCA, needs the ORCA container built from the EULA tarball). Then Phase 2: the [Agentic YARP Test Cases](Agentic-YARP-Test-Cases).

See also: [Project Objective](Project-Objective), [Phase 1 · M1 (local)](Phase1-M1-Local-EGAT), [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)
