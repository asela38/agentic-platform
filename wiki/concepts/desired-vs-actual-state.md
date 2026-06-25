---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, declarative, state]
---

# Desired vs Actual State

The declarative model: the operator specifies the **desired** end state; the system records the **actual** observed state; the [[reconciliation-loop]] continuously drives actual → desired. You declare *what*, not *how*.

## Key properties
- Desired state is durable (e.g. etcd in [[kubernetes]]); actual state is observed via [[health-checks-heartbeats]].
- Drift (actual ≠ desired) triggers corrective action automatically.
- Enables self-healing: "I want 3 replicas" survives a node crash without manual intervention.

## Agentic specialization
Desired state = a declared agent/workflow spec; actual state = the live, branching run-state of agent executions ([[state-graph]]). Because that run-state is large and stochastic, capturing "actual" reliably (event-sourcing for replay) is an open problem — see [[open-questions]] #3.

## Appears in
- [[understand-control-plane]]
- [[control-plane]] · [[reconciliation-loop]] · [[state-graph]]
- [[architecture]]
