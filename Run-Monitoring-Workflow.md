---
type: reference
up: "[[First-Time-Guide]]"
tags: [monitoring, crc, workflow, tmux, real-time, ai-runnable, operations]
related: "[[Lessons-Learned]]"
---

# Run-Monitoring Workflow (real-time, hands-off)

How to drive a long YARP run on CRC and watch it in real time so it never sits unobserved for hours. This is the mechanism used for the [KHP Fruitfly Regression](KHP-Fruitfly-Regression) arms and validated first on a small batch. It solves the failure mode where an agent launches a multi-hour run and only checks back after it has long finished.

Two independent halves: a **detached drive** that runs the pipeline and emits a heartbeat, and a **watcher** that streams that heartbeat back as events.

## Half 1 — the detached drive (survives laptop sleep / VPN drop)
Run the whole pipeline in a `tmux` session on CRC. The drive loop calls `yarp-progress` each pass, appends one heartbeat line per pass, and touches a `DONE` sentinel at the end.

```bash
# khp_drive.sh — launched via: tmux new-session -d -s <name> 'bash .../khp_drive.sh'
source ~/miniforge3/etc/profile.d/conda.sh
conda activate <env>
cd /project01/cvrl/csweet1/<run> || exit 1
export PYTHONUNBUFFERED=1
rm -f DONE
echo "$(date +%H:%M:%S) drive-start" >> heartbeat.log
for i in $(seq 1 300); do
  yarp-progress . > prog.out 2>&1
  term=$(grep -Eic 'terminated_normally' prog.out 2>/dev/null)
  echo "$(date +%H:%M:%S) pass=$i term=$term" >> heartbeat.log
  grep -q "quiescent state" prog.out && break     # terminal signal
  sleep 30
done
echo "$(date +%H:%M:%S) drive-loop-done" >> heartbeat.log
yarp-read -i -f -b <output>.pkl > read.out 2>&1 || true
touch DONE
```

**Why a bash re-invoking loop, not `yarp-loop`:** this loop re-runs `yarp-progress` every pass regardless of exit code, so a crashed pass just rolls into the next. The shipped `yarp-loop` treats a non-zero exit as fatal and stops — which is how the [KHP Mode 0](KHP-Fruitfly-Regression) run-ending `qsub` bug surfaces. The bash loop is accidentally more resilient; use it for unattended drives until that bug is fixed. (`quiescent state` is the terminal marker, not `qstat=0` — the queue briefly empties between DAG stages.)

## Half 2 — the watcher (Monitor tool, poll-loop form)
A tiny status script on CRC prints one line; the agent's **Monitor** tool poll-loops it over the area-52 ssh hop and emits one chat event per minute, self-terminating on `DONE`.

```bash
# khp_status.sh (on CRC) — prints exactly one line
cd /project01/cvrl/csweet1/<run> 2>/dev/null || exit 0
hb=$(tail -1 heartbeat.log 2>/dev/null)
q=$(qstat -u csweet1 2>/dev/null | tail -n +3 | wc -l | tr -d ' ')
d=$(test -f DONE && echo ' DONE')
printf '%s | qstat=%s%s\n' "$hb" "$q" "$d"
```

```bash
# Monitor tool command (agent-side): one event/min, stops on DONE, bounded
for i in $(seq 1 58); do
  line=$(ssh area-52.campus.nd.edu 'ssh crcfe01 "bash .../khp_status.sh"' 2>/dev/null | grep -v 'Loading CRC_default' || true)
  echo "[$(date +%H:%M:%S)] ${line:-<no response from CRC>}"
  echo "$line" | grep -q DONE && { echo "=== COMPLETE ==="; break; }
  sleep 60
done
```
Arm it with `persistent:false` and `timeout_ms` matched to the expected run length (max 3,600,000 ms = 60 min; re-arm for longer).

**Why poll-loop, not a held-open `tail -f`:** a `tail -f` over the double ssh hop dies with the ControlMaster socket; a fresh short-lived `ssh` each minute (with `|| true` on failure, surfacing `<no response>`) is resilient to transient drops.

## Coverage rules (from the Monitor tool contract)
- **The filter must catch terminal and failure states, not just progress** — silence otherwise looks identical to "still running." Emit a status line every poll (heartbeat), break on `DONE`.
- **Trust `failed_status.json`, not a `prog.out` text grep.** The heartbeat `err=` count that greps `prog.out` for "error/failed" is noisy (benign mentions, retries); the authoritative failure record is `failed_status.json` + the `failed_rxns.pkl` `outcome_label` split.
- **`qstat=0` does not mean done.** The DAG empties the queue between stages; a job count going to zero mid-run is an inter-stage gap, not completion. Key completion on the `DONE`/`quiescent state` signal.

## Alternatives
- **`/loop` (user-invoked):** a time-based heartbeat where the user asks a question every N minutes. Use when there is no discrete log event to key on, or for a coarse periodic "status?". The Monitor tool is the event-driven agent-side equivalent and is preferred for a run with a clear log.
- One-shot "tell me when X finishes" (e.g. an env build): a backgrounded `bash` command that exits on the condition, not a Monitor loop.

## Provenance
Validated 2026-07-17 on a 2-reaction batch (`mon_val`, ~10 min, Monitor caught every stage transition and self-terminated), then used to drive and watch [KHP Fruitfly Regression](KHP-Fruitfly-Regression) Arm A end-to-end.

See also: [First-Time Guide](First-Time-Guide), [Lessons Learned](Lessons-Learned), [Timing Profile](Timing-Profile), [KHP Fruitfly Regression](KHP-Fruitfly-Regression)
