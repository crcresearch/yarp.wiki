---
type: concept
up: "[[Package-Architecture]]"
source: "docs/references/yarp_3.0_tutorial.pdf"
tags: [lewis-structure, bond-electron-matrix, scoring, concept]
related: "[[YARP-3.0-Tutorial]]"
---

# Lewis Structure Score

The composite score YARP uses to rank the viability of a candidate bond-electron matrix (BEM) / Lewis structure, used both in Lewis-structure determination and in post-enumeration product screening. Definition per the [YARP 3.0 Tutorial](YARP-3.0-Tutorial) draft appendix; **lower `S^L` = more viable**.

$$S^L = f + \sum_i w_i s_i$$

where `f` is a normalizing term (default 0.0) and each `s_i` is a validity metric with weight `w_i`. There are 5 validity metrics encoding ground-state organic (and some transition-metal) chemical intuition:

| Metric | Weight `w_i` | What it captures |
|---|---|---|
| Electron deficiency `s_def` | **−1.0** | Penalty for atoms below their octet, scaled by electronegativity (more electronegative → larger penalty). |
| Octet expansion `s_exp` | **+0.1** | Penalty for atoms above their octet; transition metals are exempt. |
| Formal charge `s_fc` | **+0.1** | Always-on penalty proportional to effective electronegativity; `∝ el_n · e^{0.05(fc_n − 1)}`. |
| Radical environment `s_rad` | **−0.01** | Reward for radicals on more polarizable atoms with many bonds. |
| Aromaticity `s_aro` | **−24.0** | Strong reward for aromatic rings, heavy penalty for antiaromatic; attenuated by ring size. |

## Draft caveats (from the source)

The tutorial appendix carries two editorial `[ERM]` flags worth preserving:
- The normalizing term `f` "seems to have something to do with scoring anions/cations" and may be a historic feature that could be removed from code/manuscript — treat as uncertain.
- The aromatic term as written is **outdated**: the author notes the code has since been updated to better score fused rings. So the code in `bem_score.py` may diverge from the formula above for aromatics.

## Relevance to the codebase

Maps to `yarp/yarpecule/lewis/bem_score.py` (and `find_lewis.py`, `lewis_structure.py`). The score gates which enumerated products survive to reaction characterization (the "Lewis score threshold" in [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration) screening). Verify current weights/aromatic handling against the live code before relying on the exact numbers, given the caveat above.

See also: [YARP 3.0 Tutorial](YARP-3.0-Tutorial), [Package Architecture](Package-Architecture), [Concerted vs Sequential Enumeration](Concerted-vs-Sequential-Enumeration)
