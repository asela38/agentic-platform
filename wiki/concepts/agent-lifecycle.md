---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-lifecycle, agent-loop]
---

# Agent Lifecycle

The continuous loop an AI agent runs against its environment: **perceive (sensors) → reason (brain/LLM) → act (actuators) → observe new state → repeat**. The atomic unit the control plane manages.

## The loop
- **Perceive:** gather state from the environment (inputs, tool results, prior context).
- **Reason:** the LLM/brain decides the next action toward the goal.
- **Act:** invoke a tool/API/output (the actuator) that changes the environment.
- **Observe:** the changed state feeds the next iteration. The [[react-loop]] (Reason+Act) is the multi-step, tool-using form.

## Control-plane concerns across the lifecycle
Admission (which agents exist), scheduling/routing, budget & token limits, [[guardrails]] at each act, liveness vs *progress* ([[health-checks-heartbeats]]), and forced termination of runaway loops. State across the loop is a long branching [[state-graph]].

## Appears in
- [[understanding-ai-agents-and-workflows]]
- [[react-loop]] · [[agent-types]] · [[state-graph]] · [[control-plane]]
