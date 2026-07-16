---
type: project
up: "[[Agentic-YARP-Test-Cases]]"
tags: [phase2, project1, pilot, egat, xtb, analysis, findings]
related: "[[Lessons-Learned]]"
---

# Phase 2 · Project 1 — Pilot (5-reaction batch)

First run of [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) Project 1 (multi-modal characterization of a reaction database), as a 5-reaction pilot to build and validate the analysis before scaling. The agent drove the full loop on CRC — characterize → analyze → recommend — and by running it surfaced several non-obvious workflow behaviors. Run 2026-07-16.

## Setup

- Input: the tutorial `batch_xyz` set (5 reactant→product reaction geometries, `type: xyz, mode: reaction`) — diverse, harder reactions (aromatic N-heterocycles, a Diels-Alder, etc.).
- Stages `[egat, ll_path, ll_refine]` (EGAT → CREST + GSM TS guess at xTB → xTB `rp_opt`/`ts_opt`/`irc_val`), `n_conf: 3`, on the SGE `long` queue via apptainer. **No ORCA needed** — `ll_refine` runs entirely at xTB and its `irc_val` gives the intended/unintended verdict. DFT arm (`hl_refine`) deferred to the ORCA build (M5).
- A staged analysis script (`proj1_analyze.py`) reads the pickle and, per reaction, reports EGAT dG‡, xTB dG‡, their gap, and the IRC class, then recommends which to revisit.

## Result (real analysis output)

3 reactions in the output pickle:

| reactant → product | EGAT dG‡ | xTB dG‡ | Δ(xTB−EGAT) | class | recommendation |
|---|---|---|---|---|---|
| Oc1cn2[nH]n12 → Oc1cn[nH]n1 | 7.08 | 122.93 | +115.9 | intended (inverse) | prioritize for DFT (large gap) |
| O=C1NN1[C@H]1C=N1 → [O-]c1cncn[nH+]1 | 61.18 | 110.23 | +49.1 | intended | prioritize for DFT (large gap) |
| C=C(O)C=O.C=CC=C → O=C[C@]1(O)CC=CCC1 | 55.78 | — | — | FAILED | resample: GSM collapsed |

The judgment step worked: it flagged the two reactions where EGAT badly disagrees with xTB for higher theory, and caught the failed Diels-Alder for resampling. (The large gaps are plausibly real — hard reactions where xTB found high/unphysical saddles, exactly what "flag for DFT" should catch — but the TS structures were not eyeballed.)

## Findings (the point of running it)

- **5 unique reactions in → 3 in the pickle.** Confirmed not deduplication: a fresh `yarp-init` yields 5 distinct hashes (`3970006`, `5733034`, `2469027`, `5738650`, `643872`). Two left the tracked set during `yarp-progress`:
  - `2469027` ran **all 7 tasks (incl. `irc_validation`) then disappeared** — consistent with the `irc_val.py` design note *"all of the unintended types are going to be thrown out for now"* (likely IRC-unintended, discarded). *Not confirmed by parsing the raw IRC label.*
  - `643872` **stopped after CREST conformers** (failed/dropped before `ts_guess`).
- **Design implication for Project 1:** the pipeline **discards unintended reactions from the output pickle**, so a naive "intended vs unintended" analysis reading the pickle **cannot see the unintended ones** — they are already gone. To do Project 1 step 2 properly, either add a config to retain unintended reactions or read `STATUS.json`/`SCRATCH` (where they persist). This is the key lesson for building the full 100-reaction run.
- **Silent shrinkage of the tracked set.** Reactions leave `STATUS.json`/pickle without a summary record; the only signal was the task tally dropping mid-run (29→22) and the init-vs-final count mismatch. At scale this needs an explicit reconciliation check (compare `yarp-init` count to final pickle).
- **Collapsed-GSM scratch stalls the analysis pass.** Reaction `5738650`'s GSM collapsed ("string images collapsed before converging"), producing a 64 MB scratch that put `yarp-progress` into a 17-min NFS `D`-state (≈2 s CPU) — an unattended-run robustness hazard. The underlying `ts_guess` SGE job also thrashed (57 min wallclock, 53 s CPU) until walltime-killed.

## Next

- Scale the analysis to a larger sample (RGD1-drawn) once the "retain unintended" question is resolved.
- Add the DFT arm (`hl_refine`) after the ORCA container is built (M5) to complete the EGAT→xTB→DFT quality comparison Project 1 specifies.

See also: [Agentic YARP Test Cases](Agentic-YARP-Test-Cases), [Project Objective](Project-Objective), [Lessons Learned](Lessons-Learned), [Phase 1 · M4](Phase1-M4-CRC-xTB-Path)
