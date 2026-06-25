---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, state-graph, workflow, run-state]
---

# State Graph

The "playbook" of a multi-step agent workflow modeled as nodes (steps) and edges (transitions), with conditional routing between them — the control plane's representation of *what should happen and in what order*.

## Example (e-commerce refund)
- **Node A:** intent classifier (detect refund / missing item)
- **Node B:** shipping/inventory agent (warehouse vs in-transit status)
- **Node C:** conditional router (ask the user, or route to the financial refund agent)

Each node enforces a strict output **contract** ([[structured-output-contracts]]) so the next node gets clean data.

## Desired-spec vs run-state
The graph is both the *declared workflow* ([[desired-vs-actual-state]]) and, as it executes, a long **branching run-state** (context, tool calls, partial outputs). Persisting that run-state (event-sourcing for replay/idempotency) is open — [[open-questions]] #3. Whether a central engine or events drive transitions is [[orchestration-vs-choreography]].

## Appears in
- [[understand-control-plane]]
- [[understanding-ai-agents-and-workflows]]
- [[desired-vs-actual-state]] · [[orchestration-vs-choreography]] · [[react-loop]] · [[structured-output-contracts]]
