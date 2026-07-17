---
type: synthesis
up: "[[Lessons-Learned]]"
tags: [crc, bringup, retrospective, hpc, operations, dft]
related: "[[Project-Objective]]"
---

# CRC Bring-up Retrospective — Running YARP End-to-End on HPC

The full, honest record of standing up the YARP EGAT→xTB→DFT pipeline on the ND CRC cluster for the first time (2026-07-16). Every problem, its cause, and its fix — captured because the bring-up was a goldmine of operational data. Companion to the [Lessons Learned](Lessons-Learned) playbook; this page is the *narrative + analysis*, that page is the *do-this-next-time*.

## The pattern: layered bring-up ("whack-a-mole")

Each run made progress, hit **a different wall**, we fixed that wall, and the next run got one layer deeper before hitting the next. That is the signature of a first end-to-end bring-up: each layer (connection → storage → containers → scheduler → job config → level-of-theory settings) *hides the next problem until the previous one clears*. You cannot see the DFT-timeout until you've fixed the NFS-stall. It feels like failure-after-progress; it is actually steady, if bumpy, forward motion. The fixes compound and are durable.

## What was actually fragile — categorized

| Issue | Environmental | Our inexperience | YARP code |
|---|---|---|---|
| Laptop sleep → VPN/agent drops (lost *monitoring*; jobs unaffected) | ●●● | ● | — |
| Slow `import yarp` per pass on NFS | ●● | — | ● (re-imports each pass) |
| **`yarp-progress` re-walks growing SCRATCH → `D`-state hang** | ● | — | ●●● |
| Finding VAST / storage permissions | ●● | ●● | — |
| apptainer build stalls on NFS tmpdir | ●● | ●● | — |
| `openmpi=4.1.8` not on conda-forge | — | ● | ● (over-pinned def) |
| DFT opts timed out (over-parallelized SCF, `n_cpus:4`) | — | ●●● | ● (no adaptive default) |
| DFT **IRC** timed out (1 h walltime too short) | — | ●● | ● (barrier only saved on IRC complete) |

**Verdict:** the large majority was environmental + first-time inexperience, not YARP being broken. Every scientific stage (EGAT, CREST, GSM, xTB refine, ORCA DFT) produced correct results when given the right conditions. The one genuine code-fragility is the `yarp-progress` scratch re-walk. The core pipeline and chemistry are sound.

## Layer by layer

### 1. Connection (laptop ↔ area-52 ↔ crcfe01)
The laptop sleeping dropped the VPN/Tailscale + ssh-agent key repeatedly, killing *monitoring* (never the cluster jobs). **Fix:** run long cluster work as an **autonomous tmux drive** that submits → polls `yarp-progress` → reads results, launched once and independent of the laptop. `caffeinate -dimsu` + a keychain-backed key reduce the drops.

### 2. Environment
CRC has no conda (login python 3.9; modules only 3.12/3.14). **Fix:** Miniforge + `conda env create -f environment.yml` (NOT `mamba env create` — it prompts on `/dev/tty` and hangs detached). `environment.yml` is missing `pandas`/`psutil`. Editable install for the entry points.

### 3. Storage (the big one)
`yarp-progress`'s preflight re-walks the *entire, growing* SCRATCH tree on every pass. On the home NFS (`superior-data`, slow metadata) this degrades to 10+ min/pass or a full `D`-state hang as GSM/xTB/DFT output accumulates. **Fix:** put the working dir on **VAST flash** (`vaststore01` → `/project01`, `/temp180`) — an **~8× faster** metadata walk (3000 files: 2820 ms on `/users` vs 338 ms on `/project01`). Re-running on `/project01/cvrl/csweet1/` removed the stall entirely.
- **Access:** csweet1 can write `/project01/cvrl` via the `cvrl` group. No `/temp180/csweet1` (admin-provisioned), and not in `bsavoie2-1` so no Savoie VAST/group storage. Node-local `/tmp`(=`/scratch`, xfs) is fast but NOT shared → unusable for the working dir (compute nodes can't see it).

### 4. Containers
Images `erm42/yarp:{egat,crest,pysis_xtb}` are public on Docker Hub; pre-pull as `.sif` on the frontend (compute nodes are offline). **ORCA can't be pulled** (EULA) — build it. Build gotchas: (a) `apptainer build --fakeroot` works without a subuid mapping; (b) it **stalls with `APPTAINER_TMPDIR` on NFS** — use node-local `/tmp`; (c) match the container's OpenMPI to ORCA's build within the 4.1.x ABI series (`"openmpi>=4.1,<4.2"`); (d) name the output `orca_6.0.1.sif` regardless of ORCA version (YARP hard-codes that name).

### 5. Level-of-theory config (the DFT deep-dive)
This is the subtlest and most reusable lesson. Three consecutive DFT runs, each revealing the next issue:
- **`m5_dft` (n_cpus:4 DFT):** the ORCA SCF took ~5 min/cycle — **MPI over-parallelization** (4 processes for an 8-atom molecule = communication-bound; a standalone H₂O single point ran in **2 s serial**). The geometry opts never converged inside the 1 h walltime → killed → reactions to `failed_rxns`, no DFT column.
- **`m5_dft2` (n_cpus:1 DFT):** SCF back to seconds; reactant/product/TS opts converged (6/8 `hl_refine` tasks `terminated_normally`). But the two **IRC validations** are a *path walk* — forward + backward, ~40–80 DFT steps each, ORCA re-handling the Hessian each step (~2–5 min/step). They didn't finish inside 1 h either → timeout.
- **`m5_dft3` (n_cpus:1 + `max_runtime: "06:00:00"`):** the fix — the DFT IRC needs a long walltime, not more cores. *(In progress at time of writing.)*
- **Key gotcha:** the DFT **barrier is only written to the reaction object when `irc_validation` completes** (set in the IRC step's final results). So an IRC timeout yields *no DFT column* even though the reactant/product/TS optimizations finished. Barrier ≠ opts done; barrier = IRC done.
- **Rule of thumb:** small molecules → DFT `n_cpus: 1` (avoid MPI overhead); slow stages (DFT, IRC) → raise `max_runtime`. Defaults (`n_cpus:4`, `01:00:00`) come from the tutorial and are wrong for tiny test systems.

## Chronology (M5)
`orca_6.0.1.sif` built + validated (H₂O PBE/def2-SVP, serial + 2-proc MPI, `TERMINATED NORMALLY`) → `m5_dft` (NFS, stalled) → root cause found (scratch walk) → VAST fix (~8×) → `m5_dft2` (VAST, DFT opts converge, IRC times out) → `m5_dft3` (VAST + 6 h walltime, n_cpus:1).

## The one thing for the maintainers
`yarp-progress` re-walking the full SCRATCH tree every pass is the single real robustness gap — it converts slow storage into a hang. An **incremental preflight** (track per-task state instead of re-scanning all scratch) would remove it and the per-pass `import yarp` cost is a secondary, smaller issue.

See also: [Lessons Learned](Lessons-Learned), [Project Objective](Project-Objective), [Phase 1 · M4](Phase1-M4-CRC-xTB-Path), [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot)
