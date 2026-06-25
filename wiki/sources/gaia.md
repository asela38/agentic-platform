---
type: source
paper: true
arxiv: "2311.12983"
authors: "Mialon, Fourrier, Swift, Wolf, LeCun, Scialom (Meta FAIR, HuggingFace)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, evaluation, benchmark]
---

# Source — GAIA: a Benchmark for General AI Assistants

> `raw/papers/evaluation/2311.12983-gaia.pdf` · [arXiv:2311.12983](https://arxiv.org/abs/2311.12983) · in [[agent-benchmarks]]

## Summary
466 human-authored real-world questions that are **conceptually simple for humans, hard for AI** (humans 92% vs GPT-4+plugins <30% L1, 0% L3). Each has a **single short factual answer** → cheap, robust **quasi-exact-match** scoring (no judge model). Answering requires multi-step reasoning, web browsing, multimodality, and tool use — abilities that resist memorization (answers absent from pretraining; action space too diverse to brute-force). Three difficulty levels by steps × distinct tools.

## Takeaways
1. **Decouple task difficulty from verification cost**: hard open-world task, but a constrained deterministic output → automatic, prompt-insensitive, contamination-resistant scoring.
2. A **format-enforcing prefix** ("FINAL ANSWER: …") bridges stochastic generation to the exact-match grader → [[structured-output-contracts]].
3. Auditable reasoning trace exposes ungrounded paths (unlike multiple-choice) → [[grounding-vs-hallucination]].
4. Difficulty axis = **steps × tools**; capability counts: web 355, code 154, multimodal 138.

## Concepts
[[eval-harness]] · [[tool-calling]] · [[agent-planning]] · [[grounding-vs-hallucination]] · [[structured-output-contracts]] · [[multimodal-perception]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
- **#5** *Strongest* — defines the bar a real assistant must clear; **exact-match over golden tasks** is the cheap regression gate a POC needs (no LLM judge).
- **#1** *Indirect* — measures end-to-end multi-step robustness but treats the run as a black box (outcome metric, not failure-handling).
- **#4** *Light* — its own *eval* cost is ~zero (no judge model) — argues exact-match harnesses are cheap.

## Notable for control-plane design
**Exact-match-over-golden-tasks** is the cheap, robust harness primitive — the antidote to expensive/biased LLM-as-judge eval; reserve judge-based eval for genuinely open-ended outputs. Keep a **private golden-answer set** so the agent fleet can't overfit the harness; enforce a strict **output template** so stochastic generations are mechanically scorable. The central tension: stochastic agents must hit one deterministic answer across many steps → per-step reliability over long horizons is the key SLO.
