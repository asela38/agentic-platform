---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, architecture, decision-axis]
---

# Single vs Multi-Agent

The cardinality decision: should one model or a team of role-specialized models execute a goal? Decide on **use-case fit, not raw reasoning gain** (Masterman et al.).

## Guidance (Masterman et al.)
- **Single-agent** when: narrow, well-defined tool set + well-defined process. Simpler to build, no cross-agent chatter, immune to bad peer feedback. Risk: gets stuck in execution loops if reasoning/refinement is weak.
- **Multi-agent** when: parallel/distinct execution paths, division of labor by skill, or multiple feedback perspectives. Risk: overhead, [[cascading-hallucination]], sycophancy; "multi-agent discussion does not necessarily enhance reasoning when the prompt is already robust."

## Control-plane relevance
Start **single-agent** for the thinnest POC ([[open-questions]] #5) — every survey implies the minimal viable agent is a single [[react-loop|ReAct]] loop + persona + narrow tools + one evaluator. Add multi-agent only when parallelism or multi-perspective feedback is genuinely needed; the control plane should support **both** and let the [[agent-profile|spec]] declare cardinality.

## Appears in
- [[emerging-agent-architectures-survey]] · [[llm-multi-agent-survey]]
- [[communication-topology]] · [[agent-types]] · [[react-loop]]
