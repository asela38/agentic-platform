---
type: source
paper: true
arxiv: "2404.11584"
authors: "Masterman, Besen, Sawtell, Chao (Neudesic/IBM, Microsoft)"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, survey, agent-architecture, single-vs-multi-agent, practitioner]
---

# Source — The Landscape of Emerging AI Agent Architectures

> `raw/papers/surveys/2404.11584-emerging-agent-architectures.pdf` · [arXiv:2404.11584](https://arxiv.org/abs/2404.11584)
> Practitioner-oriented — the most directly *actionable* survey for architecture decisions.

## Summary
A practitioner survey organized around **single-agent vs multi-agent** and a shared decomposition into **reasoning, planning, tool-calling**. It catalogs single-agent patterns (ReAct, RAISE, Reflexion, AutoGPT+P, LATS) and multi-agent patterns (DyLAN, AgentVerse, MetaGPT, embodied teams), then distills cross-cutting lessons: goal execution hinges on **feedback/self-correction, task decomposition, iterative refinement, and crisp role/leadership definition**. Closes soberly on evaluation, benchmark contamination, observability gaps, and bias/safety.

## Takeaways
1. Choose **single-agent** for narrow, well-defined tool sets/processes (simpler, no peer-chatter, no bad-feedback degradation); choose **multi-agent** for parallelism, division of labor, or multiple feedback perspectives — decide on use-case fit, not raw reasoning gain → [[single-vs-multi-agent]].
2. **Self-correction is the top success factor**: ReAct cut hallucination to 6% vs 14% CoT; without it agents loop forever or drift via a "snowball effect" → [[self-correction-loop]], [[agent-feedback-loops]].
3. **Leadership matters concretely**: a designated leader made teams ~10% faster; leaderless teams burned ~50% of communication just issuing orders → favors a centralized orchestrator.
4. **Constrain inter-agent communication**: structured outputs over free chat (MetaGPT docs + pub/sub); subscribe/filter so agents get only task-relevant info → [[structured-output-contracts]], [[communication-topology]].
5. **Hybrid topology is the norm**: vertical (leader + reports) for isolated tool responsibilities, horizontal (equal peers on a thread) for collaboration; systems reorganize dynamically per phase.
6. Human oversight + clear role definition (incl. access rights in the persona) raise reliability; beware **LLM sycophancy** (agents adopt unsound peer feedback).

## Taxonomy contributed
Two axes: **cardinality** (single vs multi; multi split into [[communication-topology|vertical vs horizontal]]) and a shared **capability decomposition** every agent needs — reasoning, [[agent-planning|planning]] (five approaches), [[tool-calling]] — overlaid with [[agent-profile|persona/role]], optional [[agent-memory|memory]], and a plan→act→evaluate loop.

## Concepts
[[single-vs-multi-agent]] · [[communication-topology]] · [[agent-feedback-loops]] · [[self-correction-loop]] · [[react-loop]] · [[tool-calling]] · [[agent-planning]] · [[agent-observability]] · [[structured-output-contracts]] · [[agent-coordination]] · [[state-graph]] · [[eval-harness]] · [[guardrails]] · [[hitl-hotl-hic]] · [[agent-types]]

## Entities
[[reflexion]] · [[metagpt]] · [[agentverse]] · [[dylan]] · [[crewai]] · [[langgraph]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Refine* — embed an **in-loop evaluator** (Reflexion/LATS) that critiques each step and re-plans before the next action; catching drift mid-run is essential (snowball effect).
- **#2** *Answer (core)* — vertical (orchestrated, lead-directed) vs horizontal (choreographed, peer-volunteered); empirically a designated leader is faster + cheaper → validates a central orchestrator for lifecycle/scheduling, with phase-based dynamic reorganization.
- **#3** *Touches weakly* — RAISE/Reflexion memory are durable-state hints (Reflexion uses a token-limited window, flagged); externalize memory to a DB — our gap.
- **#4** *Touches* — "communication cost" is a measured metric; message filtering / pub-sub / "don't chatter" prompts are cost-control levers → per-tenant token budgeting.
- **#5** *Refine* — thinnest viable = single-agent ReAct loop + defined persona + narrow tools + one evaluator step; defer multi-agent until genuinely needed.
