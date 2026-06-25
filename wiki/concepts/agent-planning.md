---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-anatomy, planning, reasoning]
---

# Agent Planning

The task-decomposition subsystem that turns a goal into a sequence (or graph) of steps. Distinct from low-level reasoning; the place where mid-run course-correction lives.

## Taxonomy (Wang et al.; Masterman et al.)
- **Without feedback:** single-path (CoT, Zero-shot-CoT, ReWOO), multi-path ([[state-graph|Tree/Graph-of-Thoughts]], CoT-SC), external planners (LLM+P / LLM-DP via **PDDL** — a [[structured-output-contracts|structured planning contract]]).
- **With feedback:** environmental ([[react-loop|ReAct]], DEPS, Voyager), human ([[hitl-hotl-hic]]), model/self ([[self-correction-loop|self-refine, Reflexion]]).
- Five practitioner approaches (Masterman): task decomposition · multi-plan selection · external-module-aided · reflection/refinement · memory-augmented.
- Xi et al. separate **plan formulation** from **plan reflection** (revise the plan from feedback).

## Control-plane relevance
"Planning with feedback" is the reconciliation-flavored variant: compare plan vs observed environment, re-plan on mismatch — structurally the [[reconciliation-loop]]. The control plane must supply **rich failure signals** (DEPS: detailed reasons, not just pass/fail) so the agent can re-plan ([[open-questions]] #1).

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]] · [[toolllm]]
- [[agent-brain]] · [[react-loop]] · [[self-correction-loop]] · [[state-graph]] · [[decision-tree-reasoning]]
