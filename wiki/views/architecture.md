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
| etcd | durable state store — desired spec + actual run-state ([[state-graph]], event-sourced → replayable) | open |
| scheduler | task/model router (assign steps by capability / cost / latency) | open |
| controller-manager (reconcile loops) | the **reconciler** ([[reconciliation-loop]]) — drive actual→desired (retry, re-prompt on guardrail fail via [[self-correction-loop]], self-heal, escalate) | open |
| kubelet | per-worker **agent runtime** running the [[agent-lifecycle]] (perceive→reason→act, [[react-loop]]) | open |
| CRDs + operators | agent/workflow definitions + lifecycle operators | open |
| admission webhooks | **[[guardrails]]** — [[structured-output-contracts]] validation, policy/eval gates, [[hitl-hotl-hic]] approval | open |
| node leases / liveness | [[health-checks-heartbeats]] + [[leases-and-fencing]] for agent-runtime liveness & exactly-once | open |
| config push (informers/watch) | [[config-propagation]] (push + fail-safe TTL) of policy/budget to runtimes | open |
| *(no clean analog)* | **[[eval-harness]] + tracing** for stochastic behaviour | open |

## Where the analogy breaks (the real design)

- **Determinism.** K8s pods are deterministic; agents are stochastic ([[agent-types]] — LLM-based). The reconciler can't assume same-input→same-output — it must reconcile against *eval-validated* outputs ([[eval-harness]]), not raw outputs. → [[open-questions]] #1.
- **State.** A pod's state is small and observable; an agent-run's state is a long, branching [[state-graph]] (context, tool-calls, partial outputs). Event-sourcing it is likely required for replay/idempotency; [[leases-and-fencing]] is a candidate exactly-once substrate. → #3.
- **Failure.** A failed pod restarts; a failed agent-step may need [[self-correction-loop]] re-prompt, rollback / compensation (saga), or [[hitl-hotl-hic]] escalation, not a restart. → #1.

## Reference primitives carried over from classic control planes
The K8s analogy supplies a toolbox the agentic reconciler reuses: [[health-checks-heartbeats]] (liveness), [[leases-and-fencing]] (anti-split-brain / exactly-once), [[config-propagation]] (push + fail-safe TTL), [[retry-backoff-jitter]] (resilient delivery). The agent-specific additions are [[guardrails]], [[eval-harness]], [[structured-output-contracts]], and [[hitl-hotl-hic]]. Coordination style is [[orchestration-vs-choreography]] (#2).

## Open design questions
See [[open-questions]] — the architecture's unknowns live there and drive the next ingests.

## Related
- [[open-questions]] — design-question + risk register.
- (concept pages are created as the vocabulary is first used.)
