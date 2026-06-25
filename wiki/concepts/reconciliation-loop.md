---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, reconciliation, control-loop]
---

# Reconciliation Loop

The continuously-running control loop that compares **actual** state to **desired** state ([[desired-vs-actual-state]]) and takes corrective action to close the gap. The defining discipline this project borrows from Kubernetes.

## Mechanics
- A `while`-style loop: observe current state → diff against desired → act → repeat (with a pause/jitter between iterations).
- Corrective actions in classic systems: spawn a replacement, update a registry, re-push config. In K8s this is the controller-manager. See [[kubernetes]].
- Pairs with liveness ([[health-checks-heartbeats]]), safety ([[leases-and-fencing]]), and resilient delivery ([[retry-backoff-jitter]]).

## Agentic specialization
The agentic **reconciler** must drive actual→desired over *stochastic* outputs: retry / re-prompt on guardrail failure ([[self-correction-loop]]), self-heal, or escalate to [[hitl-hotl-hic]]. A failed agent-step may need rollback/compensation, **not** a restart — the core break from K8s. See [[open-questions]] #1.

## Appears in
- [[understand-control-plane]]
- [[control-plane]] · [[desired-vs-actual-state]] · [[self-correction-loop]]
- [[architecture]]
