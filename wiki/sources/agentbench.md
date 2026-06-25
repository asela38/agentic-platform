---
type: source
paper: true
arxiv: "2308.03688"
authors: "Liu, Yu, Zhang, Xu, Lei, Lai, Gu, et al. (Tsinghua, OSU, UC Berkeley)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, evaluation, benchmark]
---

# Source — AgentBench: Evaluating LLMs as Agents

> `raw/papers/evaluation/2308.03688-agentbench.pdf` · [arXiv:2308.03688](https://arxiv.org/abs/2308.03688) · ICLR 2024 · in [[agent-benchmarks]]

## Summary
The first systematic multi-environment benchmark for LLMs-as-agents: **8 environments** in 3 groundings — code (OS, DB, Knowledge Graph), game (Card Game, Lateral-Thinking Puzzles, House-Holding), web (Web Shopping, Web Browsing). Formalizes the agent as a **POMDP**, evaluates 29 models with single-primitive CoT over 5–50 interactive rounds. Headline: a large API-vs-open gap (GPT-4 4.01 vs best OSS 0.96); poor long-horizon reasoning, decision-making, and instruction-following are the main obstacles. Ships a Server-Client, Docker-isolated toolkit.

## Takeaways
1. Measures instruction-following, planning, tool use, self-correction, and **multi-round long-horizon** decision-making under partial observability.
2. **Failure-mode taxonomy** (the reusable bit): **Context-Limit-Exceeded · Invalid-Format · Invalid-Action · Task-Limit-Exceeded · Complete** — TLE (timeout/looping) dominates.
3. Naive averaging across heterogeneous tasks misleads → **normalize per-task difficulty** before aggregating (an SLO-scorecard lesson).
4. Eval determinism via temperature=0 + full trajectory logging (an eval simplification, not a production strategy).

## Concepts
[[eval-harness]] · [[agent-observability]] · [[agent-types]] · [[agents-environment-interface]] · [[guardrails]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
- **#1** *Strong* — the 5-reason taxonomy is a ready **terminal-state enum** for control-plane health: IF/IA → schema + action-space validation; **TLE → round budgets, no-progress + loop detection** (the dominant failure); CLE → [[virtual-context-management|context management]].
- **#5** *Informative* — a POC harness must measure SR vs deterministic oracle, bounded rounds, and a typed finish-reason. The OS task is a clean minimal end-to-end loop.
- **#4** *Light* — caps history tokens (≤3500); no per-run cost model.

## Notable for control-plane design
The eval-harness must record a **typed finish-reason** for every run; AgentBench's taxonomy maps directly onto control-plane guardrails (schema validator + action-space/permission validator, environment-dependent). The Server-Client + Docker-per-worker design is itself a small data/control-plane split (isolation-per-run as a primitive).
