---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, checkpoint, resume, durable-state, mid-run]
---

# Context Snapshot / Restore

Checkpointing and resuming an **in-flight LLM generation** — saving the decoded text (closed models) or the beam-search/logits tree (open models) so a suspended generation resumes without recomputation (AIOS context manager). **Checkpoint/resume for *stochastic generation*, not just process state.**

## Why it matters
This is the missing primitive for two open questions:
- **[[open-questions]] #1 (mid-run failure):** on a guardrail/eval breach mid-run, **suspend → snapshot → remediate → resume** (or roll back to the last checkpoint) instead of kill-and-restart. The agentic answer to "compensate, don't restart."
- **[[open-questions]] #3 (durable run-state):** in-flight generation state is serializable — the "checkpoint half" of durability is proven feasible.

## Caveat
This is **checkpointing, not event-sourcing**: it persists *state snapshots*, not an append-only command log, so deterministic **replay is not provided** (decoding stays stochastic). Pair snapshots with an event/command log + idempotency keys (see [[virtual-context-management]], [[state-graph]]) for real replay.

## Control-plane relevance
Enables preemptive [[agent-scheduling]] and is the concrete mechanism behind a "pause/resume agent run" control-plane verb. Closest classic analog: container checkpointing (CRIU) + pod preemption.

## Appears in
- [[aios]]
- [[agent-scheduling]] · [[reconciliation-loop]] · [[self-correction-loop]] · [[state-graph]] · [[agent-memory]]
