---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, observability, tracing, eval]
---

# Agent Observability

Capturing the full **thought → action → observation trajectory** of an agent (as [[react-loop|ReAct]] does) for interpretability, debugging, and trust — the sibling of the [[eval-harness]] and the agentic analog of distributed tracing.

## Key points
- Record the decision trajectory, not just outcomes — essential for debugging *stochastic* agents (Masterman et al.).
- In MAS, **communication logs are the primary artifact** (LTC, ProAgent); the platform needs **system-level** tracing, not only per-agent (Guo et al. §6.5 warns benchmarks overlook emergent behavior).
- Agents express confidence poorly (calibration problem, Xi et al.) → the platform must **externally** assess success rather than trust agent self-report.

## Control-plane relevance
One of the "no clean K8s analog" cells of [[architecture]]: eval + tracing for stochastic behavior is a first-class control-plane concern. Trajectory + message-graph traces feed [[health-checks-heartbeats|progress/liveness]] signals and the [[eval-harness]]; without them, [[cascading-hallucination]] is undetectable.

## Appears in
- [[emerging-agent-architectures-survey]] · [[llm-multi-agent-survey]] · [[agent-ai-horizons-survey]]
- [[eval-harness]] · [[health-checks-heartbeats]] · [[cascading-hallucination]]
