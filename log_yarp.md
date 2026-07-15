---
type: index
up: "[[Home_yarp]]"
---

# Log — yarp

Chronological record of wiki activity.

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
