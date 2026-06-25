---
type: source
paper: true
arxiv: "2210.03629"
authors: "Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao (Princeton & Google)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, foundations, react, reasoning, acting]
---

# Source — ReAct: Synergizing Reasoning and Acting in LMs

> `raw/papers/foundations/2210.03629-react.pdf` · [arXiv:2210.03629](https://arxiv.org/abs/2210.03629) · **primary source for [[react-loop]]**

## Summary
ReAct prompts an LLM to **interleave free-form reasoning traces (thoughts) with task-specific actions** in one closed loop: actions query an environment (e.g. Wikipedia search/lookup/finish), and observations feed back into the next reasoning step. Thoughts mutate only context (plan/track/handle exceptions); actions ground reasoning in external facts. With 1–6 in-context examples it beats acting-only and reasoning-only (CoT) baselines and **sharply reduces CoT's hallucination** (0% vs 56% hallucination-failure mode on HotpotQA), producing interpretable, human-editable trajectories.

## Takeaways
1. A **general prompting paradigm** (not a model): thought→action→observation, with the LLM choosing the thought/action cadence.
2. **External actions kill hallucination** — grounding is the primary trustworthiness lever ([[grounding-vs-hallucination]]).
3. Trade-off: the structure can *reduce reasoning flexibility* and **loop** (repeat prior thoughts) — a mid-run pathology the control plane must detect and break.
4. **Human can edit a thought mid-trace** to redirect the run ([[hitl-hotl-hic]]).
5. The **trace is a structured, replayable, inspectable event log** → [[agent-observability]].

## Concepts
[[react-loop]] · [[self-correction-loop]] · [[grounding-vs-hallucination]] · [[agent-action]] · [[tool-calling]] · [[agents-environment-interface]] · [[agent-planning]] · [[agent-observability]] · [[hitl-hotl-hic]] · [[structured-output-contracts]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
- **#1** *Refine* — thoughts are the natural hook for exception handling, but ReAct has **no abort/failure semantics**; the documented loop-failure argues for an **external watchdog + step budget**.
- **#2** *Refine* — single-agent, choreography-like (LLM self-determines cadence); back-off heuristics (ReAct↔CoT-SC) are an external orchestration meta-layer → hybrid.
- **#3** *Touches* — the trace is a durable, replayable run log (used to bootstrap 3k trajectories); no idempotency for side-effecting actions.
- **#4** *Touches* — step caps act as a cost budget + back-off trigger.
- **#5** *Answer* — ReAct IS a thin-POC blueprint: frozen LLM + ~3 typed actions + append-only context loop + step budget + back-off. Maps directly onto the minimal reconciler.

## Notable for control-plane design
The observe→reason→act cycle maps onto a **reconciliation loop** (observation = actual state, thought = diff/plan, action = mutation, `finish` = converged). The trace is the **observability plane**; self-determined cadence needs external guards (step/cost budgets, loop detection).
