---
type: index
up: "[[Home_yarp]]"
---

# Index — yarp

Catalog of all wiki pages, organized by category.

## Overview
- [Home](Home_yarp) — Project summary and navigation
- [YARP Overview](YARP-Overview) — What YARP does and how a user drives it (yarp-init/progress/loop, containers)
- [Onboarding: Claude Code](Onboarding-Claude-Code) — Getting a new team member productive with Claude Code on this project (setup, reading path, CRC access, first task)

## Code
- [Package Architecture](Package-Architecture) — Map of the `yarp/` package: subpackages, modules, responsibilities
- [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline) — The EGAT→xTB→DFT ladder: what each level is trustworthy for, the intended/unintended gate, EGAT↔DFT discrepancy patterns, refinement/filter levers
- [DFT Method Selection](DFT-Method-Selection) — Functional & basis-set guidance for `hl_refine` (ωB97X > PBE; def2 family; dispersion; diffuse for charged)
- [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration) — The two product-enumeration modes and their bond semantics
- [Lewis Structure Score](Lewis-Structure-Score) — Composite BEM viability score used in Lewis determination and product screening
- [Documentation Build](Documentation-Build) — How the Sphinx/AutoAPI docs in `docs/` are generated

## Literature
- [Publications](Publications) — Hub for the YARP literature (method, applications, dataset, extensions)
- [Papers ↔ Code Coupling](Papers-Code-Coupling) — Synthesis: which paper underpins which module/model in the codebase

### Source summaries
- [Zhao-Savoie-YARP-2021](Zhao-Savoie-YARP-2021) — The original YARP method (Nat. Comput. Sci. 2021)
- [Zhao-Conformational-Sampling-2022](Zhao-Conformational-Sampling-2022) — RF-guided conformer down-selection for TS searches (JCTC 2022)
- [Zhao-Savoie-YARP-v2-2022](Zhao-Savoie-YARP-v2-2022) — YARP v2.0, unimolecular/bimolecular enumeration (Angew. 2022; local PDF is abstract-only)
- [Zhao-Heterogeneous-Catalysis-2022](Zhao-Heterogeneous-Catalysis-2022) — YARP on a Ga³⁺ catalytic surface (Nat. Commun. 2022)
- [Zhao-Glucose-Pyrolysis-2023](Zhao-Glucose-Pyrolysis-2023) — Deep network + Dijkstra analysis of glucose pyrolysis (PNAS 2023)
- [RGD1-Dataset-2023](RGD1-Dataset-2023) — 176,992-reaction TS dataset behind the barrier model (Sci. Data 2023)
- [Woulfe-YAKS-2025](Woulfe-YAKS-2025) — Kinetics-guided network exploration (JCTC 2025)
- [Model-Reactions-2025](Model-Reactions-2025) — Graphically defined model reactions for barrier/TS prediction (JCTC 2025)

## Experiments
- [Phase 1 · M1 — Local EGAT Run](Phase1-M1-Local-EGAT) — First milestone: agent drove EGAT characterization end-to-end locally (validated)
- [Phase 1 · M3 — CRC EGAT Run](Phase1-M3-CRC-EGAT) — Same job on the CRC cluster (SGE + apptainer), result identical to local (validated)
- [Phase 1 · M4 — CRC xTB Path](Phase1-M4-CRC-xTB-Path) — Heavier ll_path stage on CRC: CREST conformers + xTB GSM TS guesses (validated)
- [Phase 1 · M5 — Full-Stack DFT Run](Phase1-M5-CRC-DFT) — Complete EGAT→xTB→DFT on CRC; three-level barrier table for both reactions (validated)
- [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot) — First batch characterization + agentic analysis; surfaced the unintended-discard + count-loss findings
- [KHP Fruitfly Regression](KHP-Fruitfly-Regression) — Reproduce + root-cause YARP 3.0.1 cycle-1 failures (CREST crash, scratch-walk stall, GSM non-convergence); 15 "IRC failures" resolved as correct unintended-rejection; A/B vs v3.0.0 (Arm A filed, Arm B pending)
- [Phase 2 · Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures) — Root-cause of product-blinders batch collapse (completion 99%→25%): EGAT container hangs on a shared NFS `micromamba` lock under concurrency, amplified by YARP `local` mode never reaping child processes (orphans)

## Project
- [Project Objective](Project-Objective) — North star: LLM runs the YARP workflow (on CRC when needed)
- [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision) — From an agent that *runs* YARP to one that *drives discovery*; AI-drivable-software principles + autonomy ladder, grounded in the KHP task
- [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) — Three proposed test cases for agentic YARP v3.0
- [YARP Roadmap](YARP-Roadmap) — Known limitations + dev-team TODO (hl_refine resume, g-xTB/Gaussian integration) and the surfaced robustness gaps
- [Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts) — Developer-ready GitHub-issue-format writeups of the 6 robustness gaps (problem → repro → solution → scope → testing); drafts only, not filed
- [YARP 3.0 Tutorial](YARP-3.0-Tutorial) — Draft tutorial/manuscript summarizing the v3.0 workflow (early skeleton)

## Working notes
- [First-Time Guide](First-Time-Guide) — Prescriptive do-this-to-succeed recipe for running YARP on CRC (human or AI)
- [Lessons Learned](Lessons-Learned) — Operational playbook + AI-agent observations for running YARP on CRC
- [CRC Infrastructure](CRC-Infrastructure) — Storage tiers (VAST vs NFS vs node-local), scheduler, access; from the CRC docs + live probing
- [Run-Monitoring Workflow](Run-Monitoring-Workflow) — Detached tmux drive + Monitor-tool watcher for real-time, hands-off run tracking (heartbeat, self-terminate on DONE)
- [CRC Bring-up Retrospective](CRC-Bringup-Retrospective) — Full narrative of the first end-to-end CRC bring-up: every problem, cause, fix, and the DFT config deep-dive
- [Timing Profile](Timing-Profile) — Measured per-stage runtimes (DFT dominates ~99%); basis for ETA + RGD1 scale planning
