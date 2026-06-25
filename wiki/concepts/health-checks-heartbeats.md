---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, liveness, distributed-systems]
---

# Health Checks & Heartbeats

The two complementary liveness-detection mechanisms a [[control-plane]] uses to know whether a [[data-plane]] worker is alive — far more responsive than periodic cron-style checks.

## The two mechanisms
- **Heartbeats ❤️** — the worker repeatedly sends a tiny "I'm alive" signal at strict intervals; miss N in a row → suspect dead. Frequent, lightweight.
- **Health checks / probes 🩺** — the control plane actively pings a worker endpoint (e.g. `/healthz`); error/timeout → unhealthy. Deeper, less frequent.
- Layer them: fast heartbeat for responsiveness + slower probe for depth, without overloading workers.

## The trap: network flakiness
A few dropped heartbeats from a *healthy* worker can cause false-death → duplicate work / split-brain. The fix is not to react instantly but to gate action behind [[leases-and-fencing]].

## Agentic specialization
Liveness of agent runtimes/workers, plus a higher-order question: an agent can be "alive" yet stuck in a runaway reasoning loop (burning tokens) — liveness ≠ progress. The control plane also needs *budget/progress* probes.

## Appears in
- [[understand-control-plane]]
- [[reconciliation-loop]] · [[leases-and-fencing]] · [[kubernetes]]
