---
type: decision
adr: 1
status: Proposed
created: 2026-06-25
updated: 2026-06-25
tags: [adr, poc, architecture, agent-os-kernel]
deciders: [user]
---

# ADR-0001 — Adopt the Agent-OS Kernel (Design 3) for the v0 thinnest reconciler POC

> **Status: Proposed (draft)** · 2026-06-25 · supersedes nothing · drives the first build.

## Context
The north star is **idea → architecture → spec → a thin working reconciler POC**. The corpus (30 papers + 2 seed transcripts) is fully ingested and the design space is decision-bearing: three candidate architectures are written up with C4 diagrams —
[Design 1 · Kubernetes-native](../../designs/01-kubernetes-native/README.md),
[Design 2 · Event-driven mesh](../../designs/02-event-driven-mesh/README.md),
[Design 3 · Agent-OS kernel](../../designs/03-agent-os-kernel/README.md).

[[open-questions]] **#5** has converged on a single thinnest-POC shape across 10+ sources, and risk **R2** (apparatus-as-substitute) says: stop accumulating wiki, **build the reconciler**. This ADR picks the architecture for v0 and scopes it tightly.

## Decision drivers
- **Speed to a working loop** — v0 must validate the core *declarative-spec → reconcile → eval/HITL* loop, not productionize a platform (R2).
- **A single enforcement chokepoint** — we want one place to attach guardrails, eval, metering, and routing.
- **Direct mapping to the converged #5 spec** — minimize translation risk.
- **Cheap to iterate** — single developer, fast inner loop, no cluster/broker ops.
- **An honest evolution path** — v0 must not be a dead end.

## Considered options
| Option | Summary | Why not for v0 |
|---|---|---|
| **Design 1 — K8s-native** | Declarative CRDs + operator/reconciler; agents as pods. | Heaviest: needs a cluster, CRDs, operators. Best *destination* for enterprise governance/HA, but slow to iterate — overkill to validate the loop. |
| **Design 2 — Event-driven mesh** | Durable shared message pool; event-sourced; choreographed workers. | Best at scale + native replay, but a durable broker (Kafka/NATS) + emergent debuggability is real infra for a v0; choreography is harder to reason about while the core loop is unproven. |
| **Design 3 — Agent-OS kernel** ✅ | Single-node AIOS/MemGPT-style kernel: typed **syscalls**, scheduler, context-snapshot, virtual-context memory, model routing. | **Chosen.** Lightest; the **syscall is the single chokepoint**; maps ~1:1 to the #5 spec; single process, fast iteration. |
| Keep ingesting / no build | Continue corpus/wiki work. | Rejected — triggers risk **R2**. |

## Decision
**Adopt Design 3 (Agent-OS Kernel) as the architecture for the v0 thinnest reconciler POC.** Build a single-node kernel where a declared **AgentSpec** is the desired state, agent logic issues typed **[[llm-system-call|syscalls]]**, and a thin reconcile layer above the syscall dispatcher drives the run to a terminal state under guardrail/eval/HITL control.

### What "the thin reconciler" means in v0
A declarative **AgentSpec** (`agent-profile` + goal + tool grant + acceptance check) is submitted. The kernel runs the [[react-loop|perceive→reason→act]] loop; the reconciler compares actual run-state to the desired terminal state and drives toward it — gating each action at the syscall boundary, snapshotting before risky actions, and escalating to HITL / self-correction on failure. This is the [[reconciliation-loop]] realized over a stochastic actor on one node.

### The converged POC shape (from [[open-questions]] #5)
- single-agent **[[react-loop|ReAct]]** loop over a declared **[[agent-profile]]**
- **one tool** via a small **[[tool-registry]]** + retrieval **[[tool-selection]]**, called through the **[[tool-calling|`<API>…→…</API>`]]** pause/execute/resume contract
- **DB-backed [[agent-memory]]** with an append-only **event log** (recall) + vector archival
- **one in-loop evaluator** ([[eval-harness]]) gated at the **[[agent-action|action boundary]]**
- **one programmable [[guardrails|guardrail]]** (structured-output + registry-membership [[api-hallucination|hallucination]] check)
- **one [[hitl-hotl-hic|HITL]] gate** on the single irreversible action
- **[[context-snapshot-restore|snapshot/restore]]** for suspend → remediate → resume

### Reference workflow (the one end-to-end task)
**E-commerce refund triage** — the worked example in both seed transcripts:
`intent → [tool: order-status lookup] → conditional → issue-refund (HITL-gated)`.
It exercises every primitive: structured-output (status), guardrail (validate/hallucination-check the tool output), HITL (approve the irreversible refund), eval (exact-match on the routing decision), and idempotency (the refund side-effect must not double on replay).
> ⚠️ **This is the one sub-decision to confirm** — the workflow is a *swappable reference workload* (alternatives: research/doc-QA with a search tool, or GitHub-issue triage). The ADR's architectural decision (Design 3) does not depend on it.

### Opinionated v0 tech defaults (swappable)
Python · single process · **SQLite** event log + local vector store (chroma/sqlite-vec) for archival memory · one model behind a **[[model-routing|router stub]]** (SLM-first) · FastAPI for the SDK/HTTP boundary · a simple code/Colang-style validator for the guardrail.

## Scope
**In scope (v0):** single-agent kernel; syscall dispatcher; one tool; DB-backed memory + event log; one guardrail; one eval gate; one HITL gate; context snapshot/restore; per-syscall telemetry (finish-reason).
**Out of scope (deferred):** multi-agent / [[communication-topology|topologies]] (#2); distribution / HA / multi-node; full multi-tenancy + [[agent-as-a-service]] billing; a real model fleet + learned router; compensation/saga beyond snapshot-resume; the K8s (Design 1) and bus (Design 2) deployments.

## Definition of done (acceptance criteria)
1. Submit an **AgentSpec**; the kernel runs the reference workflow end-to-end via the ReAct loop using exactly **one registered tool**.
2. Every tool call is validated at the **syscall boundary**; an injected malformed/hallucinated call is **blocked → self-corrected** (re-prompt with the error), not executed.
3. The irreversible action **pauses at the HITL gate**; on approve it **resumes from snapshot**.
4. **Idempotency:** killing the run mid-action and re-running **replays from the event log to the last checkpoint without duplicating the refund side-effect**.
5. An **eval gate** (exact-match on the decision) scores the run; a typed **finish-reason** ([[agent-observability]]: Complete / Invalid-Format / Invalid-Action / Task-Limit) is recorded.
6. The full run is **replayable** from the event log.

## Consequences
**Positive:** fastest path to a working loop; the syscall chokepoint gives the cleanest place to grow guardrails/eval/metering/routing; runs anywhere (incl. edge); proves #1, #3, #5 and partially #4 on day one.
**Negative / risks:** single-node — no distribution/HA/horizontal scale; coarse (process-level) multi-tenancy; the kernel is a bottleneck at fleet scale. **Mitigation:** the kernel is designed as the **per-node agent runtime** that later slots into Design 1 (as the kubelet-analog) or Design 2 (as a worker), so v0 is not a dead end.

### Open questions: proved vs deferred
| OQ | v0 outcome |
|---|---|
| #1 mid-run failure | **Proved** — snapshot/restore + self-correct + HITL |
| #3 idempotency/replay | **Proved (single-node)** — event log + idempotent tool effect |
| #5 thinnest POC | **This IS the answer** |
| #4 multi-tenancy/cost | **Partial** — syscall metering + router stub; full tenancy deferred |
| #2 orchestration vs choreography | **Deferred** — single-agent v0 |

## Related
- Designs: [Design 3 (chosen)](../../designs/03-agent-os-kernel/README.md) · [comparison index](../../designs/README.md)
- Sources: [[aios]] · [[memgpt]] · [[react]] · [[toolllm]] · [[nemo-guardrails-programmable-rails]] · [[gaia]]
- Concepts: [[agent-operating-system]] · [[llm-system-call]] · [[agent-scheduling]] · [[context-snapshot-restore]] · [[virtual-context-management]] · [[reconciliation-loop]] · [[desired-vs-actual-state]] · [[tool-registry]] · [[guardrails]] · [[eval-harness]] · [[hitl-hotl-hic]]
- Views: [[architecture]] · [[open-questions]] (#5)
