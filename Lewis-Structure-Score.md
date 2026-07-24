---
type: concept
up: "[[Package-Architecture]]"
source: "yarp/yarpecule/lewis/bem_score.py"
tags: [lewis-structure, bond-electron-matrix, scoring, concept]
related: "[[YARP-3.0-Tutorial]]"
---

# Lewis Structure Score

The composite score YARP minimizes to rank candidate bond-electron matrices (BEMs) / Lewis structures, used both in Lewis-structure determination and in post-enumeration product screening. **Lower `S^L` = more viable.** This page reflects the live implementation in `yarp/yarpecule/lewis/bem_score.py` (`bmat_score`), verified against the code on 2026-07-15; where it differs from the [YARP 3.0 Tutorial](YARP-3.0-Tutorial) draft appendix, the code wins (see "Diff vs the tutorial draft").

$$S^L = f + w_{def}\,s_{def} + w_{exp}\,s_{exp} + w_{formal}\,s_{formal} + w_{aro}\,s_{aro} + w_{rad}\,s_{rad}$$

`f` (code arg `factor`, default 0.0) is an optional normalizing offset (docstring: "normalizing with respect to something, e.g. the ionization potential"). Weights are minimization defaults; `find_lewis` turns the aromatic and radical terms off during early greedy passes and applies all five only in the final scoring.

| Metric (code) | Weight (default) | Formula as implemented |
|---|---|---|
| Electron deficiency `s_def` | `w_def = -1` | `Σ_n def_n · en_n`, where `def_n = min(electrons_n − octet_n, 0)`; `en` = Allen-scale electronegativity |
| Octet expansion `s_exp` | `w_exp = +0.1` | `Σ_n max(electrons_n − expand_n, 0)`; transition metals exempt |
| Formal charge `s_formal` | `w_formal = +0.1` | `Σ_n fc_n · en_n · e^{0.05(fc_n − 1)}` |
| Aromaticity `s_aro` | `w_aro = -24` | fused-ring Hückel term (below) |
| Radical `s_rad` | `w_rad = +0.1` ⚠️ | `Σ_n radenv_n · (diag_n mod 2)`, `radenv_n = Σ_j adj[n,j] · pol_j/(100+pol_j)` |

`electrons_n = Σ_j 2·bondorder[n,j] − lone_n` (via `return_def` / `return_expanded`).

## Aromatic term (rewritten for fused rings)

The code no longer uses the tutorial's simple `Σ_r a(r)/n_r`. Instead:

1. `get_ring_clusters` groups rings that share atoms into fused-ring clusters.
2. `is_aromatic_cluster` applies **Hückel's rule** to each cluster as one conjugated system: `+1` (4n+2, aromatic) or `−1` (4n, antiaromatic), **scaled by the number of sub-rings** in the cluster, divided by the number of unique atoms in the cluster.
3. A small bonus is added to favor fused BEMs with more individually aromatic sub-rings: `s_aro += 0.01 · Σ_r is_aromatic(r)/len(r)`.

This confirms the tutorial's own `[ERM]` note that the aromatic scoring had been updated for fused rings.

## Transition metals

`adjust_metals` implements a covalent bond classification (CBC) scheme (L / X / Z bond types) around metal centers before final scoring; metals are exempt from the octet-expansion penalty. Several 2026-05-22 guards prevent negative metal diagonals / impossible oxidation states.

## Diff vs the tutorial draft

| Term | Tutorial draft | Code (`bem_score.py`) | Verdict |
|---|---|---|---|
| `f` / `factor` | "historic? scores anions/cations" | live optional arg, default 0.0, for normalization | tutorial speculation unconfirmed; keep |
| `s_def`, `s_exp` | as written | match | ✓ agree |
| `s_formal` | `Σ el_n · e^{0.05(fc_n−1)}` | `Σ fc_n · el_n · e^{0.05(fc_n−1)}` | **code adds the `fc_n` factor** (tutorial omits it) |
| `s_aro` | `Σ a(r)/n_r`, `a ∈ {1,0,−1}` | fused-ring cluster Hückel + 0.01 bonus (above) | **tutorial outdated** |
| `w_rad` | `−0.01` | `+0.1` | **inconsistent — see flag** |

### ⚠️ Radical-weight flag (needs author confirmation)

The `w_rad` default is `+0.1` in both `bmat_score` and `_gen_bond_el_mat`, but the `bmat_score` docstring still says `default=-0.01`, and a 2026-06-19 comment argues the change is "cosmetic." That comment's own algebra (`w_rad · rad_env` should equal `−0.01 · pol/(100+pol)`) only holds if `rad_env = −0.1·pol/(100+pol)` — but the current code computes `rad_env = +pol/(100+pol)` internally (no `−0.1`). As written, the radical term therefore evaluates to `+0.1·pol/(100+pol)` per radical: a small **penalty**, opposite in sign to the documented "radicals in favorable environments are incentivized" intent, and ~10× the intended magnitude. The comment notes empirical bisection found "zero chemistry impact" on a 144-archive transition-metal sample (plausibly because the term is tiny relative to `w_aro`/`w_def`). This is flagged for the author to confirm, not silently fixed here. The tutorial's `−0.01` is the value consistent with the internal `rad_env` formula.

**Status (2026-07-24, dev lead):** no answer yet — resolving this is **on the dev TODO list**, and it requires testing to decide *which* of the two (the `+0.1` code default or the `−0.01` docstring) is the intended semantics before either is changed. Do not "fix" it blindly. A developer-ready writeup (decision-first, with a proposed radical-term pytest) is drafted as [Issue 6 in the Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts#issue-6--lewis-score-w_rad-radical-term-wrong-signmagnitude-vs-its-docstring).

*Caveat: the Lewis scoring carries many dated patch comments (2026-05-22 / 06-12 / 06-19, ZL) reconciling an "old patched YARP" with "new master," so it is under active flux; treat the weights above as a 2026-07-15 snapshot.*

## Relevance to the codebase

`yarp/yarpecule/lewis/bem_score.py` (`bmat_score` + `return_def`/`return_expanded`/`return_formals`/`is_aromatic`/`is_aromatic_cluster`/`get_ring_clusters`/`adjust_metals`), called from `lewis_structure.py` (`_gen_bond_el_mat`). The score gates which enumerated products survive to reaction characterization (the "Lewis score threshold" in [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration) screening).

See also: [YARP 3.0 Tutorial](YARP-3.0-Tutorial), [Package Architecture](Package-Architecture), [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration), [Robustness-Gap Issue Drafts](Robustness-Gap-Issue-Drafts), [YARP Roadmap](YARP-Roadmap)
