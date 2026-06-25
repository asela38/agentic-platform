---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, framework, multi-agent, sop, prior-art]
---

# MetaGPT

A multi-agent framework that encodes **Standard Operating Procedures (SOPs)** into prompts with assembly-line role assignment, and introduces the **Shared Message Pool** (pub/sub by profile). Reduces hallucination via structured workflow + standardized document I/O. Corpus: `raw/papers/multi-agent/2308.00352-metagpt.pdf`.

## Relevance
The canonical example for two project-critical ideas: **structured outputs over free chat** ([[structured-output-contracts]]) and the **Shared Message Pool** as the most implementable choreography substrate ([[communication-topology]]). Also the source of the "ordered cooperation amplifies hallucination without cross-validation" warning ([[cascading-hallucination]]).

## Appears in
- **Source paper:** [[metagpt-sop]]
- [[llm-multi-agent-survey]] · [[rise-of-llm-agents-survey]] · [[emerging-agent-architectures-survey]]
- [[communication-topology]] · [[structured-output-contracts]] · [[standard-operating-procedure]] · [[cascading-hallucination]]
