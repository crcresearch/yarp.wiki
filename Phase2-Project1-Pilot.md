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
- Execution: all submission, monitoring, and failed-reaction handling ran through **`yarp-progress`** — the agent did no custom `qsub`/`qstat` job management. The autonomous driver is a thin loop that repeatedly calls `yarp-progress .` until it reports the "quiescent state," functionally equivalent to `yarp-loop` but rolled by hand so it runs detached on CRC (surviving laptop VPN drops) and auto-runs `yarp-read` + the analysis at the end.
- A staged analysis script (`proj1_analyze.py`) reads the pickle and, per reaction, reports EGAT dG‡, xTB dG‡, their gap, and the IRC class, then recommends which to revisit.

## Result (real analysis output)

All 5 input reactions accounted for — 3 in the main pickle, 2 in `failed_rxns.pkl` (the analysis reads both):

| reactant → product | EGAT dG‡ | xTB dG‡ | Δ(xTB−EGAT) | class | recommendation |
|---|---|---|---|---|---|
| Oc1cn2[nH]n12 → Oc1cn[nH]n1 | 7.08 | 122.93 | +115.9 | intended (inverse) | prioritize for DFT (large gap) |
| O=C1NN1[C@H]1C=N1 → [O-]c1cncn[nH+]1 | 61.18 | 110.23 | +49.1 | intended | prioritize for DFT (large gap) |
| C=C(O)C=O.C=CC=C → O=C[C@]1(O)CC=CCC1 | 55.78 | — | — | incomplete* | (see note) |
| [NH4+] → [NH4+] | 3.62 | — | — | error (CREST) | investigate ("Output validation failed") |
| O=[N+]([O-])[O-] → same | 3.55 | — | — | **unintended** | resample (more TS conformers) |

**Summary: 2 intended, 1 unintended, 1 error, 1 incomplete.** The judgment step worked: it flagged the two intended reactions with large EGAT↔xTB gaps for DFT and correctly classified the unintended one. (The large gaps are plausibly real — hard reactions where xTB found high/unphysical saddles — but the TS structures were not eyeballed.)

\* The Diels-Alder (`5738650`) is "incomplete" only because its stuck `ts_guess` (collapsed GSM) was manually killed mid-run; left alone it would have been routed to `failed_rxns` as well.

## Findings (the point of running it)

- **Nothing is silently lost — `yarp-progress`'s built-in failed-reaction routine worked as designed (correction of an earlier partial-data read).** Confirmed by Ericka (its author): `save_state` in `progress_yarp.py` pulls **unintended + errored** reactions out of the main queue into **`failed_rxns.pkl`** plus a human-readable **`failed_status.json`** (with the reason, e.g. *"IRC validation failed: Outcome was 'unintended'"*), while **preserving all `SCRATCH` files for manual troubleshooting**. All 5 unique reactions (`3970006`, `5733034`, `2469027`, `5738650`, `643872`) are retained; `2469027` was correctly classified **unintended**, `643872` failed CREST output validation. This is her routine functioning correctly — the agent drove it through `yarp-progress`, not custom job logic. The earlier "data loss" read was purely discoverability: the first pass only opened the main pickle and did not know about `failed_rxns.pkl`.
- **Project 1's intended/unintended analysis is doable now, no code change.** Read the main pickle (intended) **and** `failed_rxns.pkl` / `failed_status.json` (unintended + errored). The analysis script does this. *(This supersedes the earlier note that unintended reactions were "discarded" and unseeable — that was based on reading only the main pickle.)*
- **Usability gap, not data loss:** the split across two pickles is undocumented and easy to miss (init reports "5 reactions"; the main pickle then holds fewer). A one-line reconciliation (init count == main + failed) makes it obvious at scale.
- **Collapsed-GSM scratch stalls the analysis pass (still a real robustness issue).** `5738650`'s GSM collapsed ("string images collapsed before converging"), producing a 64 MB scratch that put `yarp-progress` into a 17-min NFS `D`-state (~2 s CPU); the underlying `ts_guess` SGE job thrashed (57 min wallclock, 53 s CPU) until walltime-killed. Unattended batch runs need a per-reaction guard.

## Next

- Scale the analysis to a larger RGD1-drawn sample — the intended/unintended read (main + `failed_rxns.pkl`) is ready.
- Add the DFT arm (`hl_refine`) after the ORCA container is built (M5) to complete the EGAT→xTB→DFT quality comparison Project 1 specifies.

See also: [Agentic YARP Test Cases](Agentic-YARP-Test-Cases), [Project Objective](Project-Objective), [Lessons Learned](Lessons-Learned), [Phase 1 · M4](Phase1-M4-CRC-xTB-Path)
