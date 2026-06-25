# Design 1 — Kubernetes-native Control Plane

**Stance:** maximal control-plane discipline. The platform *is* a Kubernetes-style control plane: users declare **Agent/Workflow/Tool CRDs** (desired state), and **controllers reconcile** the actual run-state toward them. Agents run as pods on worker nodes; the analogy from `wiki/views/architecture.md` is taken literally.

> The "declarative SOP + reconciler" thesis at full strength — the opposite of AutoGen's [[conversation-programming]] "no control plane" stance.

📖 **[Full design document → `DESIGN.md`](DESIGN.md)** — architecture walk-through, component catalogue, data/state model, runtime flows (happy-path · failure-recovery · idempotent-replay · reconcile-watch), failure modes, cross-cutting concerns, deployment, trade-offs, traceability. Extra diagrams in [`diagrams/`](diagrams/).

## Diagrams (C4)
| Level | Source | Rendered |
|---|---|---|
| C1 Context | [`context.puml`](context.puml) | [`rendered/C1-kubernetes-native-context.svg`](rendered/C1-kubernetes-native-context.svg) |
| C2 Container | [`container.puml`](container.puml) | [`rendered/C2-kubernetes-native-container.svg`](rendered/C2-kubernetes-native-container.svg) |
| C3 Component (Reconciler) | [`component.puml`](component.puml) | [`rendered/C3-kubernetes-native-component.svg`](rendered/C3-kubernetes-native-component.svg) |

![Container view](rendered/C2-kubernetes-native-container.svg)

## Components → wiki concepts
| Container | Concept | K8s analog |
|---|---|---|
| API Server (CRDs) | `desired-vs-actual-state`, `agent-profile`, `standard-operating-procedure` | kube-apiserver |
| State Store (event-sourced) | `state-graph`, durable run-state (#3) | etcd |
| Scheduler + Model Router | `agent-scheduling`, `model-routing` | kube-scheduler |
| Controller-Manager | `reconciliation-loop`, `self-correction-loop` | controller-manager |
| Guardrail Admission Webhook | `guardrails`, `api-hallucination`, `hitl-hotl-hic` | admission webhooks |
| Eval Harness | `eval-harness` | *(no clean analog)* |
| Tool Registry | `tool-registry`, `tool-selection` | resource registry |
| Agent Runtime | `agent-lifecycle`, `react-loop` | kubelet |
| Agent Memory Store | `agent-memory`, `virtual-context-management` | — |
| Lease & Fencing (component) | `leases-and-fencing` | node leases |

## How it answers the open questions
- **#1 (mid-run failure):** the Reconciler's `Self-Correction Handler` → `Compensation/Saga Handler` → `HITL Escalation`, with a `Checkpoint/Resume Coordinator`. Failures are reconciled, not dropped.
- **#2 (orchestration vs choreography):** **orchestrated** — a single logical control plane owns scheduling/lifecycle; workers execute. Auditable, predictable.
- **#3 (idempotency/replay):** event-sourced **State Store** + **Lease & Fencing Manager** for exactly-once step execution.
- **#4 (multi-tenancy/cost):** namespaces + RBAC + ResourceQuota analogs; `Model Router` for per-step cost; `agent-as-a-service` is native.
- **#5 (thinnest POC):** ❌ **worst fit** — heavy (needs a cluster, CRDs, operators). This is the *destination*, not the v0.

## Trade-offs
**Strengths:** most operationally mature; best governance, multi-tenancy, and HA; leverages the entire K8s ecosystem (RBAC, quotas, operators, GitOps). Strongest answer to #4 and durability.
**Weaknesses:** heaviest to build and operate; CRD/operator scaffolding is slow to iterate; overkill for early validation; the stochastic-agent reconcile semantics (compensation, eval-gated convergence) are net-new on top of K8s primitives.

**Choose when:** enterprise / K8s-native org, many tenants, strong compliance + audit needs, long-lived platform.
