---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-types, taxonomy]
---

# Agent Types

A taxonomy of agents by the complexity of their "brain" — useful for deciding *which* control-plane guarantees each class needs.

## The classes
1. **Reflex agents ⚡** — pure if-then on the current moment; no memory, no foresight (e.g. motion-light, keyword→API call). Deterministic, cheap, brittle to phrasing.
2. **Goal / utility-based agents 🎯** — evaluate options to reach a goal or maximize a score (e.g. GPS routing). Deliberate but still rule/math-bound.
3. **Learning / LLM-based agents 🧠** — reason over intent & context, plan, use tools, self-correct (e.g. coding assistant that runs/fixes its own code). Powerful but **stochastic**.

## Why it matters here
The jump to LLM agents trades determinism for judgment — and judgment is exactly what makes them need [[guardrails]], an [[eval-harness]], and [[hitl-hotl-hic]]. The control plane should likely apply *graduated* rigor: heavier validation for LLM agents, light-touch for reflex ones.

## Appears in
- [[understanding-ai-agents-and-workflows]]
- [[agent-lifecycle]] · [[react-loop]] · [[guardrails]]
