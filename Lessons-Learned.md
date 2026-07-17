---
type: reference
up: "[[Project-Objective]]"
tags: [lessons-learned, playbook, crc, operations, ai-agent]
related: "[[Phase1-M4-CRC-xTB-Path]]"
---

# Lessons Learned — Running YARP on CRC with an Agent

Consolidated operational playbook and meta-observations from Phase 1 (an LLM agent driving YARP on the ND CRC cluster: [M1](Phase1-M1-Local-EGAT) local EGAT, [M3](Phase1-M3-CRC-EGAT) CRC EGAT, [M4](Phase1-M4-CRC-xTB-Path) CRC xTB `ll_path`). Read this before the next run to skip the traps we already hit.

## Operational playbook (do-this-next-time)

**Environment (CRC)**
- CRC has **no conda** (login python 3.9; modules only 3.12/3.14). Install **Miniforge** in `/users/<netid>`, then `conda env create -f environment.yml` (env `yarp`, py 3.10) + `pip install pandas psutil` + `pip install -e .`.
- Use **`conda env create`, not `mamba env create`** — mamba 2.x prompts "Confirm changes: [Y/n]" reading from `/dev/tty`, so it hangs in a detached session and **ignores a piped `yes`**.
- `environment.yml` is **missing `pandas` and `psutil`** (both imported at runtime). Install them explicitly.
- **Never run two conda/mamba installs at once** — a leftover process deadlocks the second on NFS package-cache locks (`D` state, empty env). Kill stragglers first.
- conda linking over NetFile NFS is **slow** (~34.5k files, ~20 min) but works — watch file-count growth, not `du`.
- **Switching between two code versions (A/B) — swap the package, don't clone the env.** The `yarp` env is **~1.3 GB / ~41k files**; `conda create --clone` reads all of it off NFS home and takes 15+ min. A VAST `--prefix` destination barely helps — the *read* side is the NFS-bound source env. Since two YARP versions share a byte-identical `environment.yml`, just `pip install -e /users/<netid>/yarp_<ver>` into the existing env (seconds), run, then `pip install -e` the original back. Reinstall only the changed package, not the whole env. (Learned the hard way doing the [KHP Arm B](KHP-Fruitfly-Regression) v3.0.0 vs 3.0.1 A/B.)
- **Persistent background work must run in `tmux`, not `nohup … &` inside the ssh hop.** A `nohup`ed job launched via `ssh area-52 'ssh crcfe01 "… &"'` is dropped when the outer ssh returns; `tmux new-session -d -s <name> '<cmd>'` survives.
- **A killed `conda create` leaves a broken env** — the env dir and entrypoints exist but there is **no `bin/python`**. `rm -rf` it fully before retrying (that rm is itself slow over NFS).

**Containers**
- Images are public on Docker Hub under **`erm42/yarp`** (`egat`, `crest`, `pysis_xtb`). **Pre-pull on the frontend** (`apptainer pull`), because compute nodes are offline and YARP's in-job auto-pull will fail there.
- Naming: YARP maps `erm42/yarp:egat` → **`erm42_yarp_egat.sif`** under `job_manager.sif_location` (a directory). Name the file exactly that.
- **ORCA (DFT) can't be pulled** — build it on CRC from the EULA tarball. Recipe that worked (built + validated 2026-07-16):
  - Get the tarball onto CRC (ORCA Forum, EULA). Adapt the def (`containers/orca/orca_6.0.1.def`): point `%files` at the actual tarball name, and **match its OpenMPI**. We had ORCA 6.1.1 / OpenMPI 4.1.8, but conda-forge tops out earlier in 4.1.x, so use `micromamba create ... "openmpi>=4.1,<4.2"` (ABI-compatible within 4.1.x; we ended up on 4.1.6 and it ran fine).
  - **Build tmpdir must be node-local, not NFS.** `apptainer build` with `APPTAINER_TMPDIR` on `/users` (NFS) **stalls at OCI extraction** (processes `Sl+`, ~0 CPU, tmpdir not growing). Set `APPTAINER_TMPDIR=/tmp/...` (node-local `/` had ~730 GB free) — then it built in ~5 min.
  - `apptainer build --fakeroot` **works without a subuid mapping** (single-UID fakeroot is enough for this apt-based def).
  - Name the output **`orca_6.0.1.sif`** under `sif_location` regardless of the ORCA version inside — YARP's calculators hard-code that filename (`min_opt.py`/`ts_opt.py`/`irc_val.py`).
  - Validate before trusting it: `apptainer exec <sif> /opt/orca/orca water.inp`. A H₂O PBE/def2-SVP single point ran serial and 2-proc MPI, identical energy, `ORCA TERMINATED NORMALLY`.

**Running**
- Run `yarp-init`/`yarp-progress` with **`PYTHONUNBUFFERED=1`** — Python block-buffers stdout when redirected to a file, so logs look empty and a running job looks hung.
- First `import yarp` over NFS is **slow (~2–5 min cold)**; a `yarp-progress` analysis pass over GSM output can take minutes. Slow ≠ stuck.
- Config quirks: **EGAT hard-requires `n_cpus: 8`** (a `config.py` guard). EGAT is CPU-only → `queue: long` (not `gpu`).
- **DFT (`hl_refine`/ORCA) settings for small test systems** — the tutorial defaults are wrong for tiny molecules (full story in [CRC Bring-up Retrospective](CRC-Bringup-Retrospective)): (a) use **`n_cpus: 1`** — 4-core MPI on an 8-atom molecule is communication-bound (~5 min/SCF vs ~2 s serial), which times out the geometry opts; (b) raise **`max_runtime`** well above the 1 h default (e.g. `"06:00:00"`) because the DFT **IRC** is a forward+backward path walk of many DFT steps; (c) note the DFT **barrier is only written when `irc_validation` completes** — an IRC timeout gives *no DFT column* even if the reactant/product/TS opts finished.
- Completion signal: the driver terminal state is **`terminated_normally`** (not `completed`); `yarp-progress` prints "quiescent state" when the DAG is done. `ll_path` tasks are **per-reaction** (`reactant_conformer`/`product_conformer`/`ts_guess`), not global.
- `yarp-read -ia` shows only the **EGAT barrier table**; `ll_path` output is TS-guess *geometries* in `SCRATCH/*_ll_path.ts_guess/gsm_run*/splined_hei.xyz`. After `ll_refine`, per-reaction results live in dicts keyed by level: `rxn.barrier['egat_rgd1']`, `rxn.barrier['xtb_pysisyphus']`, and `rxn.outcome_label['xtb_pysisyphus']` (intended / inverse_intended / *_unintended).

**Batch characterization / analysis (from the [Project 1 pilot](Phase2-Project1-Pilot))**
- **Unintended + errored reactions go to a separate `failed_rxns.pkl`, not the main pickle.** `save_state` (`progress_yarp.py`) routes IRC-unintended and stage-failed reactions to `failed_rxns.pkl` + a human-readable `failed_status.json` (with the reason), removing them from the main output. Nothing is lost — but an intended/unintended analysis **must read both** the main pickle and `failed_rxns.pkl`. *(Earlier note that unintended reactions were "discarded/unseeable" was a partial-data read — retracted.)*
- **Reconcile counts to avoid confusion.** `yarp-init` reports the input count; the main pickle then holds fewer (the rest are in `failed_rxns.pkl`). Check `init count == main + failed` so the split is obvious, especially at scale.
- **⚠️ Root cause of the recurring stalls: `yarp-progress` re-walks the whole growing SCRATCH tree over NFS every pass.** Its preflight ("Synchronizing conformer data… / Performing pre-flight checks…") traverses all reaction scratch on each invocation. As a multi-stage run accumulates output (GSM `qm_calcs` = many small files, xTB, DFT), that NFS walk degrades to 10+ min per pass or hangs in `D`-state (observed: a single clean pass produced zero output in 11 min; a collapsed-GSM 64 MB scratch caused a 17-min `D`-state hang). It scales fine for tiny/short runs and badly as scratch grows — this is why the [pilot](Phase2-Project1-Pilot) and the M5 DFT run both stalled.
  - **RESOLVED — put the working dir on VAST flash storage, not the home NFS.** CRC's fast tier is VAST (`vaststore01.crc.nd.edu`, mounted at `/temp180`, `/project01`, `/store01`); the home NFS (`/users`, `superior-data`) is slow for metadata. Benchmark: walking 3000 small files took **~2820 ms on `/users` vs 338 ms on `/project01` (≈8× faster)**. Re-running M5 with the working dir on `/project01/cvrl/csweet1/` removed the `D`-state stalls entirely — the DAG flowed through xTB and DFT without hanging (validated 2026-07-16). Only the working dir (SCRATCH) needs to move; the conda env and `.sif` images can stay on `/users`.
  - **Access caveat:** VAST/`temp180` per-user and `/groups/<PI>` dirs are group-gated. csweet1 has no `/temp180/csweet1` and isn't in `bsavoie2-1` (so no Savoie group/VAST access), but *does* have write access to `/project01/cvrl` via the `cvrl` group. For the Savoie group's own runs, being in `bsavoie2-1` grants `/temp180/bsavoie2` (VAST) + `/groups/bsavoie2`.
  - Residual: each `yarp-progress` pass still re-imports YARP from the NFS env (~1–2 min/pass); a smaller, secondary cost that doesn't stall. Upstream, an incremental preflight would remove the re-walk entirely.

**Access (area-52 → crcfe01)**
- Reach area-52 via **`area-52.campus.nd.edu` (VPN)** or the Tailscale short name; the ControlMaster socket lives on area-52 (24 h after an interactive password+Duo login).
- **The laptop sleeping drops everything** (VPN/Tailscale + ssh-agent key → `Permission denied` or DNS failure). Run **`caffeinate -dimsu &`** during a session, and add the area-52 key to the keychain (`ssh-add --apple-use-keychain`).
- **Decouple long cluster work from the laptop:** launch an **autonomous tmux drive script** (submit → poll `yarp-progress` → quiescent → `yarp-read`) once, and it runs to completion regardless of connection drops. This was the single most important pattern — every job survived repeated laptop-sleep disconnects.
- **⚠️ Frontend compute policy — the driver runs on the frontend, keep it light.** Compute (EGAT/CREST/GSM/xTB) goes to **SGE** (`qsub`, `queue: long`), but the `yarp-progress` *driver* loop runs on the login node (`crcfe0{1,2,3}`), which has a usage policy — too much frontend compute can get you **evicted**. Measured footprint: a pass uses **~0.4 core for ~4 min** (the NFS `import yarp` + scratch scan), sub-single-core, fine for a bounded run. For large/long runs, raise the inter-pass `sleep` to cut the duty cycle (the per-pass cost is mostly the NFS env import — an env on VAST would shrink it). Don't run sustained multi-core work on the frontend.

## AI-agent perspective (what was interesting)

- **Ops dominated, not science.** The chemistry was trivial (2 reactions, ~30 s of EGAT compute); ~95% of effort was provisioning, container plumbing, NFS slowness, and connection flakiness. For the project's thesis ("can an LLM run the workflow instead of a grad student?"), the honest early answer: the orchestration and judgment are well within reach — **the real bottleneck is HPC operations**, which an agent is actually well-suited to (tireless retry loops, autonomous drives, log parsing).
- **The code is reasonably agent-drivable, with sharp edges.** Good affordances: a `STATUS.json` DAG, a clean "quiescent state" completion signal, and a helpful `FileNotFoundError` for the ORCA `.sif` that even tells you the build command. Sharp edges that tripped the first driver: terminal state `terminated_normally` (not `completed`), the exact-8-CPU EGAT guard, and the `.sif` name sanitization.
- **A clean install surfaces the repo's own doc gaps.** `environment.yml` missing `pandas`/`psutil`, `setup.py` version `3.0.0` vs docs `conf.py` `0.4.0`, and a stale autoapi index — the "works on the maintainer's machine" gaps show up immediately when an agent builds from scratch.
- **Reading code + its comments together caught a latent bug.** The Lewis-score `w_rad` default (`+0.1`) contradicts its own 2026-06-19 "cosmetic" comment (which implies `-0.01` given the internal `rad_env = +pol/(100+pol)`), yielding a wrong-sign, ~10× radical term. See [Lewis Structure Score](Lewis-Structure-Score). Flagged to the author, not silently fixed.
- **Monitoring has automation-specific pitfalls.** Buffered stdout makes running jobs look dead; on NFS, "progressing?" is a file-count delta (not `du`) and "hung?" is a `D`-state/lock question. These are exactly the signals a human watching a terminal reads intuitively but an agent must be told to check.

## Open / next

M5 (DFT refine) needs the ORCA container. The `w_rad` flag awaits the author's call. Then Phase 2 ([Agentic YARP Test Cases](Agentic-YARP-Test-Cases)).

See also: [Project Objective](Project-Objective), [Phase 1 · M3](Phase1-M3-CRC-EGAT), [Phase 1 · M4](Phase1-M4-CRC-xTB-Path), [Lewis Structure Score](Lewis-Structure-Score), [KHP Fruitfly Regression](KHP-Fruitfly-Regression) (the scratch-walk stall reproduced + quantified at 36-reaction scale), [Run-Monitoring Workflow](Run-Monitoring-Workflow)
