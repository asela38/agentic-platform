---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, fencing, leases, split-brain, distributed-systems]
---

# Leases & Fencing

The safety mechanism that prevents a suspected-dead-but-actually-alive worker from causing **split-brain** or duplicate work when the [[control-plane]] spins up a replacement.

## How it works
- **Lease (TTL token):** the control plane grants a worker the right to do work for a fixed window (e.g. 60s); the worker must continuously **renew** it.
- **Fencing:** if the control plane stops hearing from the worker, it waits for the lease to expire before launching a replacement. The worker, knowing its lease lapsed, **voluntarily self-terminates / stops working** — it "disarms" itself.
- Net effect: the old and new workers can never both act on the same task, even under a network partition. Trades a bounded delay (lease length) for correctness.

## Why it matters here
Directly addresses the false-death problem from [[health-checks-heartbeats]]. The lease/TTL idea recurs at the data plane as a fail-safe ([[config-propagation]]).

## Agentic specialization
Leases are a candidate substrate for **idempotency & exactly-once agent execution** — fencing a stalled agent-run before a retry prevents double tool-calls (e.g. issuing a refund twice). See [[open-questions]] #3.

## Appears in
- [[understand-control-plane]]
- [[health-checks-heartbeats]] · [[reconciliation-loop]] · [[config-propagation]] · [[kubernetes]]
