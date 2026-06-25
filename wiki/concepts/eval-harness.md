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

## Eval-signal strength (the benchmark cluster)
Three eval styles, strongest-grounding last:
- **Exact-match over golden tasks** ([[gaia|GAIA]]) — *decouple task difficulty from verification cost*: hard open-world task, one deterministic answer → cheap, robust, contamination-resistant scoring (no judge model). Keep a **private** golden set; enforce an output template.
- **Execution / test-grounded** ([[swe-bench|SWE-bench]]) — the **strongest** signal: run the artifact against a test suite. **FAIL_TO_PASS** (did it do the job) + **PASS_TO_PASS** (did it break anything = a regression guardrail). Generalizes to any state-mutating action.
- **LLM-as-judge / fuzzy** ([[constitutional-ai|RLAIF lineage]]) — for genuinely open-ended outputs; reliability is capability-dependent → multi-run + judge against *stored observations*, not live re-calls.

**Typed finish-reasons** ([[agentbench|AgentBench]]): every run should record Complete / Context-Limit / Invalid-Format / Invalid-Action / Task-Limit(timeout-or-loop) — a ready terminal-state enum for [[agent-observability]] and #1. Normalize per-task difficulty before aggregating an SLO scorecard.

## Role in the control plane
This is the "no clean K8s analog" cell of [[architecture]] — evals + tracing for stochastic behavior are a *first-class* control-plane concern here, and the reconciler should reconcile against **eval-validated** outputs, not raw ones. Eval also gates [[model-routing]] (prove a cheaper model still passes). See [[open-questions]] #1, R1.

## Appears in
- [[understanding-ai-agents-and-workflows]] · [[agentbench]] · [[gaia]] · [[swe-bench]] · [[constitutional-ai]]
- [[guardrails]] · [[hitl-hotl-hic]] · [[structured-output-contracts]] · [[agent-observability]] · [[model-routing]]
- [[architecture]]
