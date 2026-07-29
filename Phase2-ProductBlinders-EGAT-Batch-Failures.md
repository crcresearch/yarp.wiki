---
type: project
up: "[[Agentic-YARP-Test-Cases]]"
tags: [phase2, project3, product-blinders, egat, container, apptainer, micromamba, orphan-processes, local-scheduler, failure-modes, khp]
related: "[[KHP-Fruitfly-Regression]]"
---

# Phase 2 · Product-Blinders EGAT Batch Failures (root-caused)

Root-cause investigation of why large **product-blinders** batch runs (the first real exercise of [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) Project 3) fail to finish. Driven from the data under `authoritative/khp/product_blinders/egat_off` on 2026-07-29. **Verdict: the runs do not fail on chemistry or EGAT accuracy — they fail because the EGAT container hangs at startup on a shared NFS lock under concurrency, and YARP's `local` scheduler never cleans up the hung processes, so orphaned containers accumulate and make it worse.** Three compounding, fixable defects; none fundamental to EGAT.

Full report (with commands + fix sketches): `claude_workspace/investigation/EGAT_failure_report.md`.

## Setup
- **What it is:** product-blinders directed enumeration toward KHP (3-hydroperoxypropanal) target products, EGAT-only characterization. Here **`egat_off` = the control arm where EGAT barriers are NOT used to filter between cycles** (EGAT still runs to populate the network). `product_blinders/egat_75` is the corresponding blinder-on arm.
- **Layout:** `batch_NN / tXX(target) / {distance_metric}_k{beam} / cycleM /`, each `{metric}_k{beam}` = one SGE job (`#$ -pe smp 10`, `-q long`) that runs cycles 2→5 sequentially, each cycle = `yarp-init` then `yarp-loop -w . -i 1 -d 120`. YARP runs in **`local` scheduler + apptainer, `max_active_jobs: 1`** *inside* each SGE job, so EGAT is a local apptainer subprocess on the compute node.
- **Grid:** 640 runs/batch = 5 targets × 8 distance metrics × 4 beam widths (1/5/10/20) × 4 cycles. `mcs_bond_edit_distance` excluded from all analysis below (a separate, consistent `yarp_init` failure, out of scope per dev lead).
- **Classifier:** user's `parse_batch_tree.py` → `completed` (yarp_loop.out has the shutdown marker) / `loop error` / `init error`.

## The failure (measured)

**Completion collapses after batch_01, as a step-change** (`batch_summary.csv`, mcs excluded):

| batch | completion % | dominant failure |
|---|---|---|
| batch_01 | 98.6% (552/560) | — (8 init only) |
| batch_02 | 48.8% | loop error |
| batch_03 | 46.6% | loop error |
| batch_04 | 28.0% | loop error |
| batch_05 | 25.9% | loop error |
| batch_06 | 35.2% | loop error |
| batch_07 | 28.4% | loop error |

Pooled batches 01–07 (mcs excluded): **completed 1744 · loop error 2139 · init error 37.** So the `yarp_loop` (EGAT characterization) stage is where it dies; enumeration almost always succeeds.

Two things ruled out a workload-size explanation:
- **Beam width is *inversely* related to failure** — pooled 02–07 loop errors: k1=582, k5=562, k10=531, **k20=464**. If per-call volume drove it, the biggest calls (k20) would fail most.
- **Reaction count doesn't discriminate** — loop-error jobs average *fewer* reactions (694) than completed ones (770).

The failed loops are **77% timeout / 23% crash** (batch_02 terminal lines): 283× "YARP total runtime reached. Shutting down." (hit the `yarp-loop -d 120` cap) vs 84× "progress_yarp.py failed with exit code N." *The SGE master `.o` falsely prints "Successfully finished cycleN" on the timeouts because `yarp-loop` exits 0 on timeout — trust the shutdown marker, not the `.o`.*

## Root cause (three compounding defects)

**1. [ROOT] The EGAT container's `micromamba run` takes a process lock on NFS home.** The hung EGAT scratch (`SCRATCH/GLOBAL_egat.ml_predict/`) shows `forward.log` = 0 bytes, `forward_out.csv` absent, mtime frozen ~1 min after launch, and `forward.err`:
```
error    libmamba Could not set lock (Resource temporarily unavailable)
warning  libmamba Cannot lock '/users/emille35/.cache/mamba/proc'
    Waiting for other mamba process to finish
```
The container's `%runscript` (`claude_workspace/egat_container/egat.def`) is `micromamba run -p /opt/egat-env python …`; `micromamba run` registers its process under a lock. `MAMBA_ROOT_PREFIX=/opt/micromamba` is on the **read-only SquashFS**, so micromamba falls back to the default `~/.cache/mamba/proc` — inside the container that is the **host NFS home**, a single lock **shared across every concurrent EGAT container on every node**. Under batch concurrency the containers block on it and **never reach inference** → the loop runs its full 120 min and shuts down. (The read-only-fallback reason is inferred; the observed lock path on NFS home and its universality are measured.)

This is **contention-gated, same bug throughout** — the smoking-gun control (EGAT scratch outcomes):

| batch | EGAT tasks | forward output produced | `forward.err` has lock warning | ends stuck-waiting |
|---|---|---|---|---|
| batch_01 | 548 | 453 (83%) | 246 (45%) | 242 |
| batch_02 | 555 | 327 (59%) | 499 (90%) | 498 |
| batch_04 | 553 | 32 (6%) | 552 (99.8%) | 552 |

Lock prevalence 45%→90%→99.8%, output success 83%→59%→6%, tracking the completion collapse. Prevalence across batches 02–05: **2102 / 2104** EGAT `forward.err` carry the lock signature. batch_01 wasn't "clean" — it was *less contended*. (This explains the beam-independence and timeout-not-crash signatures: the hang is *before* inference.)

**2. [AMPLIFIER] YARP `local` mode never reaps children → orphans → snowball.** `LocalJobManager.submit` (`yarp/reaction/external/job_manager.py`) does `subprocess.Popen(["bash", script])` and returns only `str(process.pid)` — the handle is discarded, so nothing can ever `.terminate()`/`.kill()` it; there is **no kill/cleanup method**, and `is_running` is just `psutil.pid_exists`. `run_yarp_loop.py`'s timeout and crash exits write a log line and exit **without killing the job**. So each hung EGAT tree (`bash → apptainer → micromamba → python`) is **leaked as an orphan** that keeps waiting on / holding the NFS lock, worsening contention for later jobs. Because the submit script runs cycles 2→5 in one SGE job, a hung cycle's container also runs *through the later cycles* and commonly survives SGE teardown. This is the **CRC "orphaned processes" email of 2026-07-22 (hosts d32cepyc191/240)**. Same fault-isolation family as the [Mode 0 gap](Robustness-Gap-Issue-Drafts#issue-1--a-single-failed-qsub-submission-aborts-the-entire-run-mode-0) in the [KHP investigation](KHP-Fruitfly-Regression).

**3. [LATENT] No CPU-thread cap in the container.** CPU-only PyTorch 2.4 / DGL 2.4 with no `OMP_NUM_THREADS`/`torch.set_num_threads` grabs all node cores regardless of `smp 10`/`n_cpus:8`. Not the current killer (the lock hangs before inference), but it will cause oversubscription the moment defect 1 is fixed and many EGAT calls actually run concurrently on a shared node.

## Recommended fixes (proposed, untested — priority order)
1. **Kill the shared lock (rebuild container):** drop `micromamba run`; bake activation so `/opt/egat-env/bin` is on `PATH` and `%runscript` calls `python` directly. No-rebuild stopgap: launch EGAT with a private node-local root, `apptainer run -e --env MAMBA_ROOT_PREFIX=/tmp/egat_mamba.$$ --bind /tmp:/tmp …`, so the lock is never shared over NFS.
2. **Reap children in `local` mode:** launch with `start_new_session=True`, track the PGID, add a `kill()` (`os.killpg` SIGTERM→SIGKILL), and have the loop's timeout/crash paths kill active jobs before exiting.
3. **Cap threads** in the container (`OMP_NUM_THREADS`/`MKL_NUM_THREADS`, `torch.set_num_threads`) to the allocation; ideally YARP passes `--env OMP_NUM_THREADS=<n_cpus>`.
4. **Interim:** throttle concurrent EGAT jobs (keeps the lock uncontended, the batch_01 regime) until 1–2 ship.

## Caveats / scope
- `mcs_bond_edit_distance` (0% throughout) and the Dijkstra "negative weights" warning in post-processing (a separate, known issue — the −1000 default barrier for failed EGAT predictions) are **out of scope** here.
- Lock prevalence measured on batches 02–05; batches 06–07 assumed to share the mechanism, not each individually root-caused.
- Fixes are proposed and **not yet tested**. Chemical correctness of enumeration/predictions was not inspected — this page is about *why runs don't finish*.

See also: [Agentic YARP Test Cases](Agentic-YARP-Test-Cases), [KHP Fruitfly Regression](KHP-Fruitfly-Regression), [Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts), [YARP Roadmap](YARP-Roadmap), [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline), [Lessons Learned](Lessons-Learned)
