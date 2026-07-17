---
type: project
up: "[[Project-Objective]]"
tags: [phase1, milestone, dft, orca, crc, vast, result]
related: "[[CRC-Bringup-Retrospective]]"
---

# Phase 1 · M5 — Full-Stack DFT Run (complete)

The full **EGAT → xTB → DFT** pipeline ran end-to-end on CRC under autonomous agent control and produced a complete multi-level barrier table for both reactions. Completed 2026-07-17 00:30. This closes the technical stack: every level of theory now runs on the cluster driven by the agent. The bumpy path to get here is in the [CRC Bring-up Retrospective](CRC-Bringup-Retrospective).

## What ran

- System: HAA / glycolaldehyde (`O=CCO`), 2 enumerated reactions (same as [M3](Phase1-M3-CRC-EGAT)/[M4](Phase1-M4-CRC-xTB-Path)).
- Stages `[egat, ll_path, ll_refine, hl_refine]`: EGAT → CREST + GSM TS guess (xTB) → xTB refine + IRC → **DFT refine + IRC (ORCA, PBE-D3BJ/def2-SVP)**.
- Working dir on **VAST** (`/project01/cvrl/csweet1`) — no scratch-walk stalls. DFT `n_cpus: 1` (avoid MPI over-parallelization) and `hl_refine max_runtime: "06:00:00"` (the DFT IRC is a slow path walk). Drove autonomously; wall-clock ~3 h, dominated by the DFT IRC.

## Result — three levels of theory (forward dG‡, kcal/mol)

Both reactions completed all levels and passed DFT IRC (retained in the main pickle, not `failed_rxns`):

| Reaction | Reactant → Product | EGAT | xTB | DFT (PBE-D3BJ/def2-SVP) |
|---|---|---|---|---|
| 2107297 | O=CCO → C=COO | 96.84 | 50.19 | **36.04** |
| 2409865 | O=CCO → O[C@H]1CO1 | 74.98 | 87.27 | **72.10** |

Reverse dG‡ also captured: rxn 2107297 — EGAT 33.81 / xTB 93.63 / DFT 100.7; rxn 2409865 — EGAT 57.42 / xTB 83.61 / DFT 53.31.

## What it shows

The multi-level screening premise (the basis of [Project 1](Agentic-YARP-Test-Cases)) holds up on real numbers:
- **Rxn 2107297: EGAT (96.84) over-predicts the DFT barrier (36.04) by ~60 kcal/mol.** xTB (50.19) is closer but still ~14 off. This is exactly the "EGAT disagrees badly → escalate to DFT" case the Project-1 analysis is designed to flag.
- **Rxn 2409865: EGAT (74.98) and DFT (72.10) agree within ~3 kcal/mol**; xTB (87.27) runs high.

So EGAT is a fast filter that is occasionally far off, and the xTB→DFT ladder catches it — the intended value of the pipeline, demonstrated end-to-end.

## Config lessons that made it work (see also Lessons-Learned)

- Working dir on **VAST**, not NFS home (removes the `yarp-progress` scratch-walk stall).
- DFT **`n_cpus: 1`** for small molecules (4-core MPI is communication-bound → ~5 min/SCF → opts time out).
- **`max_runtime: "06:00:00"`** on `hl_refine` — the DFT IRC (forward+backward path walk) needs it; the 1 h default times out, and the DFT barrier is only written when `irc_validation` completes.

See also: [Project Objective](Project-Objective), [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), [Phase 1 · M4](Phase1-M4-CRC-xTB-Path), [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)
