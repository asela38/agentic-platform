---
type: design
design: 3
slug: kernel
title: Agent-OS Kernel
status: chosen-v0-poc
tags: [design, agent-os-kernel, poc, aios, memgpt]
---

# Design 3 — Agent-OS Kernel

> The chosen v0 POC ([[0001-agent-os-kernel-for-thinnest-poc|ADR-0001]]). A single-node [[agent-operating-system|operating system]] for stochastic LLM agents: agents issue typed [[llm-system-call|system calls]] and a kernel schedules, snapshots, budgets, and governs every shared resource. See the [comparison index](../README.md) and the [[architecture|architecture view]].

## 1. Summary & design stance

Design 3 treats the agent runtime as an **operating system**. Agent applications never touch an LLM, a tool, a vector store, or the event log directly. They issue **typed system calls** — `llm`, `memory`, `storage`, `tool` — and a single-node **kernel** mediates all of them. This is the [[aios|AIOS]] kernel pattern (syscall dispatcher, scheduler, context/memory/storage/tool/access managers) fused with [[memgpt|MemGPT]]'s virtual-context memory, then wrapped in a thin declarative layer so the kernel is also a **reconciler**, not just an interpreter.

The stance is deliberately minimal. Where Design 1 spends its complexity budget on CRDs and controllers and Design 2 on a durable broker, Design 3 collapses the entire control surface onto **one chokepoint: the syscall boundary**. Everything the platform must do that the source literature does not — metering, idempotent replay, guardrail/eval gating, HITL escalation, model routing — attaches at that single seam. That is why it is the **lightest design and the best fit for the thinnest POC** ([[open-questions]] #5), and why it is the architecture [[0001-agent-os-kernel-for-thinnest-poc|ADR-0001]] selects for v0.

## 2. Problem context, goals & non-goals

The platform's north star is `idea → architecture → spec → a thin working reconciler`. v0 must validate the **declarative-spec → reconcile → eval/HITL** loop over a stochastic actor, on the cheapest possible substrate, with one enforcement chokepoint to grow guardrails and metering against.

A key tension from the ingest drives the design: **[[aios|AIOS]] and [[memgpt|MemGPT]] are operating systems, not control planes.** An OS is *imperative* — request/response, syscall-in/result-out. A control plane is *declarative* — you state desired state and a [[reconciliation-loop|reconcile loop]] drives toward it. Design 3 adopts the OS *mechanisms* (syscalls, scheduling, paging, snapshots) as its **runtime**, and adds a **thin declarative/reconcile layer above the syscall dispatcher**: an **AgentSpec** is the desired terminal state, and the `Scheduler` + `Guardrail/Eval Rails` together form the **proto-reconciler** that compares actual run-state to the spec's acceptance check and drives the run forward, gating each [[agent-action|action]] at the syscall seam.

**Goals.** (a) Run a single-agent [[react-loop|ReAct]] loop end-to-end from a declared [[agent-profile]]. (b) Gate and meter every resource access at the syscall boundary. (c) Prove mid-run recovery via [[context-snapshot-restore|snapshot/restore]] + [[self-correction-loop|self-correction]] + [[hitl-hotl-hic|HITL]]. (d) Prove idempotent replay from an event log on a single node. (e) Stay buildable by one developer in one process.

**Non-goals (deferred).** Multi-node distribution, HA, and horizontal scale; fine-grained multi-tenancy and [[agent-as-a-service]] billing; multi-agent topologies and inter-node choreography ([[orchestration-vs-choreography]] is answered "orchestrated, single-agent-first"); a real model fleet with a learned router; saga/compensation beyond snapshot-resume. These are where Designs 1 and 2 take over (§13).

## 3. Architecture walk-through (Context → Container → Component)

**Context (C1).** Two human roles — the **Agent Developer** (writes agent apps against the SDK, declares profiles + tool grants) and the **Human Approver** (confirms irreversible operations) — interact with one system, the **Agent-OS Kernel**. The kernel is the only thing that talks to the three externals: the **Model Fleet** (SLM + LLM — the schedulable "cores"), **External Tools & APIs**, and the **Observability Backend**. Every outbound call is per-syscall, routed by capability/cost, and metered.

![C1 — System Context](rendered/C1-agent-os-kernel-context.svg)

**Container (C2).** Inside a single node sit the **Agent Application(s)**, the **Kernel SDK + Framework Adapters** (which redirect existing ReAct/Reflexion/AutoGen/MetaGPT calls onto kernel syscalls without rewriting agent code), the **AIOS Kernel** process, the **Storage Backend** (SQLite/Postgres + vector DB holding the append-only event log + archival store), and an **Observability** sidecar emitting per-syscall traces and finish-reason telemetry. The SDK→kernel edge carries the typed syscalls; the kernel fans out to fleet, tools, and storage.

![C2 — Container](rendered/C2-agent-os-kernel-container.svg)

**Component (C3).** The kernel decomposes into nine modules behind the **Syscall Dispatcher**: the dispatcher (the metering + authorization chokepoint) routes authorized syscalls to the **Scheduler**, which time-slices a shared model via the **Model Router** and preempts/resumes long generations through the **Context Manager**. Memory syscalls flow to the **Memory Manager** (tiered + virtual-context paging) which evicts to the **Storage Manager** (event log + archival). Tool syscalls flow to the **Tool Manager** (registry + validation + hallucination check). The **Access Manager** authorizes and opens the HITL gate; the **Guardrail/Eval Rails** gate every output and, on failure, trigger a Context-Manager snapshot + self-correction.

![C3 — Component](rendered/C3-agent-os-kernel-component.svg)

## 4. Component catalogue

| Module | Responsibility | Interface (in → out) | Key decisions |
|---|---|---|---|
| **Syscall Dispatcher** | Decompose agent requests into typed, thread-bound syscalls; the single metering + authorization chokepoint | SDK syscall → routed to module; emits telemetry | One seam for all governance; every syscall carries `run_id`, `tenant`, `idempotency_key` |
| **Agent Scheduler** | FIFO/Round-Robin over syscalls; preemptive time-slicing of the shared model; per-tenant token/cost **budgets** | enqueued syscall → dispatched to router/module | Preemption requires resumability → couples tightly to Context Manager; budgets are the cost lever (#4) |
| **Context Manager** | [[context-snapshot-restore\|Snapshot/restore]] of in-flight generation → suspend → remediate → resume | `snapshot()→checkpoint_id`; `restore(id)` | Checkpoint *before* risky/irreversible actions; the unit of mid-run recovery (#1) |
| **Memory Manager** | Tiered working/recall memory; [[virtual-context-management\|virtual-context paging]]; warning/flush eviction + recursive summary | memory syscall → page-in/out via Storage | MemGPT model: the LLM context window is "RAM", archival is "disk"; eviction is LRU-K |
| **Storage Manager** | Persist evicted memory + the append-only **event log**; the **replay** source | append(event); `replay(run_id)→events` | Event log is the system of record ([[state-graph]], #3); single-node durability via SQLite |
| **Tool Manager** | [[tool-registry\|Tool registry]] + retrieval [[tool-selection\|selection]]; pre-execution arg validation; concurrency limits; [[api-hallucination\|hallucination]] (registry-membership) check | tool syscall → validated external call | A non-registered tool is a hallucination → blocked before execution, never called |
| **Access Manager** | Privilege-group [[agent-access-control\|RBAC]]; [[hitl-hotl-hic\|HITL]] confirmation gate for irreversible ops (delete/overwrite/spend) | authorize(group, syscall); open_gate(op) | Coarse process-level tenancy in v0; the irreversible-op gate is explicit, not heuristic |
| **Model Router** | Route each LLM syscall to the cheapest capable core | llm syscall → (SLM default \| LLM on demand) | [[slm-agentic-ai\|SLM-first]] ([[model-routing]]); a stub in v0, a learned router later |
| **Guardrail / Eval Rails** | Inline per-syscall structured-output + policy validation; acceptance gate (exact-match / execution / judge) | output → pass \| fail→snapshot+self-correct | [[nemo-guardrails-programmable-rails\|Programmable rails]] ([[guardrails]] + [[eval-harness]]); the proto-reconciler's gate |
| **SDK + Adapters** | Redirect existing framework calls onto syscalls; expose the typed API | framework call → typed syscall | Adapters mean agents keep their [[react-loop\|ReAct]] code; the kernel is transparent |

## 5. Data & state model

**Typed syscall taxonomy.** Four families, each a metered, authorized, gated call (signatures in §14):
- `llm.*` — `complete` / `embed` (routed to a core, budget-charged).
- `memory.*` — `read` / `write` / `search` (working/recall tiers; may page).
- `storage.*` — `append` / `replay` / `checkpoint` (the event-log + snapshot surface).
- `tool.*` — `call` (registry-validated, hallucination-checked, HITL-gated if irreversible).

**Event-log + archival schema.** The event log is append-only and the system of record (full schema in §14): `(run_id, seq, type, payload, ts, idempotency_key)`. `type` ∈ {`llm_call`, `tool_call`, `memory_op`, `decision`, `snapshot`, `hitl`, `finish`}. Archival memory is a separate **vector store** keyed `(run_id, mem_id, embedding, text, tier, created_ts, last_access_ts)` for semantic recall on page-in.

**Tiered memory model.** Three tiers, MemGPT-style: **working** (the live context window — "RAM", token-bounded), **recall** (recent evicted turns in the event log — "swap"), **archival** (summarized/embedded in the vector store — "disk"). [[virtual-context-management|Virtual-context paging]] watches occupancy: a **warning** threshold (~70%) triggers proactive summary; a **flush** threshold (~90%) force-evicts least-recently-used spans into recall/archival and replaces them with a recursive summary, so the context window never overflows — this is the in-design answer to the Context-Limit finish reason (§8).

**Tool-registry schema.** `(tool_id, name, json_schema, side_effect_class, irreversible: bool, embedding, privilege_group)`. `side_effect_class` ∈ {`read`, `write`, `irreversible`} drives both the HITL gate and idempotency requirements. The embedding powers retrieval-based [[tool-selection|selection]].

**AgentSpec (desired state).** The declarative input — the [[desired-vs-actual-state|desired state]] the reconciler drives toward:
```yaml
agentSpec:
  profile:        {role, system_prompt, persona}   # agent-profile
  goal:           "triage and refund order #123"
  toolGrants:     [order-status, issue-refund]      # privilege-scoped
  acceptanceCheck: {type: exact-match, on: decision} # eval gate
  budget:         {tokens: 50000, usd: 0.20}
  hitlOn:         [irreversible]                     # gate policy
```

## 6. Key runtime flows

**Happy path.** The AgentSpec is submitted via the SDK; the dispatcher opens a run, the Access Manager authorizes, the Scheduler dispatches an `llm` syscall via the Router to the fleet, the rails gate the reasoning, a `tool` syscall is validated by the Tool Manager, the rails gate the tool output, and `memory`/`storage` syscalls append the trace to the event log before returning `finish-reason = Complete`.

![Happy path](rendered/S-happy-kernel.svg)

**Failure recovery.** A tool output fails the rails ([[api-hallucination|hallucination]]/schema); the rails snapshot via the Context Manager and re-prompt the model with the error ([[self-correction-loop|self-correction]]); if it still fails on an irreversible op, the Access Manager opens the [[hitl-hotl-hic|HITL]] gate; on human approval the run restores from the snapshot and proceeds.

![Failure recovery](rendered/S-failure-kernel.svg)

**Idempotent replay.** The kernel is killed mid tool side-effect; on restart the Storage Manager replays the event log to the last checkpoint, and the `idempotency_key` on the tool syscall lets the external tool deduplicate, so the side-effect does not double-execute and the run resumes.

![Idempotent replay](rendered/S-replay-kernel.svg)

**Syscall preemption.** Two agents' `llm` syscalls contend for the shared core; the Scheduler's Round-Robin time-slice preempts the in-flight generation, the Context Manager snapshots it, the second agent runs, then the first is restored and resumed — demonstrating that **preemption requires resumability**.

![Syscall preemption](rendered/S-preempt-kernel.svg)

## 7. Open questions #1–#5

- **#1 (mid-run failure) — proved.** Scheduler **preemption + Context Manager snapshot/restore** give checkpoint-resume for a stochastic run; the rails gate per syscall and trigger suspend → remediate → resume.
- **#2 (orchestration vs choreography) — deferred.** **Orchestrated** (central kernel), single-agent-first. Multi-agent would be multiple apps over one kernel, but single-node means no inter-node choreography ([[orchestration-vs-choreography]]).
- **#3 (idempotency/replay) — proved (single-node).** Storage Manager event log + snapshots + `idempotency_key`; a distributed/HA story (leases/[[leases-and-fencing|fencing]]) is future work.
- **#4 (multi-tenancy/cost) — partial / best chokepoint.** The **syscall is the single point** to meter, throttle, authorize, and route — Scheduler budgets + Access Manager privilege groups + Model Router. Tenancy is coarse (process-level).
- **#5 (thinnest POC) — best fit.** Maps ~1:1 to the converged POC shape: ReAct loop + one tool + DB-backed memory + event log + one rail + one HITL gate. The natural home for ADR-0001.

## 8. Failure modes & recovery

Applying the [[agentbench|AgentBench]] **finish-reason taxonomy** as first-class, recorded outcomes:

| Finish reason | Cause | In-design recovery |
|---|---|---|
| **Context-Limit** | Context window overflow | Memory Manager **[[virtual-context-management\|virtual-context paging]]** — warning-summary then flush-evict to recall/archival; the run continues rather than truncating |
| **Invalid-Format** | Output violates [[structured-output-contracts\|structured-output contract]] | **Guardrail rails** reject → snapshot → [[self-correction-loop\|re-prompt with error]] |
| **Invalid-Action** | Tool not in registry / bad args / [[api-hallucination\|hallucinated API]] | **Tool Manager** registry-membership + arg validation blocks before execution; rails self-correct |
| **Task-Limit** | Loop / no progress / budget exhausted | **Scheduler budgets** (token/cost/step caps) + loop detection terminate with a typed reason |
| **Complete** | Acceptance check passes | Eval rail scores; finish event appended |

Crash recovery is orthogonal: a kernel kill mid-run is recovered by **event-log replay to the last checkpoint** with idempotency-keyed side-effects (§6, flow `S-replay-kernel`).

## 9. Cross-cutting concerns

- **Multi-tenancy** — the Access Manager's **privilege groups** partition tools, budgets, and memory namespaces. On a single node this is **coarse** (process-level isolation, not cgroups/namespaces); fine-grained tenancy is a Design 1/2 evolution.
- **Observability** — the **per-syscall logger** emits OTLP traces for every call plus the typed **finish-reason** ([[agent-observability]]). This same call log feeds the LLM→SLM conversion flywheel (which calls a big LLM handled and could be distilled to an SLM).
- **Cost** — two levers compose: **Scheduler budgets** (per-tenant token/USD/step caps that abort on exhaustion → Task-Limit) and the **Model Router** ([[slm-agentic-ai|SLM-first]] [[model-routing]], escalate to LLM only when a syscall needs it).
- **Guardrail + eval inline** — [[guardrails]] and the [[eval-harness|eval]] acceptance gate run **inline per syscall**, not as a batch post-step, so a bad action is blocked at the boundary before it becomes a side-effect.

## 10. Deployment & operations

A single node hosts everything in one OS process space: the Agent App(s), the Kernel SDK, the AIOS Kernel process, and the local Storage backend (SQLite + vector store); only the Model Fleet, Tools, and Observability backend are external. It runs on a laptop, an edge box, or on-device.

![Deployment](rendered/D-deploy-kernel.svg)

**Operations.** Start/stop is process lifecycle; durability is the SQLite event log + checkpoints; recovery is replay. **Scaling and HA are the explicit v0 weakness:** there is no horizontal scale, no failover, and the kernel is a single point of contention at fleet scale. Those properties require evolving the kernel into a per-node runtime under a distributed control plane (§13) — by design, so v0 is not a dead end.

## 11. Technology choices

| Concern | v0 choice | Rationale | Alternatives |
|---|---|---|---|
| Runtime | **Python, single process** | Fastest inner loop; native to the agent ecosystem | Rust/Go kernel (the C2 long-term shape) for real preemption/perf |
| Event log | **SQLite** (append-only) | Zero-ops durable log on one node; trivial replay | Postgres (multi-writer), the Design 2 broker |
| Archival memory | **sqlite-vec / chroma** | Local vector store, no service to run | pgvector, hosted vector DB |
| SDK boundary | **FastAPI** | Simple HTTP/IPC seam for the syscall API | gRPC, in-process only |
| Models | **one SLM-first behind a router stub** | [[slm-agentic-ai\|SLM-first]] economics; router stub is a 1-line policy | learned/cost-aware router, real fleet |
| Guardrail | **Colang or plain-code validator** | One [[nemo-guardrails-programmable-rails\|programmable rail]] is enough for v0 | full NeMo Guardrails, policy engine |

## 12. Trade-offs & when to choose

**Strengths.** Simplest to build and iterate; the syscall chokepoint is the cleanest single surface for metering/governance/routing; runs on one node including edge/on-device; realizes the thinnest POC almost 1:1.

**Weaknesses.** Single-node — no native distribution, HA, or horizontal scale; coarse process-level multi-tenancy; the kernel becomes a bottleneck at fleet scale.

**Choose when** you are at v0/POC, single-tenant or edge, optimizing for iteration speed and a clean metering seam. It is the **recommended starting point** — then evolve.

## 13. Evolution path

The kernel is designed to **slot into the larger designs rather than be thrown away**. As the per-node runtime it becomes the **kubelet-analog** inside [Design 1 (K8s-native)](../01-kubernetes-native/README.md) — the thing that actually runs a scheduled agent pod, with the cluster control plane handling CRDs, multi-tenancy, and HA above it. Or it becomes a **worker** inside [Design 2 (event-driven mesh)](../02-event-driven-mesh/README.md) — consuming seed events from the shared pool and emitting result events, with the kernel's event log feeding the broker's native event-sourcing. Either path turns v0's single-node weakness into a distributed strength without rewriting the runtime.

## 14. Implementation blueprint (v0 POC)

**Module-by-module build order** (each is a thin first cut):
1. **Storage Manager** — SQLite event log + `append`/`replay`/`checkpoint`; the foundation everything else writes through.
2. **Syscall Dispatcher** — the typed API + `run_id`/`tenant`/`idempotency_key` envelope + telemetry hook.
3. **Model Router (stub)** — one SLM endpoint, `route()` returns it; charge tokens to budget.
4. **Memory Manager** — working/recall tiers over the event log; archival via local vector store; warning/flush paging.
5. **Tool Manager** — registry (one tool: `order-status`, plus irreversible `issue-refund`), arg validation, registry-membership hallucination check.
6. **Access Manager** — privilege group check + HITL gate on `irreversible`.
7. **Guardrail/Eval Rails** — one structured-output rail + one exact-match acceptance check; on fail → snapshot + self-correct.
8. **Context Manager** — `snapshot`/`restore` of the run's context envelope.
9. **Scheduler** — FIFO first; RR + preemption (couples to Context Manager) for the preemption demo.
10. **SDK + one adapter** — submit AgentSpec, run the ReAct loop.

**Typed syscall API (sketch):**
```python
# every syscall carries (run_id, tenant, idempotency_key); all are metered, authorized, gated
def llm_complete(run_id: str, prompt: Msgs, *, model_hint: str | None = None) -> Completion: ...
def llm_embed(run_id: str, text: str) -> Vector: ...

def memory_read(run_id: str, key: str) -> Span | None: ...
def memory_write(run_id: str, span: Span, *, tier: Literal["working","recall","archival"]) -> None: ...
def memory_search(run_id: str, query: str, k: int = 5) -> list[Span]: ...

def storage_append(run_id: str, event: Event) -> int: ...           # returns seq
def storage_replay(run_id: str, to_checkpoint: bool = True) -> list[Event]: ...
def storage_checkpoint(run_id: str) -> str: ...                     # returns checkpoint_id

def tool_call(run_id: str, tool_id: str, args: dict,
              *, idempotency_key: str) -> ToolResult: ...           # validated, hallucination-checked, HITL-gated
```

**Event-log schema:**

| Column | Type | Notes |
|---|---|---|
| `run_id` | TEXT | the run this event belongs to |
| `seq` | INTEGER | monotonic per-run sequence (ordering + replay cursor) |
| `type` | TEXT | `llm_call`·`tool_call`·`memory_op`·`decision`·`snapshot`·`hitl`·`finish` |
| `payload` | JSON | type-specific body (prompt, args, result, finish-reason…) |
| `ts` | TIMESTAMP | wall-clock append time |
| `idempotency_key` | TEXT | dedup key for side-effecting `tool_call`s; NULL for pure reads |

```sql
CREATE TABLE event_log (
  run_id TEXT NOT NULL, seq INTEGER NOT NULL, type TEXT NOT NULL,
  payload JSON NOT NULL, ts TIMESTAMP NOT NULL, idempotency_key TEXT,
  PRIMARY KEY (run_id, seq)
);
CREATE UNIQUE INDEX uq_idem ON event_log(run_id, idempotency_key) WHERE idempotency_key IS NOT NULL;
```

**ADR-0001 acceptance criteria → modules + flows:**

| # | Acceptance criterion | Module(s) | Flow(s) |
|---|---|---|---|
| 1 | AgentSpec runs the reference workflow end-to-end via ReAct with one registered tool | SDK + Adapter, Dispatcher, Tool Manager, Scheduler | `S-happy-kernel` |
| 2 | Malformed/hallucinated tool call blocked at the syscall boundary → self-corrected, not executed | Guardrail/Eval Rails, Tool Manager, Context Manager | `S-failure-kernel` |
| 3 | Irreversible action pauses at the HITL gate; on approve resumes from snapshot | Access Manager, Context Manager | `S-failure-kernel` |
| 4 | Kill mid-action → replay from event log to last checkpoint without duplicating the refund | Storage Manager, Tool Manager (idempotency_key) | `S-replay-kernel` |
| 5 | Eval gate scores the run; typed finish-reason recorded | Guardrail/Eval Rails, Storage Manager | `S-happy-kernel`, §8 |
| 6 | Full run replayable from the event log | Storage Manager | `S-replay-kernel` |

## 15. Traceability

| Kernel module | Wiki concept(s) | Source paper(s) |
|---|---|---|
| Syscall Dispatcher | [[llm-system-call]], [[agent-operating-system]] | [[aios]] |
| Agent Scheduler | [[agent-scheduling]] (FIFO/RR + preemption), cost budgets | [[aios]] |
| Context Manager | [[context-snapshot-restore]] | [[aios]], [[memgpt]] |
| Memory Manager | [[virtual-context-management]], [[agent-memory]] | [[memgpt]] |
| Storage Manager | [[state-graph]] (event log + archival) | [[memgpt]], [[aios]] |
| Tool Manager | [[tool-registry]], [[tool-selection]], [[api-hallucination]] | [[toolllm]], [[gorilla]] |
| Access Manager | [[agent-access-control]], [[hitl-hotl-hic]] | [[aios]] |
| Model Router | [[model-routing]], [[agent-foundation-model]] | [[slm-agentic-ai]] |
| Guardrail / Eval Rails | [[guardrails]], [[eval-harness]], [[structured-output-contracts]] | [[nemo-guardrails-programmable-rails]], [[gaia]], [[agentbench]], [[swe-bench]] |
| SDK + Adapters | [[react-loop]], [[tool-calling]], [[agent-action]] | [[react]] |

---
*Related:* [[0001-agent-os-kernel-for-thinnest-poc|ADR-0001]] · [[open-questions]] · [[architecture]] · [comparison index](../README.md) · [Design 1](../01-kubernetes-native/README.md) · [Design 2](../02-event-driven-mesh/README.md)
