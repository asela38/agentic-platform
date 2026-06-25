---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-anatomy, action, side-effects, idempotency]
---

# Agent Action

The **effector module** that translates an agent's decisions into effects: textual output, [[tool-calling|tool invocation]], or embodied action. The point where the agent touches the world — and the **non-idempotent surface**.

## Anatomy (Wang et al.)
- **Goal:** task completion · communication · exploration.
- **Production:** memory recollection vs plan following.
- **Action space:** external tools (APIs, DBs, other models) vs internal knowledge.
- **Impact:** changes the environment **and** internal state, and can trigger new actions.

## Control-plane relevance
- The **action boundary is the control point** (Durante et al.): insert [[guardrails]] / eval / [[hitl-hotl-hic]] *before* the next action side-effects the world — not merely at final output. This is the most transferable answer to [[open-questions]] #1.
- "Impact alters internal state / environment" is exactly the surface that breaks idempotency ([[open-questions]] #3) — actions need [[leases-and-fencing|fencing]] / exactly-once treatment that the surveys do not provide.
- Routing effects through typed [[tool-calling]] / [[structured-output-contracts]] makes actions interpretable, auditable, and adversarially robust.

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-autonomous-agents-survey]]
- [[tool-calling]] · [[guardrails]] · [[leases-and-fencing]] · [[agent-brain]]
