---
title: "Design 1 — Kubernetes-native Control Plane"
design: k8s
status: candidate
tags: [design, control-plane, kubernetes]
---

# Design 1 — Kubernetes-native Agentic Control Plane

> Companion to [`README.md`](README.md). C4 sources: [`context.puml`](context.puml) · [`container.puml`](container.puml) · [`component.puml`](component.puml). Sequence/deployment sources live in [`diagrams/`](diagrams/). See the cross-design index at [`../README.md`](../README.md).

## 1. Summary & design stance

This design takes the [[architecture|control-plane analogy]] **literally**: the Agentic Platform *is* a Kubernetes-style [[control-plane]]. Operators do not imperatively drive agents; they **declare desired state** as `Agent`, `Workflow`, and `Tool` custom resources (CRDs), and a fleet of controllers continuously **reconciles** the actual run-state toward that spec. Agents run as pods on worker nodes; the control plane owns scheduling, admission, and lifecycle. It is the maximal-discipline answer in the design space — the deliberate opposite of a "no control plane" conversational stance.

The stance rests on three load-bearing commitments. First, **[[desired-vs-actual-state|declarative desired state]] plus a [[reconciliation-loop]]**: every run is a convergence problem, not a script, so partial failures are *reconciled* rather than dropped. Second, **[[orchestration-vs-choreography|orchestration]]**: a single logical control plane owns scheduling and lifecycle, which buys auditability and predictability at the cost of a central dependency. Third, **durable, [[state-graph|event-sourced]] run-state with [[leases-and-fencing]]**, which is what makes idempotent replay and exactly-once side effects achievable under stochastic agent behaviour.

The design is strongest where the source literature is weakest: governance, multi-tenancy, HA, and durable recovery. It is *worst* for a thinnest-POC ([[open-questions|#5]]) — it needs a cluster, CRDs, and operators before it does anything. It is therefore positioned as the **destination**, not the v0 (see [[0001-agent-os-kernel-for-thinnest-poc]] and §13).

## 2. Problem context, goals & non-goals

Stochastic LLM agents fail in ways deterministic services do not: they hallucinate tool calls ([[api-hallucination]]), emit malformed structured output, loop, exceed context windows, and produce non-reproducible trajectories. Running *fleets* of them for many tenants, with audit and cost control, is an operations problem the agent-framework literature largely ignores. Kubernetes already solved the analogous problem for containers — declarative intent, reconciliation, scheduling, admission, quotas, RBAC. This design asks: *what if we inherit that machinery wholesale and add only the stochastic-agent-specific semantics on top?*

**Goals.** (1) Declarative [[standard-operating-procedure|SOP]]/workflow as desired state; (2) durable run-state that survives crashes and supports replay ([[open-questions|#3]]); (3) bounded, auditable recovery from mid-run failure ([[open-questions|#1]]); (4) first-class multi-tenancy and cost governance ([[open-questions|#4]]); (5) inline [[guardrails]] + [[eval-harness|eval]] gating on every [[agent-action]].

**Non-goals.** Single-node / edge deployment (that is [Design 3](../03-agent-os-kernel/README.md)); emergent [[orchestration-vs-choreography|choreography]] and maximal decoupling (that is [Design 2](../02-event-driven-mesh/README.md)); being the cheapest thing to stand up for a demo. We also do not attempt to *replace* Kubernetes primitives where they already fit — we reuse RBAC, namespaces, ResourceQuota, leader election, and informers rather than reinventing them.

## 3. Architecture walk-through (Context → Container → Component)

**Context (C1).** The platform is one system boundary. Two human roles touch it: the **Platform Engineer**, who applies CRDs via `kubectl`/API, and the **Human Approver**, who clears [[hitl-hotl-hic|HITL]] gates. Four external systems sit outside: the **Model/LLM fleet** (the agent "brain"), **External Tools & APIs** (the side-effect surface), an **Observability backend**, and an **Identity Provider** (OIDC → tenant identity). The platform routes inference, validates and issues tool calls, and emits traces.

![Context (C1)](rendered/C1-kubernetes-native-context.svg)

**Container (C2).** Inside the cluster boundary, the front door is the **API Server** (CRDs). The **State Store** is event-sourced (etcd/Postgres) and holds both desired spec and actual run-state as an append-only log. The **Controller-Manager (Reconciler)** runs the loops that drive actual→desired. The **Scheduler + Model Router** binds steps to runtimes and picks the cheapest capable model. The **Guardrail Admission Webhook** is the inline per-action gate; it defers acceptance to the **Eval Harness**. The **Tool Registry** is the versioned, retrieval-backed catalogue. **Agent Runtime** pods are the kubelet analog running the [[react-loop|ReAct loop]]; each reads/writes the **Agent Memory Store**. An **Observability/Tracing** container exports everything via OTLP.

![Container (C2)](rendered/C2-kubernetes-native-container.svg)

**Component (C3).** Zooming into the Controller-Manager: a **Workflow Controller** (informer/watch) enqueues reconcile keys; the **Reconcile Loop** diffs the [[state-graph]] and decides the next action. Failure handling is a chain — **Self-Correction Handler** ([[self-correction-loop]], bounded re-prompt) → **Compensation/Saga Handler** (roll back side effects) → **HITL Escalation Controller** (pause for a human). Cross-cutting modules support all of these: the **Lease & Fencing Manager** ([[leases-and-fencing]]), **Backoff + Jitter Retry** ([[retry-backoff-jitter]]), and the **Checkpoint/Resume Coordinator** ([[context-snapshot-restore]]).

![Component — Reconciler (C3)](rendered/C3-kubernetes-native-component.svg)

## 4. Component catalogue

| Container / Component | Responsibility | Interface | Key decisions |
|---|---|---|---|
| **API Server** (Go) | Declarative front door for `Agent`/`Workflow`/`Tool` CRDs; authn/z; the single point of entry | `kubectl`/HTTPS in; gRPC to State Store | Spec is [[desired-vs-actual-state\|desired state]] only; validation/mutation runs as admission plugins ([[structured-output-contracts]]) |
| **State Store** (etcd/Postgres, event-sourced) | Durable desired spec + actual run-state as an append-only event log → [[state-graph]] | watch + gRPC | Event-sourcing chosen over CRUD so replay/idempotency ([[open-questions\|#3]]) is native; etcd for spec, Postgres for the high-volume run-state log |
| **Scheduler + Model Router** (Go) | Binds workflow steps to runtimes; routes each step to the cheapest capable model | gRPC | [[agent-scheduling]] + [[model-routing]] fused: placement and model choice are one decision so cost is a scheduling input |
| **Controller-Manager / Reconcile Loop** (Go) | Diffs desired vs actual; drives convergence; orchestrates failure handling | watch/gRPC | Level-triggered, idempotent [[reconciliation-loop]]; leader-elected for HA |
| **Guardrail Admission Webhook** (Go + Colang) | Inline per-action gate: schema/[[structured-output-contracts\|structured-output]] validation, policy/PII, [[api-hallucination\|hallucination]] check, HITL trigger | gRPC (admit/reject) | Programmable rails ([[nemo-guardrails-programmable-rails]]); *every* [[agent-action]] passes through — the chokepoint for safety |
| **Eval Harness** (Python) | Acceptance gates: exact-match golden tasks, execution/test-grounded, LLM-as-judge | gRPC | [[eval-harness]] gates convergence *and* [[model-routing]]; admission defers acceptance here |
| **Tool Registry** (Postgres + vector index) | Versioned tool/API catalogue; retrieval-based [[tool-selection]]; freshness via [[config-propagation]] | gRPC | Vector index enables [[tool-selection]] at scale; versioning bounds [[api-hallucination]] |
| **Agent Runtime** (Python pod) | kubelet analog: runs perceive→reason→act ([[react-loop]]); executes admitted tool calls | gRPC + HTTPS | Stateless between steps; all durable state lives in the log + memory store |
| **Agent Memory Store** (Vector DB + event log) | Tiered [[agent-memory]] (working/recall/archival); recency·relevance·importance retrieval | gRPC | Memory is durable + replayable, not in-process — required for crash recovery |
| **Workflow Controller** (informer/watch) | Watches CRs + run-state events; enqueues reconcile keys | informer → work queue | Dedup + rate-limit at the queue |
| **Self-Correction Handler** | On guardrail/eval failure: re-prompt with the error, bounded N | internal | [[self-correction-loop]]; N is the Task-Limit guard (§8) |
| **Compensation/Saga Handler** | On terminal failure: roll back / compensate side-effecting steps | internal + event append | Compensation, *not* restart — side effects already happened |
| **HITL Escalation Controller** | Pauses run, packages context as approval ticket, resumes on response | internal + Approver API | [[hitl-hotl-hic]]; pause is a first-class run state |
| **Lease & Fencing Manager** | TTL leases for exactly-once step execution; prevents split-brain / double tool-calls | internal | [[leases-and-fencing]] with monotonic fencing tokens |
| **Backoff + Jitter Retry** | Resilient retries for transient scheduler/tool/LLM failures | internal wrapper | [[retry-backoff-jitter]]; only transient classes retry |
| **Checkpoint/Resume Coordinator** | Snapshot/restore in-flight run-state for suspend-remediate-resume | internal + event append | [[context-snapshot-restore]]; checkpoints are events |

## 5. Data & state model

**Desired state — CRD specs.** Three custom resources express intent. An `Agent` CR is the [[agent-profile]]: persona/system prompt, allowed tool refs, model class/budget, memory policy, and guardrail policy refs. A `Workflow` CR is the declarative [[standard-operating-procedure|SOP]] ([[metagpt-sop]]): an ordered/branching DAG of steps, each naming an agent, inputs, an acceptance/eval gate, and a compensation handler. A `Tool` CR registers a tool into the [[tool-registry]] (schema, version, side-effect class, RBAC scope). Specs carry only *desired* state; `status` subresources carry observed state (`phase`, `observedGeneration`, conditions), exactly as core Kubernetes does.

```yaml
# Workflow CR (desired state — illustrative)
apiVersion: agents.platform/v1
kind: Workflow
metadata: { name: triage-run, namespace: tenant-acme }
spec:
  steps:
    - id: classify
      agentRef: triage-agent
      modelBudget: { class: small, maxTokens: 4000 }
      acceptance: { eval: golden:triage-v3, judge: rubric:triage }
      compensation: noop
    - id: remediate
      agentRef: fixer-agent
      dependsOn: [classify]
      acceptance: { eval: exec:tests }
      compensation: saga:rollback-ticket
status:
  phase: Running
  observedGeneration: 7
  conditions: [{type: AdmissionPassed, status: "True"}]
```

**Actual state — event-sourced run-state.** The run is a [[state-graph]] materialised from an append-only event log. Each event is `{runId, stepId, type, seq, fenceToken, idemKey, payload, ts}`. Event types include `RunCreated`, `StepStarted`, `StepObservation`, `StepRejected`, `Checkpoint`, `Compensation`, `RunComplete`. Run-state is a *fold* over these events, which is what makes **replay** (§6) and **idempotency** ([[open-questions|#3]]) native rather than bolted on — the log is the source of truth, the materialised view is a cache.

**Agent memory model.** [[agent-memory]] is tiered: **working** (the current context window / scratchpad, ephemeral), **recall** (recent run history, retrieved by recency·relevance·importance), and **archival** (long-term vector store). The Memory Store persists all three durably and ties them to the event log so a resumed run reconstructs the same context.

**Tool-registry schema.** Each registry entry is `{name, version, jsonSchema, sideEffectClass, rbacScope, embedding, deprecated}`. The embedding powers retrieval-based [[tool-selection]]; `sideEffectClass` (read / idempotent-write / non-idempotent-write) drives the saga and idempotency logic; `version` + `deprecated` bound [[api-hallucination]] by ensuring the model only ever sees current, valid signatures via [[config-propagation]].

## 6. Key runtime flows

**Reconcile tick (steady state).** The core control loop is level-triggered. An informer watches the State Store; any spec or run-state change enqueues a (deduplicated) reconcile key. The Reconcile Loop dequeues, diffs desired vs actual, and either no-ops (converged, record `observedGeneration`) or takes exactly one step toward desired and requeues with rate-limited backoff. This is the [[reconciliation-loop]] beating once per change.

![Reconcile tick](rendered/S-reconcile-k8s.svg)

**Happy path.** An engineer applies a `Workflow` CR; the API Server persists the spec and appends `RunCreated`. The watch fires, the Reconciler diffs, and asks the Scheduler to bind the first step to a runtime and a model. The Agent Runtime runs a [[react-loop|ReAct]] step, proposes a tool call, and submits it to Admission, which defers to the Eval gate; on pass, the action is admitted and a `StepObservation` is appended. The new event re-triggers reconcile; when actual == desired, the Reconciler appends `RunComplete`. Events are appended throughout — the log is never a side channel.

![Happy path](rendered/S-happy-k8s.svg)

**Failure recovery.** A mid-run tool call is **rejected** by a guardrail/eval gate. The Reconciler routes it to the **Self-Correction Handler**, which re-prompts with the error (bounded N — [[self-correction-loop]]). If it still fails at N, the design branches: the recoverable branch **checkpoints** the run, raises a **HITL** ticket, pauses, and resumes from the checkpoint on human approval; the unrecoverable branch hands off to the **Compensation/Saga Handler**, which appends compensation events to roll back side-effecting steps (compensate, never blind-restart).

![Failure recovery](rendered/S-failure-k8s.svg)

**Idempotent replay.** An Agent Runtime crashes mid side-effecting tool call. Its TTL **lease expires**; the Lease & Fencing Manager reports the step orphaned. The Reconciler replays the event log to the last checkpoint, acquires a *fresh* lease with a higher fencing token (F2 > F1), and re-dispatches the step to a replacement runtime carrying the **same idempotency key**. The tool, keyed on that idemKey, returns the cached result if the effect already committed, or executes exactly once if it never did — so the side effect cannot double-fire. This is [[leases-and-fencing]] + event-sourcing delivering exactly-once semantics.

![Idempotent replay](rendered/S-replay-k8s.svg)

## 7. Open questions (#1–#5)

- **#1 — Mid-run failure (strong).** Met by the reconcile chain: [[self-correction-loop|Self-Correction]] → Compensation/Saga → [[hitl-hotl-hic|HITL]], with [[context-snapshot-restore|Checkpoint/Resume]]. Failure is a state to reconcile from, not a dropped run. See §6 and §8.
- **#2 — Orchestration vs choreography (orchestrated by design).** A single logical control plane owns scheduling and lifecycle ([[orchestration-vs-choreography]]). This is the explicit trade: auditability and predictability over decoupling. The central plane is the dependency cost; [Design 2](../02-event-driven-mesh/README.md) takes the opposite bet.
- **#3 — Idempotency / replay (strong).** Native: the event-sourced State Store + [[leases-and-fencing]] give replay-to-checkpoint and exactly-once step execution (§6 replay flow). This is one of the platform's net-new contributions over the source literature.
- **#4 — Multi-tenancy / cost (strong).** Namespaces + RBAC + ResourceQuota analogs isolate tenants; the [[model-routing|Model Router]] makes per-step cost a scheduling input; [[agent-as-a-service]] is native to the CRD/API surface (§9).
- **#5 — Thinnest POC (weak — worst fit).** Deferred. The design needs a cluster, CRDs, and operators before it runs anything, so it is the *destination*, not the v0. [[0001-agent-os-kernel-for-thinnest-poc|ADR-0001]] selects [Design 3](../03-agent-os-kernel/README.md) for v0; this design is the governance-driven evolution target (§13).

## 8. Failure modes & recovery

Mapping the [[agentbench|AgentBench]] finish-reason taxonomy onto this design's reconcile / admission / lease layers makes failure handling concrete and testable:

| Finish reason | Detected at | Reconciler response |
|---|---|---|
| **Context-Limit** | Agent Runtime / Memory Store | [[context-snapshot-restore\|Checkpoint]] + summarise working→recall memory; resume with compacted context; if irreducible, escalate to HITL |
| **Invalid-Format** | Guardrail Admission (schema gate) | Reject → [[self-correction-loop\|Self-Correction]] re-prompt with the [[structured-output-contracts\|schema error]] (bounded N) |
| **Invalid-Action** | Admission ([[api-hallucination\|hallucination]] / RBAC / [[tool-registry]] check) | Reject → re-prompt with valid tool signatures from the registry; persistent failure → saga/HITL |
| **Task-Limit** | Reconcile Loop (step/retry budget) | Stop at budget N; Compensation/Saga to roll back, then HITL — prevents [[cascading-hallucination]] loops |
| **Complete** | Eval Harness acceptance gate | Append `RunComplete`; run reconciled |

Two infrastructure failure classes sit beneath the taxonomy. **Runtime crash** is handled by the lease layer: an expired lease + fencing token + event replay (§6) recovers without double side-effects. **Control-plane node loss** is handled by leader election — a standby Controller-Manager resumes reconciliation from the durable log, since no run-state lives in controller memory. The invariant throughout: *all* durable state is in the event log, so every recovery path is a fold-and-continue.

## 9. Cross-cutting concerns

**Security & multi-tenancy.** Each tenant is a namespace with RBAC and a ResourceQuota (token/pod/step caps). The API Server enforces authz on CRD verbs; the external OIDC identity provider supplies tenant identity. The Guardrail Admission Webhook is a mandatory mutating/validating gate — no [[agent-action]] reaches an external tool without passing policy, PII, and RBAC-scope checks. Tool RBAC scopes in the registry bound what each agent may even attempt.

**Observability & tracing.** Every step emits thought/action/observation spans via OTel; finish-reason telemetry (§8) feeds dashboards; the event log itself is a complete, replayable audit trail ([[agent-observability]]). System-level (multi-agent) tracing correlates by `runId`.

**Cost / token budgeting.** Cost is a *scheduling input*: the [[model-routing|Model Router]] picks the cheapest model that passes the step's eval gate, and ResourceQuota caps per-tenant token spend. Per-step budgets in the CR (`modelBudget`) are enforced at admission.

**Guardrails + eval placement.** [[guardrails]] sit **inline** at admission (synchronous, blocking, per-action); [[eval-harness|eval]] sits **behind** admission as the acceptance authority and also gates model routing. This split keeps the fast safety check synchronous while letting richer acceptance logic (golden tasks, execution grounding, LLM-judge) live in a dedicated harness ([[swe-bench]], [[gaia]] as gate fixtures).

## 10. Deployment & operations

![Deployment](rendered/D-deploy-k8s.svg)

**Topology.** Control-plane nodes (HA, 3×, leader-elected) host the API Server, Scheduler+Router, Controller-Manager, Admission webhook, Eval Harness, and Tool Registry. A replicated/quorum **State Store tier** holds the event log. **Worker nodes** (autoscaled) run Agent Runtime pods inside per-tenant namespaces (RBAC + ResourceQuota) alongside the Memory Store. The Model fleet, external Tools, and Observability backend are external.

**HA.** Controllers are leader-elected; on a control-plane node loss a standby resumes from the durable log (no run-state in memory — see §8). The State Store runs with quorum replication.

**Scaling characteristics.** Worker pods scale horizontally with load (HPA on queue depth / token throughput). The Reconcile Loop scales via sharded work queues and per-namespace concurrency. The practical bottlenecks are the State Store write path (mitigated by separating the high-volume run-state log into Postgres) and admission/eval latency on the critical path (mitigated by caching eval verdicts and keeping guardrail rails cheap).

## 11. Technology choices

| Concern | Choice | Rationale | Alternatives |
|---|---|---|---|
| CRDs + controllers | **Go** (controller-runtime / Kubebuilder) | Native fit for informers, leader election, admission webhooks; reuses the whole K8s ecosystem | Rust (kube-rs) — less mature operator tooling |
| Spec store | **etcd** | Battle-tested watch semantics for desired state | Consul — fewer K8s-native integrations |
| Run-state log | **Postgres (event-sourced)** | High-volume append + replay + rich queries; decouples hot run-state from etcd | EventStoreDB; Kafka (→ converges toward [Design 2](../02-event-driven-mesh/README.md)) |
| Agent runtime | **Python pods** | Ecosystem for [[react-loop\|ReAct]], tool SDKs, model clients | TS/Node — weaker ML tooling |
| Guardrails | **Colang / programmable rails** | [[nemo-guardrails-programmable-rails\|Declarative rails]] map cleanly to an admission gate | Hand-rolled validators — less expressive |
| Eval | **Python harness** | Golden/exec/judge gates reuse existing eval libs | In-process checks — no isolation |
| Tool registry | **Postgres + pgvector** | One store for catalogue + retrieval [[tool-selection]] | Dedicated vector DB — extra moving part |
| Memory | **Vector DB + event log** | Tiered [[agent-memory]] with durable, replayable backing | In-process memory — loses crash recovery |
| Observability | **OpenTelemetry → Prometheus/Tempo/Grafana** | Standard, vendor-neutral [[agent-observability]] | Proprietary APM — lock-in |

The guiding principle: **reuse Kubernetes primitives wherever they fit (RBAC, quotas, leader election, informers, admission) and build net-new only for stochastic-agent semantics** (event-sourced run-state, compensation/eval-gated convergence, fencing for tool side-effects).

## 12. Trade-offs & when to choose

**Strengths.** Most operationally mature; best governance, multi-tenancy, and HA; inherits the entire K8s ecosystem (RBAC, quotas, operators, GitOps); the strongest answer to durability ([[open-questions|#3]]) and multi-tenancy/cost ([[open-questions|#4]]). Failure handling is principled and auditable.

**Weaknesses.** Heaviest to build and operate; CRD/operator scaffolding is slow to iterate; overkill for early validation; the stochastic-agent reconcile semantics (compensation, eval-gated convergence, fencing) are net-new *on top of* K8s primitives, so the "we just inherit Kubernetes" framing undersells the real work. The central control plane is a hard dependency and a [[orchestration-vs-choreography|coordination]] bottleneck.

**Choose when:** an enterprise / K8s-native org with many tenants, strong compliance and audit needs, and a long-lived platform horizon. **Avoid when:** you need a v0 next week, you are single-node/edge, or throughput/decoupling dominate over governance.

## 13. Evolution path

This design is the **governance destination**, not the starting point. Per [[0001-agent-os-kernel-for-thinnest-poc|ADR-0001]], the v0 should be [Design 3 — Agent-OS Kernel](../03-agent-os-kernel/README.md): cheapest to iterate, with the syscall as a clean chokepoint for metering, guardrails, and routing. Two composition paths lead here:

1. **Design 3 kernel as the per-node runtime.** The single-node AIOS/MemGPT-style kernel ([[aios]]) becomes the **Agent Runtime** inside a worker pod — the kubelet-analog runtime in this design's deployment. The kernel's context-snapshot and per-syscall metering slot directly under this design's Checkpoint/Resume and cost-budgeting concerns.
2. **Choreographed worker pools from Design 2.** Swapping the Postgres run-state log for a durable broker (Kafka) and letting workers consume events directly turns the worker tier into the [Design 2](../02-event-driven-mesh/README.md) choreographed mesh, with this design's control plane as the **thin orchestrator** over it. The cross-design index calls this the credible production end-state: a K8s control plane (1) scheduling choreographed worker pools (2), each pod running a kernel runtime (3).

The migration is incremental because all three share the same ontology (§[`../README.md`](../README.md)) — event-sourcing, [[model-routing]], [[guardrails]], [[tool-registry]], [[agent-memory]] — and differ only in *where the control-plane discipline lives*.

## 14. Traceability

| Component | Wiki concept(s) | Source paper(s) |
|---|---|---|
| API Server (CRDs) | [[desired-vs-actual-state]], [[agent-profile]], [[standard-operating-procedure]] | [[metagpt-sop]] |
| State Store (event-sourced) | [[state-graph]], [[context-snapshot-restore]] | — |
| Scheduler + Model Router | [[agent-scheduling]], [[model-routing]] | [[aios]] |
| Controller-Manager / Reconcile Loop | [[reconciliation-loop]], [[desired-vs-actual-state]] | — |
| Self-Correction Handler | [[self-correction-loop]], [[react-loop]] | [[agentbench]] |
| Compensation / Saga Handler | [[agent-action]] | — |
| HITL Escalation Controller | [[hitl-hotl-hic]] | — |
| Lease & Fencing Manager | [[leases-and-fencing]], [[health-checks-heartbeats]] | — |
| Backoff + Jitter Retry | [[retry-backoff-jitter]] | — |
| Checkpoint/Resume Coordinator | [[context-snapshot-restore]] | [[aios]] |
| Guardrail Admission Webhook | [[guardrails]], [[structured-output-contracts]], [[api-hallucination]], [[hitl-hotl-hic]] | [[nemo-guardrails-programmable-rails]] |
| Eval Harness | [[eval-harness]] | [[agentbench]], [[swe-bench]], [[gaia]] |
| Tool Registry | [[tool-registry]], [[tool-selection]], [[config-propagation]] | — |
| Agent Runtime | [[agent-lifecycle]], [[react-loop]], [[tool-calling]] | [[aios]] |
| Agent Memory Store | [[agent-memory]] | [[aios]] |
| Observability / Tracing | [[agent-observability]] | [[agentbench]] |
| Failure taxonomy (§8) | [[self-correction-loop]], [[cascading-hallucination]] | [[agentbench]] |

> Design family: [[architecture]] · [[open-questions]] · [[0001-agent-os-kernel-for-thinnest-poc]]. Siblings: [Design 2 — Event-driven Mesh](../02-event-driven-mesh/README.md) · [Design 3 — Agent-OS Kernel](../03-agent-os-kernel/README.md).
