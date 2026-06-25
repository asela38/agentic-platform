---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, syscall, scheduling, metering, observability]
---

# LLM System Call

The typed, thread-bound request — **LLM / memory / storage / tool** — that an agent issues to the [[agent-operating-system|kernel]] instead of acting directly (AIOS). The **atomic schedulable / meterable / authorizable / observable unit** of agent work.

## Why it matters
Decomposing an agent run into typed syscalls routed through a **centralized queue** gives the platform **one chokepoint** for the things a control plane must own:
- **Schedule** ([[agent-scheduling]]) — FIFO/Round-Robin, preemption.
- **Meter & throttle** — per-tenant token/cost budgeting and rate limits ([[open-questions]] #4).
- **Authorize** — [[agent-access-control]] checks before execution.
- **Observe** — per-call tracing ([[agent-observability]]).
- **Validate** — [[guardrails]] / [[structured-output-contracts]] at syscall admission.

## Control-plane relevance
The single most transferable idea from AIOS: make the syscall (not the whole run) the unit. It is the natural place to attach budgeting, admission, and tracing — the enforcement surface the [[reconciliation-loop]] acts through.

## Appears in
- [[aios]]
- [[agent-scheduling]] · [[agent-operating-system]] · [[agent-observability]] · [[agent-access-control]]
