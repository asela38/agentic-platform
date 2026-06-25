---
type: source
paper: true
arxiv: "2308.11432"
authors: "Wang, Ma, Feng, Zhang, et al. (Gaoling School of AI, Renmin University)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, survey, agent-architecture, agent-memory, agent-planning, evaluation]
---

# Source — A Survey on LLM based Autonomous Agents

> `raw/papers/surveys/2308.11432-llm-autonomous-agents-survey.pdf` · [arXiv:2308.11432](https://arxiv.org/abs/2308.11432)

## Summary
A holistic survey organized around **construction, application, and evaluation**. Its central contribution is a unified agent-construction framework of four modules — **Profile, Memory, Planning, Action** — where the profile shapes memory and planning, all feeding the action module that touches the environment. It treats **capability acquisition** (fine-tuning vs prompt-engineering vs "mechanism engineering") as orthogonal to architecture, then builds an evaluation taxonomy (subjective vs objective). A reference-architecture/taxonomy paper — the cleanest decomposition of an agent's internals, i.e. the *managed object* a control plane schedules.

## Takeaways
1. The **profile→(memory, planning)→action** decomposition is a stable per-run component set the control plane manages — it is the agent runtime, not the control plane.
2. [[agent-memory]] is modeled as short-term (context window) vs long-term (external vector store / **DB via SQL**, e.g. ChatDB), with read/write/reflection operations.
3. Memory *reading* is a scored retrieval: `argmax(α·recency + β·relevance + γ·importance)` — a tunable, inspectable policy.
4. Memory *writing* must handle **duplication** (dedup/aggregate) and **overflow** (FIFO eviction) — memory needs a lifecycle/GC policy → bears on [[open-questions]] #3.
5. [[agent-planning]] splits by feedback: *without* (CoT, ToT, external PDDL planners like LLM+P) vs *with* (environmental, human, model/self-refine) — the closed-loop variant is reconciliation-flavored.
6. The action module's **impact** changes the environment AND internal state — the explicit **non-idempotent surface** where replay/idempotency concerns live.
7. [[capability-acquisition]] introduces "mechanism engineering" (critic trial-and-error, debate, experience accumulation, self-evolution) as a third path beyond weights and prompts.

## Taxonomy contributed
The unified **Profile / Memory / Planning / Action** construction framework ([[agent-profile]] · [[agent-memory]] · [[agent-planning]] · [[agent-action]]); capability-acquisition axis ([[capability-acquisition]]); evaluation taxonomy (subjective: human/Turing; objective: metrics/protocols/benchmarks) feeding [[eval-harness]].

## Concepts
[[agent-profile]] · [[agent-memory]] · [[agent-planning]] · [[agent-action]] · [[tool-calling]] · [[capability-acquisition]] · [[react-loop]] · [[self-correction-loop]] · [[state-graph]] · [[desired-vs-actual-state]] · [[eval-harness]] · [[structured-output-contracts]] · [[hitl-hotl-hic]] · [[guardrails]] · [[agent-types]]

## Entities
[[reflexion]] · [[voyager]] · [[generative-agents]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Refine* — agent's native failure response is **re-plan/self-correct**, not compensate/rollback; control plane must supply *rich* failure signals (DEPS: detailed failure reasons) and own checkpoint-vs-HITL above the agent.
- **#3** *Strongly refines (most relevant)* — memory module = durable run-state design space; **ChatDB** (transactional DB memory) is the closest replayable/queryable substrate; adopt external memory with explicit write/overflow/reflection policies. Replay determinism + tool-side-effect idempotency still open.
- **#4** *Touches* — cost ≈ number of LLM calls per step (memory read/write + plan + act); meter per-module call counts.
- **#5** *Refine* — thinnest reconciler-demonstrating agent = ReAct loop over a declared [[agent-profile]] + one external tool + DB/file-backed memory.
