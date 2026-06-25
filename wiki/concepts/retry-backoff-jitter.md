---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, resilience, retries, backoff, jitter]
---

# Retry, Backoff & Jitter

The resilience pattern for control-plane calls (e.g. pushing config) that may transiently fail, without overwhelming a struggling system or synchronizing a fleet into a spike.

## The pattern
- **Retry** instead of giving up on transient failures.
- **Exponential backoff** — space retries out with growing delays (e.g. 3s → 3m → 9m) so a struggling receiver gets time to recover.
- **Jitter** — add randomness to each delay so N independent clients don't retry in lockstep and create a **thundering herd**. (`sleep(delay + random_jitter)`.)
- After max attempts: stop, trigger an alert / fall back.

## Agentic specialization
Applies to inter-agent calls, tool/API invocations, and LLM provider calls (rate limits, 5xx). Backoff+jitter also governs the bounded **re-prompt** attempts in the [[self-correction-loop]] before terminal escalation.

## Appears in
- [[understand-control-plane]]
- [[config-propagation]] · [[reconciliation-loop]] · [[self-correction-loop]]
