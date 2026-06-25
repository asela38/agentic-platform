---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, propagation, consistency, push-pull]
---

# Config Propagation (Push/Pull + Fail-safe TTL)

How the [[control-plane]] gets configuration to the [[data-plane]], and how the data plane stays safe when that channel fails.

## Push vs pull
- **Push** (preferred for hot data planes): control plane actively delivers config (HTTP webhook to an admin endpoint, or writing to a shared cache like Redis). The data plane never wastes cycles polling.
- **Pull:** data plane periodically fetches. Simpler, but adds latency and load.

## Propagation delay & consistency
Updates take time to reach every worker → an **eventually-consistent** window (CAP). Tools: **time-based activation** (ship config early with "activate at timestamp T") for coordinated launches; choose strict vs eventual per use case (e.g. security patches favor *fast eventual* over strict, since one lagging node shouldn't block the world).

## Fail-safe TTL (disconnected operation)
The data plane stamps each config with a TTL. If it hasn't heard a fresh OK from the control plane within the window, it **stops trusting stale config** (e.g. returns 503) — safety over guesswork. Mirrors [[leases-and-fencing]] on the data-plane side.

## Agentic specialization
Propagating policy/guardrail/budget updates to agent runtimes, plus a fail-safe: if the control plane is unreachable, agents should refuse risky autonomous actions rather than act on stale policy.

## Appears in
- [[understand-control-plane]]
- [[control-plane]] · [[data-plane]] · [[leases-and-fencing]] · [[retry-backoff-jitter]]
