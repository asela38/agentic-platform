---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, foundation-model, brain, specialization]
---

# Agent Foundation Model

A large pretrained LLM/VLM **specialized into an agent** — via domain action-space, memory, tools, and (optionally) agent-specific training. Durante et al.'s framing: foundation models are *building blocks*; the agent is the specialization.

## Two construction patterns (Durante et al.)
- **Compose frozen submodels** — chain LLM + vision encoders (Flamingo / BLIP-2 / LLaVA style).
- **Unified Agent Transformer** — add **agent tokens** (a reserved subspace of the action space) to visual + language tokens for end-to-end, domain-specialized, cheaper, more interpretable agents.

## Control-plane relevance
Clean separation of concerns: the control plane manages **agent instances** (specialized model + action-space + memory + tools), not the base model — mirroring how K8s manages pods, not the kernel. "Agent tokens as a typed action-space subspace" is a useful mental model for [[structured-output-contracts]]. A smaller specialized model can be cheaper than a proprietary LLM — a cost lever for [[open-questions]] #4 (though not a tenancy mechanism).

## Appears in
- [[agent-ai-horizons-survey]] · [[rise-of-llm-agents-survey]]
- [[agent-brain]] · [[structured-output-contracts]]
