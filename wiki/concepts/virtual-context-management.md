---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, memory, virtual-memory, paging, durable-state]
---

# Virtual Context Management

The OS-virtual-memory technique (MemGPT) of **paging data between the in-context window and external storage** to simulate unbounded context on a fixed-context model. The concrete remedy to the **context-overflow limit** every survey flagged.

## Memory hierarchy
- **Main context** (in-context tokens ≈ RAM): system instructions (the "kernel"), **working context** (durable facts/persona), and a **FIFO queue** of recent history.
- **External context** (≈ disk): **recall storage** (append-only message log — effectively an **event log**) + **archival storage** (queryable durable DB, e.g. pgvector).
- Only the top tier is visible to inference; data must be **paged in** to influence the model.

## Mechanics
- **Self-editing memory:** the LLM manages its own memory via validated [[tool-calling|function calls]] (`working_context.append/replace`, `archival_storage.insert/search`).
- **Recursive-summary eviction:** ~70% window → *warning* (save out); ~100% → *flush* (~50% evicted, summary regenerated); evicted content persists in recall and is retrievable.
- **Context paging:** paginated retrieval bounds paged-in data so recall can't itself overflow.

## Control-plane relevance
The blueprint for durable [[agent-memory]]: treat **recall = event log**, **archival = queryable state**, **working context = compacted checkpoint**. The eviction policy is a transplantable **state-compaction / GC** policy for long-running reconcilers. *Does not* solve idempotency/replay (stochastic functions, destructive `replace`) — layer immutable event-sourcing underneath ([[open-questions]] #3).

## Appears in
- [[memgpt]]
- [[agent-memory]] · [[state-graph]] · [[context-snapshot-restore]] · [[tool-calling]]
