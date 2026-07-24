---
type: reference
up: "[[Lessons-Learned]]"
tags: [tutorial, onboarding, crc, first-time, ai-runnable]
related: "[[CRC-Bringup-Retrospective]]"
---

# Running YARP on CRC — First-Time Guide (human or AI)

A prescriptive, do-exactly-this path to run the YARP EGAT→xTB→DFT pipeline on the ND CRC cluster and have it **succeed the first time**. Written for a first-time human user *and* an AI agent — the steps are the same. The *why* behind each choice is in [Lessons Learned](Lessons-Learned) and the [CRC Bring-up Retrospective](CRC-Bringup-Retrospective); this page is just the recipe. Substitute your NetID for `csweet1` and your writable VAST path for `/project01/cvrl/csweet1`.

## 0. The three rules that prevent most failures

1. **Working dir on VAST, never on the NFS home.** Put the run under `/project01/...` (VAST flash), not `/users/...`. On NFS home, `yarp-progress` stalls as scratch grows. (`/groups/<PI>` — shared hybrid-SSD — is a viable fallback; `/bluefs`/`/goldfs` are login-node-only and `/tmp` is node-local, so neither works for a working dir. Full tier map + the CRC docs link: [CRC Infrastructure](CRC-Infrastructure).)
2. **DFT is expensive; tier it.** EGAT+xTB is seconds-to-minutes/reaction; DFT is ~1–2 h/reaction. Run EGAT+xTB on everything, DFT only on the subset the analysis flags.
3. **Run detached.** Launch the drive in `tmux` on the cluster so it survives your laptop sleeping / VPN dropping. Never tie a multi-hour run to your ssh session.

## 1. Access
Set up a persistent ControlMaster to the frontend once; every automated call then reuses the socket for 24 h. Pick the form that matches how you reach campus:

- **Default (on campus or VPN): connect directly to `crcfe01`.** Put the managed ControlMaster block from the `crc` skill in *your* `~/.ssh/config` (`Host crcfe01`, your NetID, password auth, `ControlMaster auto`, `ControlPersist 24h`). Mint it once with an interactive `ssh crcfe01` (NetID + Duo), which also mints the Kerberos ticket your home NFS mount needs. Automated calls are then a **single hop**: `ssh crcfe01 "<cmd>"`.
- **Variant (laptop not campus-resident, e.g. Tailscale): jump through a persistent campus host you own.** Park the socket on a long-lived campus box (for csweet1 that is area-52) and double-hop: `ssh area-52.campus.nd.edu 'ssh crcfe01 "<cmd>"'`. Only needed if you cannot hold a direct socket to `crcfe01`. *(The command examples below use this jump form; direct users simply drop the `ssh area-52.campus.nd.edu '...'` wrapper and run `ssh crcfe01 "<cmd>"`. The single hop also avoids the nested-quote/paren breakage the double hop is prone to.)*
- If running from a laptop, `caffeinate -dimsu &` during a session so it does not sleep and drop the socket. Long runs should go in **detached tmux on crcfe01** (§5) so they survive a dropped socket regardless.
- Confirm a writable VAST path: `find /project01 /temp180 -maxdepth 1 -writable -type d`. (Group storage like `/temp180/<PI>` or `/project01/<group>` needs that group's membership.)

## 2. Environment (once)
CRC has no conda. Install Miniforge in home and build the env:
```bash
# on crcfe01
git clone https://github.com/Savoie-Research-Group/yarp.git /users/csweet1/yarp
curl -fsSL -o ~/mf.sh https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash ~/mf.sh -b -p /users/csweet1/miniforge3
source /users/csweet1/miniforge3/etc/profile.d/conda.sh
conda env create -f /users/csweet1/yarp/environment.yml      # NOT mamba env create (it hangs on a prompt)
conda activate yarp
pip install pandas psutil                                     # missing from environment.yml
pip install -e /users/csweet1/yarp
```

## 3. Containers (once)
Pre-pull on the frontend (compute nodes are offline). Store `.sif`s in one dir and point `sif_location` at it.
```bash
mkdir -p /users/csweet1/yarp_sif
for i in egat crest pysis_xtb; do apptainer pull /users/csweet1/yarp_sif/erm42_yarp_${i}.sif docker://erm42/yarp:${i}; done
```
**ORCA (DFT)** can't be pulled (EULA). Download the tarball from the ORCA Forum, then build (must be node-local tmpdir, or it stalls):
```bash
export APPTAINER_TMPDIR=/tmp/$USER APPTAINER_CACHEDIR=/tmp/$USER-cache; mkdir -p $APPTAINER_TMPDIR $APPTAINER_CACHEDIR   # /tmp is node-local + fast (auto-cleaned ~10 days)
# adapt containers/orca/orca_6.0.1.def: point %files at your tarball, set micromamba openmpi to match ("openmpi>=4.1,<4.2")
apptainer build --fakeroot /users/csweet1/yarp_sif/orca_6.0.1.sif <your.def>   # output MUST be named orca_6.0.1.sif
```

## 4. The input.yaml — sane defaults baked in
Key fields that make runs succeed (full example in `tutorials/v3.0.0`):
```yaml
initialize:
  job_manager:
     scheduler: sge
     queue: long                 # EGAT/xTB/DFT are CPU jobs
     container: apptainer
     sif_location: /users/csweet1/yarp_sif
     max_active_jobs: 100
stages: [egat, ll_path, ll_refine, hl_refine]
egat:      { method: ml_rxn_prop, model: egat_rgd1, n_cpus: 8, mem_per_cpu: 1000 }   # EGAT hard-requires 8 cpus
# ll_path / ll_refine: n_cpus 4 is fine (xTB is fast)
hl_refine:                         # DFT (ORCA) — the two settings that matter:
  rp_opt:  { software: orca, lot: PBE D3BJ def2-SVP, n_cpus: 1, max_runtime: "06:00:00", ... }
  ts_opt:  { software: orca, lot: PBE D3BJ def2-SVP, n_cpus: 1, max_runtime: "06:00:00", ... }
  irc_val: { software: orca, lot: PBE D3BJ def2-SVP, n_cpus: 1, max_runtime: "06:00:00", ... }
```
- **DFT `n_cpus: 1`** — 4-core MPI on a small molecule is communication-bound (~5 min/SCF vs ~2 s serial) and times out. Serial converges in minutes.
- **DFT `max_runtime: "06:00:00"`** — the default 1 h is too short for the DFT IRC (a forward+backward path walk). The DFT barrier is only written when `irc_validation` completes.
- **`PBE D3BJ def2-SVP` here is a cheap "make it run" first pass, not a production-accuracy setting.** Pure functional + double-ζ basis is the cheap corner on both axes. For results you intend to trust, use a range-separated hybrid (ωB97X) + dispersion + at least def2-TZVP (diffuse def2-SVPD/TZVPD for charged systems), optionally as a higher-accuracy second HL round (`hl_refine2`). See [DFT Method Selection](DFT-Method-Selection) and [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline).

## 5. Run it (detached)
```bash
mkdir -p /project01/cvrl/csweet1/myrun && cp input.yaml /project01/cvrl/csweet1/myrun/
# yarp-init, then a loop of yarp-progress until quiescent, all in one tmux session, unbuffered:
tmux new-session -d -s yarp 'source ~/miniforge3/etc/profile.d/conda.sh; conda activate yarp; \
  cd /project01/cvrl/csweet1/myrun; export PYTHONUNBUFFERED=1; \
  yarp-init input.yaml; \
  for i in $(seq 1 300); do yarp-progress . > prog.out 2>&1; \
    grep -q "quiescent state" prog.out && break; sleep 45; done; \
  yarp-read -i -f -b *.pkl > read.out 2>&1'
```

## 6. Monitor
For hands-off real-time tracking use the [Run-Monitoring Workflow](Run-Monitoring-Workflow) (detached drive + Monitor watcher, self-terminating on `DONE`). To check manually:
```bash
ssh area-52.campus.nd.edu 'ssh crcfe01 "tail -3 /project01/cvrl/csweet1/myrun/prog.out; qstat -u csweet1 | tail -n +3 | wc -l"'
```
A pass every ~1 min with a changing task tally = healthy. A `yarp-progress` process in `D` state with ~0 CPU for many minutes = the NFS scratch-walk stall (you are not on VAST).

## 7. Read the results — both pickles
```bash
yarp-read -i -f -b myrun.pkl            # intended reactions: EGAT / xTB / DFT columns
python -c "import pickle; d=pickle.load(open('failed_rxns.pkl','rb')); print(len(d))"   # unintended + errored, with reasons in failed_status.json
```
`init` reports the input count; the main pickle holds fewer — the rest are in `failed_rxns.pkl`. Always check `init == main + failed`.

## 8. When it fails — taxonomy and fix
| Symptom | Cause | Fix |
|---|---|---|
| `yarp-progress` in `D` state, ~0 CPU, many min | scratch re-walk on NFS home | move working dir to **VAST** |
| DFT geometry opt never converges, hits walltime | DFT over-parallelized (`n_cpus:4`) | DFT **`n_cpus: 1`** |
| DFT IRC killed at walltime | 1 h default too short | **`max_runtime: "06:00:00"`** |
| A reaction runs 57 min at ~0 CPU then dies | GSM "string images collapsed" (pathological reaction) | let it time out / add a per-reaction guard; resample with more conformers |
| `mamba env create` hangs | interactive prompt on `/dev/tty` | use `conda env create` |
| apptainer build stalls at extraction | `APPTAINER_TMPDIR` on NFS | set it to node-local `/tmp` |
| `ModuleNotFoundError: pandas/psutil` | missing from `environment.yml` | `pip install pandas psutil` |

See also: [Lessons Learned](Lessons-Learned), [CRC Bring-up Retrospective](CRC-Bringup-Retrospective), [Timing Profile](Timing-Profile), [DFT Method Selection](DFT-Method-Selection), [Reaction-Characterization Pipeline](Reaction-Characterization-Pipeline), [Project Objective](Project-Objective), [Onboarding: Claude Code](Onboarding-Claude-Code)
