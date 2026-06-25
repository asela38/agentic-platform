---
type: source
paper: true
arxiv: "2305.18323"
authors: "Xu, Peng, Lei, Mukherjee, Liu, Xu"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, reasoning-planning, cost, planner-worker-solver]
---

# Source — ReWOO: Decoupling Reasoning from Observations

> `raw/papers/reasoning-planning/2305.18323-rewoo.pdf` · [arXiv:2305.18323](https://arxiv.org/abs/2305.18323) · **the token-cost paper ([[open-questions]] #4)**

## Summary
ReWOO decouples reasoning from tool observations. ReAct-style TAO loops re-feed the entire accumulated context at every step (stateless APIs) → prompt redundancy growing **quadratically in steps**. ReWOO splits the agent into **Planner** (composes the full interdependent blueprint upfront via "foreseeable reasoning", using `#E` evidence-variable placeholders) → **Worker** (executes tool calls to fill `#E`) → **Solver** (combines plan + evidence). Reasoning is produced **once**, ahead of execution. Result: ~**64% fewer tokens** + **+4.4%** accuracy over ReAct (5× token efficiency on HotpotQA), more robust to tool failure, and the Planner distills into a 7B model matching GPT-3.5.

## Takeaways
1. The dominant agent token cost is **interleaving redundancy** — context re-fed k times. Plan-then-fetch feeds it ~twice.
2. **Decoupling reasoning from observation is a first-class cost lever** ([[open-questions]] #4).
3. **Planner/Worker/Solver** is an orchestrated, role-separated pipeline ([[agent-coordination]], [[orchestration-vs-choreography]]); roles are independently swappable/scalable.
4. The plan is a **serializable DAG** (`Plan, #E_s`) — inspectable, auditable, replay-amenable.
5. **Tradeoff:** upfront plans are less adaptive mid-run (degrade when little is known a priori, e.g. ALFWorld) — the static-plan-vs-reactive-reconciliation tension.

## Concepts
[[agent-planning]] · [[react-loop]] · [[tool-calling]] · [[tool-selection]] · [[orchestration-vs-choreography]] · [[agent-coordination]] · [[structured-output-contracts]] · [[tool-registry]]

## Entities
[[langgraph]] · [[agent-benchmarks]]

## Tested against open questions
- **#4** *Strong (central)* — quantifies quadratic-in-steps cost for interleaved agents vs near-constant for decoupled planning; **plan once, execute many**.
- **#2** *Strong* — central orchestration (Planner authors the blueprint, Solver aggregates) vs ReAct's emergent step-local choreography; favors role-separated components.
- **#1** *Two-sided* — more robust to per-step tool failure, but the **plan-time-vs-run-time** tension: a committed upfront plan can't adapt when reality diverges → hybrid (decoupled plan + replan trigger on contradiction).
- **#3** *Supportive* — the static plan DAG is amenable to durable capture/replay.
- **#5** *Strong* — Planner→Worker→Solver is a minimal three-prompt agent skeleton.

## Notable for control-plane design
Planner = desired-plan generator, Worker = data-plane tool executor, Solver = aggregator/reconciler — **pluggable, separately-scalable** (swap a 7B Planner). Tool-set curation matters (extraneous tools hurt Planner selection → scoped per-task [[tool-registry]]). Core tension to design around: **decoupled plan (cheap, robust) vs reactive reconciliation (adaptive)** — likely hybrid.
