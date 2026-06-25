---
type: source
created: 2026-06-25
updated: 2026-06-25
tags: [source, ai-agents, agentic-workflows, stochasticity]
---

# Source — Understanding AI Agents and Their Workflows

> Origin: `raw/Understanding AI Agents and Their Workflows.md` — Gemini tutorial conversation (2026-06-24), the agent loop → agent taxonomy → multi-agent workflows → managing stochasticity.

## Summary
A Socratic walkthrough of AI agents from the ground up. An agent runs a continuous **perceive → reason → act** loop against an environment; the [[react-loop]] (Reason+Act) extends it to multi-step tool use. Agents form a taxonomy from rigid reflex (if-then) through goal/utility-based to modern learning/LLM-based agents that reason, plan, use tools, and self-heal. Scaling to *teams* of specialized agents mirrors **microservices**, surfacing the [[orchestration-vs-choreography]] tradeoff. The unifying hurdle is **stochasticity** — same input ≠ same output — managed (never eliminated) by three strategies: deterministic [[guardrails]], an [[eval-harness]] (incl. LLM-as-judge fuzzy testing), and [[structured-output-contracts]] for safe handoffs. Human oversight is layered via the [[hitl-hotl-hic]] spectrum, routed by risk.

## Takeaways
1. **The agent loop:** perceive (sensors) → reason (brain/LLM) → act (actuators) → observe → repeat. [[react-loop]] = the multi-step, tool-using extension. See [[agent-lifecycle]].
2. **Agent taxonomy:** reflex → goal/utility-based → learning/LLM-based. The leap to LLM agents is *intent & judgment* over keyword matching. See [[agent-types]].
3. **Multi-agent ≈ microservices**, with the [[orchestration-vs-choreography]] tradeoff: manager-agent (predictable, bottleneck) vs event-driven pub/sub (scalable, hard to debug).
4. **Stochasticity is the central engineering hurdle**, managed by deterministic [[guardrails]] (live brakes), an [[eval-harness]] (pre-prod crash-test + LLM-as-judge), and [[structured-output-contracts]] (Pydantic/JSON-Schema) for crash-proof handoffs.
5. **Human oversight spectrum** [[hitl-hotl-hic]]: in-the-loop (must approve) / on-the-loop (monitor+interrupt) / in-command (AI as tool). Route by risk — high-value→HITL, low-value→HOTL.

## Concepts
[[agent-lifecycle]] · [[agent-types]] · [[react-loop]] · [[orchestration-vs-choreography]] · [[guardrails]] · [[eval-harness]] · [[structured-output-contracts]] · [[hitl-hotl-hic]] · [[state-graph]] · [[self-correction-loop]]

## Entities
[[pydantic]] · [[gemini]]

## Tested against open questions
Refines [[open-questions]] **#2** (orchestration vs choreography — names the microservices analogy & tradeoffs directly) and **#1** (eval/guardrail/self-correct + HITL escalation as mid-run-failure responses). Reinforces **R1** (differentiate on eval/guardrail/HITL-native control plane).
