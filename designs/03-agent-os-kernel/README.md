# Design 3 — Agent-OS Kernel

**Stance:** treat the agent runtime as an **operating system**. Agent apps never touch resources directly — they issue **typed system calls** (LLM / memory / storage / tool), and a single-node **kernel** schedules, snapshots, budgets, and governs everything. Directly models [[aios|AIOS]] (kernel modules) + [[memgpt|MemGPT]] (virtual-context memory). The lightest design and the **best fit for the thinnest POC**.

> Note the key tension from the ingest: AIOS/MemGPT are *operating systems* (imperative request/response), not *control planes* (declarative reconciliation). This design adopts their mechanisms as the runtime and keeps a thin declarative/reconcile layer above the syscall dispatcher (the `Guardrail/Eval Rails` + scheduler form the proto-reconciler).

📖 **[Full design document → `DESIGN.md`](DESIGN.md)** — incl. an **Implementation blueprint (v0 POC)** mapping every module + flow to [[0001-agent-os-kernel-for-thinnest-poc|ADR-0001]]'s 6 acceptance criteria (syscall API sketch + event-log schema). Runtime flows (happy-path · failure-recovery · idempotent-replay · syscall-preemption) and extra diagrams in [`diagrams/`](diagrams/).

## Diagrams (C4)
| Level | Source | Rendered |
|---|---|---|
| C1 Context | [`context.puml`](context.puml) | [`rendered/C1-agent-os-kernel-context.svg`](rendered/C1-agent-os-kernel-context.svg) |
| C2 Container | [`container.puml`](container.puml) | [`rendered/C2-agent-os-kernel-container.svg`](rendered/C2-agent-os-kernel-container.svg) |
| C3 Component (Kernel) | [`component.puml`](component.puml) | [`rendered/C3-agent-os-kernel-component.svg`](rendered/C3-agent-os-kernel-component.svg) |

![Component view](rendered/C3-agent-os-kernel-component.svg)

## Components → wiki concepts
| Kernel module | Concept |
|---|---|
| Syscall Dispatcher | `llm-system-call`, `agent-operating-system` |
| Agent Scheduler | `agent-scheduling` (FIFO/RR + preemption), cost budgets (#4) |
| Context Manager | `context-snapshot-restore` (checkpoint/resume) |
| Memory Manager | `virtual-context-management`, `agent-memory` |
| Storage Manager | event log + archival → `state-graph` (#3) |
| Tool Manager | `tool-registry`, `tool-selection`, `api-hallucination` check |
| Access Manager | `agent-access-control`, `hitl-hotl-hic` |
| Model Router | `model-routing` |
| Guardrail / Eval Rails | `guardrails`, `eval-harness` |
| SDK + Adapters | `react-loop`, `conversation-programming` (adapts existing frameworks) |

## How it answers the open questions
- **#1 (mid-run failure):** scheduler **preemption + Context Manager snapshot/restore** = checkpoint-resume for a stochastic run (suspend → remediate → resume); `Guardrail/Eval Rails` gate per syscall.
- **#2 (orchestration vs choreography):** **orchestrated** (central kernel), single-agent-first; multi-agent via multiple apps over one kernel — but **single-node**, no inter-node choreography.
- **#3 (idempotency/replay):** Storage Manager event log + snapshots — but single-node; a distributed/HA story is future work.
- **#4 (multi-tenancy/cost):** ✅ **best metering chokepoint** — the **syscall** is the single point to meter/throttle/authorize/route; scheduler budgets + Access Manager privilege groups + Model Router.
- **#5 (thinnest POC):** ✅ **best fit** — maps almost 1:1 to the converged POC shape in [[open-questions]] #5 (ReAct loop + one tool + DB-backed memory + event log + one rail + one HITL gate). This is the natural home for **ADR-0001**.

## Trade-offs
**Strengths:** simplest to build and iterate; the syscall chokepoint gives the cleanest metering/governance surface; runs on a single node (even on-device/edge); directly realizes the thinnest POC.
**Weaknesses:** **single-node** — no native distribution, HA, or horizontal scale; multi-tenancy is coarser (process-level); becomes a bottleneck at fleet scale → would need to evolve toward Design 1 or 2.

**Choose when:** v0 / POC, single-tenant or edge, fast iteration. **Recommended starting point** — evolve to Design 1 (enterprise) or Design 2 (scale) once validated.
