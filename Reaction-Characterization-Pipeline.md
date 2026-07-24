---
type: concept
up: "[[YARP-Overview]]"
extends: "[[YARP-Overview]]"
tags: [pipeline, egat, xtb, dft, levels-of-theory, accuracy, methodology]
related: "[[DFT-Method-Selection]]"
---

# Reaction-Characterization Pipeline (EGAT → xTB → DFT)

How YARP's three-tier characterization ladder works and — the point of this page — **what each level is actually trustworthy for**. The tiers are not just "increasingly accurate versions of the same number"; each plays a *distinct epistemic role*, and treating an EGAT or xTB barrier as if it were a DFT barrier is a category error. This page records the Savoie-group guidance on those roles (source: Ericka Roy Miller, YARP dev lead, 2026-07-24) alongside the observed behavior from the [M5 full-stack run](Phase1-M5-CRC-DFT). Stage mechanics and the DAG live in [YARP Overview](YARP-Overview); DFT functional/basis choice lives in [DFT Method Selection](DFT-Method-Selection).

## The three levels and what each is for

| Level | Stage(s) | Trust the **barrier**? | Actual role |
|---|---|---|---|
| **EGAT** | `egat` | Sometimes (in-distribution only) | Fast ML pre-screen over the whole enumerated network |
| **xTB** | `ll_path` + `ll_refine` | **No** | TS-geometry guess + intended/unintended **validity check** ("should we bother with DFT?") |
| **DFT** | `hl_refine` (+ `hl_refine2`, …) | Yes — quality depends on [functional/basis](DFT-Method-Selection) | The accurate arbiter; the number you report |

### EGAT — a fast filter that always answers
EGAT (`egat_rgd1`) is ML inference trained on DFT-level barriers from the [RGD1 dataset](RGD1-Dataset-2023). Because it is a regressor over reaction graphs, **it will always emit a barrier — even for a reaction that has no valid transition state at all** (i.e. one DFT/xTB would reject). EGAT has no notion of TS validity. In-distribution it can be spot-on; out-of-distribution it can be badly wrong (see [EGAT ↔ DFT discrepancy patterns](#egat--dft-discrepancy-patterns-a-living-record) below). Its job is triage, not truth.

### xTB — the barrier is not the point, the TS is
The Savoie group's collective wisdom (not yet the maintainer's own measured experience, so recorded here as group convention) is that **xTB barriers are not high quality and should not be trusted as energetics**. What xTB (GFN2, via GSM in Pysisyphus) *is* good at is producing **decent transition-state geometries** — good enough to serve as initial guesses for a DFT-level TS optimization in `hl_refine`. Equally important, the xTB `ll_path` → `ll_refine` sequence (GSM TS guess → TS opt → IRC) supplies an **intended/unintended validity check that EGAT structurally lacks**: the IRC confirms whether the optimized TS actually connects the enumerated reactant and product. So xTB's real function is a cheap **"should we bother running DFT?" gate** — the barrier is untrustworthy, but "does a valid TS exist that links reactant to product" is exactly the check worth running before spending DFT time.

### DFT — the accurate arbiter
`hl_refine` (ORCA) re-optimizes reactant/product/TS and runs a DFT IRC; the DFT barrier is the trustworthy number. **How** trustworthy depends strongly on the functional and basis set — this is a real cost/accuracy decision, not a formality. See [DFT Method Selection](DFT-Method-Selection). The pipeline's example configs (M5, the [First-Time Guide](First-Time-Guide)) use PBE-D3BJ/def2-SVP, which is the *cheap* end chosen to make small test systems run, not a production-accuracy setting.

## The intended/unintended gate

This is the pipeline's central control-flow rule and follows directly from the roles above:

- EGAT proposes a barrier for **every** enumerated reaction, valid TS or not.
- xTB's IRC (`ll_refine.irc_validation`) labels each reaction `intended` / `inverse_intended` / `unintended`; unintended (and errored) reactions are routed to `failed_rxns.pkl` by `save_state` (see [Phase 2 Project 1 Pilot](Phase2-Project1-Pilot) and [Lessons Learned](Lessons-Learned)).
- **YARP strictly forbids a reaction labelled `unintended` at the xTB level from ever reaching DFT.** A reaction must pass the xTB validity gate to be eligible for `hl_refine`.

There is a reasonable argument for making this configurable (letting a suspect xTB verdict be overridden and sent to DFT anyway), but per the dev lead that flexibility is **not** YARP's primary use-case and is not currently built in. The design bet is that xTB TS-existence is a reliable enough pre-DFT filter to justify the hard cutoff, even though xTB *energetics* are not trusted. (Caveat already on record in [KHP Fruitfly Regression](KHP-Fruitfly-Regression): a poor xTB TS could in principle mislabel a genuinely-intended reaction, and whether the xTB unintended *rate* is well-calibrated is still an open chemical question.)

## EGAT ↔ DFT discrepancy patterns (a living record)

Building intuition for **when EGAT can be trusted** is an active goal. EGAT is only as representative as [RGD1](RGD1-Dataset-2023); reactions whose chemistry is under-represented in that training corpus get poor EGAT predictions. This section is a running log of observed EGAT-vs-DFT discrepancies and the chemistry that seems to drive them — extend it as more full-stack runs land.

**Reported weak spot (group anecdote, not yet systematically measured):** reactions involving **oxygen–oxygen bond breaking/forming**, which are poorly represented in RGD1. Attributed to a colleague with applied-YARP experience; recorded as a hypothesis to test, not an established metric.

**Corroborating data point (n = 1, from [M5](Phase1-M5-CRC-DFT)):** of the two HAA reactions taken to DFT, the one where EGAT disagreed wildly with DFT is precisely an **O–O-bond-forming** reaction:

| Reaction | Forms O–O bond? | EGAT | xTB | DFT | EGAT − DFT |
|---|---|---|---|---|---|
| 2107297 · `O=CCO → C=COO` (→ vinyl hydroperoxide) | **yes** | 96.84 | 50.19 | 36.04 | **+60.8** |
| 2409865 · `O=CCO → O[C@H]1CO1` (→ epoxide) | no | 74.98 | 87.27 | 72.10 | +2.9 |

The O–O-forming reaction shows a ~61 kcal/mol EGAT over-prediction; the reaction with no O–O bond is accurate to ~3. This is a single data point from a 2-reaction run — **consistent with** the O–O anecdote, not a confirmation of it. Numbers are forward ΔG‡ in kcal/mol from the M5 three-level table.

## Configuration levers worth knowing

**Multiple high-level refinement rounds** (`hl_refine`, `hl_refine2`, …). You can chain HL stages to exploit differences in DFT functional or basis: each stage's `initial_geom` is seeded from the prior stage's optimized geometry (referenced by `label` + `lot` + `software`). The worked example `tutorials/v3.0.0/reaction_characterization/3_refine_rxn_path/multi_modal_refinement` runs `hl_refine` at PBE-D3BJ/def2-SVP and then `hl_refine2` at PBE0-D3BJ/def2-SVP, the second seeded from the first's ORCA geometries. This is how you'd do e.g. a cheap-functional first pass followed by a more reliable functional/larger basis (see [DFT Method Selection](DFT-Method-Selection)).

**Pre-characterization barrier filters** (`pre_characterize_filters`). A stage can filter reactions on a *previous* level's result before it spends compute. The example `tutorials/v3.0.0/reaction_characterization/2_init_rxn_path/with_egat_filters` puts this on `ll_path`:

```yaml
ll_path:
  method: init_rxn_path
  pre_characterize_filters:
     type: barrier
     source: egat_rgd1
     threshold: 80.0
```

so reactions with an EGAT barrier > 80 kcal/mol are routed to `failed_rxns.pkl` **before** GSM at xTB — cutting the xTB cost by using EGAT as an upstream screen. This is the built-in, config-level form of the cost-tiering the [Agentic YARP Test Cases](Agentic-YARP-Test-Cases) do by analysis.

## Known limitation

There is currently **no way to resume at `hl_refine`** from a pickle whose reaction objects have already completed the full xTB analysis — you cannot hand YARP a finished-through-xTB pickle and have it pick up at DFT. This is a known gap on the dev TODO list; see [YARP Roadmap](YARP-Roadmap), along with planned software integrations (g-xTB, Gaussian) that will change the level-of-theory options above.

See also: [YARP Overview](YARP-Overview), [DFT Method Selection](DFT-Method-Selection), [YARP Roadmap](YARP-Roadmap), [Phase 1 · M5](Phase1-M5-CRC-DFT), [RGD1 Dataset](RGD1-Dataset-2023), [Phase 2 · Project 1 Pilot](Phase2-Project1-Pilot), [KHP Fruitfly Regression](KHP-Fruitfly-Regression)
