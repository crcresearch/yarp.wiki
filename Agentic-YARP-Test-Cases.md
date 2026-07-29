---
type: project
up: "[[Home_yarp]]"
source: "docs/references/project_mockups.md"
tags: [agentic-yarp, test-cases, v3.0, proposal]
---

# Agentic YARP Test Cases

Three proposed test cases for **agentic YARP (v3.0)** — scenarios where an agent orchestrates YARP functionality end-to-end. Authored by the user (Chris Sweet) in `docs/references/project_mockups.md`.

> **Status: proposals, not executed work.** These define the target scope for agentic YARP; none has been run or filed as a result yet. Projects 1–2 use documented functionality; Project 3 depends on functionality that is undocumented or still in development (flagged below).

## Project 1 — Multi-modal reaction characterization for a database

Given ~100 XYZ files (reactant → product geometries):
1. Run YARP sequential **EGAT → xTB → DFT** characterization for all reactions with a modest TS-conformer count (~3).
2. Analyze intended/unintended outcomes and EGAT→xTB→DFT barrier quality.
3. Decide which reactions to revisit with more TS conformers and/or a higher DFT functional/basis set.

This mirrors the data-generation workflow of the [RGD1 dataset](RGD1-Dataset-2023). Uses documented functionality.

## Project 2 — Thermal degradation / stability screening

Given ~100 molecules (e.g. polymer monomer candidates):
1. Run 1 cycle of product enumeration + EGAT→xTB→DFT characterization per molecule.
2. Flag candidates with no reaction barriers below a threshold as "potentially stable".
3. Run a **second** enumeration + characterization cycle on those to catch strongly exothermic 2-step reactions that could compromise stability.

The two-cycle enumeration→characterization loop is documented (`tutorials/v3.0.0`); the agentic novelty is the candidate analysis that stitches functionality together. See [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration).

## Project 3 — Product-directed CRN exploration

Given a starting reagent + experimentally observed major/minor products:
1. Use **product blinders** to guide multi-cycle enumeration + characterization toward both major and minor products.
2. Combine the two resulting networks with the **`network` class**.
3. Visualize the most kinetically important reagent→product paths by lowest overall barrier.
4. *Bonus:* convert the YARP network to **Cantera** and simulate fluxes/concentrations at the experimental temperature/initial concentration.

Depends on functionality the author flags as **undocumented / in-development**: product blinders (tied to an in-progress manuscript), the `network` class (likely needing improvements), and the Cantera conversion (exists elsewhere, not yet in the YARP GitHub). The Cantera + kinetics direction connects to [YAKS](Woulfe-YAKS-2025); network path analysis connects to [glucose pyrolysis](Zhao-Glucose-Pyrolysis-2023).

**First product-blinders runs executed (2026-07-29):** the enumeration itself works, but large batch campaigns fail to *finish* for infrastructure reasons, root-caused in [Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures) — an EGAT-container NFS-lock hang under concurrency, amplified by YARP's `local` scheduler not reaping child processes. Not a chemistry or blinder-logic problem.

## Common thread

All three exercise the agent's ability to run YARP's EGAT→xTB→DFT pipeline at scale and then *reason over the results* to decide next actions (re-characterize, screen, or extend the network) — the defining capability of "agentic" YARP versus scripted YARP.

These test cases are the concrete instances of the broader [Project Objective](Project-Objective) (LLM runs the workflow, on CRC when needed). Project 1 has a first run: [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot); Project 3 has its first runs + a root-caused failure analysis: [Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures).

See also: [Project Objective](Project-Objective), [YARP Overview](YARP-Overview), [YARP 3.0 Tutorial](YARP-3.0-Tutorial), [RGD1 Dataset](RGD1-Dataset-2023), [YAKS](Woulfe-YAKS-2025), [Publications](Publications), [Product-Blinders EGAT Batch Failures](Phase2-ProductBlinders-EGAT-Batch-Failures)
