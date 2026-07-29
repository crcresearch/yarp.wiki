---
type: synthesis
up: "[[YARP-Roadmap]]"
tags: [issues, robustness, developer, fault-isolation, testing, roadmap]
related: "[[YARP-Roadmap]]"
---

# Robustness-Gap Issue Drafts

Developer-ready writeups of the robustness gaps this project surfaced, drafted in a GitHub-issue shape so the dev team can file and act on them. **These are drafts, not filed issues** — no GitHub issue has been created. Each follows a fixed template: (1) problem overview, (2) reproduction, (3) proposed solution + justification, (4) expected code scope, (5) testing-suite expansion. Code line numbers are against `master` @ `99e9b9d` and may drift. Evidence lives in [KHP Fruitfly Regression](KHP-Fruitfly-Regression), [Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures), [Lessons Learned](Lessons-Learned), [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), and [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision); the summary table is in [YARP Roadmap](YARP-Roadmap). Issues 1–6 came from the KHP work; **Issues 7–8** were added from the product-blinders campaign.

The repo has a live `pytest` suite under `test/` (e.g. `test/main_yarp/test_progress_yarp.py`, `test/yarpecule/lewis/test_bem_score.py`), so most proposals below can be covered by extending it; where only a live-cluster case study is practical, that is called out.

---

## Issue 1 — A single failed `qsub` submission aborts the entire run (Mode 0)

**Priority: highest.** This is the run-ending failure flagged as the dev lead's top concern.

### 1. Problem overview
`job_manager.submit()` shells out with `subprocess.run(..., check=True)`, so **any** non-zero scheduler exit (transient scheduler hiccup, quota exceeded, malformed submit script) raises an uncaught `CalledProcessError` that propagates through `progress_yarp()` → `main()` and kills the whole run. A single job submission failing is fatal to the entire batch — the opposite of fault isolation. `capture_output=True` even captures the scheduler's stderr, but the exception path discards it, so the *reason* the submission failed is swallowed.

### 2. Reproduction
1. Run a batch through the shipped `yarp-loop` (not a hand-rolled re-invoking bash loop, which masks this by re-running each pass regardless of exit code).
2. Force one `qsub`/`sbatch` to fail — any of: point a stage's `queue:` at a nonexistent queue, exceed the scheduler job quota, or corrupt one generated `submit_*.sh`.
3. Observe `yarp-loop` crash with `subprocess.CalledProcessError: Command '['qsub', '.../submit_gsm.sh']' returned non-zero exit status 1` at `progress_yarp.py:519` / `job_manager.py:34`, and the loop exit with "failed with exit code 1; exiting loop." The remaining healthy reactions never finish.

### 3. Proposed solution
Wrap the submission so a failed submit is a **contained, typed task failure**, not an exception that escapes:
- Catch the non-zero exit inside `submit()` (or at the call sites), mark that task failed and route the reaction to `failed_rxns.pkl` with a structured reason (`{stage, reaction, cause: "job submission failed", scheduler_stderr}`), **or** retry with bounded exponential backoff for transient failures, then fail typed if retries exhaust.
- Log the captured scheduler stderr instead of discarding it.

Justification: this is the canonical fault-isolation principle — one unit of work failing must not be fatal to the batch. It also converts an opaque crash into an actionable, logged failure, which is what an autonomous driver (or a human) needs.

### 4. Expected scope
Small and localized:
- `yarp/reaction/external/job_manager.py` — the SGE `submit()` (`qsub`, line ~34) **and** the SLURM `submit()` (`sbatch`, line ~20) share the `check=True` pattern; fix both.
- `yarp/progress_yarp.py` — the two call sites, `job_manager.submit(script_path)` for global tasks (~line 452) and pipeline tasks (~line 519), need the failed-submission → task-state transition.
- Optionally a small retry/backoff helper. No DAG-semantics change.

### 5. Testing
- **pytest (preferred):** extend `test/main_yarp/test_progress_yarp.py`, which already mocks `job_manager` and exercises failure scenarios (`test_failure_scenario_1_global_task_failed`). Add a case where the mocked `submit` raises `CalledProcessError` (and one where it returns non-zero) and assert: (a) `progress_yarp` does not raise, (b) the task is marked failed with the scheduler stderr recorded, (c) other pending tasks still advance. A unit test on `job_manager.submit` with a monkeypatched `subprocess.run` asserts it returns a typed failure rather than propagating.
- **CRC case study:** a 3–5 reaction run with one deliberately bad `queue:` name; assert the run completes with that reaction in `failed_rxns.pkl` and the others characterized.

---

## Issue 2 — `yarp-progress` re-walks the entire growing SCRATCH tree every pass

**Priority: high.** The one genuine core code-fragility (per the [bring-up retrospective](CRC-Bringup-Retrospective)); it turns slow storage into a hang.

### 1. Problem overview
Each `yarp-progress` pass runs a preflight ("Synchronizing conformer data…" / "Performing pre-flight checks…") that traverses **all** reaction scratch. As a multi-stage run accumulates output — GSM `qm_calcs` alone reached **322,576 files at peak on the 36-reaction KHP cycle-1 case** — the NFS metadata walk degrades to 10+ min/pass or hangs the process in uninterruptible `D` state (`wchan rpc_wait_bit_killable`). It scales fine for tiny runs and pathologically as scratch grows. It bites even on VAST flash (VAST only raised the threshold). State is being **recomputed from the filesystem every pass** instead of tracked.

### 2. Reproduction
1. Configure a batch of ~30+ reactions through `egat → ll_path → ll_refine`; working dir on home NFS to see it fastest (VAST needs larger scale).
2. Drive with repeated `yarp-progress .` passes and time each pass.
3. As scratch grows, watch per-pass wall time climb; `ps`-inspect the driver to catch it in `D` state with an FD open on a GSM `qm_calcs` dir. `find SCRATCH | wc -l` shows hundreds of thousands of tiny per-image files.

### 3. Proposed solution
Make the preflight **incremental** rather than O(everything):
- Treat `STATUS.json` (which already holds `pipeline_tasks` / `global_tasks` / dependencies) as the source of truth for task state, and only stat/scan tasks whose state could have changed since the last pass (e.g. tasks in a running/submitted state), rather than re-walking every reaction's scratch.
- **Never descend into an active job's scratch directory** — that is the live-writer contention that produces the `D`-state stall.

Justification: the DAG/state model already exists; the bug is that the human-facing preflight ignores it and re-derives state from disk. An incremental query against the durable manifest removes both the O(everything) walk and the walker-vs-writer NFS contention. This is the "state is tracked, not recomputed" principle.

### 4. Expected scope
Medium — this touches central logic, handle with care:
- `yarp/progress_yarp.py` — the preflight/synchronize block (~lines 123–146) and how it enumerates tasks to check.
- Possibly `yarp/reaction/state.py` and the `STATUS.json` read/write path, to expose a "changed since last pass" view.
- Must preserve exact DAG semantics (dependency gating, `terminated_normally` transitions); this is the risk, not the line count.

### 5. Testing
- **pytest:** unit-test a manifest-based state resolver in isolation — given a `STATUS.json` plus a mocked filesystem, assert it only stats tasks in non-terminal states and never opens paths under an "active" task's scratch (assert the mocked `scandir`/`stat` call set is bounded and excludes active dirs). `test/main_yarp/test_progress_yarp.py` already mocks `load_state`/`save_state`, so this fits.
- **CRC case study (the real proof):** re-run the documented **36-reaction KHP cycle-1** fixture and record per-pass wall time vs. cumulative scratch file count. Success = per-pass time stays roughly flat as scratch grows, vs. the current growth to 10+ min. The 322,576-file / `D`-state baseline is already on record for before/after comparison.

---

## Issue 3 — Non-converging GSM TS-guess jobs run unbounded (no per-reaction guard)

**Priority: high.** Same failure family as the Diels-Alder GSM collapse in the [Project 1 pilot](Phase2-Project1-Pilot).

### 1. Problem overview
A GSM (growing-string) TS-guess job that fails to converge has no per-reaction budget: it churns `qm_calcs` for the full stage walltime (observed **35+ min**, and a collapsed-GSM case **57 min** at ~zero CPU) until either a manual `qdel` or the 2 h walltime kills it. One pathological reaction stalls the whole batch and feeds the scratch-file explosion in Issue 2/4.

### 2. Reproduction
1. Include a known-pathological reaction in a batch — e.g. the tutorial `batch_xyz` Diels-Alder (`5738650`), whose GSM string images collapse ("too similar. Stopping optimization!").
2. Run through `ll_path`; watch the `ts_guess` SGE job thrash (long wall, seconds of CPU) with no early termination, holding up quiescence until walltime.

### 3. Proposed solution
Add a **per-reaction GSM budget**: a max wall (and/or max GSM restarts) after which the job is terminated and the reaction routed to `failed_rxns.pkl` with a typed reason ("GSM did not converge"). There is already a hook to build on — `ts_guess.py` has `_parse_gsm_quality()` and detects the `"too similar. Stopping optimization!"` early-stop message — so collapse detection partly exists and can drive an automatic fail instead of a silent thrash.

Justification: each reaction is an independent unit of work; its failure must be contained and bounded, not allowed to consume a full walltime and stall siblings. This is fault isolation applied to compute time.

### 4. Expected scope
Small-to-medium:
- `yarp/reaction/external/ts_guess.py` — extend the existing `_parse_gsm_quality`/early-stop handling into a hard per-reaction guard, and surface a "non-converged" verdict.
- `yarp/reaction/external/calc_base.py` — a per-stage/per-reaction walltime on the generated submission script.
- `yarp/progress_yarp.py` — the timeout/non-convergence → task-failed transition.

### 5. Testing
- **pytest:** unit-test the guard logic — feed `_parse_gsm_quality` (or the new guard) a collapsed-GSM log fixture and assert it yields a non-converged verdict that maps to a task failure; assert a job exceeding its wall budget is marked failed rather than retried forever. Fits alongside existing `test/reaction/` tests.
- **CRC case study:** a small batch containing `5738650` (or a KHP straggler); assert the batch reaches quiescence **without manual `qdel`** and that reaction lands in `failed_rxns.pkl` with the GSM-nonconvergence reason — directly testing "one bad reaction can't stall the batch."

---

## Issue 4 — GSM `qm_calcs` writes hundreds of thousands of tiny files into shared scratch

**Priority: medium** (compounds Issues 2 & 3).

### 1. Problem overview
Each GSM run writes an explosion of tiny per-image files (`image_NNN.MMM.{xtb.out,charges,gradient,xcontrol}`) into the shared working-dir scratch. On the 36-reaction KHP case this reached **322,576 files**, dropping to **23,756** once the 4 pathological GSM jobs were killed — confirming GSM `qm_calcs` churn as the dominant file-count source. Those files live on shared (NFS/VAST) storage where the `yarp-progress` walker (Issue 2) must contend with the live GSM writer.

### 2. Reproduction
Run a single `ll_path.ts_guess` GSM job and `watch 'find <gsm scratch> | wc -l'` during the run; observe the count balloon into the tens/hundreds of thousands, almost all tiny per-image files.

### 3. Proposed solution
Keep the high-churn GSM intermediates off shared storage:
- Direct GSM `qm_calcs` to **node-local `/tmp`** (fast, not shared, auto-cleaned on CRC ~10 days) rather than the shared working dir, and **clean per-image intermediates** after each GSM run completes, retaining only the products needed downstream (`splined_hei.xyz` + summary/logs).

Justification: ~10× fewer files on shared scratch, and — because node-local scratch is invisible to the progress walker — it directly removes the walker-vs-writer contention behind Issue 2. Note `calc_base.py` already `rmtree`s `scratch_dir` at teardown (line ~214), so a cleanup pathway exists to extend to intermediate cleanup mid-stage.

### 4. Expected scope
Small, localized to the GSM calculator:
- `yarp/reaction/external/ts_guess.py` — where the GSM `gsm_run{idx}` scratch is placed and the container mount (`/work`) is set.
- `yarp/reaction/external/calc_base.py` — `scratch_dir` resolution (line ~23) and cleanup (line ~214); add a node-local option and an intermediate-cleanup step.
- Care point: the container currently mounts `self.scratch_dir` to `/work`; a node-local path must be mounted and its products copied back to the shared reaction dir before teardown.

### 5. Testing
- **pytest:** unit-test that the GSM calculator resolves its working scratch to the configured node-local path and that the post-run cleanup removes per-image files while preserving `splined_hei.xyz`.
- **CRC case study:** run one `ts_guess` and assert the final **shared**-scratch file count for that reaction is bounded (e.g. < 1000) with `splined_hei.xyz` present — measured against the current per-reaction churn.

---

## Issue 5 — Reading results requires tribal knowledge (two pickles, ambiguous states)

**Priority: medium** (agent-drivability; a usability/robustness gap, not a crash).

### 1. Problem overview
Understanding a run's outcome currently requires undocumented knowledge: results are split across the **main pickle** (intended) and **`failed_rxns.pkl`** (unintended + errored, reasons in `failed_status.json`); `yarp-init` reports N reactions but the main pickle holds fewer, so a naive read looks like silent data loss; the terminal driver state is `terminated_normally`, not `completed`; and barriers/verdicts hide in level-keyed dicts (`rxn.barrier['egat_rgd1']`, `rxn.barrier['xtb_pysisyphus']`, `rxn.outcome_label['xtb_pysisyphus']`). Every one of these tripped the first driver.

### 2. Reproduction
Run any multi-reaction batch. `yarp-init` prints e.g. "5 reactions"; `yarp-read` on the main pickle shows fewer; the remainder are silently in `failed_rxns.pkl`. Nothing reconciles `init == main + failed`, and no single view lists every reaction with its stage, outcome, and barriers.

### 3. Proposed solution
Provide a single **machine-first results/status view** — a JSON (or a `yarp-read` mode) that reconciles `init count == main + failed`, and lists every reaction with `{stage reached, outcome_label, barriers per level, failure reason if any}`, using unambiguous state names. Humans get a renderer over the same data. `save_state` already writes `failed_status.json`, so this is mostly consolidating existing data into one authoritative manifest.

Justification: "results need no tribal knowledge" and "status/events are machine-first" — the AI-drivable-software principles from [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision). This is what lets an agent (or a new grad student) trust the output without memorizing attribute names and the two-pickle split.

### 4. Expected scope
Medium, mostly **additive** (not a rewrite):
- `yarp/progress_yarp.py` — extend `save_state` to emit a unified reaction manifest alongside the pickles.
- The `yarp-read` entry point — a consolidated view/flag that reads both pickles and reconciles counts.
- Docs update so the reconciliation rule is stated, not folklore.

### 5. Testing
- **pytest:** on a synthetic mixed run (some intended, some unintended, some errored), assert the unified view accounts for **every** input reaction and that `init == main + failed` holds; assert each reaction's per-level barriers and outcome are present. `test/main_yarp/test_progress_yarp.py` (which imports `save_state`) is the natural home.
- **CRC case study:** on the 5-reaction pilot or 36-reaction KHP fixture, assert the consolidated view reconciles every reaction with a reason — no "lost" reactions.

---

## Issue 6 — Lewis-score `w_rad` radical term: wrong sign/magnitude vs. its docstring

**Priority: low** (near-zero measured chemistry impact; a correctness/clarity debt). **Resolution is on the dev TODO and needs testing to decide direction** (dev lead, 2026-07-24) — do not "fix" blindly.

### 1. Problem overview
In `bem_score.py`, `bmat_score` defaults `w_rad=+0.1` (line ~20) while the docstring says `default=-0.01` (line ~59), and `rad_env = +pol/(100+pol)` is computed internally (line ~90). As written, the radical term evaluates to `+0.1·pol/(100+pol)` per radical — a small **penalty**, opposite the documented "radicals in favorable environments are incentivized" intent, and ~10× the intended magnitude. A 2026-06-19 patch comment argues the change is "cosmetic," but its algebra (`w_rad·rad_env` equal to `−0.01·pol/(100+pol)`) only holds if `rad_env = −0.1·pol/(100+pol)`, which the current internal formula is not. The comment notes empirical bisection found **zero chemistry impact** on a 144-archive transition-metal sample (plausibly because the term is tiny next to `w_aro`/`w_def`).

### 2. Reproduction
1. Read `yarp/yarpecule/lewis/bem_score.py` — confirm `w_rad=0.1` default (line ~20), docstring `default=-0.01` (line ~59), `rad_env = np.sum(adj_mat*(pol/(100+pol)), axis=1)` (line ~90).
2. Construct a radical-bearing BEM (odd electron count on an atom in a "favorable" polarizable environment) and a closed-shell comparator; evaluate the `s_rad` contribution with default weights and observe it acts as a penalty (raises `S^L`, disfavoring the radical), contradicting the docstring's reward intent.

### 3. Proposed solution
**First decide the intended semantics** (this is the testing item, not a mechanical edit): should a radical in a favorable environment be rewarded (lower `S^L`) or penalized, and at what magnitude? Then reconcile code and docstring to match:
- If **reward** is intended: fix the sign/magnitude so the effective term is the documented `−0.01·pol/(100+pol)` (adjust `rad_env` or `w_rad` consistently across `bmat_score` and `_gen_bond_el_mat`).
- If the **+0.1 penalty** is actually desired: update the docstring and the 2026-06-19 comment to match the code.

Justification: code and docstring must agree; the current state is a latent, undocumented sign error that will mislead the next reader even if it barely moves scores today. Radical chemistry is central to the combustion/KHP systems YARP targets, so getting the term right (and documented) matters beyond the transition-metal sample already checked. Because measured impact is ~0, it is low-urgency but should not be left contradictory.

### 4. Expected scope
Tiny code change, but gated on a decision:
- `yarp/yarpecule/lewis/bem_score.py` — `w_rad` default, `rad_env` formula, docstring, and the patch comment.
- `yarp/yarpecule/lewis/lewis_structure.py` — the `_gen_bond_el_mat` default must stay consistent.
- The effort is the semantics decision + a small radical benchmark, not the edit.

### 5. Testing
- **pytest:** `test/yarpecule/lewis/test_bem_score.py` currently covers the deficiency/aromatic/formal terms but has **no radical-term coverage** — add a radical-vs-non-radical BEM fixture and assert the intended ranking once semantics are fixed. Add a guard test that the documented default equals the code default, so code/docstring can't silently drift again.
- **Case study:** run `find_lewis` over a set of radical species representative of combustion intermediates and confirm the selected Lewis structures are chemically sensible under the chosen weight.

---

## Issue 7 — `local`-scheduler jobs are never reaped (orphaned processes)

**Priority: high.** Surfaced by the [Product-Blinders EGAT batch failures](Phase2-ProductBlinders-EGAT-Batch-Failures); it is the amplifier that turns a single hung job into a cascading, cluster-visible failure, and produced a CRC orphaned-process notice (2026-07-22).

### 1. Problem overview
`LocalJobManager.submit` (`yarp/reaction/external/job_manager.py`) runs `subprocess.Popen(["bash", script])` and **returns only `str(process.pid)`** — the `Popen` handle is discarded, so nothing can later `.terminate()`/`.kill()`/`.wait()` it. There is **no kill/cleanup method** on `LocalJobManager` or `BaseJobManager`; `is_running` is just `psutil.pid_exists`. `run_yarp_loop.py`'s two exits — the `-d` runtime-cap timeout ("YARP total runtime reached. Shutting down.") and the `progress_yarp` non-zero-exit crash — **write a log line and exit without killing any running job**, and the loop does not even hold the PIDs. A launched job is `bash → apptainer → micromamba → python`, so even killing the tracked PID would leave the descendants. Result: any hung/timed-out job leaks its whole process tree as an **orphan** that keeps consuming node CPU/RAM (and, in the EGAT case, keeps holding a lock other jobs need).

### 2. Reproduction
Run a batch in `local` mode where one global task hangs (e.g. the EGAT container blocked on the mamba lock, Issue 8). When `yarp-loop` hits `-d`, observe the container's process tree still running after the loop exits; with cycles run sequentially in one SGE job, it runs through later cycles and commonly survives SGE teardown → CRC orphaned-process email.

### 3. Proposed solution
Launch local jobs in their own process group (`subprocess.Popen(..., start_new_session=True)`), retain the handle / track the PGID in the job state, and add a `kill(job_id)` that does `os.killpg(pgid, SIGTERM)` then `SIGKILL` after a grace period. Have `run_yarp_loop.py` (both the timeout and the crash paths) **kill all active local jobs before exiting**. This is the fault-isolation principle applied to process teardown, and the local-mode analogue of [Issue 1](Robustness-Gap-Issue-Drafts#issue-1--a-single-failed-qsub-submission-aborts-the-entire-run-mode-0).

### 4. Expected scope
Small: `job_manager.py` (`LocalJobManager` gains PGID tracking + `kill`), the loop shutdown/crash paths in `run_yarp_loop.py`, and wherever active-job IDs are held in `progress_yarp.py` state.

### 5. Testing
- **pytest:** monkeypatch `Popen`; assert `submit` retains a killable handle/PGID and that a `kill` terminates the whole group; assert the loop's timeout and crash paths invoke cleanup on all active jobs.
- **CRC case study:** a `local`-mode run with one deliberately-hung global task; assert no user processes remain on the node after the loop exits.

---

## Issue 8 — EGAT container hangs on a shared NFS lock (`micromamba run`)

**Priority: highest for product-blinders / any high-concurrency EGAT campaign.** This is the root cause of the [Product-Blinders EGAT batch failures](Phase2-ProductBlinders-EGAT-Batch-Failures) (2102/2104 failed EGAT tasks). It is a **container** bug, not in the YARP repo.

### 1. Problem overview
The EGAT container `%runscript` is `micromamba run -p /opt/egat-env python …`. `micromamba run` registers its process under a lock; the container's `MAMBA_ROOT_PREFIX=/opt/micromamba` is on the read-only SquashFS, so micromamba falls back to `~/.cache/mamba/proc` — the **host NFS home**, a single lock **shared across every concurrent EGAT container on every node**. Under batch concurrency the containers block (`Cannot lock '…/.cache/mamba/proc'` / "Waiting for other mamba process to finish") and **never reach inference**, so `yarp-loop` times out. Beam-independent (hangs before inference) and contention-gated (lock prevalence 45%→90%→99.8% across batch_01→02→04).

### 2. Reproduction
Launch many EGAT containers concurrently from the same `.sif` with a shared home. Inspect `SCRATCH/GLOBAL_egat.ml_predict/forward.err` — the mamba-lock messages, `forward.log` empty, `forward_out.csv` absent.

### 3. Proposed solution
Stop using `micromamba run` at container runtime — activate the env directly (`PATH=/opt/egat-env/bin:…`, `%runscript exec python …`), which removes the `proc` lock entirely. No-rebuild stopgap: launch with a private node-local mamba root, `apptainer run -e --env MAMBA_ROOT_PREFIX=/tmp/egat_mamba.$$ --bind /tmp:/tmp …`. While rebuilding, also add a CPU-thread cap (`OMP_NUM_THREADS`/`MKL_NUM_THREADS`, `torch.set_num_threads`) so co-scheduled EGAT jobs don't oversubscribe the node once the lock is gone.

### 4. Expected scope
Container-only: `egat_container/egat.def` (`%environment` + `%runscript`); optionally how YARP's EGAT calculator composes the `apptainer run` line if the stopgap `--env` is preferred.

### 5. Testing
- **Concurrency case study:** N concurrent EGAT containers on one node; assert all produce `forward_out.csv` with no mamba-lock waits and bounded wall time.
- **Self-test:** the container's existing `run_self_test.sh` run under `--bind /tmp` with a private `MAMBA_ROOT_PREFIX`, asserting no lock messages.

---

See also: [YARP Roadmap](YARP-Roadmap), [KHP Fruitfly Regression](KHP-Fruitfly-Regression), [Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures), [Lessons Learned](Lessons-Learned), [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision), [Lewis Structure Score](Lewis-Structure-Score), [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot)
