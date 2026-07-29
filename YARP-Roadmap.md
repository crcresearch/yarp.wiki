---
type: project
up: "[[Project-Objective]]"
tags: [roadmap, todo, development, software-integration, limitations]
related: "[[Reaction-Characterization-Pipeline]]"
---

# YARP Roadmap — Known Limitations & Planned Development

A consolidated list of known gaps and planned work in the YARP codebase, so a future session (or team member) can see what is on the dev team's radar without re-deriving it. Author-stated items (Ericka Roy Miller, dev lead, 2026-07-24) are marked; items surfaced by this project's own runs link to their evidence pages.

## Planned work (dev-team TODO)

### Resume at `hl_refine` from a completed-xTB pickle
There is currently **no way to "pick up" at the `hl_refine` (DFT) step** given a YARP pickle whose reaction objects have already completed the xTB-level analysis. You cannot feed YARP a finished-through-xTB pickle and have it start at DFT. The dev lead calls this out as unfortunate and on the TODO list. Impact: re-running or extending a study to DFT is harder than it should be, and it compounds the [scratch-walk / re-run cost](Lessons-Learned) issues. (Author-stated.) Relates to the [pipeline's](Reaction-Characterization-Pipeline) staged design.

### Broaden the level-of-theory software options
The dev team wants to slot in additional/better back-ends (author-stated):

- **g-xTB** — a developer is actively working on integrating the recently released g-xTB method, which reports significant accuracy gains over the current xTB (Pysisyphus defaults to **GFN2-xTB**). Better xTB energetics would directly strengthen the [xTB tier's](Reaction-Characterization-Pipeline) role — though note xTB's current job is the TS-validity gate, not trusted energetics, so the first payoff may be better TS geometries / fewer mis-labels.
- **Gaussian** — desired because it was a staple of prior YARP versions and because the Savoie group's conventional wisdom holds **Gaussian's Berny optimization to be the most reliable TS-optimization algorithm**. Blocked by practical difficulty: Gaussian is **not open source**, so packaging it into YARP's container structure is expected to be hard (cf. the [ORCA EULA build](CRC-Bringup-Retrospective), which was already the one container users must build themselves).

## Known robustness gaps (surfaced by this project)

These are documented in detail elsewhere; collected here so the roadmap is complete. Most are the [AI-drivable-software](AI-Driven-Discovery-Vision) surface fixes. **Developer-ready, issue-formatted writeups of all eight** (problem → reproduction → proposed solution → scope → testing) are drafted in [Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts) (drafts only — no GitHub issues filed). Issues 1–6 came from the [KHP investigation](KHP-Fruitfly-Regression); 7–8 from the [product-blinders EGAT campaign](Phase2-ProductBlinders-EGAT-Batch-Failures).

| Gap | Draft | Evidence | One-line |
|---|---|---|---|
| Uncaught `qsub` failure ends the whole run (**Mode 0**) | [#1](Robustness-Gap-Issue-Drafts#issue-1--a-single-failed-qsub-submission-aborts-the-entire-run-mode-0) | [KHP](KHP-Fruitfly-Regression) | `job_manager.submit()` uses `check=True`; wrap it — highest-priority fix |
| `yarp-progress` re-walks the growing SCRATCH tree every pass | [#2](Robustness-Gap-Issue-Drafts#issue-2--yarp-progress-re-walks-the-entire-growing-scratch-tree-every-pass) | [Lessons Learned](Lessons-Learned) / [Retrospective](CRC-Bringup-Retrospective) | incremental/manifest-based preflight instead of an O(everything) NFS walk |
| No per-reaction GSM guard (non-converging strings run unbounded) | [#3](Robustness-Gap-Issue-Drafts#issue-3--non-converging-gsm-ts-guess-jobs-run-unbounded-no-per-reaction-guard) | [KHP](KHP-Fruitfly-Regression) | max-wall / max-restart per reaction so one bad reaction can't stall the batch |
| GSM `qm_calcs` churn floods shared scratch | [#4](Robustness-Gap-Issue-Drafts#issue-4--gsm-qm_calcs-writes-hundreds-of-thousands-of-tiny-files-into-shared-scratch) | [KHP](KHP-Fruitfly-Regression) | put per-image GSM files on node-local `/tmp` and clean them |
| Result access needs tribal knowledge (two pickles, `terminated_normally` ≠ done) | [#5](Robustness-Gap-Issue-Drafts#issue-5--reading-results-requires-tribal-knowledge-two-pickles-ambiguous-states) | [Vision](AI-Driven-Discovery-Vision) | structured, machine-first status/results |
| Lewis-score `w_rad` sign/magnitude discrepancy | [#6](Robustness-Gap-Issue-Drafts#issue-6--lewis-score-w_rad-radical-term-wrong-signmagnitude-vs-its-docstring) | [Lewis Structure Score](Lewis-Structure-Score) | code `+0.1` vs docstring `−0.01`; **on TODO — needs testing to decide direction before any change** |
| `local`-scheduler jobs never reaped → orphaned processes | [#7](Robustness-Gap-Issue-Drafts#issue-7--local-scheduler-jobs-are-never-reaped-orphaned-processes) | [Product-Blinders EGAT Failures](Phase2-ProductBlinders-EGAT-Batch-Failures) | `LocalJobManager` discards the `Popen` handle; loop shutdown kills nothing → CRC orphan email |
| EGAT container hangs on shared NFS `micromamba` lock | [#8](Robustness-Gap-Issue-Drafts#issue-8--egat-container-hangs-on-a-shared-nfs-lock-micromamba-run) | [Product-Blinders EGAT Failures](Phase2-ProductBlinders-EGAT-Batch-Failures) | `micromamba run` locks on NFS home → concurrent EGAT calls block; **root cause of the product-blinders collapse** |

## See also
[Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts), [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline), [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision), [KHP Fruitfly Regression](KHP-Fruitfly-Regression), [Lessons Learned](Lessons-Learned), [Project Objective](Project-Objective)
