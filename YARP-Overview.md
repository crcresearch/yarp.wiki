---
type: concept
up: "[[Home_yarp]]"
tags: [overview, reaction-networks, workflow]
source: "[[README]]"
---

# YARP Overview

Yet Another Reaction Program (YARP) is a high-throughput reaction characterization engine for exploring chemical reaction networks. This page summarizes what YARP does and how a user drives it; module-level structure lives in [Package Architecture](Package-Architecture), and the level-of-theory ladder (what EGAT/xTB/DFT are each trustworthy for) lives in [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline).

## What it does (v3.0.0)

- Visualize and manipulate molecules with **yarpecules** (YARP's molecule objects).
- Perform multiple cycles of *break-n / form-m* product enumeration to generate reaction networks.
- Estimate forward and reverse reaction barriers with the Savoie Group's **EGAT** model trained on the RGD1 database.
- Generate an initial TS-structure guess via **CREST** conformer generation + double-ended growing string method at the **xTB** level.
- Refine reaction paths (reactant – TS – product) at both xTB (**Pysisyphus**) and DFT (**ORCA**) levels of theory.
- Perform basic network analysis on reaction networks.

## Execution model

YARP runs as three command-line executables (installed via `pip install -e .`), backing a DAG-based task scheduler:

| Executable | Source | Role |
|---|---|---|
| `yarp-init` | `yarp/initialize_yarp.py` | Parse YAML input, initialize reaction objects, set up the task scheduler; runs product enumeration if requested. |
| `yarp-progress` | `yarp/progress_yarp.py` | Advance the per-task DAG: check active jobs, submit new ones, analyze completed ones. Re-run to completion. |
| `yarp-loop` | `yarp/run_yarp_loop.py` | Convenience wrapper that re-executes `yarp-progress` at a set interval; writes to `yarp_loop.out`. |

Configuration is a single YAML file passed to `yarp-init`, split into an `initialize:` block (starting structures, job-manager settings, product enumeration) and per-stage characterization blocks (e.g. an `egat` stage using `method: ml_rxn_prop`, `model: egat_rgd1`).

## Containers

YARP delegates heavy quantum-chemistry dependencies to containers, interfacing with both **Docker** (typical on personal machines) and **Apptainer** (HPC, where root is restricted). Most containers are auto-pulled from DockerHub on first use. The **ORCA** container is the notable exception: ORCA's binaries cannot be redistributed, so users download the ORCA tarball themselves and build the container locally (`containers/orca/`). OpenMPI version must match the ORCA version or parallelization breaks.

## Where the science is published

The functionality above traces to specific papers, cataloged in [Publications](Publications): the method originates in [Zhao & Savoie 2021](Zhao-Savoie-YARP-2021) and [YARP v2.0](Zhao-Savoie-YARP-v2-2022); the EGAT/`egat_rgd1` barrier model is trained on the [RGD1 dataset](RGD1-Dataset-2023); CREST-based TS guessing follows the [conformational-sampling](Zhao-Conformational-Sampling-2022) work; and network analysis is demonstrated in the [glucose-pyrolysis](Zhao-Glucose-Pyrolysis-2023) study.

The [YARP 3.0 Tutorial](YARP-3.0-Tutorial) (draft) is the fullest single statement of the v3.0 workflow and terminology, including the two product-enumeration modes ([concerted vs sequential](Concerted-vs-Sequential-Enumeration)). Where agentic v3.0 is headed is captured in the [Agentic YARP Test Cases](Agentic-YARP-Test-Cases).

See also: [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline), [Publications](Publications), [Package Architecture](Package-Architecture), [Documentation Build](Documentation-Build), [YARP 3.0 Tutorial](YARP-3.0-Tutorial), [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration), [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)
