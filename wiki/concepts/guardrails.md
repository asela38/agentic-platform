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

## Embedded vs programmable rails (the safety cluster)
- **Embedded rails** — baked into the model at *training time* (alignment/RLHF, [[constitutional-ai|Constitutional AI]]). The **constitution** = a small, human-legible **declarative policy** (principles-as-policy) — but fixed, not runtime-changeable.
- **Programmable rails** ([[nemo-guardrails|NeMo Guardrails]]) — defined at *runtime* in a DSL (**Colang**), enforced by an **inline per-turn proxy** between user/LLM/tools, **hot-reloadable** without retraining ([[config-propagation]]). Rail types: topical, fact-check (entailment), hallucination (self-consistency), moderation (jailbreak in/out). Explicit remediation verbs: deflect / abstain / **remove last message**.
- **Defense-in-depth**: programmable rails are ~3× cost (non-batchable CoT) and not standalone — layer them with embedded rails + the [[eval-harness]].

## Role in the control plane
Guardrails are the agentic analog of K8s **admission webhooks** — the control plane's enforcement point ([[architecture]]); a **rail DSL** (Colang) ≈ a behavior-policy CRD, and a **constitution** ≈ a declarative policy spec. They are *live* protection; their effectiveness is *measured* by the [[eval-harness]]. Differentiating on eval/guardrail/HITL-native control is the project's edge — [[open-questions]] R1.

## Appears in
- [[understand-control-plane]]
- [[understanding-ai-agents-and-workflows]] · [[nemo-guardrails-programmable-rails]] · [[constitutional-ai]]
- [[eval-harness]] · [[structured-output-contracts]] · [[self-correction-loop]] · [[hitl-hotl-hic]] · [[api-hallucination]] · [[config-propagation]]
- [[gorilla]] · [[nemo-guardrails]] · [[architecture]]
