---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, environment, interface, multi-agent]
---

# Agents-Environment Interface

How agents perceive and act upon their environment (Guo et al. §3.1). One of the four MAS design aspects; defines the "world" the agent is grounded in.

## Three types (Guo et al.)
- **Sandbox** — simulated, constrained environment (code interpreter, Minecraft, game rules). Safe for testing/evaluation.
- **Physical** — real world with physics constraints (robotics — largely [[multimodal-perception|out of scope]] for us).
- **None** — pure agent-to-agent, no external environment (e.g. debate).

## Control-plane relevance
The interface determines what "actual state" means for [[desired-vs-actual-state|reconciliation]] and where [[agent-action|action]] side-effects land. A **sandbox** interface is the natural substrate for the [[eval-harness]] and for safe execution of unverified agent actions before they touch production — relevant to the thinnest POC ([[open-questions]] #5).

## Appears in
- [[llm-multi-agent-survey]]
- [[grounding-vs-hallucination]] · [[agent-action]] · [[eval-harness]]
