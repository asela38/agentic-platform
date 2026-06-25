# Agentic Platform — Three Candidate Designs

Three distinct architectures for the **Agentic Control Plane**, each grounded in the ingested corpus (`raw/papers/`) and the synthesis wiki (`wiki/`). They occupy **different points in the design space** the wiki surfaced — they are not variations on one idea but three coherent answers to the same [[open-questions|open questions]].

Each design ships a full **C4** set (Context / Container / Component) as PlantUML, with rendered SVGs.

| # | Design | One-liner |
|---|---|---|
| 1 | [Kubernetes-native Control Plane](01-kubernetes-native/) | Declarative CRDs + operator/reconciler; agents as pods. The literal K8s analogy. |
| 2 | [Event-driven Choreographed Mesh](02-event-driven-mesh/) | Durable shared message pool; event-sourced state; choreographed workers + thin orchestrator. |
| 3 | [Agent-OS Kernel](03-agent-os-kernel/) | Single-node AIOS/MemGPT-style kernel: syscalls, scheduler, context-snapshot, virtual memory, model routing. |

## How they differ (the design axes)
| Axis | 1 · K8s-native | 2 · Event mesh | 3 · Agent-OS kernel |
|---|---|---|---|
| **Coordination** (#2) | Orchestration (central control plane) | Choreography + thin orchestrator | Orchestration (central kernel) |
| **Workflow definition** | Declarative CRDs / SOP | Declarative SOP → seed events | Imperative syscalls + SDK adapters |
| **Deployment surface** | Kubernetes cluster | Distributed + durable broker | Single node (incl. edge/on-device) |
| **Run-state model** (#3) | Event-sourced store + leases | **Native event-sourcing** (the log) | Event log + context snapshots |
| **Cardinality** | Multi-agent fleet | Many concurrent workers | Single-agent-first |
| **Multi-tenancy/cost** (#4) | Namespaces + quotas + router | Bus partitions + router | Syscall chokepoint + router |
| **Mid-run failure** (#1) | Reconcile → self-correct → saga → HITL | Interceptor + debate + saga events | Preempt + snapshot/restore + rails |
| **Cost lever** | ResourceQuota + model routing | Early-stop + model routing | Per-syscall metering + model routing |
| **Build cost / iteration** | High / slow | Medium / medium | **Low / fast** |
| **Best at** | Governance, HA, multi-tenancy | Scale, decoupling, replay | POC speed, metering, edge |
| **Weakest at** | v0 speed (overkill) | Debuggability (emergent) | Distribution / HA |
| **Thinnest-POC fit (#5)** | ❌ | ⚠️ | ✅ |

## Shared foundation
All three are **compositions of the same ontology** — `reconciliation-loop`, `agent-memory`, `tool-registry`, `guardrails`, `eval-harness`, `model-routing`, `agent-action` (the side-effect surface), `structured-output-contracts`. They differ in **where the control-plane discipline lives**: in CRDs+controllers (1), in the bus+interceptors (2), or in the kernel+syscalls (3). The platform's net-new contributions are constant across all three: **declarative spec + reconciliation, event-sourcing + idempotency + fencing under stochastic memory, and token/cost budgeting** (none solved by the source literature).

## Recommendation (an evolution path, not a single pick)
- **Start with Design 3 (Agent-OS Kernel)** for the v0 / **ADR-0001** thinnest reconciler POC — it maps almost 1:1 onto the converged POC shape and is the cheapest to iterate. The **syscall** is the cleanest place to attach metering, guardrails, and routing early.
- **Evolve to Design 1** when enterprise governance, HA, and multi-tenancy dominate (K8s-native org).
- **Evolve to Design 2** when throughput / decoupling / replay dominate (high-fan-out async workloads).

Designs 1 and 2 can also **compose**: a K8s control plane (1) that schedules choreographed worker pools over a message pool (2) is a credible production end-state. Design 3's kernel can become the **per-node agent runtime** inside either.

## Rendering
Diagrams use the C4-PlantUML stdlib (`!include <C4/C4_Context>` etc.). Rendered SVGs are committed under each design's `rendered/`. To regenerate:
```
java -jar plantuml.jar -tsvg -o rendered <design>/*.puml
```
