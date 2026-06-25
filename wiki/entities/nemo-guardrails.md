---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, toolkit, guardrails, prior-art, nvidia]
---

# NeMo Guardrails (NVIDIA)

An open-source (Apache 2.0) toolkit for adding **programmable, runtime rails** to LLM apps without retraining, using **Colang** (a dialogue-flow DSL). The runtime is an inline proxy between user, LLM, and tools that enforces topical/safety/execution rails per turn.

> Source paper: [[nemo-guardrails-programmable-rails]]. Track as prior art + a candidate for the platform's runtime guardrail layer.

## Relevance
The concrete reference implementation of [[guardrails]] as the **declarative, runtime enforcement layer** of a control plane — the admission/enforcement mechanism (≈ K8s admission webhooks) with hot-reloadable policy ([[config-propagation]]) and explicit remediation verbs (deflect/abstain/remove). **Colang** is a candidate model for a rail DSL / behavior-policy CRD. Caveat: ~3× latency/cost (non-batchable CoT) → defense-in-depth, not standalone.

## Appears in
- [[nemo-guardrails-programmable-rails]]
- [[guardrails]] · [[agent-access-control]] · [[config-propagation]]
