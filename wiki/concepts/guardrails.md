---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, guardrails, safety]
---

# Guardrails

Deterministic, traditional-code checks wrapped around a stochastic agent that **validate output before it advances** — the "brakes and seatbelts" active in live production (distinct from the pre-prod [[eval-harness]]).

## The validation pipeline
1. **Output capture** — intercept the agent's response (treat as untrusted data).
2. **Schema validation** — does it match the required format ([[structured-output-contracts]])? Prevents downstream crashes.
3. **Policy guardrails** — scan for PII leakage, toxicity, budget/cost violations.
- On failure → [[self-correction-loop]]; on terminal failure → isolate + safe fallback + alert.

## Role in the control plane
Guardrails are the agentic analog of K8s **admission webhooks** — the control plane's enforcement point ([[architecture]]). They are *live* protection; their effectiveness is *measured* by the [[eval-harness]]. Differentiating on eval/guardrail/HITL-native control is the project's edge — [[open-questions]] R1.

## Appears in
- [[understand-control-plane]]
- [[understanding-ai-agents-and-workflows]]
- [[eval-harness]] · [[structured-output-contracts]] · [[self-correction-loop]] · [[hitl-hotl-hic]] · [[api-hallucination]]
- [[gorilla]] · [[architecture]]
