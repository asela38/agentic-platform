---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, tool-use, hallucination, guardrails, failure-taxonomy]
---

# API Hallucination

An agent emitting a call to a tool/API that **does not exist** in the [[tool-registry|registry]] — distinct from an *error* (a real tool invoked with bad arguments). Gorilla defines it precisely: a call that is **not a sub-tree of any known API**, detectable via AST/schema matching.

## Why the distinction matters
The two failure classes need **different reconciliation responses** ([[open-questions]] #1):
- **Hallucination** (unknown tool) → **hard block** before execution. Cheap, deterministic, no LLM needed.
- **Error** (known tool, bad args) → **repair / retry** (re-prompt with the validation error, [[self-correction-loop]]).

## Control-plane relevance
A pre-execution **[[guardrails|guardrail]]** the control plane enforces at [[llm-system-call|syscall]]/[[agent-action|action]] admission — analogous to a K8s admission webhook rejecting an unknown resource kind. Registry membership ([[tool-registry]]) makes it checkable without invoking the model; grounding via retrieval ([[grounding-vs-hallucination]]) reduces its frequency.

## Appears in
- [[gorilla]] · [[toolllm]]
- [[guardrails]] · [[tool-registry]] · [[grounding-vs-hallucination]] · [[structured-output-contracts]]
