---
type: reference
up: "[[CRC-Bringup-Retrospective]]"
tags: [timing, performance, cost, dft, planning]
related: "[[Lessons-Learned]]"
---

# Timing Profile — YARP Stages on CRC

Measured per-stage runtimes from completed CRC runs, for cost estimation, ETA, and scale planning. Mined 2026-07-17 with `mine_timing.py` from scratch-dir mtime spans (per-task wall span) plus ORCA `TOTAL RUN TIME` (precise DFT compute).

## Per-stage timing — `m5_dft3` (complete EGAT→xTB→DFT, 2 HAA reactions)

| Stage | What runs | n | mean | max |
|---|---|---|---|---|
| `egat` | ML barrier prediction | 1 | **6 s** | 6 s |
| `ll_path` | CREST conformers + GSM TS-guess (xTB) | 5 | **2.3 m** | 7.9 m |
| `ll_refine` | xTB reactant/product/TS opt + IRC | 7 | **35 s** | 82 s |
| `hl_refine` | **DFT (ORCA PBE-D3BJ/def2-SVP) opt + IRC** | 7 | **41 m** | **2.15 h** |

DFT precise (ORCA `TOTAL RUN TIME`): **7 calcs, 4.8 h summed compute, ~41 min/calc mean**; the IRC is the 2.15 h max.

## The cost structure is extremely lopsided

- **EGAT + xTB is cheap** — seconds to a few minutes per reaction.
- **DFT is ~99% of the cost** — mean 41 min, up to 2+ h/task; ~4.8 h of ORCA compute for *two* reactions. The DFT **IRC** (forward+backward path walk) is the single largest item.

## Failure-mode outliers (visible in the timing)

- `proj1_pilot` `ll_path` max **59 m** = the collapsed-GSM reaction (thrashed until walltime).
- `m5_dft2` `hl_refine` max **34 m** = the DFT IRC killed at the 1 h walltime (before the `06:00:00` fix).

## Extrapolation to an RGD1 sample (~100 reactions)

- **EGAT + xTB on all 100:** ~5–15 min each, parallelized via `max_active_jobs` → **~1–3 h wall-clock**. Cheap, reliable.
- **DFT on all 100:** ~1–2 h/reaction → **~200 h of compute**; even at 20–50 concurrent jobs that is most of a day to several days.
- **Therefore tiering is mandatory, not optional:** run EGAT+xTB on all, let the analysis flag the subset where EGAT/xTB disagree, and DFT only that subset. If ~20% escalate, DFT ≈ 40 h compute → ~a day at modest concurrency, hours at high. This is exactly the Project-1 design.

## Caveats

- Wall-spans include queue/idle time; the ORCA `TOTAL RUN TIME` (4.8 h) is the trustworthy DFT compute figure.
- Sample is 2 reactions — the RGD1 projection is an extrapolation, not a measurement. Tighten with SGE `qacct -j <id>` (authoritative wall-clock + queue wait) and by instrumenting the drive with per-task start/end timestamps (planned).

See also: [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), [Lessons Learned](Lessons-Learned), [Phase 1 · M5](Phase1-M5-CRC-DFT)
