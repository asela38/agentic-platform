---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, benchmarks, evaluation, aggregator]
---

# Agent Benchmarks (aggregator)

The evaluation benchmarks recurring across the surveys — the empirical substrate for the [[eval-harness]]. Aggregated here rather than as separate pages.

| Benchmark | Measures | In corpus |
|---|---|---|
| **AgentBench** | LLMs as agents across diverse environments | `raw/papers/evaluation/2308.03688-agentbench.pdf` |
| **GAIA** | general AI-assistant tasks (real-world reasoning + tool use) | `raw/papers/evaluation/2311.12983-gaia.pdf` |
| **SWE-bench** | resolving real GitHub issues (software agents) | `raw/papers/evaluation/2310.06770-swe-bench.pdf` |
| **ToolBench / ToolEval** | tool/API-use mastery; LLM-judge pass+win rate (ToolLLM) | `raw/papers/tool-use/2307.16789-toolllm.pdf` |
| **APIBench** | tool-selection + API-hallucination via AST matching (Gorilla) | `raw/papers/tool-use/2305.15334-gorilla.pdf` |
| WebArena / WebShop / Mind2Web | web-agent environments | — |
| SmartPlay / WildBench | gaming / open-ended eval | — |

## Relevance
- Evaluation is **hard and partly unsolved**: benchmark contamination, static benchmarks, self-authored eval sets, and stochastic re-runs undermine single-pass pass/fail (Masterman et al.). → the [[eval-harness]] must assume non-determinism (multi-run, distributional checks).
- Existing benchmarks **overlook emergent MAS behavior** (Guo et al. §6.5) → need system-level eval, see [[agent-observability]], [[cascading-hallucination]].
- **ToolEval** models an automatic LLM-judge eval (pass rate + win rate, multi-run averaging, ~87% human agreement); its caveat — score against **stored observations**, not live re-calls (APIs are temporally variable) — is key for [[open-questions]] #3.
- **APIBench** measures [[api-hallucination]] deterministically via AST sub-tree matching — a cheap pre-execution [[guardrails|guardrail]].

## Appears in
- **Source papers:** [[agentbench]] · [[gaia]] · [[swe-bench]]
- [[llm-autonomous-agents-survey]] · [[llm-multi-agent-survey]] · [[emerging-agent-architectures-survey]] · [[rise-of-llm-agents-survey]] · [[toolllm]] · [[gorilla]] · [[toolformer]]
- [[eval-harness]] · [[agent-observability]] · [[api-hallucination]]
