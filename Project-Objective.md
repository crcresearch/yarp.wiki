---
type: project
up: "[[Home_yarp]]"
tags: [objective, agentic-yarp, automation, crc]
related: "[[Agentic-YARP-Test-Cases]]"
---

# Project Objective

The north star of this effort (CRS_research / agentic YARP): **let an LLM agent run the YARP workflow end-to-end in place of a graduate student**, including executing calculations on HPC (the Notre Dame CRC clusters) when scale requires it.

## What "running the workflow" means

The grad-student loop the agent must take over:
1. Write the input YAML (starting structures, enumeration settings, job-manager config, characterization stages).
2. `yarp-init input.yaml` — build reaction objects + task scheduler.
3. Repeatedly `yarp-progress <dir>` (or `yarp-loop`) — advance the DAG: submit jobs, check active ones, analyze completed ones, until all tasks finish.
4. Monitor jobs, diagnose failures, resubmit.
5. **Analyze results and decide next actions** — re-characterize with more TS conformers, raise the DFT level, screen candidates, or extend the network.

Steps 1–4 are orchestration; step 5 is the judgment that makes it "agentic" (see the common thread in [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)).

## Execution substrate (already partly built)

YARP's job manager supports three schedulers, validated in `yarp/util/config.py` (`local`, `sge`, `slurm`):
- **`local`** + Docker — the low-friction path for development/validation on a workstation.
- **`sge`** — the scheduler ND's **CRC** runs; submission via `qsub` (`yarp/reaction/external/job_manager.py`), with SGE batch headers in `calc_base.py` already tuned toward CRC (an `[ERM]` note flags `#$ -pe smp` as possibly CRC-specific). Apptainer is the intended container runtime on HPC.
- **`slurm`** — supported (e.g. Anvil); has an `account`/billing field.

So enabling CRC execution is primarily integration + validation of the existing `sge` path, not new scheduler code. Relevant Claude Code skills for the agent side: `crc` (qsub via ControlMaster jump-host) and `area-52` (GPU workstation / CRC jump host).

## Rough roadmap

1. **Drive the workflow end-to-end under agent control** — get a minimal reaction characterized start-to-finish, first `local`/Docker, then the `sge`/CRC path.
2. **Reproduce Ericka's test cases** — work through [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) (Project 1 is closest to documented/RGD1-style workflow and lowest-risk; Project 3 depends on undocumented functionality).
3. **New experiments** — identify further high-value agentic experiments once the loop is reliable.

> Status: Phase 1 proven (M1 local EGAT, M3 CRC EGAT, M4 CRC xTB `ll_path`, all validated — see [M1](Phase1-M1-Local-EGAT), [M3](Phase1-M3-CRC-EGAT), [M4](Phase1-M4-CRC-xTB-Path)). **Phase 2 started: the [Project 1 pilot](Phase2-Project1-Pilot)** ran a 5-reaction batch with agentic analysis (2 intended, 1 unintended, 1 error, 1 incomplete). Established that unintended/failed reactions are retained in a separate `failed_rxns.pkl` (not lost), so the intended/unintended analysis is ready to scale. **M5 done: DFT refinement runs end-to-end in YARP.** The `hl_refine` stage ran a real PBE-D3BJ/def2-SVP geometry optimization in the ORCA container (`orca_6.0.1.sif`) and terminated normally, so the full **EGAT→xTB→DFT** stack now works on CRC under agent control. The full multi-stage *aggregation* didn't complete cleanly, exposing the central scaling blocker: **`yarp-progress` re-walks the whole growing SCRATCH tree over NFS every pass** (see [Lessons Learned](Lessons-Learned)). **M5 fully complete: the full EGAT→xTB→DFT stack ran end-to-end on CRC** and produced a three-level barrier table for both HAA reactions ([Phase 1 · M5](Phase1-M5-CRC-DFT)) — e.g. rxn 2107297 EGAT 96.84 / xTB 50.19 / DFT 36.04, showing EGAT can be ~60 kcal/mol off (the exact case Project 1 flags). Getting here resolved the scaling blocker (working dir on **VAST**, ~8× faster) and the DFT config traps (`n_cpus:1`, 6 h walltime) — full story in [CRC Bring-up Retrospective](CRC-Bringup-Retrospective). Open/next: scale Project 1 to a larger RGD1-drawn sample (on VAST); optionally an upstream incremental-preflight fix. Updated as milestones land.

See also: [Agentic YARP Test Cases](Agentic-YARP-Test-Cases), [YARP Overview](YARP-Overview), [Package Architecture](Package-Architecture), [YARP Roadmap](YARP-Roadmap) (known limitations + planned work), [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision) (where this objective is headed)
