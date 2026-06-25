---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, control-plane]
---

# Control Plane

The decision-making "brain" of a distributed system: it holds the desired state, makes policy/topology/scheduling decisions, monitors the execution layer, and pushes configuration down to the [[data-plane]]. It is **not** on the hot path of every request.

## Key properties
- Separated from the data plane for independent scaling, fault isolation, and performance (the data plane survives a control-plane outage).
- Owns: registry/state, admission & validation, [[reconciliation-loop]], liveness detection ([[health-checks-heartbeats]]), [[config-propagation]].
- In Kubernetes: apiserver + etcd + scheduler + controller-manager. See [[kubernetes]].

## Agentic specialization
The **Agentic Control Plane** owns orchestration, agent [[agent-lifecycle]], token/cost budgets, [[guardrails]], and routing. Crucially it treats agent *output as untrusted data* — capture → validate → [[self-correction-loop]] → escalate. See [[architecture]].

## Appears in
- [[understand-control-plane]]
- [[data-plane]] · [[reconciliation-loop]] · [[desired-vs-actual-state]] · [[guardrails]]
- [[architecture]]
