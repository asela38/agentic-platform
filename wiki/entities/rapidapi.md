---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, api-marketplace, tool-registry, prior-art]
---

# RapidAPI

The real-world API marketplace ToolLLM uses as its tool source — **16,464 REST APIs across 49 categories**, organized hierarchically (category → collection → tool → API). The concrete instantiation of a [[tool-registry]] at scale.

## Relevance
A working example of the **registry the control plane must manage**: structured, hierarchical, versioned, and large enough that [[tool-selection|retrieval-based routing]] is mandatory. Its key caveat — API responses are **temporally variable / non-idempotent** — is direct evidence for [[open-questions]] #3: durable runs must **store observations**, not re-call live APIs.

## Appears in
- [[toolllm]]
- [[tool-registry]] · [[tool-selection]]
