---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-anatomy, brain, reasoning]
---

# Agent Brain

The LLM-centric **cognitive core** of an agent: the module that integrates knowledge, reasoning, decision-making, and (in some decompositions) memory and planning. Xi et al.'s "brain" in the brain/perception/action triad; the controller that makes the agent adaptable.

## Key points
- Sub-capabilities (Xi et al.): natural-language interaction; knowledge (linguistic/commonsense/domain, with editing & hallucination mitigation); reasoning & planning; transferability/generalization.
- Implemented by a [[agent-foundation-model]] — a pretrained LLM/VLM specialized into an agent (Durante et al.). The control plane manages the *agent instance*, not the base model.
- Treated as a **black box producing unpredictable output** (Durante §2.2.6) → must be constrained externally by prompts, [[guardrails]], and environmental context.

## Control-plane relevance
The brain is the stochastic "controller" inside the [[data-plane]] worker. Because it won't guarantee convergence, the [[reconciliation-loop]] around it must impose termination/bounded-retry and validate its outputs ([[eval-harness]], [[structured-output-contracts]]).

## Appears in
- [[rise-of-llm-agents-survey]]
- [[agent-foundation-model]] · [[agent-memory]] · [[agent-planning]] · [[agent-action]] · [[agent-types]]
