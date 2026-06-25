---
type: view
topic: architecture
created: 2026-06-25
updated: 2026-06-25
status: draft
tags: [architecture, control-plane, kubernetes-analogy]
---

# Architecture — Agentic Control Plane

> [!note] Status: seed draft
> The load-bearing design view. The K8s↔agentic mapping below is the working analogy; **the open questions are where the analogy breaks** — that's the real design surface. Update this page on every ingest/decision that bears on the architecture.

## The control-plane analogy (living map)

The platform brings the Kubernetes control-plane discipline — *declarative desired-state + continuous reconciliation* — to fleets of stochastic LLM agents.

| Kubernetes | Agentic control plane | Status |
|---|---|---|
| kube-apiserver | declarative Agent/Workflow API (submit desired workflows) | open |
| etcd | durable state store — desired spec + actual run-state (event-sourced → replayable) | open |
| scheduler | task/model router (assign steps by capability / cost / latency) | open |
| controller-manager (reconcile loops) | the **reconciler** — drive actual→desired (retry, re-prompt on guardrail fail, self-heal, escalate) | open |
| kubelet | per-worker **agent runtime** running perceive→reason→act | open |
| CRDs + operators | agent/workflow definitions + lifecycle operators | open |
| admission webhooks | **guardrails** — structured-output validation, policy/eval gates, HITL approval | open |
| *(no clean analog)* | **eval harness + tracing** for stochastic behaviour | open |

## Where the analogy breaks (the real design)

- **Determinism.** K8s pods are deterministic; agents are stochastic. The reconciler can't assume same-input→same-output — it must reconcile against *eval-validated* outputs, not raw outputs. → [[open-questions]] #1.
- **State.** A pod's state is small and observable; an agent-run's state is a long, branching trace (context, tool-calls, partial outputs). Event-sourcing the state graph is likely required for replay/idempotency. → #3.
- **Failure.** A failed pod restarts; a failed agent-step may need rollback / compensation (saga) / human escalation, not a restart. → #1.

## Open design questions
See [[open-questions]] — the architecture's unknowns live there and drive the next ingests.

## Related
- [[open-questions]] — design-question + risk register.
- (concept pages are created as the vocabulary is first used.)
