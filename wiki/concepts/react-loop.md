---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, react, reasoning, tool-use]
---

# ReAct Loop (Reason + Act)

The multi-step extension of the [[agent-lifecycle]] where an LLM agent interleaves **reasoning** and **action (tool use)**: reason about what's needed → act (call a tool) → read the result → reason again → ... until the goal is met.

## Example
Customer asks "where's my order?" → agent calls the tracking API → sees a delay → *decides on its own* to call a weather API at the shipping hub → finds a storm → explains the exact cause. The agent chains tool calls driven by intermediate reasoning, not a fixed script.

## Control-plane implications
Each ReAct step is an `act` that the control plane must gate ([[guardrails]]) and trace. The loop can run away (cost/latency) → needs budget caps + termination. Every step mutates the [[state-graph]], which is what makes agent run-state long and branching (vs a K8s pod) — see [[desired-vs-actual-state]] and [[open-questions]] #3.

## Appears in
- **Primary source:** [[react]]
- [[understanding-ai-agents-and-workflows]] · [[reflexion-verbal-rl]]
- [[agent-lifecycle]] · [[agent-types]] · [[state-graph]]
