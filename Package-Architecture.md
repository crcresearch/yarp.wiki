---
type: synthesis
up: "[[Home_yarp]]"
tags: [architecture, package-layout, modules]
extends: "[[YARP-Overview]]"
---

# Package Architecture

Map of the `yarp/` Python package as it exists in source (branch `master`, `setup.py` version 3.0.0). This is the layout the Sphinx AutoAPI build reflects; see [Documentation Build](Documentation-Build) for how it is rendered.

## Top-level package

`yarp/` holds the three executable entry points plus five subpackages:

- `initialize_yarp.py`, `progress_yarp.py`, `run_yarp_loop.py` — the `yarp-init` / `yarp-progress` / `yarp-loop` CLIs (see [YARP Overview](YARP-Overview)).

## Subpackages

| Subpackage | Modules | Responsibility |
|---|---|---|
| `yarpecule/` | `yarpecule`, `atom_mapping`, `distance_metrics`, `hashes`, `input_parsers` | Core molecule object and operations on it. |
| `yarpecule/graph/` | `adjacency`, `fragment`, `smiles` | Graph representation, fragmentation, SMILES I/O. |
| `yarpecule/lewis/` | `find_lewis`, `lewis_structure`, `bem_score` | Lewis-structure determination and scoring. |
| `reaction/` | `reaction`, `state`, `enum`, `generate_rxns`, `filters`, `conformer`, `ml_barrier` | Reaction objects, break-n/form-m enumeration, filtering, EGAT barrier prediction. |
| `reaction/conf_sampling/` | `indicator`, `joint_opt`, `select_pairs` | Conformer sampling and joint optimization for reaction pairs. |
| `reaction/external/` | `calc_base`, `calc_factory`, `conf_gen`, `ts_guess`, `ts_opt`, `irc_val`, `min_opt`, `ml_predict`, `job_manager` | Interfaces to external QC tools (CREST/xTB/ORCA/Pysisyphus): TS guessing, optimization, IRC validation, job management. |
| `util/` | `config`, `constants`, `input`, `misc`, `obabel`, `properties`, `rdkit`, `write_files` | Shared utilities: config/input parsing, constants, OpenBabel/RDKit bridges, file writers. |
| `network/` | `network`, `path` | Reaction-network representation and path analysis. |

## Observations worth knowing

- **Version mismatch**: `setup.py` declares `3.0.0`; the docs `conf.py` hardcodes `release = '0.4.0'`. The docs are stamped with a stale version.
- **Stale hand-written doc index**: `docs/source/index.rst` still lists an older flat layout (`yarp.constants`, `yarp.enum`, ... and a `pyTEST_Example.*` package) that no longer matches this nested package. AutoAPI generates the true tree at build time, but those manual toctree entries and a `:doc:\`usage\`` / `:ref:\`install\`` reference are dangling (the two structural build warnings). See [Documentation Build](Documentation-Build).

## Subpackages ↔ papers

- `reaction/conf_sampling/` implements [Conformational Sampling 2022](Zhao-Conformational-Sampling-2022).
- `reaction/enum.py` / `generate_rxns.py` implement the enumeration of [YARP 2021](Zhao-Savoie-YARP-2021) / [v2.0](Zhao-Savoie-YARP-v2-2022), in [concerted or sequential](Concerted-vs-Sequential-Enumeration) mode.
- `reaction/ml_barrier.py` (`egat_rgd1`) is trained on the [RGD1 dataset](RGD1-Dataset-2023).
- `yarpecule/lewis/bem_score.py` implements the [Lewis Structure Score](Lewis-Structure-Score) used for Lewis-structure determination and product screening.
- `network/` corresponds to the analysis in [Glucose Pyrolysis 2023](Zhao-Glucose-Pyrolysis-2023).

See also: [YARP Overview](YARP-Overview), [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline), [Documentation Build](Documentation-Build), [Publications](Publications), [Papers ↔ Code Coupling](Papers-Code-Coupling), [YARP 3.0 Tutorial](YARP-3.0-Tutorial), [Lewis Structure Score](Lewis-Structure-Score), [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration)
