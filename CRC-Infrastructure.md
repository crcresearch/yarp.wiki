---
type: reference
up: "[[First-Time-Guide]]"
tags: [crc, infrastructure, storage, reference]
related: "[[Lessons-Learned]]"
---

# CRC Infrastructure Reference

Durable reference for the ND CRC cluster as it bears on running YARP. Sourced from the CRC docs (<https://docs.crc.nd.edu>, storage at `/infrastructure/storage.html`) **plus live `mount` probing** — because the docs do not (yet) mention the VAST flash tier, which is the single most useful storage for high-throughput YARP runs.

## Storage tiers (the decision that matters most)

| Path | Backend | ~Quota | Compute-node shared? | Speed | Use for YARP |
|---|---|---|---|---|---|
| `/project01`, `/temp180`, `/store01` | **VAST flash** (`vaststore01`) | large (100s TB) | **yes** | **fast** (metadata ~8× home NFS) | **working dir / SCRATCH** — best choice |
| `/groups/<PI>` | NetApp NFS, hybrid SSD | 5 TB | yes | moderate | shared group data + computational outputs; viable working-dir fallback |
| `/users/<netid>` | NetApp NFS (`superior-data`) | 100 GB | yes | slow metadata | home: env, containers, small files. **Not** the working dir. |
| `/bluefs`, `/goldfs` | NetApp NFS (`superior-hdddata`) | 1 TB+ | **login nodes only** | — | long-term/archival (`goldfs` = nightly snapshots). Jobs can't reach it. |
| `/tmp` → `/scratch` | node-local xfs | 500 GB–1 TB | **no (node-local)** | fast | per-job local scratch, and `APPTAINER_TMPDIR` for builds. **Auto-deleted after ~10 days.** |
| `/afs` | AFS | — | — | legacy, being retired | avoid |

**Benchmark:** a 3000-small-file walk took **~2820 ms on `/users` vs 338 ms on `/project01`** (VAST). See [Timing Profile](Timing-Profile) / [Lessons Learned](Lessons-Learned).

**Access reality:** VAST/`temp180` per-user and `/groups/<PI>` dirs are group-gated. csweet1 can write `/project01/cvrl` (CVRL group) but has no Savoie access (`/temp180/bsavoie2`, `/groups/bsavoie2` need `bsavoie2-1` membership).

**Per-user access (verified 2026-07-20):**

| NetID | Groups | Writable working dirs |
|---|---|---|
| `emille35` | `bsavoie2-1` (Savoie) | `/temp180/bsavoie2/emille35` (VAST flash — preferred SCRATCH), `/groups/bsavoie2/emille35` (NetApp NFS, hybrid SSD, ~5 TB group quota) |
| `csweet1` | CVRL | `/project01/cvrl/csweet1` (VAST flash); **no** Savoie access |

Being in `bsavoie2-1`, `emille35` has the real Savoie group storage csweet1 lacked; use `/temp180/bsavoie2/emille35` (VAST) as the working dir per rule #1 of the [First-Time Guide](First-Time-Guide). Access confirmed via a live login on the `crcfe02` frontend (`crcfe01` was hanging on login 2026-07-20).

## Compute & software
- **Scheduler: SGE/UGE** — `qsub` / `qstat` / `qdel` / `qacct` (not SLURM). Frontends `crcfe0{1,2,3}.crc.nd.edu`.
- **No conda** — use Environment Modules (`module load python/3.12`) or install Miniforge in home (what YARP uses).
- **Containers: Apptainer** at `/usr/bin/apptainer`; `--fakeroot` works without a subuid mapping.
- The `/software` tree is read-only module installs.

## Notes
- The May 2025 maintenance migrated home storage AFS→NetApp.
- `/scratch365` (Panasas) appears in older docs but is permission-denied / being retired (June 2026).

See also: [First-Time Guide](First-Time-Guide), [Lessons Learned](Lessons-Learned), [CRC Bring-up Retrospective](CRC-Bringup-Retrospective)
