---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, pydantic, structured-output, python]
---

# Pydantic

Python data-validation library used to enforce **schema-compliant LLM outputs** — turning a fuzzy natural-language response into a typed, parseable object a downstream agent can consume without crashing.

## Role in the platform
The concrete instrument behind [[structured-output-contracts]]: define the expected schema, force/validate the LLM's JSON against it, and reject + trigger a [[self-correction-loop]] on mismatch. This is the determinism bridge for inter-agent handoffs in [[orchestration-vs-choreography]] designs.

## Appears in
- [[understanding-ai-agents-and-workflows]]
- [[structured-output-contracts]] · [[self-correction-loop]] · [[guardrails]]
