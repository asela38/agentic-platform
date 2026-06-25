---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, feedback, self-correction, reconciliation]
---

# Agent Feedback Loops

The umbrella for the explicit critique/evaluation steps that catch error drift **before it compounds** — the single most-cited success factor across the surveys (Masterman et al.). The conceptual bridge between [[self-correction-loop]] (the agent fixing its own output) and the [[reconciliation-loop]] (the control plane driving actual→desired).

## Feedback sources (Guo et al.; Wang et al.)
- **Environmental** — observe the result of an action ([[react-loop]], DEPS).
- **Agent** — peer critique, debate, voting (also a [[cascading-hallucination|cross-check]] gate).
- **Human** — [[hitl-hotl-hic]] validation/feedback.
- **Self / model** — self-refine, Reflexion verbal feedback, SelfCheck.
- **None** — open-loop (brittle; agents loop or drift via the snowball effect).

## Control-plane relevance
"Plan → act → evaluate, re-plan on drift" is structurally the K8s reconcile step (observe actual → diff desired → act). The evaluator IS the controller's diff-and-correct stage; **bounding it** prevents the runaway-loop failure mode. The control plane should make the feedback signal **rich** (detailed failure reasons), not binary ([[open-questions]] #1).

## Appears in
- [[emerging-agent-architectures-survey]] · [[llm-autonomous-agents-survey]] · [[rise-of-llm-agents-survey]]
- [[self-correction-loop]] · [[reconciliation-loop]] · [[react-loop]] · [[agent-planning]]
