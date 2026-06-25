---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, multi-agent, communication]
---

# Multi-Agent Communication

How agents in a team exchange information — "the critical infrastructure supporting collective intelligence" (Guo et al.). Decomposed into three sub-concerns: **paradigm × structure × content**.

## The three lenses (Guo et al.)
- **Paradigm (style):** cooperative · debate · competitive. Debate/voting doubles as a runtime cross-check ([[eval-harness]] gate).
- **Structure (topology):** see [[communication-topology]] — layered / centralized / decentralized / shared-message-pool. This is the [[orchestration-vs-choreography]] axis.
- **Content:** what is exchanged — code segments, votes, plans, strategies; prefer [[structured-output-contracts|structured]] content over free chat.

## Control-plane relevance
Communication is the surface the control plane governs. Governance must operate on the **communication graph** (validate messages between agents), not just per-agent outputs — because errors propagate ([[cascading-hallucination]]). A typed, filtered event bus beats broadcast and also controls cost ([[open-questions]] #4).

## Appears in
- [[llm-multi-agent-survey]] · [[emerging-agent-architectures-survey]]
- [[communication-topology]] · [[orchestration-vs-choreography]] · [[agent-coordination]] · [[cascading-hallucination]]
