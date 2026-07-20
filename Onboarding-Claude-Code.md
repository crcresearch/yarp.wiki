---
type: reference
up: "[[Home_yarp]]"
tags: [onboarding, claude-code, team, getting-started, ai-runnable]
related: "[[First-Time-Guide]]"
---

# Onboarding: Driving YARP with Claude Code

How a new team member with a Claude Code account gets productive on this project fast, by leaning on what is already built (the wiki, the guides, the skills) instead of relearning it. Written for Ericka's onboarding; reusable for anyone joining. Substitute your NetID and your own group paths throughout.

## 0. One-time setup
- Get your Claude Code account (done).
- Clone the code: `git clone <yarp-remote> yarp`.
- **Clone the wiki too, this is the step people miss.** The wiki is a *separate* git repo (`crcresearch/yarp.wiki`) that lives at `wiki/yarp.wiki/` and is gitignored by the main repo. Without it, your agent cannot read the shared memory: `git clone <wiki-remote> wiki/yarp.wiki`.
- Open Claude Code in the repo root. `CLAUDE.md` auto-loads and points your agent at the wiki and its protocols.

## 1. Let your agent orient you (fastest path)
Your first prompt:

> "Read CLAUDE.md and `wiki/yarp.wiki/index_yarp.md`, then give me an orientation to this project, what has been done, and how the wiki works."

Your agent self-orients (CLAUDE.md → wiki) and orients *you*. This also demonstrates the core pattern in one shot: **the wiki is the shared, compounding memory** for the project, and your agent reads and writes it.

## 2. The reading path (wiki, in order)
1. [Home](Home_yarp) → [Project Objective](Project-Objective) (the north star)
2. [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision) (where this is going, and why software surfaces matter)
3. [First-Time Guide](First-Time-Guide) (the prescriptive do-this-to-succeed recipe, dual-audience human/AI)
4. [KHP Fruitfly Regression](KHP-Fruitfly-Regression) (the first production task, and your case)
5. [Lessons Learned](Lessons-Learned) + [Run-Monitoring Workflow](Run-Monitoring-Workflow) (the operational playbook)

The point: **do not relearn the CRC bring-up or the config traps, they are filed.** That is the payoff of the wiki.

## 3. CRC access (your setup, simpler than the transcripts)
On campus or VPN you connect **directly to `crcfe01`**, no jump host. Run this once **on the machine you launch Claude Code from** (edit `NETID`), it writes a managed ControlMaster block to your `~/.ssh/config` and is idempotent (safe to re-run):

```bash
#!/usr/bin/env bash
# Persistent ControlMaster to the CRC frontend (crcfe01), on THIS machine.
# Run on the box you launch Claude Code from, while on campus or VPN. NOT area-52.
set -euo pipefail
NETID="${1:-emille35}"          # <-- your CRC NetID, or pass as first arg
CONFIG=~/.ssh/config
MARK="# >>> crcfe01 ControlMaster block (managed) >>>"
mkdir -p ~/.ssh; chmod 700 ~/.ssh
if [ -e "$CONFIG" ] && grep -qF "$MARK" "$CONFIG"; then
  echo "[setup] Block already present in $CONFIG — nothing to do."
else
  [ -e "$CONFIG" ] && cp "$CONFIG" "${CONFIG}.backup.$(date +%s)"
  cat >> "$CONFIG" << EOF

$MARK
Host crcfe01 crcfe0?
    HostName %h.crc.nd.edu
    User $NETID
    PreferredAuthentications password,keyboard-interactive
    PubkeyAuthentication no
    GSSAPIAuthentication no
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 24h
    ServerAliveInterval 60
    ServerAliveCountMax 3
# <<< crcfe01 ControlMaster block (managed) <<<
EOF
  chmod 600 "$CONFIG"
  echo "[setup] Appended ControlMaster block for User=$NETID to $CONFIG."
fi
echo "Next: mint the socket ONCE (on campus/VPN):  ssh crcfe01   # password + Duo, then exit"
echo "Confirm:  ssh -O check crcfe01   # expect: Master running (pid=...)"
```

The one interactive `ssh crcfe01` (NetID + Duo) also mints the Kerberos ticket your home NFS mount needs. After that, automated calls are a **single hop**: `ssh crcfe01 "<cmd>"`. (`%h`, `%r`, `%p`, and `~` in the block are SSH placeholders, they stay literal; only `$NETID` is substituted.)

- The area-52 double-hop you will see in the transcripts is *Chris's* workaround for a laptop that is not campus-resident (Tailscale). You do not need it, and skipping it avoids the nested-quote/paren breakage the double hop kept causing.
- Long runs go in **detached tmux on crcfe01** so they survive a dropped socket (laptop sleep / VPN drop); you just re-auth to check back in. See [Run-Monitoring Workflow](Run-Monitoring-Workflow).
- Use **your own group storage** (`bsavoie2` VAST / `/groups/bsavoie2`) for working dirs, not the `cvrl` paths in the transcripts. Working dir on VAST flash, never the NFS home (see [First-Time Guide](First-Time-Guide) rule 1).

## 4. Claude Code, the features worth knowing (you are a strong dev, so just these)
- **Plan mode** (Shift+Tab) before non-trivial work.
- **`/context` then `/compact`** for long sessions instead of restarting.
- **Subagents:** Explore for codebase recon, Plan for design questions.
- **Skills / slash commands:** this repo ships `/wiki-experiment`, `/wiki-source`, `/wiki-lint`, and a `crc` skill for the cluster.
- **Auto mode:** the agent acts on low-risk steps and pauses for destructive/shared-state changes.
- **claude-code-guide** agent for any "can Claude do X?" question about the tool itself.

## 5. The one habit that matters: the wiki discipline
Read it to recall context; write to it to remember. Every significant result, decision, or lesson gets filed. Every wiki edit ends with a commit (run the Verification Gate first; push via the `wiki_push` protocol). Your agent knows all of this from `CLAUDE.md`, your job is to trust it and let it maintain the shared brain. When a wiki claim conflicts with what you observe now, trust the observation and have your agent flag the stale page.

## 6. A good first task (for the dev lead)
Your natural first Claude Code task is **fixing Mode 0**, the run-ending `qsub` crash you flagged. We localized it to `job_manager.py:34` / `progress_yarp.py:519` with the fix sketched in [KHP Fruitfly Regression](KHP-Fruitfly-Regression): wrap the submit so a non-zero `qsub` exit marks the task failed / retries with backoff and logs qsub's stderr, instead of raising an uncaught `CalledProcessError`. It is small, high-value for the 3.0.1 release, and a clean showcase of Claude Code on code you know best.

See also: [First-Time Guide](First-Time-Guide), [Project Objective](Project-Objective), [Vision: AI-Driven Discovery](AI-Driven-Discovery-Vision), [KHP Fruitfly Regression](KHP-Fruitfly-Regression), [Lessons Learned](Lessons-Learned), [Run-Monitoring Workflow](Run-Monitoring-Workflow)
