---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, capability, learning, lifecycle]
---

# Capability Acquisition

How an agent *gains* task skills — an axis **orthogonal to architecture** (Wang et al. call architecture the "hardware", capability acquisition the "software/learning"). Governs how an agent's competence evolves over its [[agent-lifecycle]].

## Paths (Wang et al.; Guo et al.)
- **With fine-tuning:** human-annotated, LLM-generated, or real-world datasets.
- **Without fine-tuning:** prompt engineering, and **mechanism engineering** — critic trial-and-error, crowd-sourcing/debate, **experience accumulation** (skill libraries, e.g. Voyager), self-driven evolution.
- In MAS, capability grows via feedback (env / agent / human / none) + adjustment (memory, self-evolution, **[[capability-acquisition|dynamic agent generation]]** at runtime).

## Control-plane relevance
Defines what "an agent improving over time" means — the lifecycle the control plane reconciles. A per-agent capability matrix (which modules/skills each implements) is a useful template for an **agent-capabilities spec/CRD**. Runtime dynamic generation of agents is a scaling lever tied to [[open-questions]] #4.

## Appears in
- [[llm-autonomous-agents-survey]] · [[llm-multi-agent-survey]] · [[toolformer]]
- [[agent-lifecycle]] · [[agent-memory]] · [[tool-learning]] · [[voyager]]
