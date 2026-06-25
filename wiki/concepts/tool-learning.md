---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, tool-use, learning, capability]
---

# Tool Learning

How a model **acquires** the ability to use tools — *which/when/how* to invoke them — as opposed to the runtime act of [[tool-calling]]. Toolformer's contribution: self-supervised **loss-filtered bootstrapping** (sample candidate calls → execute → keep those that reduce next-token loss → finetune), rather than human-annotated tool traces.

## Key points
- A specialization of [[capability-acquisition]] focused on tools.
- The **loss-reduction filter** is a label-free automated eval that admits/rejects each candidate action — a model for a **capability-registry admission test** ("prove a tool measurably improves outcomes before granting it").
- Build-time, not runtime: bad calls are pruned during dataset construction, never caught mid-run → pairs with a separate runtime [[guardrails|guardrail]].
- Sample-inefficient; cost-blind (ignores tool-call compute cost).

## Control-plane relevance
Mostly a **data-plane / model-prep** concern (how an agent gains tool competence), but the loss-filter idea transfers to **admitting tools into the [[tool-registry]]**: a desired-vs-actual utility check at registration time. The control plane supplies what tool-learning lacks: chaining/orchestration, runtime guardrails, cost-aware scheduling.

## Appears in
- [[toolformer]]
- [[tool-calling]] · [[capability-acquisition]] · [[tool-registry]] · [[eval-harness]]
