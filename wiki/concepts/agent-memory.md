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

## Control-plane relevance
- A **DB-backed memory (ChatDB pattern)** is the closest thing to replayable, queryable, idempotent state — the spine of [[open-questions]] #3.
- Memory needs an explicit **lifecycle/GC policy** (write/overflow/reflection) the control plane should own; context-window overflow is a hard scaling limit.
- Conceptually an append-only event log → aligns with event-sourcing the [[state-graph]].

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]]
- [[agent-brain]] · [[state-graph]] · [[desired-vs-actual-state]] · [[generative-agents]] · [[reflexion]]
