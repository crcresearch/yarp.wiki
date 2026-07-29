---
type: index
up: "[[Home_yarp]]"
---

# Log — yarp

Chronological record of wiki activity.

## [2026-07-29] experiment | Product-blinders EGAT batch failures root-caused
- by: erm42 via claude-code
- Created [Phase 2 · Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures): root-caused why product-blinders (Project 3) batch runs under `authoritative/khp/product_blinders/egat_off` fail to finish. Completion collapses 98.6% (batch_01) → 25–49% (batch_02–07), overwhelmingly at the `yarp_loop` (EGAT) stage (pooled 01–07: 1744 completed / 2139 loop error / 37 init error); `mcs_bond_edit_distance` excluded per dev lead
- **ROOT CAUSE (measured):** the EGAT container `%runscript` uses `micromamba run`, whose process lock falls back to NFS home `~/.cache/mamba/proc` (the container's `MAMBA_ROOT_PREFIX=/opt/micromamba` is read-only) → one lock shared across every concurrent EGAT container; under batch concurrency they block ("Waiting for other mamba process to finish") and never reach inference → `yarp-loop` hits its `-d 120` cap. Contention-gated control: lock prevalence 45%→90%→99.8% (batch_01/02/04), forward-output success 83%→59%→6%; 2102/2104 failed EGAT `forward.err` carry the signature
- **AMPLIFIER:** `LocalJobManager` discards the `Popen` handle (PID-only, no kill) and `run_yarp_loop` timeout/crash exits kill nothing → hung EGAT trees leak as orphans still holding the lock → snowball + the CRC orphaned-process email (2026-07-22, d32cepyc191/240). Ruled out workload: beam width *inversely* correlates with failure (k1 582 > k20 464 loop errors); loop-error jobs average fewer reactions (694) than completed (770)
- Filed two developer-ready drafts (**Issues 7–8**) in [Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts); added both to the [YARP Roadmap](YARP-Roadmap) gaps table (all-six→all-eight); linked Project 3 in [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) + back-ref on [KHP Fruitfly Regression](KHP-Fruitfly-Regression) (same KHP system); index updated
- Fixes proposed, **untested**: drop `micromamba run` / node-local `MAMBA_ROOT_PREFIX`; reap children in `local` mode (killpg on shutdown); cap container threads. Full report at `claude_workspace/investigation/EGAT_failure_report.md`. Data read-only — no `authoritative/` files modified

## [2026-07-24] synthesis | Robustness-gap issue drafts + tutorial-authority + w_rad status
- by: erm42 via claude-code
- Created [Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts): developer-ready, GitHub-issue-format writeups of the 6 identified robustness gaps (Mode 0 qsub abort; scratch re-walk preflight; unbounded GSM; GSM scratch churn; two-pickle tribal knowledge; Lewis w_rad). Each has problem → reproduction → proposed solution+justification → code scope → testing plan. **Drafts only — explicitly NOT filed as GitHub issues** (per user)
- Grounded scope/testing against live code @ 99e9b9d: verified `job_manager.py` SGE submit L34 + SLURM submit L20 both use `check=True`; `progress_yarp.py` submit call sites L452/L519 + preflight L123–146; `ts_guess.py` already has `_parse_gsm_quality`/early-stop hook; `bem_score.py` w_rad=+0.1 L20 / docstring −0.01 L59 / rad_env L90. Mapped each test to real modules (`test/main_yarp/test_progress_yarp.py` has failure-scenario + submit mocks; `test/yarpecule/lewis/test_bem_score.py` has NO radical coverage yet)
- **Tutorial authority (user):** added a rule to [YARP 3.0 Tutorial](YARP-3.0-Tutorial) — the tutorial describes what the code IS doing, not what it SHOULD do; where they disagree, trust the code and flag the tutorial stale (descriptive not prescriptive; reinforces the global observed-code-wins rule)
- **w_rad status (user):** no answer yet; resolving it is on the dev TODO and needs testing to decide which of code/docstring is intended before any change. Recorded on [Lewis Structure Score](Lewis-Structure-Score) + Issue 6; do-not-fix-blindly
- Wired the drafts into [YARP Roadmap](YARP-Roadmap) (deep-linked per-issue table) + index (Project)

## [2026-07-24] ingest | Lead-dev insights on the EGAT→xTB→DFT pipeline
- by: erm42 via claude-code
- Ericka (YARP dev lead) supplied 8 points on the level-of-theory pipeline. Created three pages: [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline) (concept — what each level is trustworthy for), [DFT Method Selection](DFT-Method-Selection) (reference — functional/basis guidance), [YARP Roadmap](YARP-Roadmap) (project — known limits + dev TODO)
- **Epistemic roles captured:** xTB barriers are NOT trusted (group convention) — xTB's value is decent TS *geometries* (DFT ts_opt initial guesses) + the GSM→ts_opt→IRC intended/unintended validity gate that EGAT lacks; EGAT always emits a barrier even with no valid TS; xTB is a "should we bother with DFT" check. YARP strictly forbids xTB-`unintended` reactions from ever reaching DFT (configurable-in-principle but not the primary use-case)
- **EGAT↔DFT discrepancy record started:** group anecdote = EGAT poor on O–O bond breaking/forming (under-represented in [RGD1](RGD1-Dataset-2023)). Corroborated n=1 from [M5](Phase1-M5-CRC-DFT): the ~61 kcal/mol EGAT over-prediction (rxn 2107297, `O=CCO → C=COO`) is the O–O-bond-forming one; the accurate rxn (→ epoxide) has none. Logged as consistent-with, not confirmation
- **DFT method guidance:** ωB97X (range-sep hybrid) > PBE (pure, cheap/poor); always dispersion (D3BJ), esp. bimolecular; def2 family — def2-SVP first pass, def2-TZVP min for reliable geometries, def2-SVPD/TZVPD (diffuse) for charged. Flagged that the wiki's PBE/def2-SVP examples (M5, First-Time-Guide) are the cheap "make it run" corner, not production accuracy
- **Config levers** (verified against tutorials): multi-round HL refinement (`hl_refine`→`hl_refine2`, each seeded from prior geom; `3_refine_rxn_path/multi_modal_refinement` does PBE→PBE0) and `pre_characterize_filters {type: barrier, source: egat_rgd1, threshold: 80.0}` on `ll_path` to screen on EGAT before xTB (`2_init_rxn_path/with_egat_filters`)
- **Roadmap TODOs (author-stated):** no way to resume at `hl_refine` from a completed-xTB pickle; integrating g-xTB (accuracy over GFN2-xTB) and Gaussian (Berny = group's gold-standard TS optimizer, blocked by closed-source/container difficulty). Consolidated with the already-known Mode 0 / scratch-walk / GSM-guard / w_rad gaps
- Cross-linked into YARP-Overview, Package-Architecture, Project-Objective, RGD1, M5, First-Time-Guide; updated index + Home (Code: Pipeline; Project: Roadmap)

## [2026-07-20] update | Recorded emille35 CRC access + paths
- by: erm42 via claude-code
- Verified via live login on the `crcfe02` frontend (`crcfe01` was hanging on login): `emille35` is in group `bsavoie2-1` (Savoie) with two writable working dirs — `/temp180/bsavoie2/emille35` (VAST flash, preferred SCRATCH) and `/groups/bsavoie2/emille35` (NetApp NFS)
- Updated the "Access reality" note in [CRC Infrastructure](CRC-Infrastructure) with a per-user access table (emille35 vs csweet1); emille35 has the real Savoie group storage csweet1 lacked
- Confirms the NetID `emille35` that the 2026-07-20 onboarding entry had inferred-but-unconfirmed for Ericka

## [2026-07-17] experiment | KHP Arm B (v3.0.0) complete — A/B verdict
- by: Chris Sweet via claude-code
- Ran identical case on v3.0.0 (swap-the-package into existing env). Result: 13 intended + 17 unintended + 7 CREST errors = 37, vs Arm A 14/15/7 = 36
- **Verdict: 3.0.1 is NOT dramatically regressed vs v3.0.0.** Failures are largely pre-existing (CREST-3.0.2 crashes, GSM non-convergence, Mode 0/2 orchestration) and reproduce on v3.0.0
- CLEAN findings: (a) the 6 CREST crashes are deterministic + version-independent (identical failing hashes, #44 hypothesis REFUTED); (b) the one #44 effect is narrow -- C=COCOO fails in BOTH versions, just at different stages (v3.0.0 CREST-crashes it, 3.0.1 drops it at init), no net change; (c) Mode 2 scratch stall reproduces on v3.0.0
- Intended counts 14 vs 13 are within GSM/kill noise (n=1, 7 vs 4 stragglers killed); both below the SI Table 6 reference of 16 (which is post-DFT). Reverted env to current 99e9b9d after the run

## [2026-07-20] update | Onboarding: add copy-paste ControlMaster setup script
- by: Chris Sweet via claude-code
- Added a parameterized (NETID) version of the crcfe01 ControlMaster setup script to [Onboarding: Claude Code](Onboarding-Claude-Code) §3, run on the user's own machine (direct, no area-52); regenerated the docs PDF handout
- Ericka's NetID inferred as emille35 from her yarp_loop.out paths (to confirm)

## [2026-07-20] reference | Onboarding page + First-Time-Guide access generalized
- by: Chris Sweet via claude-code
- Ericka is getting a Claude Code account; created [Onboarding: Claude Code](Onboarding-Claude-Code) (setup incl. cloning the separate wiki repo, self-orientation prompt, reading path, CRC access, Claude Code features, first task = fix Mode 0)
- Generalized First-Time-Guide access: direct ControlMaster to crcfe01 is the default (on campus/VPN, single hop); the area-52 double-hop is a variant for a non-campus-resident laptop (Tailscale). Ericka has no area-52 access and does not need it
- Linked Onboarding into index (Overview) + Home (Getting Started)

## [2026-07-17] synthesis | Vision: AI-Driven Discovery page created
- by: Chris Sweet via claude-code
- After completing the first production task (KHP cycle-1 A/B), filed [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision): from an agent that *runs* YARP to one that *drives discovery*
- Core thesis (grounded in the KHP failure modes): the scientific core is good; nearly all AI-friction is at the surfaces (I/O, status, error handling, control). Distilled 7 principles for AI-drivable scientific software + an autonomy ladder (L0 human -> L1 runs [done] -> L2 operates resiliently -> L3 decides science -> L4 drives discovery)
- Near-term surgical fixes (fault isolation, state store, structured events, config validation) generalize the KHP dev-team recommendations; linked into index + Home under Project

## [2026-07-17] update | Lessons-Learned: frontend compute policy note
- by: Chris Sweet via claude-code
- Noted the CRC frontend usage policy: yarp-progress driver runs on the login node and can be evicted if too heavy. Measured ~0.4 core/~4 min per pass (NFS import + scratch scan); fine bounded, raise inter-pass sleep for long runs
- Also saved to the crc-docs-reference Claude memory (follows the user across CRC projects)

## [2026-07-17] update | Lessons-Learned: conda env A/B ops
- by: Chris Sweet via claude-code
- Added env-management lessons from the [KHP Arm B](KHP-Fruitfly-Regression) setup: for a two-version A/B, swap the package (pip install -e the alt code, seconds) instead of `conda create --clone` (reads ~1.3 GB / ~41k files off NFS, 15+ min; VAST --prefix barely helps since the read side is NFS-bound)
- Also filed: persistent CRC background work needs tmux, not nohup-in-ssh (dropped when the outer ssh returns); a killed conda clone leaves a broken env with no bin/python (rm -rf before retry)

## [2026-07-17] reference | Run-Monitoring Workflow filed
- by: Chris Sweet via claude-code
- Filed [Run-Monitoring Workflow](Run-Monitoring-Workflow): the project-shaped half of the real-time monitoring pattern (detached tmux drive writing heartbeat + DONE sentinel; Monitor-tool poll-loop over the ssh hop, self-terminating on DONE)
- Captures the coverage rules (filter must catch terminal+failure states; trust failed_status.json over prog.out grep; qstat=0 != done) and why the bash re-invoking loop beats yarp-loop for unattended drives (Mode 0 resilience)
- User-shaped half ("give a status ~1/min when waiting") stays in Claude memory per the memory-boundary rule; validated on mon_val, used for KHP Arm A

## [2026-07-17] update | KHP regression — Ericka's answers + run-ending qsub bug pinned
- by: Chris Sweet via claude-code
- Ericka replied with her init.out + yarp_loop.out. Her run-ending failure root-caused to a line: job_manager.submit() uses subprocess.run(..., check=True); a non-zero qsub exit raises an uncaught CalledProcessError (progress_yarp.py:519 / job_manager.py:34) that ends the whole run. Filed as Mode 0 (most severe) in [KHP Fruitfly Regression](KHP-Fruitfly-Regression)
- Our bash drive loop masked it (re-invokes yarp-progress each pass regardless of exit code); the shipped yarp-loop stops on non-zero exit
- Confirmed: current 3.0.1 = master @ 99e9b9d; input schema unchanged v3.0.0<->v3.0.1 (Arm B now UNBLOCKED); container location a non-issue; no DFT-only path
- Reference outcomes captured: SI Table 6 = 16 intended after xTB+DFT; Fig 5 = 4 priority products. rdkit check: 2 of 4 priority products (malondialdehyde+water, performic acid+ethylene) already in Arm A's 14 xTB-intended

## [2026-07-17] experiment | KHP fruitfly regression — Arm A failure modes reproduced
- by: Chris Sweet via claude-code
- Ericka (dev lead) asked us to troubleshoot KHP fruitfly cycle-1 failures on pre-release 3.0.1 and A/B vs stable v3.0.0. Filed [KHP Fruitfly Regression](KHP-Fruitfly-Regression)
- Arm A (3.0.1 @ 99e9b9d = v3.0.0-493, xTB, DFT deferred): O=CCCOO enumerated 37 products -> 1 geometry-gen skip (C=COCOO, the #44 area) -> 36 reactions; final outcome **14 characterized + 22 failed**
- Failure modes: (1) CREST trialopt crash at product_conformer (6 rxns); (2) yarp-progress full-scratch re-walk -> NFS RPC D-state stall, 322,576 files from GSM qm_calcs churn, bites even on VAST; (3) unbounded non-converging GSM ts_guess jobs (4 rxns, killed)
- IRC dig RESOLVED the biggest surprise: the 15 "IRC-validation failures" are all outcome_label 'unintended' -- correct IRC quality-filter rejection routed to failed_rxns by design, NOT crashes. Honest split is 14 intended + 15 unintended + 7 genuine errors (6 CREST + 1 TS-opt). Corrected the page.
- Arm B (v3.0.0) pending Ericka's answers; dev-team recommendations filed (manifest-based progress, GSM scratch to /tmp, per-reaction GSM guard)

## [2026-07-17] ingest | CRC docs -> CRC-Infrastructure reference
- by: Chris Sweet via claude-code
- Ingested the CRC docs (docs.crc.nd.edu) + live mount probing into a [CRC Infrastructure](CRC-Infrastructure) reference page (storage tiers, scheduler, access) and a crc-docs-reference memory
- Key facts captured: /groups shared hybrid-SSD; /bluefs+/goldfs login-only; /tmp node-local auto-cleaned ~10d; VAST (vaststore01 -> /project01,/temp180) is the fast tier and is NOT in the CRC docs (found via mount)
- Augmented the First-Time Guide with the storage-tier fallbacks + docs link

## [2026-07-17] reference | First-Time Guide (human or AI) + Phase 2 memo updated
- by: Chris Sweet via claude-code
- Created [First-Time Guide](First-Time-Guide): prescriptive do-this-to-succeed recipe (access/VAST, env, containers+ORCA build, input.yaml with sane DFT defaults, detached drive, monitoring, reading both pickles, failure taxonomy) — dual-audience human/AI
- Updated the docs/ Phase 2 memo with the latest results (M5 3-level DFT table, VAST scaling fix, measured timing/cost) and reframed to "Phase 2 Progress"; noted timing/monitoring harness as the next report
- Split the "how to run it" guide from the "what we found" memo, per the incremental team-reporting approach

## [2026-07-17] reference | Timing profile mined from completed runs
- by: Chris Sweet via claude-code
- Mined per-stage runtimes (mine_timing.py: scratch mtime spans + ORCA TOTAL RUN TIME) → [Timing Profile](Timing-Profile)
- Key numbers (m5_dft3): egat 6s, ll_path mean 2.3m, ll_refine mean 35s, hl_refine(DFT) mean 41m/max 2.15h; DFT ~99% of cost (4.8h ORCA compute for 2 reactions)
- Implication: RGD1 scale needs DFT tiering (EGAT+xTB on all ~1-3h; DFT only on flagged subset). Failure outliers visible: GSM-collapse 59m, IRC-walltime 34m

## [2026-07-17] experiment | M5 complete — full EGAT→xTB→DFT run + 3-level barrier table
- by: Chris Sweet via claude-code
- The m5_dft3 run (VAST working dir, DFT n_cpus:1, hl_refine max_runtime 6h) completed end-to-end; both HAA reactions characterized at all three levels and passed DFT IRC (retained in main pkl)
- Real 3-level forward dG‡ (kcal/mol): rxn 2107297 EGAT 96.84 / xTB 50.19 / DFT 36.04; rxn 2409865 EGAT 74.98 / xTB 87.27 / DFT 72.10 — rxn 1 shows EGAT ~60 off from DFT (the Project-1 use case)
- Filed [Phase 1 · M5](Phase1-M5-CRC-DFT); updated Project-Objective (M5 complete) and index

## [2026-07-16] synthesis | CRC Bring-up Retrospective (full operational record)
- by: Chris Sweet via claude-code
- Created [CRC Bring-up Retrospective](CRC-Bringup-Retrospective): the complete narrative of the first end-to-end YARP bring-up on CRC — the layered "whack-a-mole" pattern, an environmental/inexperience/code-fragility categorization table, and layer-by-layer problems+fixes (connection, env, storage/VAST, containers, level-of-theory config)
- DFT deep-dive documented: n_cpus:4 over-parallelization → opt timeout; n_cpus:1 fixes opts but IRC path-walk still times out at 1h; fix = raise max_runtime; DFT barrier only written when irc_validation completes
- Added the DFT-config rule to Lessons-Learned; linked the retrospective into index + Home
- Context: user flagged this as "a gold mine of data for running the code"

## [2026-07-16] experiment | Scaling blocker resolved: working dir on VAST removes the stall
- by: Chris Sweet via claude-code
- Root cause was yarp-progress re-walking growing SCRATCH over slow home NFS. Fix: move working dir to VAST flash (vaststore01 → /project01, /temp180). Benchmark: 3000-file walk ~2820 ms on /users vs 338 ms on /project01 (~8x)
- Re-ran M5 full pipeline with working dir on /project01/cvrl/csweet1 — DAG flowed through egat→ll_path→ll_refine→hl_refine(DFT) with NO D-state stalls; DFT jobs running (TS opt on geometry cycle 1); passes fast
- Access note: csweet1 has /project01/cvrl via cvrl group; no Savoie /temp180 or /groups access (not in bsavoie2-1). Filed to Lessons-Learned + Project-Objective

## [2026-07-16] experiment | Full-pipeline DFT run: hl_refine validated + root-cause of stalls found
- by: Chris Sweet via claude-code
- Ran HAA (2 rxns) through egat→ll_path→ll_refine→hl_refine on CRC; hl_refine.reactant_optimization executed a real PBE-D3BJ/def2-SVP ORCA geometry opt and TERMINATED NORMALLY (8.5 min) — DFT works end-to-end in YARP; full EGAT→xTB→DFT stack validated
- Full run did NOT aggregate cleanly: identified root cause of all prior stalls — yarp-progress preflight re-walks the entire growing SCRATCH tree over NFS every pass; degrades to 10+ min/pass or D-state hangs as DFT/GSM output accumulates (one clean pass produced zero output in 11 min)
- Filed the root-cause + mitigations to Lessons-Learned; updated Project-Objective (M5 done; scratch-walk cost is the central scaling blocker)

## [2026-07-16] experiment | ORCA/DFT container built + validated (M5 unblocked)
- by: Chris Sweet via claude-code
- Built the ORCA apptainer container on CRC from the user's ORCA 6.1.1 / OpenMPI 4.1.8 tarball → /users/csweet1/yarp_sif/orca_6.0.1.sif (4.5 GB)
- Two gotchas: openmpi=4.1.8 not on conda-forge (relaxed to ">=4.1,<4.2", landed on 4.1.6, ABI-compatible); apptainer build stalled with APPTAINER_TMPDIR on NFS — fixed by using node-local /tmp (730 GB free)
- Validated: H2O PBE/def2-SVP single point ran serial AND 2-proc MPI with identical energy (-76.272234), ORCA TERMINATED NORMALLY. Recipe filed to Lessons-Learned; Project-Objective updated (M5 unblocked)

## [2026-07-16] update | Fold in Ericka's clarification on failed-reaction handling
- by: Chris Sweet via claude-code
- Ericka (author) confirmed the failed_rxns.pkl/failed_status.json split + SCRATCH preservation is her built-in yarp-progress routine working as designed
- Updated Phase2-Project1-Pilot: noted the agent drove everything through yarp-progress (thin loop of repeated calls, ~= yarp-loop; no custom qsub/qstat), and attributed the failed-reaction segregation to her routine; the earlier "data loss" read was pure discoverability (only opened the main pickle)

## [2026-07-16] update | Correction: unintended reactions are retained, not discarded
- by: Chris Sweet via claude-code
- Investigated the "retain unintended" question in code: `save_state` (progress_yarp.py) routes unintended + errored reactions to a separate `failed_rxns.pkl` + `failed_status.json`, removing them from the main pickle — nothing is lost
- Verified on CRC: failed_rxns.pkl held the 2 missing pilot reactions (2469027 = unintended; 643872 = CREST output-validation failure) with reasons in failed_status.json
- Corrected Phase2-Project1-Pilot, Lessons-Learned, Project-Objective: the earlier "unintended discarded / silent count loss" was a partial-data read (only the main pickle); analysis now reads both pickles → full 5-reaction picture (2 intended, 1 unintended, 1 error, 1 incomplete)
- Net: Project 1's intended/unintended analysis is doable now with no code change; email question about retaining unintended is answered

## [2026-07-16] update | Reorganize Home + Index into clear categories
- by: Chris Sweet via claude-code
- Restructured Home_yarp and index_yarp into consistent top-level categories: Overview, Code, Literature, Experiments, Project, Working notes
- Home now links the key pages under each heading (8 paper summaries remain under the Publications hub per the curated-nav convention); Index is comprehensive
- Verified 0 broken links and every content page reachable from the Index

## [2026-07-16] ingest | Phase 2 Project 1 pilot + findings
- by: Chris Sweet via claude-code
- Filed [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot): agent drove a 5-reaction batch (egat -> ll_path -> ll_refine at xTB) on CRC + ran a staged analysis script producing intended/unintended + EGAT-vs-xTB comparison + revisit recommendations
- Real result: 3 reactions in output (2 intended, both flagged for DFT on large EGAT-xTB gaps; 1 GSM-collapse failure flagged resample)
- Key findings: 5 unique inputs -> 3 in pickle (NOT dedup; confirmed via fresh init = 5 hashes); unintended reactions are discarded from output by design (irc_val.py "thrown out" note) so pickle-based intended/unintended analysis can't see them; collapsed-GSM 64MB scratch stalled yarp-progress 17 min in NFS D-state
- Updated Lessons-Learned (batch/analysis gotchas), Agentic-YARP-Test-Cases, Project-Objective (Phase 2 started), index

## [2026-07-16] synthesis | Papers ↔ Code coupling map
- by: Chris Sweet via claude-code
- Created [Papers ↔ Code Coupling](Papers-Code-Coupling) synthesis: table mapping each of the 8 publications to the module/model it underpins, plus the three couplings that mattered operationally (RGD1→egat_rgd1; conf-sampling paper→conf_sampling/ + the sklearn 1.3.0 env pin; model-reactions→TS-search accelerant)
- Cross-linked from Publications and Package-Architecture See also; added to index under Publications

## [2026-07-16] synthesis | Lessons Learned playbook
- by: Chris Sweet via claude-code
- Consolidated the scattered M1/M3/M4 gotchas into a single [Lessons Learned](Lessons-Learned) operational playbook (env, containers, running, access) for easy future reuse
- Added an "AI-agent perspective" section: ops-dominated-not-science, code agent-drivability sharp edges, repo doc gaps a clean install surfaces, the Lewis w_rad latent-bug find, automation-specific monitoring pitfalls
- Linked into index (Tooling) and cross-referenced Lewis-Structure-Score

## [2026-07-15] ingest | Phase 1 M4 — CRC xTB ll_path validated
- by: Chris Sweet via claude-code
- Filed [Phase 1 · M4](Phase1-M4-CRC-xTB-Path): extended the CRC pipeline to ll_path (CREST conformers + pysisyphus GSM TS guess at xTB); all per-reaction tasks terminated_normally for both reactions
- Real artifacts: 3 CREST conformers/species, 3 GSM TS guesses/reaction (splined_hei.xyz, 8-atom structures)
- Pre-pulled crest (480M) + pysis_xtb (714M) apptainer images on the frontend (compute nodes are offline); autonomous tmux drive survived repeated laptop-sleep area-52 drops
- Updated Project-Objective (M1+M3+M4 done) and index; next is M5 DFT refine (needs ORCA container)

## [2026-07-15] ingest | Phase 1 M3 — CRC EGAT run validated
- by: Chris Sweet via claude-code
- Filed [Phase 1 · M3](Phase1-M3-CRC-EGAT): agent drove yarp-init → yarp-progress (qsub to SGE `long` queue) → EGAT in apptainer on a compute node → yarp-read; barriers identical to local M1
- Documented the CRC environment set up under /users/csweet1 (Miniforge + conda env from environment.yml + pandas/psutil + editable install; erm42_yarp_egat.sif via apptainer pull)
- Captured provisioning gotchas: mamba env-create /dev/tty prompt (use conda env create), NFS lock deadlock from concurrent installs, slow NFS linking/imports (PYTHONUNBUFFERED + tmux), sif naming convention, area-52 auth flaps on laptop sleep → autonomous tmux drive pattern
- Updated Project-Objective (M1+M3 done) and index

## [2026-07-15] ingest | Phase 1 M1 — local EGAT run validated
- by: Chris Sweet via claude-code
- Filed [Phase 1 · M1](Phase1-M1-Local-EGAT): agent drove yarp-init → yarp-progress → yarp-read end-to-end on local/Docker; EGAT characterized 2 reactions of glycolaldehyde (real yarp-read table recorded)
- Findings captured: environment.yml missing `pandas` + `psutil`; EGAT hard-requires n_cpus=8; driver terminal state is `terminated_normally` / "quiescent state"; ~30s actual EGAT compute (local is validation-only, CRC is for heavy/parallel compute)
- Honest caveat noted: no bundled reference output exists for the 1_ml_rxn_prop tutorial level, so validated by completion+sanity not exact match
- Updated Project-Objective status (M1 done) and index

## [2026-07-15] create | Project Objective (agentic YARP north star)
- by: Chris Sweet via claude-code
- Recorded the stated project objective: an LLM agent runs the YARP workflow end-to-end in place of a grad student, on CRC when scale requires
- Grounded the execution substrate in code: `yarp/util/config.py` validates schedulers local/sge/slurm; CRC uses `sge` (qsub in job_manager.py), SGE headers in calc_base.py already CRC-tuned per an ERM note — so CRC support is integration/validation, not new code
- Rough roadmap: (1) drive workflow end-to-end local→CRC, (2) reproduce [Agentic YARP Test Cases](Agentic-YARP-Test-Cases), (3) new experiments
- Linked into Agentic-YARP-Test-Cases, index, and Home

## [2026-07-15] update | Lewis score diffed against bem_score.py
- by: Chris Sweet via claude-code
- Rewrote [Lewis Structure Score](Lewis-Structure-Score) to match the live `yarp/yarpecule/lewis/bem_score.py` (was based on the tutorial-draft appendix); source: changed to the code file
- Corrections: aromatic term is now a fused-ring Hückel cluster score + 0.01 bonus (tutorial's `Σ a(r)/n_r` was outdated); formal-charge term includes an `fc_n` factor the tutorial omitted; documented the `adjust_metals` CBC scheme for transition metals
- FLAGGED (not fixed): `w_rad` default is `+0.1` in code but docstring says `-0.01`; with the internal `rad_env = +pol/(100+pol)`, the radical term evaluates to a small penalty, opposite the documented reward intent — the 2026-06-19 "cosmetic" comment's equivalence does not hold as written. Needs author confirmation.

## [2026-07-15] ingest | YARP 3.0 tutorial + agentic test-case mockups
- by: Chris Sweet via claude-code
- Ingested docs/references/yarp_3.0_tutorial.{tex,pdf} and project_mockups.md
- Created [YARP 3.0 Tutorial](YARP-3.0-Tutorial) (source-summary, flagged as early draft), broke out two concept pages: [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration) and [Lewis Structure Score](Lewis-Structure-Score) (with the source's ERM caveats preserved)
- Created [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) (type: project) for the 3 proposed v3.0 test cases; marked as proposals-not-executed, with Project 3's undocumented/in-development dependencies (product blinders, network class, Cantera conversion) flagged
- Cross-linked into YARP-Overview and Package-Architecture (bem_score.py ↔ Lewis score; enum.py ↔ enumeration modes); added Methodology-concepts and Project categories to index/Home

## [2026-07-15] ingest | YARP publication set (8 papers)
- by: Chris Sweet via claude-code
- Ingested 8 Savoie-group papers downloaded to docs/references/: original YARP (2021), conformational sampling (2022), YARP v2.0 (2022), heterogeneous catalysis (2022), glucose pyrolysis (2023), RGD1 dataset (2023), YAKS (2025), model reactions (2025)
- Created a [Publications](Publications) hub + 8 source-summary pages; PDFs read via parallel subagents, numbers reported only where explicitly stated in each paper
- Wired the lineage as typed `extends:` edges (v2.0 ← 2021; sampling/catalysis ← 2021; RGD1/YAKS/model-reactions/pyrolysis ← v2.0) with reciprocal See-also back-references
- Cross-linked papers into [YARP Overview](YARP-Overview) and [Package Architecture](Package-Architecture) (subpackage ↔ paper map)
- HONEST FLAG: the Angewandte v2.0 PDF (03_...) is a single-page abstract capture only (verified `pdfinfo` Pages: 1); that page is built from the abstract and marked incomplete

## [2026-07-15] ingest | Docs build → first content pages
- by: Chris Sweet via claude-code
- Built the Sphinx/AutoAPI docs (venv workaround, no conda env present): build succeeded, 276 warnings, 95 HTML pages
- Created [YARP Overview](YARP-Overview), [Package Architecture](Package-Architecture), [Documentation Build](Documentation-Build) — synthesized from README + package source, not a dump of the 95 API pages
- Recorded observations: setup.py 3.0.0 vs conf.py release 0.4.0; stale flat-module toctree and dangling usage/readme refs in docs/source/index.rst
- Updated index_yarp.md and Home_yarp.md with Overview / Architecture / Tooling categories

## [2026-07-15] create | Wiki initialized
- by: Chris Sweet
- Created wiki structure with namespaced navigation files
- Ready for first ingest
