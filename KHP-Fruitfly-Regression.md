---
type: project
up: "[[Project-Objective]]"
tags: [khp, regression, yarp-3.0.1, failure-modes, crest, gsm, irc, yarp-progress, xtb, crc, vast]
related: "[[Lessons-Learned]]"
source: "[[Zhao-Savoie-YARP-2021]]"
---

# KHP Fruitfly Regression Investigation

A troubleshooting task from Ericka (YARP dev lead): reproduce and root-cause the failure modes she hit running the "KHP fruitfly" cycle-1 case on the pre-release YARP 3.0.1 code, and set up an A/B against the stable `v3.0.0` tag to isolate which failures are regressions. The KHP fruitfly is a two-cycle product-enumeration + characterization (xTB → DFT) study on **3-hydroperoxypropanal** (`O=CCCOO`), reproducing the autoignition chemistry of [Zhao & Savoie 2021](Zhao-Savoie-YARP-2021). It is intended to become an overdue regression test case for the YARP codebase.

## Task framing (from Ericka's email, 2026-07-17)
- Dev team just finished a batch of PRs for a **3.0.1** release targeted for Monday.
- Running just **cycle 1** of the KHP fruitfly (her `input.yaml`) gives "results quite disheartening and full of failure modes that break the yarp-progress logic pipeline."
- Ask: run on current code, and also check out the earlier stable **v3.0.0** tag, to help triage. No "we should see X, Y, Z" reference outcomes extracted yet.

## Configuration (Arm A)
| Field | Value |
|---|---|
| Molecule | `O=CCCOO` (3-hydroperoxypropanal), species mode |
| Enumeration | concerted, `n_break 2`, `n_form 2`, no ring filter, lewis_score 0.0 |
| Stages run | egat → ll_path → ll_refine (**DFT/hl_refine deferred**, see note) |
| Level of theory | xTB (gfn2) throughout ll_path/ll_refine |
| Code version | `Savoie-Research-Group/yarp` master @ **`99e9b9d`** = `git describe` **`v3.0.0-493-g99e9b9d`** |
| Working dir | `/project01/cvrl/csweet1/khp_a` (VAST flash) |
| Containers | `erm42/yarp:{egat,crest,pysis_xtb}` |

**DFT deferred, deliberately.** Ericka's `input.yaml` requests `hl_refine` at wB97X-D3BJ/def2-TZVP RIJCOSX, `n_cpus:8`, over all enumerated reactions. Her reported breakage is orchestration ("breaks the yarp-progress pipeline"), which surfaces at enumeration/xTB, well before DFT; full DFT over 36 reactions at that level is days of compute. So Arm A ran xTB-and-below to characterize the pipeline failures cheaply. Two config notes: her file **omits `sif_location`** (added `/users/csweet1/yarp_sif` to let it run), and DFT `n_cpus:8` is the same over-parallelization knob that timed out small-molecule SCFs in [M5](Phase1-M5-CRC-DFT) — flagged, untested here.

## Enumeration result (current code @ 99e9b9d)
`yarp-init` enumerated **37 products**, all passed the Lewis/charge filters, then **1 was skipped**: `SKIPPED! Unable to form valid product (C=COCOO) geom from reactant (O=CCCOO) geom` → **36 reactions initialized**. Enumeration itself did not crash (rc=0). The skip is in the product-enumeration geometry-generation path that commit **#44 "Bug fix: Product enumeration geometry generation"** (the current HEAD) modified.

## Arm A outcome (3.0.1 @ 99e9b9d, xTB, 36-reaction KHP cycle-1)
Full accounting of the 36 reactions at run completion (`DONE` written 13:55): **14 characterized + 22 failed**.

| Outcome | Count | Stage | Note |
|---|---|---|---|
| Characterized (xTB barrier) | 14 | completed egat→ll_path→ll_refine | in main pkl `3HP_cyc1.pkl`, all 14 have barriers (EGAT + xTB fwd/rev dG‡) |
| Failed | 15 | `ll_refine.irc_validation` | **dominant failure mode; root cause not yet determined** |
| Failed | 6 | `ll_path.product_conformer` | CREST crash (mode 1 below) |
| Failed | 1 | `ll_refine.transition_state_optimization` | xTB TS-opt failure |

Counts are the final post-`DONE` values from the run's own `failed_status.json` (22 entries) and `3HP_cyc1.pkl` (14 objects, all with a `barrier`), loaded live. Note the GSM ts_guess stragglers (4 non-converging jobs, below) were `qdel`-ed at ~35 min to close the run; with no ts_guess entries in the failure table, those reactions failed downstream (folded into the 15 IRC-validation failures). 14 + 22 = 36 accounts for every enumerated reaction. (A mid-run snapshot taken ~3 min before completion read 16 + 20; two more reactions failed IRC before the drive quiesced.)

## Failure modes (root-caused)

### Mode 1 — CREST `trialopt` crash at product-conformer generation (6 reactions)
`ll_path.product_conformer` fails with YARP's `"Output validation failed."` The scratch `crest_run.err` shows a hard CREST abort:
```
ERROR STOP
trialopt_warning_  at crest-3.0.2/src/algos/setuptest.f90:349
```
CREST 3.0.2 (in the container) aborts in its trial-optimization setup on these enumerated product geometries; YARP catches the missing output and routes the reaction to `failed_rxns.pkl`. The CREST binary is container-provided and identical across code versions, so a raw CREST crash is not itself a 3.0.1-vs-3.0.0 code regression — **but** the geometries fed to CREST come from product-enumeration geometry generation, which #44 changed. **Hypothesis (untested, Arm B):** if v3.0.0 hands CREST cleaner geometries that do not crash it, #44 introduced a geometry regression.

### Mode 2 — yarp-progress re-walks the growing SCRATCH tree every pass → NFS RPC stall
Root-caused live: the driving `yarp-progress` process sat in **`D` state, wchan `rpc_wait_bit_killable`** (an NFS RPC wait) for 10+ minutes per pass, with FD open on a GSM ts_guess `qm_calcs` directory. SCRATCH held **322,576 files** at peak, almost all tiny per-image GSM files (`image_NNN.MMM.{xtb.out,charges,gradient,xcontrol}`) created and deleted faster than a walker can stat them. The mechanism: **the GSM (growing-string) TS-guess stage writes an explosion of tiny files into shared scratch, and `yarp-progress` re-walks the whole tree each pass, contending with the live GSM writer over NFS.** Passes ballooned to 5–16 min (vs 30–60 s for a 5-reaction batch).

Crucially this happens **on VAST flash** (which is NFS-backed), so it is not "use faster disk" — VAST only raised the threshold. When the 4 pathological GSM jobs were killed, SCRATCH dropped **322,576 → 23,756 files**, confirming GSM `qm_calcs` churn as the file-count source. This is the same root cause flagged in [Lessons Learned](Lessons-Learned) / [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), now reproduced and quantified at 36-reaction scale.

### Mode 3 — non-converging GSM TS-guess jobs run unbounded (4 reactions)
Four `ll_path.ts_guess` GSM jobs (e.g. reaction `3482633`) ran 35+ min with no convergence and no per-reaction guard, indefinitely churning `qm_calcs` (feeding Mode 2) until they would hit the 2 h walltime. Same failure family as the Diels-Alder GSM-collapse in the [Project 1 pilot](Phase2-Project1-Pilot). Killing them let yarp-progress route them to `failed_rxns` and the drive to finish — which is exactly what a per-reaction GSM guard should do automatically.

### Mode 4 — IRC-validation failures (13 reactions) — DOMINANT, root cause open
The single largest failure category: 15 of 36 reactions failed at `ll_refine.irc_validation`. **Root cause not yet determined** — the count is real (from `failed_status.json`) but the per-reaction IRC logs have not been inspected. Candidates to check: xTB IRC not connecting reactant↔product (genuine unintended/incorrect TS), IRC job error/timeout, or a validation-logic bug. This is the top open item and the most important one for Ericka's regression suite.

## A/B plan (Arm B — v3.0.0, PENDING)
Arm B checks out the `v3.0.0` tag (493 commits behind current), rebuilds its env, and runs the same case to isolate regressions — chiefly whether the Mode 1 CREST crash and the #44 geometry skip disappear on v3.0.0. **Caveat:** v3.0.0's input schema / environment.yml / executables may differ across 493 commits, so Ericka's 3.0.1-authored `input.yaml` may need adaptation; whether the KHP two-cycle workflow even existed at v3.0.0 is an open question sent to her. Arm B is gated on those answers.

## Recommendations to the dev team (from Arm A alone)
1. **yarp-progress must not full-tree-walk scratch every pass.** Track task state from a manifest / only-changed-tasks scan; never descend into an active job's scratch dir. This is the "breaks the pipeline" bug.
2. **GSM `qm_calcs` churn should live on node-local `/tmp`, not shared scratch, and be cleaned.** 322k tiny files per modest batch is the file-count driver.
3. **Add a per-reaction GSM guard** (max wall / max GSM restarts) so one non-converging string cannot stall the batch.
4. **Root-cause the 15 IRC-validation failures** — the dominant failure and the key regression-test signal.
5. Minor: `input.yaml` should not silently need `sif_location`; DFT `n_cpus:8` on small molecules is likely wrong (see [M5](Phase1-M5-CRC-DFT)).

## Open follow-ups
- Arm B on v3.0.0 (gated on Ericka's answers: what "current 3.0.1" points to; does v3.0.0 support this case; her container setup; reference outcomes from the SI).
- Root-cause Mode 4 (13 IRC failures) by reading per-reaction IRC logs.
- Confirm/refute the #44 geometry-regression hypothesis (Modes 1 and the enumeration skip).
- If pipeline survives xTB, add DFT on a flagged subset only.

See also: [Lessons Learned](Lessons-Learned), [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot), [Phase 1 · M5](Phase1-M5-CRC-DFT), [Zhao-Savoie-YARP-2021](Zhao-Savoie-YARP-2021), [Project Objective](Project-Objective)
