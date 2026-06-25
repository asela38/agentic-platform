---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, tool-use, registry, control-plane, capability-catalog]
---

# Tool Registry

A managed, queryable **catalog of available tools/APIs** — with structured metadata, versions, and constraints — that the platform routes over. The control-plane analog of the **API-server's resource/CRD registry**, and the key control-plane idea from the tool-use cluster (Gorilla, ToolLLM).

## Key points
- Tools are **versioned objects** with a structured spec (name, args, constraints, perf, docs) — Gorilla normalizes model cards to JSON; ToolLLM uses RapidAPI's category→collection→tool→API hierarchy over 16k+ APIs.
- The catalog is too big to prompt-stuff → access it by **[[tool-selection]]** (retrieval/routing), never by loading the whole thing.
- **Freshness is [[config-propagation]]**: new tool versions land in the registry and reach agents via retrieval, not redeploy/retrain (Gorilla's test-time doc retrieval).
- Membership enables a guardrail: a call to a tool *not* in the registry is an [[api-hallucination]] → hard block.

## Control-plane relevance
The registry is a **declared resource catalog the control plane owns and serves**; [[tool-selection]] is the scheduler/admission step that binds an agent to a valid capability. Treat registry/retriever **freshness as a health-checked dependency** ([[health-checks-heartbeats]]) — a bad lookup degrades every downstream [[agent-action|action]]. Constraint-aware selection ≈ scheduling predicates/affinity.

## Appears in
- [[gorilla]] · [[toolllm]]
- [[tool-selection]] · [[tool-calling]] · [[api-hallucination]] · [[config-propagation]] · [[rapidapi]]
