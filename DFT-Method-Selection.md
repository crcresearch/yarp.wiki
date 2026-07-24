---
type: reference
up: "[[Reaction-Characterization-Pipeline]]"
tags: [dft, functional, basis-set, def2, dispersion, accuracy, hl-refine]
related: "[[Reaction-Characterization-Pipeline]]"
---

# DFT Method Selection (functional & basis set)

Guidance on choosing the DFT functional and basis set for YARP's `hl_refine` stage, where the choice materially changes how reliable the resulting barrier is. This is a genuine **cost/accuracy trade-off**, not a formality. Source: Ericka Roy Miller (YARP dev lead) + Savoie-group convention, 2026-07-24. The level of theory is set per HL stage via the `lot:` field (e.g. `lot: PBE D3BJ def2-SVP`); multiple stages can escalate the method — see [multi-round refinement](Reaction-Characterization-Pipeline#configuration-levers-worth-knowing).

## Functionals

| Class | Example | Cost | Accuracy | Use |
|---|---|---|---|---|
| Pure (GGA) | **PBE** | cheap | typically poor | fast first pass only |
| Range-separated hybrid | **ωB97X** | more expensive | better | **preferred for production** YARP work |

- **Pure functionals (e.g. PBE)** are cheap but typically low-accuracy. Fine as a cheap first pass, not for a number you want to trust.
- **Range-separated hybrids (e.g. ωB97X)** are the best-performing choice for YARP contexts — more expensive, but the reliability is worth it.
- **Always apply a dispersion correction** (e.g. D3BJ) on DFT calculations. It captures long-range interactions and matters especially for **bimolecular** reactions, where reactant/product complexes have real long-range contacts.

## Basis sets — the def2 family

Favor the **def2** basis-set family:

| Basis | When |
|---|---|
| **def2-SVP** | cheap first pass |
| **def2-TZVP** | minimum for **reliable geometries** — aim here for trustworthy results |
| **def2-SVPD / def2-TZVPD** | **charged systems** — adds diffuse functions; significantly higher cost |

- **def2-SVP** is acceptable for a first pass but not for reliable geometries.
- **def2-TZVP** (triple-ζ) is the practical minimum when you need geometries you can trust.
- **Charged systems** need diffuse functions: use **def2-SVPD** or **def2-TZVPD**. Diffuse functions increase computational cost substantially, so add them when the chemistry (anions/cations) demands it, not by default.

## Note on the wiki's example configs

The example runs recorded elsewhere in this wiki — the [M5 full-stack run](Phase1-M5-CRC-DFT) and the [First-Time Guide](First-Time-Guide) recipe — use **PBE-D3BJ/def2-SVP**. By the guidance above that is the *cheap* corner of both axes (pure functional + double-ζ basis): it was chosen to get small test systems running end-to-end and to validate the pipeline, **not** as a production-accuracy recommendation. For results you intend to trust, move up to a range-separated hybrid (ωB97X) with dispersion and at least def2-TZVP, and add diffuse functions for charged species. A natural pattern is a cheap first HL pass followed by a higher-accuracy `hl_refine2` (see [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline#configuration-levers-worth-knowing)).

## Caveat

This is Savoie-group convention and the dev lead's practice, recorded as guidance — not a YARP-internal benchmark. No systematic functional/basis accuracy study has been filed to this wiki; when one is run, cross-reference it here.

See also: [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline), [Phase 1 · M5](Phase1-M5-CRC-DFT), [First-Time Guide](First-Time-Guide), [YARP Roadmap](YARP-Roadmap)
