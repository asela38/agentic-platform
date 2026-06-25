---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, system, self-correction, memory]
---

# Reflexion

A single-agent technique for **verbal self-reflection**: an LLM evaluator critiques a trajectory and the agent stores the verbal feedback (short-term sliding window + persistent long-term store) to improve on the next attempt. Corpus: `raw/papers/foundations/2303.11366-reflexion.pdf`.

## Relevance
A core exemplar of the in-loop evaluator pattern for [[self-correction-loop]] / [[agent-feedback-loops]] and a memory design point ([[agent-memory]]). Note the surveys flag its memory as a **token-limited window, not a database** — motivating externalized durable memory for [[open-questions]] #3.

## Appears in
- **Source paper:** [[reflexion-verbal-rl]]
- [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]] · [[rise-of-llm-agents-survey]]
- [[self-correction-loop]] · [[agent-feedback-loops]] · [[agent-memory]]
