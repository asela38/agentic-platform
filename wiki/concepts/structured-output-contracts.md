---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, structured-output, schema, contracts]
---

# Structured-Output Contracts

Forcing an LLM to return data in a fixed schema (JSON Schema / [[pydantic]]) so a fuzzy natural-language response becomes a typed, parseable object — the determinism bridge that lets stochastic agents hand off to each other without crashing.

## How it works
- Define the expected schema; constrain/validate the LLM's output against it.
- Example: a Quality Verdict agent must return `{ "approved": bool, "reason": str, "refund_amount_cents": int }` so the Banking agent can safely read `refund_amount_cents`.
- Mismatch → reject and trigger the [[self-correction-loop]].

## Role in the architecture
The enabling primitive for clean transitions in a [[state-graph]] and for either coordination style in [[orchestration-vs-choreography]]. It is the first layer of [[guardrails]] (schema validation) and the spec the [[eval-harness]] checks against.

## Appears in
- [[understand-control-plane]]
- [[understanding-ai-agents-and-workflows]]
- [[guardrails]] · [[eval-harness]] · [[self-correction-loop]] · [[state-graph]] · [[orchestration-vs-choreography]] · [[pydantic]]
