---
type: synthesis
up: "[[Project-Objective]]"
tags: [vision, ai-driven, architecture, agentic, design, discovery, north-star]
related: "[[KHP-Fruitfly-Regression]]"
extends: "[[Project-Objective]]"
---

# Vision: AI-Driven Discovery

A forward-looking position on where this project is going: from an AI agent that *runs* the YARP workflow in place of a graduate student, toward an agent that *drives discovery* with it. Grounded in the first production task ([KHP Fruitfly Regression](KHP-Fruitfly-Regression)), not aspiration alone. The near-term is concrete and mostly surgical; the long-term reframes what the software is for.

## The north star, extended
The [Project Objective](Project-Objective) is "an LLM runs the YARP workflow instead of a grad student." Running the first real production task end-to-end suggests a natural extension: the value is not the agent *operating* the pipeline, it is the agent *reasoning about the science while operating it*, triaging failures, tiering cost, reconciling results against the literature, and proposing what to characterize next. "Runs the workflow" is the floor, not the ceiling.

## What the first production task taught us
The single most important finding from the KHP A/B is architectural, not chemical:

> **The scientific core is good; almost all AI-friction is at the surfaces (I/O, status, error handling, control).** The chemistry (enumeration, EGAT, the GSM/xTB/DFT ladder, the IRC intended/unintended filter, multi-level barrier records) produces real results. What makes it hard for an agent is that every interface assumes a human is watching a terminal and will intervene.

The tell: YARP's bones are already a task graph (`STATUS.json` holds `pipeline_tasks` / `global_tasks` / dependencies). The DAG is treated as internal bookkeeping while the human-facing surface is a rendered table and pickles that require the object API to read. The right abstraction exists; it just is not the interface.

The whole session was the agent **compensating** for missing surfaces: we built monitoring from scratch, learned undocumented config invariants by hitting timeouts, killed non-converging jobs by hand, reconciled two separate pickles, decoded outcome labels, and root-caused tool crashes from scratch logs. Every one of those is a surface the software could have provided.

## Principles for AI-drivable scientific software
Distilled from the failure modes in [KHP Fruitfly Regression](KHP-Fruitfly-Regression):

1. **Fault isolation is non-negotiable.** One failed job submission or one pathological reaction must never be fatal to the batch. (We hit both: an uncaught `qsub` exception ended a whole run; one non-converging GSM search stalled the pipeline.) Each unit of work is independent; failures are contained, typed, and recorded.
2. **State is tracked, not recomputed.** Progress should be an incremental query against a durable store, not an O(everything) re-walk of a growing scratch tree. (The re-walk drowned in NFS I/O at hundreds of thousands of files, even on flash storage.)
3. **Errors are structured and actionable.** `{stage, reaction, cause, evidence, suggested action}`, not "Output validation failed" that forces the agent to dig into a tool's stderr.
4. **Status and events are machine-first.** A JSON view of "all reactions, stage, barriers, outcome" plus a typed event stream. Heartbeat, per-task timing, and ETA are derived from events, not bolted on. Humans get a renderer over the same data.
5. **Config validates itself.** Catch the traps at submit time (level-of-theory / cpu / walltime mismatches, missing container paths), instead of the agent learning them by timeout.
6. **Control plane is separate from compute.** Orchestration is a lightweight service with a scheduler abstraction (SGE/SLURM/local/cloud) and per-task budgets (max wall, max restarts) so pathological cases self-terminate. It does not run heavy work where it should not (e.g. a login node).
7. **Results need no tribal knowledge.** No "read both pickles," no "init == main + failed," no memorized attribute names, no "terminated_normally ≠ completed."

## A ladder of autonomy
Where we are, and where this goes:

| Level | The agent... | Status |
|---|---|---|
| 0 | Human runs the workflow | baseline |
| 1 | **Runs** the workflow end-to-end | **done** (KHP cycle 1) |
| 2 | **Operates resiliently** — monitors, triages failures, tiers DFT, kills stragglers, reconciles counts | done *manually* this session; should be internalized by the software |
| 3 | **Decides the science** — which reactions to escalate to DFT, when a result is suspicious, when to resample | glimpsed (flagged EGAT-vs-DFT gaps, spot-checked unintended, root-caused a geometry regression, reconciled against SI Table 6) |
| 4 | **Drives discovery** — proposes what systems/reactions to explore, forms and tests hypotheses, closes the loop with literature and experiment | the vision |

The enabling insight: **you cannot reach Levels 3-4 while the agent spends its cycles compensating for Level-1 surface gaps.** AI-drivable software is the prerequisite for AI-driven discovery.

## What "AI-driven discovery" means beyond running YARP
At Level 3-4 the agent is doing what a good graduate student does between runs:
- **Cost-tiers automatically** — cheap methods on everything, expensive methods only where the science demands (we did this by hand: EGAT+xTB on all, DFT on the flagged subset).
- **Triages and root-causes failures** — distinguishes a real chemical result (unintended reaction) from a tool crash (CREST) from an orchestration bug (scratch stall), as we did in the KHP taxonomy.
- **Reconciles against the literature** — checks results against known references and flags discrepancies (we verified the SI Table 6 count and caught a mis-cited figure).
- **Proposes the next experiment** — cycle 2 from cycle-1 products, a broader substrate, a resample with more conformers, a higher level of theory where EGAT and DFT disagree.
- **Reasons about confidence** — knows n=1 is not a trend, that a count difference can be stochastic, that a claim needs a same-corpus measurement (we held this line throughout the A/B).

## Near-term vs long-term
- **Near-term (surgical, on YARP):** fault isolation, a SQLite state store, structured status + events, config validation. Four changes, no chemistry touched, that would move the agent from Level 1 to a solid Level 2 and remove most of the friction we hit. These are the [KHP](KHP-Fruitfly-Regression) dev-team recommendations, generalized.
- **Architecture, if starting fresh:** a reaction is an isolated, resumable state machine; a durable job store is the source of truth; a scheduler abstraction with per-task budgets; typed events as the universal interface; tool crashes as first-class typed results; a thin API an agent calls (submit spec, poll structured status, fetch JSON results). Keep the DAG model, stage modularity, containers, the multi-level barrier record, and the IRC filter, those already work.
- **Long-term (the vision):** the agent as a discovery driver, with the software as an AI-drivable substrate rather than a human-operated batch tool.

## Caveat
This is grounded in one production case (KHP cycle 1). It is a strong first read of the architecture and the trajectory, not a verdict from broad use. It should be revisited as more cases (cycle 2, other substrates, the RGD1 scale) exercise different parts of the system.

See also: [Project Objective](Project-Objective), [KHP Fruitfly Regression](KHP-Fruitfly-Regression), [Lessons Learned](Lessons-Learned), [Run-Monitoring Workflow](Run-Monitoring-Workflow), [YARP Overview](YARP-Overview)
