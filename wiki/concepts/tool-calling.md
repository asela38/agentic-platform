---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, tool-use, action, structured-output]
---

# Tool Calling

The agent capability of invoking external functions/APIs/databases to **pull or push** data — the bounded, typed, auditable [[agent-action|action]] surface, distinct from reasoning/planning. Includes **tool learning** (learn to use / select / even *make* tools).

## Why it matters
- Tool-mediated actions are "more interpretable and robust" and more adversarially resilient than free-form text generation (Xi et al.) — a strong argument for making typed tool calls the **only sanctioned data-plane effect path**.
- Realized via [[structured-output-contracts]] (e.g. Gorilla generates precise API arguments; ChatDB emits SQL; PDDL for planning).
- Tool learning paths: learn-from-demo, learn-from-feedback, meta-tool/curriculum learning.

## Control-plane relevance
The control plane should mediate and validate every tool call (schema + policy + budget) — it is the admission/enforcement point. Tool calls are where [[leases-and-fencing|fencing]] and idempotency must be enforced, since tools have real side effects ([[open-questions]] #3).

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]]
- [[agent-action]] · [[structured-output-contracts]] · [[guardrails]]
