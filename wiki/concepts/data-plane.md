---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, data-plane]
---

# Data Plane

The execution "muscle" of a distributed system: it does the actual high-throughput work (moving packets, serving requests, running compute) against a **locally-cached copy** of configuration pushed by the [[control-plane]]. It must be fast and must not query the control plane per request.

## Key properties
- Reads config from a local cache; never blocks on the control plane for each request.
- Should degrade safely when disconnected — a **fail-safe TTL** ([[config-propagation]]) makes it refuse to trust stale config forever rather than act on guesswork.
- In Kubernetes: worker nodes (kubelet + kube-proxy). See [[kubernetes]].

## Agentic specialization
The **Agentic Data Plane** = LLM inference calls, agent reasoning/[[react-loop]] execution, vector-DB fetches, and tool/API invocations. Its outputs are stochastic, so the [[control-plane]] validates them before they update system state or reach the user.

## Appears in
- [[understand-control-plane]]
- [[control-plane]] · [[config-propagation]]
- [[architecture]]
