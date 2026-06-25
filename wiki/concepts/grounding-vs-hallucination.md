---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, grounding, hallucination, rag, safety]
---

# Grounding vs Hallucination

The principle that binding an agent to **live environment state + external retrieval (RAG)** reduces hallucinated/ungrounded actions. Agents relying purely on pretrained internal knowledge are especially prone to hallucinate and lose world-state (Durante et al. §2.2.1).

## Key points
- Grounding = the agent perceives current world state and acts against it, rather than confabulating from frozen weights.
- Mitigations: RAG / external knowledge retrieval, environmental feedback in the loop, [[multimodal-perception|perception]] of real state.
- Contrast the MAS-specific failure: [[cascading-hallucination]] (errors propagate between agents).

## Control-plane relevance
Grounding is a [[guardrails|guardrail]] at the input side and a reconciliation analogue: "perceive actual state → act toward goal → get feedback → correct" ([[reconciliation-loop]]). The control plane can enforce grounding by requiring retrieval/verification before high-stakes [[agent-action|actions]] ([[open-questions]] #1).

## Appears in
- [[agent-ai-horizons-survey]]
- [[guardrails]] · [[reconciliation-loop]] · [[cascading-hallucination]] · [[multimodal-perception]]
