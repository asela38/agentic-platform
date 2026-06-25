# Design 2 — Event-driven Choreographed Mesh

> Design documentation for one of three candidate architectures for the Agentic Platform Control Plane. See the [comparison index](../README.md) and the design [[architecture]] view. This document elaborates the [README](README.md) stance; it does not change the component names or stance fixed there.

## 1. Summary & design stance

Design 2 is the **choreography-first** answer to the control-plane problem. Specialized agent workers **react to events** on a durable **shared message pool** (Kafka or NATS JetStream); there is no central reconciler driving each step. Run-state is **event-sourced by construction** — the append-only log *is* the run-state, so replay, idempotency and time-travel come for free rather than being bolted on. A *thin* orchestrator (Admission / SOP Intake) exists only to admit goals: it validates the declarative [[standard-operating-procedure]], enforces tenant quotas, and emits a single seed event. From there, control is **emergent**: workers subscribe by [[agent-profile|role-profile]], consume what matches, and publish results that other workers in turn consume.

This places the design at the scalable, decoupled end of the [[orchestration-vs-choreography]] axis. The control-plane discipline that Design 1 puts in CRDs + controllers, and Design 3 puts in a kernel + syscalls, here lives **in the bus and in inline interceptors**: a [[guardrails|Guardrail Interceptor]] validates every inter-agent message *before delivery*, and a Reviewer/Critic worker provides debate/vote gating against [[cascading-hallucination]]. The stance is directly inspired by MetaGPT's shared message pool ([[metagpt-sop]]) and the shared-message-pool entry of the [[communication-topology]] taxonomy.

The trade is explicit: maximal scale and decoupling in exchange for **harder global reasoning** — "what is the whole run doing right now?" must be reconstructed from the log, and emergent behavior is harder to govern than a central plan.

## 2. Problem context, goals & non-goals

The platform is a Kubernetes-analogous control plane for **stochastic** LLM agents. Unlike deterministic workloads, agent steps fail non-deterministically, hallucinate tool calls ([[api-hallucination]]), and accrue token cost per step. The five [[open-questions]] frame every design: (#1) mid-run failure handling, (#2) orchestration vs choreography, (#3) idempotency/replay under stochastic memory, (#4) multi-tenancy and cost, (#5) the thinnest viable POC.

**Goals for Design 2.** Maximize throughput and decoupling for **async, long-running, high-fan-out** agent workloads. Make event-sourcing and idempotency *native* (the #3 sweet spot). Let worker types ([[single-vs-multi-agent|multi-agent]]) scale independently by consumer-group. Push guardrails and eval onto the bus so policy is enforced inline, not as an afterthought. Keep the orchestrator thin enough that it is never the bottleneck.

**Non-goals.** This design does *not* aim to be the thinnest POC (#5) — a durable broker is non-trivial v0 infra; Design 3's kernel wins there. It does not centralize a "desired-vs-actual" reconciler ([[desired-vs-actual-state]]); convergence is choreographed, not reconciled. It deliberately accepts **eventual consistency**: there is no single transactional view of run-state, and global invariants (e.g. cross-worker HITL coordination) are harder than in Design 1. It is not optimized for single-node or edge deployment.

## 3. Architecture walk-through (Context → Container → Component)

**Context (C1).** Two human roles bound the system: the **Workflow Author** declares an SOP (roles, ordering, output contracts) and publishes the seed goal; the **Human Approver** reviews HITL events and approves high-risk steps ([[hitl-hotl-hic]]). The platform talks to four external systems: the **LLM/Model Providers** fleet (model-routed per event), **External Tools & APIs**, an **Observability Backend** (the event log streamed as traces), and an **Identity Provider** for per-tenant RBAC.

![Context](rendered/C1-event-driven-mesh-context.svg)

**Container (C2).** Inside the boundary, the **Admission / SOP Intake** (Go) is the thin orchestrator. The **Durable Shared Message Pool** (Kafka / NATS JetStream) is the choreography substrate; the **Event Store** persists every event as event-sourced run-state ([[state-graph]]). Three **Agent Worker** types — Planner/Researcher, Executor/Tool, Reviewer/Critic — subscribe by profile and publish through the **Guardrail Interceptor**. Supporting services: **Eval Service**, **Tool Registry**, **Memory Service**, **Model Router**, **Saga / Compensation Coordinator**, and **Observability**.

![Container](rendered/C2-event-driven-mesh-container.svg)

**Component (C3).** A single Agent Worker decomposes into: a **Subscriber** (consumer group, role-matched), an **Idempotency / Dedup Guard** ([[leases-and-fencing]] by event key), the **ReAct Loop** ([[react-loop]], bounded by step/token budget + loop detection), a **Planner**, a **Tool Client** ([[tool-selection]]), a **Memory Client** (virtual-context paging), a **Structured-Output Validator** ([[structured-output-contracts]]), a **Self-Correction** module ([[self-correction-loop]]), and a **Publisher** that emits through the guardrail.

![Component (Agent Worker)](rendered/C3-event-driven-mesh-component.svg)

## 4. Component catalogue

| Component | Role |
|---|---|
| **Admission / SOP Intake** (Go) | Thin orchestrator: validates the declarative SOP, enforces per-tenant quotas, emits the single seed goal event. Never drives steps. |
| **Durable Shared Message Pool** (Kafka / NATS JetStream) | Append-only event backbone. Workers publish/subscribe by role-profile. The choreography substrate and [[config-propagation]] channel. |
| **Event Store** (Kafka log / Postgres) | The event-sourced run-state ([[state-graph]]). Source of truth for replay, idempotency, and time-travel (#3). |
| **Agent Worker: Planner/Researcher** (Python) | Subscribes by profile; runs [[react-loop|ReAct]]; decomposes the goal ([[rewoo|plan-then-execute]]); emits tool-task events. |
| **Agent Worker: Executor/Tool** (Python) | Consumes tool-task events; executes validated tool calls ([[agent-action]]); publishes observations. |
| **Agent Worker: Reviewer/Critic** (Python) | Debate/vote cross-check; emits eval verdicts; primary guard against [[cascading-hallucination]] ([[eval-harness]]). |
| **Guardrail Interceptor** (sidecar + Colang rails) | Inline on the bus: validates every inter-agent message (schema/policy/hallucination) *before delivery* ([[nemo-guardrails-programmable-rails]]). |
| **Eval Service** (Python) | Acceptance gates on result events: exact-match / execution-grounded / LLM-as-judge. |
| **Saga / Compensation Coordinator** (Go) | Listens for failure events; emits compensating actions; escalates to HITL ([[self-correction-loop]]). |
| **Model Router** (Go) | Routes each event's inference to the cheapest capable model ([[model-routing]]). |
| **Memory Service** (Vector DB + event log) | Per-run tiered [[agent-memory]]: recall = the event log; archival = vector store. |
| **Tool Registry Service** (Postgres + vector) | Versioned [[tool-registry]] + retrieval-based [[tool-selection]]. |
| **Subscriber** (component) | Consumer group; pulls events matching this agent's [[agent-profile|role-profile]]. |
| **Idempotency / Dedup Guard** (component) | Drops already-processed event keys; exactly-once effects on replay ([[leases-and-fencing]]). |
| **ReAct Loop** (component) | Interleaves reason→act→observe; bounded by step + token budget + loop detection. |
| **Planner** (component) | Decomposes the goal (plan-then-execute / decision-tree); chooses the next [[tool-calling|tool]]. |
| **Tool Client / Memory Client** (components) | Retrieval-based tool selection + validated calls; tiered memory r/w with virtual-context paging. |
| **Structured-Output Validator** (component) | Enforces the output contract before publishing ([[structured-output-contracts]] + hallucination check). |
| **Self-Correction** (component) | On validation/eval failure: re-prompt with the error; backtrack on dead ends. |
| **Publisher** (component) | Emits result/observation events through the Guardrail Interceptor. |

## 5. Data & state model

**The event store IS the run-state.** There is no separate "actual-state" table reconciled against a "desired-state" spec. Each run is the ordered sequence of its events; the current state is a left-fold over that sequence. This is native [[state-graph|event-sourcing]] — the discriminating strength behind open question #3.

**Event schema.** Every event carries a stable envelope: `event_id` (ULID), `event_key` (the idempotency/dedup key), `run_id`, `tenant_id`, `causation_id` (the event that triggered this one), `correlation_id` (the run), `role_profile` (subscription routing), `type`, `schema_version`, `payload`, and `produced_by`. Core **event types**: `GoalAdmitted`, `ToolTaskRequested`, `ObservationProduced`, `EvalVerdict`, `ResultReady`, `StepFailed`, `CompensationRequested`, `HITLRequested`, `ApprovalDecision`. Validators reject any event whose payload violates its registered schema ([[structured-output-contracts]]).

**Topic / partition design.** Topics are **per-tenant + per-stage** (e.g. `t-acme.plan`, `t-acme.tool`, `t-acme.review`). The **partition key is `run_id`**, which guarantees per-run ordering (causal consistency within a run) while allowing many runs to process in parallel. Worker types map to **consumer groups**, so a worker pool scales horizontally by adding consumers up to the partition count. Per-tenant topics give natural ACL boundaries (#4).

**Memory model.** Recall memory *is* the event log (no separate write). Archival/semantic memory lives in the vector store, written by the Memory Client; on context overflow the [[agent-memory|memory]] client does virtual-context paging. Working memory is the in-flight ReAct scratchpad, never durable.

**Tool-registry schema.** Each tool entry: `tool_id`, `version`, JSON-Schema `input_contract`/`output_contract`, an embedding for retrieval-based [[tool-selection]], a `risk_class` (drives guardrail strictness and HITL), and `tenant_scope`. The Tool Client retrieves candidates by embedding similarity, then binds the versioned contract the Validator enforces — closing the [[api-hallucination]] gap.

## 6. Key runtime flows

**Happy path.** The Author submits SOP + seed goal; Admission publishes `GoalAdmitted`. The Planner worker consumes it (through the guardrail), publishes `ToolTaskRequested`; the Executor consumes that, calls the tool, publishes `ObservationProduced`; the Reviewer emits an `EvalVerdict`/`ResultReady`. The Event Store persists every event along the way.

![Happy path](rendered/S-happy-mesh.svg)

**Failure & recovery.** A worker publishes a result that fails the Guardrail Interceptor's inline check or the Reviewer's debate (the cascading-hallucination guard). The interceptor **blocks delivery** and returns the error; the worker **self-corrects and republishes**. On terminal failure (budget exhausted), the interceptor emits `StepFailed`; the Saga Coordinator consumes it and emits a `CompensationRequested` plus an `HITLRequested` event for the Human Approver.

![Failure & recovery](rendered/S-failure-mesh.svg)

**Idempotent replay.** Under at-least-once delivery, an already-processed event is redelivered after a worker crash (before offset commit). The worker's Idempotency/Dedup Guard recognizes the `event_key`, **drops the duplicate**, the tool side-effect is *not* repeated, and the run continues from the log.

![Idempotent replay](rendered/S-replay-mesh.svg)

**Choreography fan-out.** One `AccountVerified` event on the pool is consumed *in parallel* by multiple subscribed workers (e.g. Banking + Collection) by role-profile, each doing concurrent downstream processing — the choreography pattern that gives this design its fan-out scale.

![Choreography fan-out](rendered/S-fanout-mesh.svg)

## 7. Open questions #1–#5

- **#1 mid-run failure — interceptor + debate + saga.** The Guardrail Interceptor validates every message before delivery; the Reviewer/Critic adds debate/vote gating against [[cascading-hallucination]]; the Saga Coordinator turns terminal failure events into compensations or HITL. Strong, but distributed across components.
- **#2 orchestration vs choreography — choreography-leaning hybrid.** Choreography with a thin orchestrator: the converging "hybrid" answer, weighted decisively toward decoupled pub/sub workers ([[orchestration-vs-choreography]]).
- **#3 idempotency/replay — BEST fit.** The Event Store *is* native event-sourcing (replay/time-travel); the per-worker Idempotency/Dedup Guard ([[leases-and-fencing]]) ensures exactly-once effects. This is the design's signature strength.
- **#4 multi-tenancy/cost — good.** Quotas at admission; per-event [[model-routing]]; early-stopping; per-tenant topic partitions + ACLs on the bus.
- **#5 thinnest POC — medium fit.** Workers are individually simple, but a durable broker (Kafka/NATS) is non-trivial v0 infra — see [[0001-agent-os-kernel-for-thinnest-poc]] for why Design 3 wins the POC.

## 8. Failure modes & recovery

Applying the AgentBench finish-reason taxonomy ([[agentbench]]): **task-limit-reached** (step/token budget hit → bounded ReAct emits `StepFailed`), **invalid-action** (malformed tool call → Validator + guardrail block before delivery), **context-limit** (memory paging, else fail), and **complete** (normal). Each finish reason becomes a typed event, so failure is first-class run-state, not a lost exception.

Event-driven failure modes are specific to this design and are the operational cost of the bus:

- **Poison messages** — an event that repeatedly crashes its consumer. Mitigation: bounded retry, then route to a **dead-letter topic** with the original `causation_id` for offline triage.
- **Duplicate delivery** — at-least-once redelivery. Mitigation: the Idempotency/Dedup Guard keyed on `event_key` (the replay flow); side-effects are made idempotent at the Tool Client.
- **Dead-letter accumulation** — DLQ depth is a first-class SLO; the Saga Coordinator can replay or compensate from it.
- **Consumer lag** — workers fall behind producers. Mitigation: lag is the **autoscaling signal** for worker pools and a back-pressure trigger at admission.
- **Cascading hallucination across the bus** — a hallucinated output, once published, is consumed and amplified by downstream workers ([[cascading-hallucination]]). This is the most dangerous mode here and is exactly why the Guardrail Interceptor sits *inline before delivery* and the Reviewer/Critic debates results *before* fan-out — containment at the publish boundary, not after propagation.

## 9. Cross-cutting concerns

**Multi-tenancy.** Enforced by **topic ACLs and partition keys**: per-tenant topics give isolation and quota boundaries; `tenant_id` in every envelope lets the guardrail and router apply per-tenant policy. Admission rejects events that exceed a tenant's quota before they reach the bus ([[agent-as-a-service]]).

**Observability.** Built directly **from the event log** — the log is streamed to the OTel pipeline, with `correlation_id`/`causation_id` reconstructing the causal trace of an otherwise emergent run ([[agent-observability]]). This is the design's answer to its own weakness: governing emergent behavior requires reconstructing the run from events, so observability is not optional tooling but the primary debugging surface.

**Cost / early-stop.** Per-event [[model-routing]] sends each inference to the cheapest capable model; bounded ReAct budgets and loop detection early-stop runaway loops; Admission caps per-run/per-tenant spend.

**Guardrail + eval placement.** Both live **on the bus**: the Guardrail Interceptor inline before delivery (schema/policy/hallucination), the Eval Service on result events (acceptance gates). Placement on the bus — rather than inside each worker — keeps policy uniform across heterogeneous worker types.

## 10. Deployment & operations

![Deployment](rendered/D-deploy-mesh.svg)

The **Broker Cluster** (3+ nodes, quorum-replicated) hosts the message pool and the event store — the durable spine; losing it loses the platform, so it is the HA-critical tier. A stateless **Admission Tier** autoscales behind the API. **Worker-Pool Node(s)** run Planner / Executor / Reviewer pods, **each with a Guardrail sidecar** so message validation is co-located and cannot be bypassed. **Platform Services** host the Saga Coordinator, Model Router, Memory and Tool Registry services. External estate: Model Fleet, Tools, Observability Backend.

**Scaling & back-pressure.** Worker pools scale on **consumer lag**; partition count sets the parallelism ceiling per stage. Back-pressure propagates naturally: when lag grows, Admission throttles new goal events. **HA** comes from broker replication + consumer-group rebalancing — any worker can die and its partitions are reassigned, with the Idempotency Guard making the resulting redelivery safe.

## 11. Technology choices

| Concern | Choice | Rationale | Alternatives |
|---|---|---|---|
| Message pool / event store | **Kafka** (or **NATS JetStream**) | Durable, partitioned, replayable log = native event-sourcing; mature consumer groups | Pulsar; Redis Streams (less durable) |
| Schema enforcement | **Schema Registry** (Avro/Protobuf) | Versioned event contracts; rejects malformed payloads at the edge | JSON-Schema in-band only |
| Workers | **Python** (ReAct/LLM) | Richest agent/LLM ecosystem | — |
| Orchestrator / router / saga | **Go** | Low-latency, concurrent, simple ops for the thin control pieces | Rust |
| Guardrails | **Colang rails** sidecar | Programmable per-message rails ([[nemo-guardrails-programmable-rails]]) | In-worker validators only |
| Observability | **OpenTelemetry** | Event log → OTLP traces; causal reconstruction | Vendor agents |

**NATS JetStream vs Kafka.** JetStream is lighter to operate and a credible choice for smaller deployments; Kafka wins at very high throughput and for its mature partition/consumer-group tooling. The design is written to either — the abstraction the workers depend on is "durable, partitioned, replayable log."

## 12. Trade-offs & when to choose

**Strengths.** Highly scalable and decoupled; native event-sourcing → replay/idempotency "for free"; resilient with no central bottleneck; workers scale independently; a natural fit for async, long-running, high-fan-out workloads.

**Weaknesses.** Emergent behavior is **hard to debug and govern** (the survey-flagged choreography cost); requires operating a durable broker; eventual consistency complicates global reasoning and HITL coordination; answering "what is the run doing right now?" needs reconstruction from the log.

**Choose when** throughput, decoupling, and replay dominate: many concurrent agents, event-native async domains, and a team comfortable operating Kafka/NATS. **Avoid when** you need a thinnest-possible v0 (choose Design 3) or strong centralized governance/HA with a single reconciled view (choose Design 1).

## 13. Evolution path

The three designs **compose**. A credible production end-state is a **Kubernetes control plane (Design 1) that schedules these choreographed worker pools** over the message pool: K8s gives the worker pools placement, quotas, and HA, while the bus gives them decoupling and event-sourcing — the reconciler manages pool *capacity* while choreography manages run *flow*. Independently, **Design 3's Agent-OS kernel can become the per-node worker runtime** inside a Planner/Executor/Reviewer pod, contributing its syscall chokepoint for metering and its context-snapshot/virtual-memory machinery to individual workers. A pragmatic trajectory: **start on Design 3** for the v0 POC ([[0001-agent-os-kernel-for-thinnest-poc]]), adopt **this bus** when fan-out/throughput dominate, and wrap it in **Design 1** when enterprise governance/HA dominate.

## 14. Traceability

| Component | Wiki concept(s) | Source paper(s) |
|---|---|---|
| Admission / SOP Intake | [[standard-operating-procedure]], [[agent-as-a-service]] | [[metagpt-sop]] |
| Durable Shared Message Pool | [[communication-topology]], [[orchestration-vs-choreography]], [[config-propagation]] | [[metagpt-sop]] |
| Event Store | [[state-graph]], [[desired-vs-actual-state]] | [[aios]] |
| Planner / Executor Workers | [[react-loop]], [[react-loop|plan-then-execute]], [[agent-action]], [[single-vs-multi-agent]] | [[rewoo]], [[agentbench]] |
| Reviewer/Critic Worker | [[cascading-hallucination]], [[eval-harness]], [[multi-agent-communication]] | [[gaia]], [[swe-bench]] |
| Guardrail Interceptor | [[guardrails]], [[structured-output-contracts]] | [[nemo-guardrails-programmable-rails]] |
| Eval Service | [[eval-harness]] | [[swe-bench]], [[gaia]], [[agentbench]] |
| Saga / Compensation Coordinator | [[self-correction-loop]], [[hitl-hotl-hic]] | [[agentbench]] |
| Model Router | [[model-routing]] | [[aios]] |
| Memory / Tool Registry services | [[agent-memory]], [[tool-registry]], [[tool-selection]], [[api-hallucination]] | [[aios]] |
| Idempotency / Dedup Guard | [[leases-and-fencing]] | [[aios]] |
| Subscriber / role-profile routing | [[agent-profile]], [[agent-coordination]] | [[metagpt-sop]] |
| Observability (from event log) | [[agent-observability]] | [[agentbench]] |

> Cross-design links: [Design 1 — Kubernetes-native](../01-kubernetes-native/README.md) · [Design 3 — Agent-OS Kernel](../03-agent-os-kernel/README.md) · [comparison index](../README.md) · open questions: [[open-questions]].
