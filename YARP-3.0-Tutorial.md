---
type: source-summary
up: "[[YARP-Overview]]"
source: "docs/references/yarp_3.0_tutorial.pdf"
tags: [tutorial, methodology, draft, v3.0]
related: "[[Package-Architecture]]"
---

# YARP 3.0 Tutorial (draft)

An in-progress tutorial/manuscript collecting the Savoie group's approach to high-throughput reaction characterization and network exploration for YARP 3.0. Source: `docs/references/yarp_3.0_tutorial.{tex,pdf}` (LaTeX + PDF). Lead author Ericka Roy Miller; corresponding Brett M. Savoie (Notre Dame).

> **⚠️ Draft status:** this is an early skeleton, not a finished document — placeholder abstract ("Let's go YARP!"), section content mostly in outline-bullet form, placeholder author strings ("The Quartet", "The OGs"), and inline `[ERM: ...]` editorial notes. Treat structure and definitions as current intent; treat specific claims as provisional until the manuscript matures.

> **⚠️ The code is authoritative over this tutorial.** Per the author (Ericka Roy Miller, 2026-07-24): the tutorial was written to **describe what the code *is* doing, not what it *should* do**. Wherever the tutorial and the current source disagree, **trust the code and flag the tutorial as stale** — do not treat the tutorial as a spec the code is expected to meet. This is the descriptive-vs-prescriptive distinction, and it is the reason the [Lewis Structure Score](Lewis-Structure-Score) page was rewritten to match `bem_score.py` rather than the tutorial appendix. It reinforces the global rule (when a wiki/source claim conflicts with observed code, the observation wins).

## Scope (stated)

- **In scope:** the group's philosophy of high-throughput reaction characterization + CRN exploration (Section 2), and detailed user guides for common use-cases (Section 3).
- **Out of scope:** [YAKS](Woulfe-YAKS-2025), and "probably organometallics".

## Methodology outline

- **Representing molecules & reactions:** the [yarpecule](Package-Architecture) object (adjacency matrices, Lewis structures, atom-mapping, hash identifiers) and the reaction object (state/conformer objects, property storage, hashes).
- **Reaction characterization pipeline:** EGAT reaction-property screening → reactant–product conformer-pair selection (joint optimization + [conformer-pair selector model](Zhao-Conformational-Sampling-2022)) → TS guess via growing string method → low-level then high-level TS refinement/validation → a **directed acyclic graph (DAG) workflow** for containerized characterization (matches the `yarp-progress` DAG in [YARP Overview](YARP-Overview)).
- **Reaction network exploration:** product enumeration ([concerted vs sequential](Concerted-vs-Sequential-Enumeration)) → post-enumeration viability screening ([Lewis score](Lewis-Structure-Score) threshold, formal-charge threshold, strained-rings filter) → multi-cycle candidate selection (built-in pipeline filtering, property-based filtering, separating products for unimolecular decomposition, **product blinders**).
- **Misc support:** [model reactions](Model-Reactions-2025) for conformationally flexible systems; water-catalyzed reactions.

## Planned case studies

KHP (γ-ketohydroperoxide) "fruitfly" reproduction; water-catalyzed [glucose pyrolysis](Zhao-Glucose-Pyrolysis-2023); a model-reactions walkthrough (TBD).

## Why this matters here

The tutorial is the clearest single statement of the v3.0 workflow and terminology, and it names functionality (product blinders, the `network` class) that the [agentic test-case proposals](Agentic-YARP-Test-Cases) depend on. Two pieces of its content are broken out as their own pages: [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration) and the [Lewis Structure Score](Lewis-Structure-Score).

See also: [YARP Overview](YARP-Overview), [Package Architecture](Package-Architecture), [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration), [Lewis Structure Score](Lewis-Structure-Score), [Agentic YARP Test Cases](Agentic-YARP-Test-Cases)
