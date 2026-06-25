---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, self-correction, harness, guardrails]
---

# Self-Correction Loop

The control plane's automated corrective action when an agent's output fails validation: feed the **specific error back to the agent** and ask it to fix it, using the LLM's own reasoning to heal the broken output — bounded by a max-attempts cap.

## Mechanics
1. Agent produces output → [[control-plane]] captures it (output is untrusted data).
2. Validate against schema / policy ([[structured-output-contracts]], [[guardrails]]).
3. On failure: re-prompt — *"Your last response failed validation: {error}. Rewrite it correctly."*
4. Loop up to N attempts (with [[retry-backoff-jitter]] sensibilities).
5. **Terminal failure** (N exceeded): isolate the agent, return a safe fallback to the user, log raw output + prompt + error, alert operators.

## Where it sits
This is the agent-specific extension of the [[reconciliation-loop]] — the "harness" wrapping a stochastic worker. It is one candidate answer to mid-run failure; alternatives (rollback/compensation, checkpoint-resume, HITL) live in [[open-questions]] #1.

## Appears in
- [[understand-control-plane]]
- [[understanding-ai-agents-and-workflows]]
- [[reconciliation-loop]] · [[guardrails]] · [[structured-output-contracts]] · [[hitl-hotl-hic]] · [[pydantic]]
