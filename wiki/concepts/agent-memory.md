---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-anatomy, memory, run-state, durability]
---

# Agent Memory

The subsystem an agent uses to persist and recall experience. The **strongest candidate substrate for durable run-state** ([[open-questions]] #3) — multiple surveys converge on it.

## Structure & operations (Wang et al.; Xi et al.)
- **Short-term** (in-context window) vs **long-term** (external store).
- **Formats:** natural language · embeddings (vector store) · **databases / SQL** (ChatDB — transactional, queryable) · structured lists/trees (GITM).
- **Operations:** *read* — scored retrieval `argmax(α·recency + β·relevance + γ·importance)` (tunable, inspectable); *write* — must handle **duplication** (dedup/aggregate) and **overflow** (FIFO eviction, deletion); *reflection* — summarize low-level memories into higher-level insights (see [[agent-feedback-loops]]).

## Concrete designs (the memory papers)
- **[[virtual-context-management|MemGPT]]** — OS virtual-memory for context: a tiered hierarchy (working context = compacted hot state · recall storage = append-only **event log** · archival = queryable DB) with self-editing via [[tool-calling|function calls]] and recursive-summary eviction. The remedy to context overflow.
- **[[aios]]** — tiered, per-agent-bounded RAM with **LRU-K eviction** to a vector-DB store; plus [[context-snapshot-restore]] for in-flight generation state.

## Control-plane relevance
- A **DB-backed memory** (ChatDB / pgvector) is the closest thing to replayable, queryable state — the spine of [[open-questions]] #3.
- Memory needs an explicit **lifecycle/GC policy** (write/overflow/reflection/eviction) the control plane should own; the [[virtual-context-management]] warning/flush policy is a transplantable template.
- Treat **recall = event log, archival = queryable state, working context = checkpoint**. But both papers' state mutations are stochastic/destructive → layer immutable event-sourcing + idempotency keys underneath for real replay ([[state-graph]]).

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]] · [[memgpt]] · [[aios]] · [[generative-agents-simulacra]] · [[reflexion-verbal-rl]] · [[voyager-lifelong-agent]]
- [[agent-brain]] · [[state-graph]] · [[desired-vs-actual-state]] · [[virtual-context-management]] · [[context-snapshot-restore]] · [[generative-agents]] · [[reflexion]] · [[letta]]
