---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, tool-use, action, structured-output]
---

# Tool Calling

The agent capability of invoking external functions/APIs/databases to **pull or push** data — the bounded, typed, auditable [[agent-action|action]] surface, distinct from reasoning/planning. The runtime *act* (vs [[tool-learning]] = acquiring the ability, and [[tool-selection]] = choosing which tool).

## Why it matters
- Tool-mediated actions are "more interpretable and robust" and more adversarially resilient than free-form text generation (Xi et al.) — a strong argument for making typed tool calls the **only sanctioned data-plane effect path**.
- Realized via [[structured-output-contracts]] — e.g. Toolformer's `<API> name(input) → result </API>` in-band contract; Gorilla generates precise API arguments; ChatDB emits SQL; PDDL for planning.
- The **pause-execute-resume** decoding boundary (Toolformer) is the natural insertion point for guardrails, caching, leases, and cost accounting.

## The tool-use cluster (how the pieces fit)
- **[[tool-learning]]** — how a model acquires tool-use ability (Toolformer self-supervised).
- **[[tool-registry]]** — the managed catalog of tools/APIs the platform serves.
- **[[tool-selection]]** — retrieval/routing to pick the right tool from the registry at scale.
- **[[api-hallucination]]** — calling a non-existent tool; a pre-execution guardrail blocks it.
- **[[decision-tree-reasoning]]** — multi-step tool use with backtracking (DFSDT).

## Control-plane relevance
The control plane should mediate and validate every tool call (schema + policy + budget) — the admission/enforcement point ([[llm-system-call|syscall]] boundary). Tool calls are where [[leases-and-fencing|fencing]] and idempotency must be enforced, since tools have real, often **non-idempotent** side effects → store observations, not re-calls ([[open-questions]] #3).

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]] · [[emerging-agent-architectures-survey]] · [[toolformer]] · [[gorilla]] · [[toolllm]] · [[aios]]
- [[agent-action]] · [[structured-output-contracts]] · [[guardrails]] · [[tool-registry]] · [[tool-selection]] · [[tool-learning]]
