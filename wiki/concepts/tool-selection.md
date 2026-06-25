---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, tool-use, routing, retrieval]
---

# Tool Selection

The routing decision of **picking the right tool(s) from a large [[tool-registry|registry]]** for a given intent — distinct from *invoking* a chosen tool ([[tool-calling]]). The scalable alternative to prompt-stuffing every tool definition.

## Mechanism
- **Retrieval-augmented**: a retriever (dense bi-encoder ≫ BM25/ada-002 in ToolLLM; BM25/GPT-Index in Gorilla) fetches the most relevant tool docs per request and injects them into context.
- Scales where static manifests/manual picking don't; can even surface **better-than-specified** tools (ToolLLM's retriever sometimes beats the ground-truth set).
- **Double-edged**: a weak/stale retriever can *hurt* output (Gorilla) — selection quality gates every downstream action.

## Control-plane relevance
This is the **scheduler/admission step** of the [[tool-registry]]: given desired intent, fetch the relevant capability spec and bind a valid tool — analogous to scheduling against a subset of nodes, not the whole cluster state. Bounds context **cost** regardless of registry size ([[open-questions]] #4); the retriever is a health-checked dependency.

## Appears in
- [[gorilla]] · [[toolllm]]
- [[tool-registry]] · [[tool-calling]] · [[config-propagation]] · [[agent-scheduling]]
