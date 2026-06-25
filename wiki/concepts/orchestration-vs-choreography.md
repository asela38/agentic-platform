---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, orchestration, choreography, multi-agent]
---

# Orchestration vs Choreography

The core architectural tradeoff for coordinating a *team* of agents — structurally the same choice as in microservices. Directly [[open-questions]] #2.

## The two approaches
- **Orchestration (manager agent) 🧑‍💼** — a central agent directs the workflow, evaluating each step's output before routing the next.
  - *Pros:* predictable, strict policy enforcement, easy to reason about.
  - *Cons:* the manager is a bottleneck — every hop pays LLM latency/tokens.
- **Choreography (event-driven) 🔗** — agents publish events to a broker (Kafka/RabbitMQ-style); interested agents react and can run in parallel.
  - *Pros:* scalable, decoupled, concurrent.
  - *Cons:* hard to monitor/debug; silent failures have no central catcher.

## The AI twist
Unlike deterministic microservices, the "services" are stochastic LLMs — so either approach needs [[structured-output-contracts]] to keep handoffs clean. A likely answer is **hybrid**: an orchestrated control plane (policy, admission, HITL) over choreographed worker agents (throughput).

## Appears in
- [[understanding-ai-agents-and-workflows]]
- [[structured-output-contracts]] · [[state-graph]] · [[control-plane]]
- [[architecture]] · [[open-questions]]
