# Design 2 — Event-driven Choreographed Mesh

**Stance:** choreography-first. Specialized agents **react to events** on a durable **shared message pool**; run-state is **event-sourced** by construction. A *thin* orchestrator exists only to admit goals (validate the declarative SOP, enforce tenant quotas) and host global policy — it does not drive each step. Inspired by MetaGPT's shared message pool and the `communication-topology` taxonomy.

> The scalable, decoupled end of the `orchestration-vs-choreography` axis — with the control-plane discipline pushed into the bus (event-sourcing) and inline interceptors (guardrails) rather than a central reconciler.

📖 **[Full design document → `DESIGN.md`](DESIGN.md)** — architecture walk-through, component catalogue, event/state model, runtime flows (happy-path · failure-recovery · idempotent-replay · choreography-fanout), failure modes, cross-cutting concerns, deployment, trade-offs, traceability. Extra diagrams in [`diagrams/`](diagrams/).

## Diagrams (C4)
| Level | Source | Rendered |
|---|---|---|
| C1 Context | [`context.puml`](context.puml) | [`rendered/C1-event-driven-mesh-context.svg`](rendered/C1-event-driven-mesh-context.svg) |
| C2 Container | [`container.puml`](container.puml) | [`rendered/C2-event-driven-mesh-container.svg`](rendered/C2-event-driven-mesh-container.svg) |
| C3 Component (Agent Worker) | [`component.puml`](component.puml) | [`rendered/C3-event-driven-mesh-component.svg`](rendered/C3-event-driven-mesh-component.svg) |

![Container view](rendered/C2-event-driven-mesh-container.svg)

## Components → wiki concepts
| Container | Concept |
|---|---|
| Admission / SOP Intake | `standard-operating-procedure`, `agent-as-a-service` (quotas) |
| Durable Shared Message Pool | `communication-topology` (shared-message-pool), `config-propagation` |
| Event Store | `state-graph`, event-sourced run-state (#3) |
| Agent Workers (Planner / Executor / Reviewer) | `react-loop`, `single-vs-multi-agent`, `agent-profile` |
| Reviewer/Critic worker | `cascading-hallucination` (debate/vote cross-check), `eval-harness` |
| Guardrail Interceptor | `guardrails` (inline, per-message) |
| Saga / Compensation Coordinator | `self-correction-loop`, compensation (#1) |
| Model Router | `model-routing` |
| Memory / Tool Registry services | `agent-memory`, `tool-registry`, `tool-selection` |
| Idempotency/Dedup Guard (component) | `leases-and-fencing` (event-key dedup) |

## How it answers the open questions
- **#1 (mid-run failure):** the **Guardrail Interceptor** validates every inter-agent message *before delivery*; a **Reviewer/Critic** worker provides debate/vote gating against `cascading-hallucination`; the **Saga Coordinator** consumes failure events and emits compensations or HITL events.
- **#2 (orchestration vs choreography):** **choreography** with a thin orchestrator — the converging "hybrid" answer, weighted toward decoupled pub/sub workers.
- **#3 (idempotency/replay):** ✅ **best fit** — the **Event Store** *is* native event-sourcing (replay/time-travel); the per-worker **Idempotency/Dedup Guard** ensures exactly-once effects.
- **#4 (multi-tenancy/cost):** quotas at admission; `Model Router` per event; early-stopping; partition/ACL the bus per tenant.
- **#5 (thinnest POC):** ⚠️ medium — workers are simple, but a durable bus (Kafka/NATS) is non-trivial infra for a v0.

## Trade-offs
**Strengths:** highly scalable and decoupled; native event-sourcing → replay/idempotency come "for free"; resilient (no central bottleneck); workers scale independently; natural fit for async, long-running, high-fan-out workloads.
**Weaknesses:** emergent behavior is **hard to debug/govern** (the survey-flagged choreography cost); requires a durable broker; eventual consistency complicates global reasoning and HITL coordination; "what is the overall run doing right now?" needs reconstruction from the log.

**Choose when:** high throughput / many concurrent agents, async + event-native domains, teams comfortable operating Kafka/NATS and event-driven systems.
