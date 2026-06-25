---
type: source
paper: true
arxiv: "2310.08560"
authors: "Packer, Wooldridge, Lin, Fang, Patil, Stoica, Gonzalez (UC Berkeley)"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, memory, durable-state, operating-system]
---

# Source — MemGPT: Towards LLMs as Operating Systems

> `raw/papers/memory-state/2310.08560-memgpt.pdf` · [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
> **The key paper for durable run-state ([[open-questions]] #3)** — the concrete remedy to the context-overflow limit every survey flagged.

## Summary
MemGPT treats the fixed context window as a constrained memory resource and borrows **OS virtual memory** to give an LLM the *illusion* of unbounded context ([[virtual-context-management]]). It defines a two-tier **memory hierarchy** — **main context** (in-context tokens = RAM) vs **external context** (archival + recall storage = disk) — and lets the LLM manage its own memory entirely through **function calls** ([[tool-calling]]). A queue manager handles message flow and context-overflow eviction (warning/flush thresholds + recursive summarization), while OS-style **interrupts** and function chaining (`request_heartbeat=true`) drive multi-step control flow. Beats fixed-context baselines on multi-session chat and multi-doc QA whose accuracy is capped by what fits in the window.

## Takeaways
1. **Virtual context management**: page relevant data in, evict less-relevant data out — a finite-context model behaves as if context were unbounded (RAM↔disk on a page fault).
2. Main context = three regions: read-only **system instructions** (the "kernel"), writeable **working context** (durable facts/persona), and a **FIFO queue** (rolling history; first slot = recursive summary of evicted messages).
3. Eviction is **threshold-driven**: ~70% → **warning** (save important content out); ~100% → **flush** (~50% evicted, summary regenerated); evicted messages persist in **recall storage**, retrievable via function calls → [[virtual-context-management|recursive-summary eviction]].
4. Memory edits/recalls are **fully self-directed** by the LLM (`working_context.append/replace`, `archival_storage.insert/search`) — [[agent-action|self-editing memory]].
5. **Function chaining via interrupts**: `request_heartbeat` chains the next call; otherwise yield until the next event. Paginated retrieval bounds paged-in data so recall can't overflow.
6. Capability is gated by the base model's function-calling quality (GPT-4 strong); accuracy stays **flat as documents/nesting grow** while fixed-context baselines degrade.

## Mechanism contributed
The two-tier [[virtual-context-management|memory hierarchy]] (main vs external context); **self-editing memory** via a validated function schema (the function executor parses completion tokens, validates args, feeds errors back as a loop); the **queue manager** (owns FIFO + recall storage, enforces warning/flush eviction); **interrupts + control flow** (event-driven inference; heartbeat-chaining vs yield). Recall storage = an **append-only message log** (≈ event log); archival storage = a queryable durable DB (pgvector); working context = a **compacted hot-state snapshot**.

## Concepts
[[virtual-context-management]] · [[agent-memory]] · [[state-graph]] · [[tool-calling]] · [[structured-output-contracts]] · [[react-loop]] · [[self-correction-loop]] · [[agents-environment-interface]] · [[agent-as-a-service]]

## Entities
[[letta]] · [[generative-agents]] · [[reflexion]] · [[agent-benchmarks]]

## Tested against open questions
- **#3** *Central — strong* — the durable-state reference design: recall storage = append-only **event log**; archival storage = queryable durable DB; working context = compacted **checkpoint**. Adopt the **log + compacted-state + checkpoint** shape. *Caveat:* MemGPT does **not** give idempotency or deterministic replay — functions/summarization are stochastic, `working_context.replace` is a destructive mutation (not event-sourced), no fencing/versioning. Layer immutable event-sourcing + idempotency keys *underneath*. Its eviction policy is a transplantable **state-compaction / GC** policy for long-running reconcilers.
- **#1** *Touches (weak)* — function executor feeds **runtime errors back** mid-run (primitive self-correction); no semantic eval gating or rollback.
- **#2** *Touches* — single-agent **self-orchestration** (the LLM schedules its own calls via interrupts/yields); nothing about multi-agent coordination.
- **#4** *Touches (does not solve)* — the window-as-budget with warning/flush thresholds is a reusable **budgeting primitive**, but no tenants/quotas/cost-attribution.
- **#5** *Strongly relevant* — MemGPT ≈ a thinnest durable-state POC: fixed-context LLM + parser + queue manager + two external stores + ~4 memory functions, wirable in one loop.

## OS analogy: reinforce vs break
*Reinforces:* resource-manager with externalized state + an event/pressure-driven control loop (eviction policy ≈ a reconciler enforcing a resource policy). *Breaks:* **imperative self-management, not declarative reconciliation** — the agent procedurally decides what to page; no desired-vs-actual separation, the agent is its own controller (a conflation K8s avoids), and state mutations are destructive + stochastic. Single-node; no scheduler/leases/multi-node consistency. → use as the **durable-memory data-plane primitive**, wrapped by a declarative control plane.
