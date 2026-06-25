---
type: source
paper: true
arxiv: "2212.08073"
authors: "Bai, Kadavath, Kundu, Askell, ... Kaplan (Anthropic)"
year: 2022
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, safety, alignment, rlaif]
---

# Source — Constitutional AI: Harmlessness from AI Feedback

> `raw/papers/safety-guardrails/2212.08073-constitutional-ai.pdf` · [arXiv:2212.08073](https://arxiv.org/abs/2212.08073)
> **Scope note:** largely a *training-time alignment* paper — out of scope for runtime control-plane machinery; ingested for its transferable ideas (principles-as-policy, LLM-as-judge).

## Summary
Trains a harmless-but-non-evasive assistant with **~zero human harm-labels** — the only human oversight is a short list (~16) of natural-language principles (the "constitution"). Two phases: (1) **SL** — the model **critiques its own response against a sampled principle, then revises** (iterated), and is finetuned on the revisions; (2) **RLAIF** — an **LLM (not a human) judges** which of two responses better satisfies a principle, producing AI preference data → a preference model → RL. Chain-of-thought in the critique/judge steps improves results. A Pareto improvement over RLHF with far fewer human labels.

## Takeaways
1. The **constitution = a small, human-legible, declarative policy** (~16 principles) instead of tens of thousands of labels.
2. **Self-critique-and-revise** is a canonical [[self-correction-loop]] template (identify violation → rewrite), iterable.
3. **RLAIF / LLM-as-judge** is the lineage of automated [[eval-harness]] scoring; judge accuracy rises with scale + CoT (capability-dependent).

## Concepts
[[guardrails]] · [[self-correction-loop]] · [[eval-harness]] · [[agent-feedback-loops]]

## Entities
(method, not a tracked system — Anthropic)

## Tested against open questions
- **#1** *Indirect* — critique→revise as a runtime self-correction template (detect policy violation → regenerate), distinct from blind retry. Lineage only; the paper is offline training.
- **Eval (cross-cutting)** — strong lineage for **LLM-as-judge**; supports model-as-judge for scoring agent output, with reliability caveats.
- **#2/#3/#4/#5** — out of scope (alignment training, not control-plane machinery).

## Notable for control-plane design
**Principles-as-declarative-policy**: a "constitution" is conceptually a [[guardrails|guardrail policy spec]] — authored once, enforced broadly (maps onto a desired-state/policy artifact). **AI-as-judge** for scalable eval ([[eval-harness]]) without per-case human labels. **Critique-and-revise** generalizes from training into a runtime guardrail/repair step. **Out of scope:** model *training* — the platform consumes aligned models, it doesn't produce them.
