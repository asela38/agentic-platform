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

## Plan-then-execute & the cost lever
- **Plan-and-Solve** (zero-shot "devise a plan, then carry it out") reduces *missing-step* errors and makes the plan an **inspectable, decoupled artifact** → enables a dry-run/plan-preview + [[hitl-hotl-hic]] approval stage.
- **ReWOO** decouples reasoning from observation (Planner→Worker→Solver): produce the full plan *once* upfront instead of re-feeding context per step → ~64% fewer tokens (a first-class **cost lever**, [[open-questions]] #4). Tradeoff: upfront plans are **less adaptive mid-run** — the static-plan-vs-reactive-reconciliation tension → likely hybrid (decoupled plan + replan-on-contradiction).

## Control-plane relevance
"Planning with feedback" is the reconciliation-flavored variant: compare plan vs observed environment, re-plan on mismatch — structurally the [[reconciliation-loop]]. The control plane must supply **rich failure signals** (DEPS: detailed reasons, not just pass/fail) so the agent can re-plan ([[open-questions]] #1). A declared plan (or [[standard-operating-procedure|SOP]]) is the agentic [[desired-vs-actual-state|desired state]] the reconciler drives toward.

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]] · [[toolllm]] · [[plan-and-solve]] · [[rewoo]]
- [[agent-brain]] · [[react-loop]] · [[self-correction-loop]] · [[state-graph]] · [[decision-tree-reasoning]] · [[standard-operating-procedure]]
