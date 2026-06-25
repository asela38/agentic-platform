---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, evals, testing, llm-as-judge]
---

# Eval Harness

An automated, pre-production test environment that runs many synthetic cases against an agent to measure how often it succeeds/fails — the "crash-test facility" before the agent hits the road (distinct from live [[guardrails]]).

## Why & how
- LLMs are stochastic, so you can't test a prompt once — you need a **dataset** of cases incl. edge cases (e.g. unsupported currency, ambiguous "¥" symbol).
- Produces a statistical confidence score ("94% accurate at sorting refunds") on every prompt/code change.
- **LLM-as-judge / fuzzy testing 🌫️** — a cheaper LLM judges semantic criteria ("was it polite and on-topic?") instead of exact string matching.
- Run *before* shipping a change (e.g. a new currency) to catch systemic flaws before they touch production.

## Role in the control plane
This is the "no clean K8s analog" cell of [[architecture]] — evals + tracing for stochastic behavior are a *first-class* control-plane concern here, and the reconciler should reconcile against **eval-validated** outputs, not raw ones. See [[open-questions]] #1, R1.

## Appears in
- [[understanding-ai-agents-and-workflows]]
- [[guardrails]] · [[hitl-hotl-hic]] · [[structured-output-contracts]]
- [[architecture]]
