---
type: source
paper: true
arxiv: "2304.03442"
authors: "Park, O'Brien, Cai, Morris, Liang, Bernstein (Stanford & Google)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, foundations, memory, agent-society]
---

# Source — Generative Agents: Interactive Simulacra of Human Behavior

> `raw/papers/foundations/2304.03442-generative-agents.pdf` · [arXiv:2304.03442](https://arxiv.org/abs/2304.03442) · UIST '23 · source paper for entity [[generative-agents]] · **canonical [[agent-memory]] design**

## Summary
LLM-backed agents that simulate believable human behavior over long horizons via a cognitive architecture centered on a **memory stream** — an append-only, timestamped natural-language log of observations. A **retrieval function** scores memories by `recency·importance·relevance` to fit the context window; **reflection** periodically synthesizes memories into a cited tree of higher-level insights; **planning** recursively decomposes a daily agenda and re-plans on new observations. 25 agents in "Smallville" produce emergent social behavior (info diffusion, relationships, coordination). Ablations show each component is causally necessary (full vs memoryless Cohen's d = 8.16).

## Takeaways
1. **Memory stream** = append-only, NL, timestamped event log — all behavior reasoned from it, not prompt-resident state.
2. **Retrieval scoring** (normalized): `α_rec·recency(decay 0.995) + α_imp·importance(LLM 1–10) + α_rel·relevance(cosine)` — tunable, inspectable.
3. **Reflection** = threshold-triggered synthesis into cited higher-level abstractions = **log compaction / derived state** with provenance.
4. **Planning** = recursive top-down decomposition + a perceive→"react or continue?" re-planning loop.
5. Coordination is pure **choreography** — emergent, but also uncontrolled drift (e.g. a spontaneous afternoon-drinking habit).

## Concepts
[[agent-memory]] · [[agent-planning]] · [[agent-society]] · [[self-correction-loop]] · [[agent-observability]] · [[agents-environment-interface]] · [[react-loop]] · [[grounding-vs-hallucination]] · [[orchestration-vs-choreography]]

## Entities
[[generative-agents]] · [[letta]] · [[reflexion]] · [[agent-benchmarks]]

## Tested against open questions
- **#3** *Strong (central exhibit)* — the memory stream IS durable append-only run-state; the whole eval is *replaying the stream*. **Caveats:** not idempotent (re-running a step yields fresh stochastic memories), no content-addressed IDs/dedup/fencing, and **reads mutate `last_accessed_at`** (a side effect hostile to clean replay). Unbounded growth + O(n) retrieval.
- **#5** *Strong* — ablation ladder = a minimal-increment roadmap: observation-log-only → +planning → +reflection.
- **#2** *Relevant* — choreography enables emergence but produces drift → a deterministic platform must add the orchestration layer this paper omits.
- **#1** *Partial* — the react loop re-plans but cannot roll back committed environment effects.
- **#4** *Cost* — "thousands of dollars" / days to simulate 25 agents for 2 game-days; every step does retrieval + multiple LLM calls.

## Notable for control-plane design
Adopt the **memory stream** as the durable run-state primitive `(text, created_at, last_accessed_at, importance, embedding)`; the **retrieval scorer** as the context-assembly policy; **reflection** as periodic state compaction with provenance. Contrast with [[virtual-context-management|MemGPT/Letta]]: MemGPT's explicit paging (named, addressable pages) is more idempotency-friendly; this scoring approach is simpler but recompute-costly. Lacks content-addressed IDs, fencing, transactional boundaries → exactly the [[open-questions]] #3 gap.
