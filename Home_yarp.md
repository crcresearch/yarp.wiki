---
type: index
up: "[[WIKI-INDEX]]"
---

# yarp

Welcome to the project wiki. This is an LLM-maintained knowledge base that grows as the project evolves.

## Navigation

- **[Index](index_yarp)** — Full catalog of all wiki pages
- **[Log](log_yarp)** — Chronological record of wiki updates

## Categories

**Overview**
- [YARP Overview](YARP-Overview) — What YARP does; the yarp-init/progress/loop execution model

**Code**
- [Package Architecture](Package-Architecture) — Subpackage and module map of `yarp/`
- [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline) — The EGAT→xTB→DFT ladder and what each level is trustworthy for
- [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration) — The two product-enumeration modes
- [Lewis Structure Score](Lewis-Structure-Score) — The BEM viability score (`bem_score.py`)
- [Documentation Build](Documentation-Build) — Sphinx/AutoAPI doc build in `docs/`

**Literature**
- [Publications](Publications) — Hub for the 8 core papers (method, applications, dataset, extensions)
- [Papers ↔ Code Coupling](Papers-Code-Coupling) — Which paper underpins which module/model in the code

**Experiments**
- [Phase 1 · M1 — Local EGAT](Phase1-M1-Local-EGAT) — Agent drove EGAT characterization locally
- [Phase 1 · M3 — CRC EGAT](Phase1-M3-CRC-EGAT) — Same job on the CRC cluster (SGE + Apptainer)
- [Phase 1 · M4 — CRC xTB Path](Phase1-M4-CRC-xTB-Path) — CREST conformers + xTB GSM TS guesses on CRC
- [Phase 1 · M5 — Full-Stack DFT](Phase1-M5-CRC-DFT) — Complete EGAT→xTB→DFT on CRC; three-level barrier table
- [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot) — First batch characterization + agentic analysis
- [KHP Fruitfly Regression](KHP-Fruitfly-Regression) — Reproduce + root-cause YARP 3.0.1 failure modes for the dev team; A/B vs v3.0.0

**Project**
- [Project Objective](Project-Objective) — North star: an LLM runs the YARP workflow, on CRC when needed
- [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision) — From running YARP to driving discovery; AI-drivable-software principles and an autonomy ladder
- [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) — Proposed test cases for agentic YARP v3.0
- [YARP Roadmap](YARP-Roadmap) — Known limitations + dev-team TODO
- [YARP 3.0 Tutorial](YARP-3.0-Tutorial) — Draft tutorial of the v3.0 workflow

**Working notes**
- [First-Time Guide](First-Time-Guide) — Do-this-to-succeed recipe for running YARP on CRC (human or AI)
- [Lessons Learned](Lessons-Learned) — Operational playbook + AI-agent observations for running YARP on CRC
- [CRC Bring-up Retrospective](CRC-Bringup-Retrospective) — The full first-bring-up story: problems, causes, fixes, DFT deep-dive
- [CRC Infrastructure](CRC-Infrastructure) — Storage tiers (VAST vs NFS vs node-local), scheduler, access
- [Timing Profile](Timing-Profile) — Measured per-stage runtimes; basis for ETA + scale planning

## Getting Started

**New to the project with a Claude Code account?** Start with [Onboarding: Claude Code](Onboarding-Claude-Code) (setup, reading path, CRC access, a good first task).

Ask your LLM to ingest key project documents:

> "Read the README and any key docs, then build out the wiki with concept pages, entity pages, and cross-references."

See [SCHEMA](SCHEMA_yarp) for wiki conventions and maintenance workflows.
