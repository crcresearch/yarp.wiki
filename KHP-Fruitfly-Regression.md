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

## Ericka's response (2026-07-17): confirmed answers + reference outcomes
She replied with her own `init.out` and `yarp_loop.out`. Key points:
- **Her top concern is a RUN-ENDING failure in `yarp-loop`** (a GSM submission step), plus a high rate of CREST failures that she considers **gracefully handled** by yarp-progress. See new Mode 0 below.
- **Current 3.0.1 = master @ `99e9b9d`** (confirmed, not tagged).
- **Input schema is unchanged v3.0.0 ↔ v3.0.1** ("under the hood" bug fixes / optimizations only). So **Arm B is unblocked and apples-to-apples**: her exact `input.yaml` runs on v3.0.0.
- Containers: she uses the default `yarp/containers` location; container *location* is not expected to matter once found. (Confirms `sif_location` omission is a non-issue.)
- DFT: fine to ignore to start; note **there is no DFT-only refinement path** — hl_refine requires the ll_refine xTB run first.
- **Reference outcomes (Zhao & Savoie 2021):** **SI Table 6** ("List of all intended reaction pathways", SI pp. 15-16) lists **16 cycle-1 intended pathways** (indices 0→1 … 0→25) — verified by reading the SI; `C=COCOO` is index 0→1 at 77.16 kcal/mol (matches Ericka; 3.0.1 drops it at yarp-init). The table also lists cycle-2 pathways (1→7, 1→12, 1→27, …). Ericka separately flagged 4 priority cycle-1 products she drew from the paper's **Fig 5** — note Fig 5 itself is "five multistep pathways with >20 kcal/mol barrier reduction," not a literal product list, so the 4 are her selection: `O=CC=C.OO`, `O=C=CCOO.[H2]`, `O=CCC=O.O`, `O=COO.C=C`.

### Arm A xTB-intended vs the 4 Fig-5 priority products (rdkit canonical, fragment-set match)
| Fig-5 priority product | In Arm A's 14 xTB-intended? |
|---|---|
| `O=CCC=O.O` (malondialdehyde + water) | **yes** (`O.O=CCC=O`) |
| `O=COO.C=C` (performic acid + ethylene) | **yes** (`C=C.O=COO`) |
| `O=CC=C.OO` (acrolein + H₂O₂) | no (absent at xTB; check unintended/error buckets or DFT) |
| `O=C=CCOO.[H2]` | inconclusive (her SMILES `[H2]` is malformed; no open-chain match, I have cyclic isomer `O=C1C[C@H]1OO.[H][H]`) |

2 of 4 priority channels already survive to intended at the xTB stage; the other 2 are candidates for DFT recovery or are in the unintended/error buckets. Directionally consistent with the paper given Arm A is xTB-only. Full 14-vs-16 reconciliation awaits DFT + Arm B.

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
Full accounting of the 36 reactions at run completion (`DONE` written 13:55). **The critical distinction: only 7 of the 22 "failed" are genuine errors; the other 15 are `unintended` reactions correctly rejected by the IRC quality filter (the pipeline working as designed), not crashes.**

| Outcome | Count | Stage / label | Note |
|---|---|---|---|
| **Intended** (characterized) | 14 | completed egat→ll_path→ll_refine | in main pkl `3HP_cyc1.pkl`, all 14 have barriers (EGAT + xTB fwd/rev dG‡) |
| **Unintended** (correctly rejected) | 15 | `ll_refine.irc_validation`, `outcome_label {'xtb_pysisyphus':'unintended'}` | **NOT a failure** — IRC found the TS connects different species than enumerated; routed to `failed_rxns` by design |
| **Genuine error** | 6 | `ll_path.product_conformer`, `outcome_label {}` | CREST crash (mode 1 below) |
| **Genuine error** | 1 | `ll_refine.transition_state_optimization`, `outcome_label {}` | xTB TS-opt failure |

Counts are the final post-`DONE` values from the run's own `failed_status.json` (22 entries, 15 of them `"IRC validation failed: Outcome was 'unintended'."`) and `3HP_cyc1.pkl` (14 objects, all with a `barrier`), loaded live. The `failed_rxns.pkl` split confirms it: 15 objects carry `outcome_label {'xtb_pysisyphus':'unintended'}`, 7 carry `{}` (the CREST/TS-opt errors, which never reached IRC). So the honest breakdown is **14 intended + 15 unintended + 7 genuine errors = 36**. The GSM ts_guess stragglers (4 non-converging jobs, below) were `qdel`-ed at ~35 min; those reactions are among the 15 unintended / 7 errors, not a separate ts_guess failure bucket.

**Caveat (untested):** the 15 are unintended *at the xTB level*. A poor xTB TS could mislabel a genuinely-intended reaction, and some could flip at DFT. Whether the unintended *rate* (15/36) is itself a regression vs v3.0.0, or just expected over-generation from concerted 2-break/2-form enumeration, is an Arm B question. Per-reaction chemical correctness of the `unintended` verdicts has not been inspected — only that IRC classified them, not crashed.

## Failure modes (root-caused)

### Mode 0 (MOST SEVERE, from Ericka's `yarp_loop.out`) — a single failed `qsub` ends the whole run
This is the run-ending failure Ericka flagged as her top concern, and it is now pinned to a line. `yarp-loop` crashed with:
```
progress_yarp.py:519   job_id = job_manager.submit(script_path)
job_manager.py:34      subprocess.run(["qsub", str(script_path)], capture_output=True, text=True, check=True)
subprocess.CalledProcessError: Command '['qsub', '.../3322090..._ll_path.ts_guess/submit_gsm.sh']' returned non-zero exit status 1.
[..] progress_yarp.py failed with exit code 1; exiting loop.
```
`job_manager.submit()` runs `subprocess.run(..., check=True)`, so **any** non-zero `qsub` exit (transient scheduler hiccup, quota, malformed script) raises an **uncaught** `CalledProcessError` that propagates through `progress_yarp()` → `main()` and kills the entire run. **A single failed job submission is fatal to the whole pipeline.** It is not the GSM *calculation* failing — it is the *submission* of the GSM job. `capture_output=True` even captured qsub's stderr, but the exception path discards it, so the reason qsub failed is swallowed. **Fix (small):** wrap the submit in try/except; on failure mark the task failed or retry with backoff, and log qsub's stderr. Do not let it escape.

**Why Arm A never hit this:** our bash drive loop re-invokes `yarp-progress` every pass regardless of exit code, so a crashed pass just rolls into the next. The shipped `yarp-loop` treats a non-zero exit as fatal and stops. Our custom loop was accidentally more resilient — a useful data point, but the shipped loop is what needs the fix.

### Mode 1 — CREST `trialopt` crash at product-conformer generation (6 reactions)
`ll_path.product_conformer` fails with YARP's `"Output validation failed."` The scratch `crest_run.err` shows a hard CREST abort:
```
ERROR STOP
trialopt_warning_  at crest-3.0.2/src/algos/setuptest.f90:349
```
CREST 3.0.2 (in the container) aborts in its trial-optimization setup on these enumerated product geometries; YARP catches the missing output and routes the reaction to `failed_rxns.pkl`. The CREST binary is container-provided and identical across code versions. **Arm B REFUTED the #44-regression hypothesis for these crashes:** the exact same 6 reaction hashes crash CREST on both v3.0.0 and 3.0.1 (`only ArmA: []`), so it is a CREST-3.0.2/geometry problem, not a code regression. (v3.0.0 shows a 7th CREST crash, `3483773` = `C=COCOO`, which 3.0.1 instead drops earlier at init — see Arm B results; that is the one narrow #44 effect and it changes nothing net.)

### Mode 2 — yarp-progress re-walks the growing SCRATCH tree every pass → NFS RPC stall
Root-caused live: the driving `yarp-progress` process sat in **`D` state, wchan `rpc_wait_bit_killable`** (an NFS RPC wait) for 10+ minutes per pass, with FD open on a GSM ts_guess `qm_calcs` directory. SCRATCH held **322,576 files** at peak, almost all tiny per-image GSM files (`image_NNN.MMM.{xtb.out,charges,gradient,xcontrol}`) created and deleted faster than a walker can stat them. The mechanism: **the GSM (growing-string) TS-guess stage writes an explosion of tiny files into shared scratch, and `yarp-progress` re-walks the whole tree each pass, contending with the live GSM writer over NFS.** Passes ballooned to 5–16 min (vs 30–60 s for a 5-reaction batch).

Crucially this happens **on VAST flash** (which is NFS-backed), so it is not "use faster disk" — VAST only raised the threshold. When the 4 pathological GSM jobs were killed, SCRATCH dropped **322,576 → 23,756 files**, confirming GSM `qm_calcs` churn as the file-count source. This is the same root cause flagged in [Lessons Learned](Lessons-Learned) / [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), now reproduced and quantified at 36-reaction scale.

### Mode 3 — non-converging GSM TS-guess jobs run unbounded (4 reactions)
Four `ll_path.ts_guess` GSM jobs (e.g. reaction `3482633`) ran 35+ min with no convergence and no per-reaction guard, indefinitely churning `qm_calcs` (feeding Mode 2) until they would hit the 2 h walltime. Same failure family as the Diels-Alder GSM-collapse in the [Project 1 pilot](Phase2-Project1-Pilot). Killing them let yarp-progress route them to `failed_rxns` and the drive to finish — which is exactly what a per-reaction GSM guard should do automatically.

### Mode 4 — RESOLVED: the 15 "IRC failures" are correct `unintended` classification, NOT a bug
Initially the single largest "failure" category looked alarming (15/36 at `ll_refine.irc_validation`). Inspecting `failed_status.json` and `failed_rxns.pkl` resolved it: **all 15 have `error_log = "IRC validation failed: Outcome was 'unintended'."` and `outcome_label {'xtb_pysisyphus':'unintended'}`.** These are reactions whose optimized xTB TS relaxes to different species than the enumerated reactant→product; YARP's IRC quality filter correctly labels them `unintended` and routes them to `failed_rxns.pkl` — the same by-design routing established in the [Project 1 pilot](Phase2-Project1-Pilot). **This is the pipeline working, not breaking.** It does not crash yarp-progress and needs no code fix. The genuine errors are only the 7 with empty `outcome_label` (6 CREST crashes + 1 TS-opt). Remaining questions are chemical, not orchestration: is 15/36 unintended an expected over-generation rate for concerted 2×2 enumeration, is it a regression vs v3.0.0 (Arm B), and are any of the 15 false rejections from poor xTB TS quality (would need per-reaction IRC-endpoint inspection).

## Arm B results (v3.0.0, xTB, 37-reaction KHP cycle-1) — COMPLETE
Ran the identical case on the `v3.0.0` tag (Ericka confirmed the input schema is unchanged v3.0.0 ↔ v3.0.1). Setup note: installed v3.0.0 by swapping the package into the existing env (`pip install -e … --no-deps`), not a full env clone — see [Lessons Learned](Lessons-Learned). Working dir on cvrl VAST; same xTB-only stages as Arm A.

**Head-to-head:**
| | Arm A (3.0.1 @99e9b9d, 36 rxns) | Arm B (v3.0.0, 37 rxns) |
|---|---|---|
| Enumeration | 37 → 36 (C=COCOO skipped at init) | 37 → 37 (C=COCOO kept) |
| Intended | 14 | 13 |
| Unintended | 15 | 17 |
| Errors | 7 (6 CREST + 1 TS-opt) | 7 (7 CREST) |
| GSM stragglers killed | 4 | 7 |

**Bottom line: the two versions behave essentially the same; 3.0.1 is NOT dramatically regressed vs v3.0.0 on this case.** The disheartening failures are largely **pre-existing** (CREST-3.0.2 crashes, GSM non-convergence, the Mode 0/Mode 2 orchestration bugs all reproduce on v3.0.0), not introduced by the 3.0.1 PRs.

**What the A/B established, cleanly:**
1. **The 6 CREST `trialopt` crashes are deterministic and version-independent.** Comparing the failing reaction *hashes*: Arm A's 6 CREST-failed reactions are a strict subset of Arm B's 7 (`in both: 6`, `only ArmA: []`) — identical hashes, not a count coincidence, no replicate needed. So **Mode 1 is NOT a #44 regression** — refuted. It's a CREST-3.0.2/geometry problem in both versions.
2. **The one real #44 effect is narrow and has no net outcome change: C=COCOO.** The "7th" CREST failure in Arm B (`3483773`) is exactly the product `C=COCOO` (rdkit-confirmed) — the one 3.0.1 drops at init. So C=COCOO fails in **both** versions, just at different stages: v3.0.0 passes it through init then **CREST crashes** it; 3.0.1 (post-#44) fails its **init geometry generation** and skips it. Either way C=COCOO is uncharacterized at xTB. #44 changed *where* it dies, not *whether* it's recovered.
3. **Mode 2 (scratch re-walk stall) reproduces on v3.0.0** — `yarp-progress` sat in `D`-state / NFS RPC wait for 15+ min walking a 235k-file scratch. Same orchestration code, version-independent.

**Do NOT over-read the intended counts (14 vs 13).** The intended/unintended split is confounded by the GSM straggler kills (7 in B vs 4 in A) — killed GSM reactions become downstream failures, and GSM non-convergence is stochastic, so with n=1 the 1-reaction difference is not attributable to the code version. Both land at 13–14 intended at xTB, below the SI Table 6 reference of **16** — expected, since 16 is the *post-DFT* survivor count (some xTB-unintended likely recover at DFT).

## Recommendations to the dev team
1. **Catch failed `qsub` submissions (Mode 0) — highest priority.** `job_manager.submit()` uses `subprocess.run(..., check=True)`; wrap it so a non-zero qsub exit marks the task failed / retries with backoff and logs qsub's stderr, instead of raising an uncaught `CalledProcessError` that ends the whole run. This is Ericka's run-ending failure.
2. **yarp-progress must not full-tree-walk scratch every pass.** Track task state from a manifest / only-changed-tasks scan; never descend into an active job's scratch dir. This is the drive-stall bug.
3. **GSM `qm_calcs` churn should live on node-local `/tmp`, not shared scratch, and be cleaned.** 322k tiny files per modest batch is the file-count driver.
4. **Add a per-reaction GSM guard** (max wall / max GSM restarts) so one non-converging string cannot stall the batch.
5. **The genuine error budget is small: 7/36** (6 CREST crashes + 1 TS-opt). The 15 unintended are expected filtering, not a bug — do not chase them as failures.
6. Minor: `input.yaml` should not silently need `sif_location`; DFT `n_cpus:8` on small molecules is likely wrong (see [M5](Phase1-M5-CRC-DFT)).

## Open follow-ups
- **Reproduce Mode 0 with `yarp-loop`** (not our resilient bash loop) to trigger and confirm the uncaught-`qsub` run-ender, and try to capture *why* qsub returns 1 (scheduler state / stderr).
- **Run Arm B on v3.0.0** (now unblocked): does the Mode 1 CREST crash + #44 geometry skip disappear? Does the intended count move toward the reference 16?
- Reconcile Arm A's 14 xTB-intended against the SI Table 6 reference of 16 post-DFT intended, and the 4 Fig-5 priority products (2/4 already match at xTB).
- Add DFT on the intended subset (no DFT-only path exists; must follow xTB).

See also: [Lessons Learned](Lessons-Learned), [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot), [Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures) (same KHP system; local-mode orphan gap generalizes Mode 0), [Phase 1 · M5](Phase1-M5-CRC-DFT), [Zhao-Savoie-YARP-2021](Zhao-Savoie-YARP-2021), [Project Objective](Project-Objective), [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision) (the architectural lessons this task fed into)
