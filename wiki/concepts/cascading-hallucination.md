---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, failure-mode, multi-agent, hallucination, safety]
---

# Cascading Hallucination

The MAS-specific failure mode: one agent's error is **accepted and propagated** by others through the communication graph, compounding (the "snowball effect"). Ordered/pipelined cooperation can converge to a **confident-but-wrong consensus** (Guo et al. §6.2; Xi et al.).

## Why it matters
- Mitigation must manage **information flow between agents**, not just per-agent correctness.
- Built-in cross-checks help: **debate / majority voting / cross-validation** as a runtime [[eval-harness]] gate.
- Aggravated by **LLM sycophancy** — agents adopt unsound peer feedback (Masterman et al.).

## Control-plane relevance
Argues for [[guardrails]] on the **communication graph**: validate inter-agent messages, insert consensus/debate gates, and prefer auditable [[communication-topology|centralized/layered topologies]] for high-stakes flows. A net-new risk for the platform → tracked as a risk in [[open-questions]].

## Appears in
- [[llm-multi-agent-survey]] · [[rise-of-llm-agents-survey]] · [[emerging-agent-architectures-survey]]
- [[multi-agent-communication]] · [[guardrails]] · [[eval-harness]] · [[grounding-vs-hallucination]]
