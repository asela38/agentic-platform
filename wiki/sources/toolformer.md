---
type: source
paper: true
arxiv: "2302.04761"
authors: "Schick, Dwivedi-Yu, Dessì, Raileanu, Lomeli, Zettlemoyer, Cancedda, Scialom (Meta AI)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, tool-use, tool-learning, self-supervised]
---

# Source — Toolformer: LMs Can Teach Themselves to Use Tools

> `raw/papers/tool-use/2302.04761-toolformer.pdf` · [arXiv:2302.04761](https://arxiv.org/abs/2302.04761)

## Summary
A 6.7B model finetuned to decide *which* API to call, *when*, *with what args*, and *how to splice results back* — learned **fully self-supervised** from a few demos per tool. The pipeline annotates a corpus with candidate API calls, executes them, and keeps only calls whose result **measurably reduces the LM's next-token loss**. Tool-use is added without vocabulary changes and without hurting base perplexity; five tools (QA, calculator, search, translation, calendar) yield zero-shot gains beating much larger models. Ability emerges only ~775M+ params.

## Takeaways
1. **Tool-use is learned, not hand-engineered** ([[tool-learning]]): one self-supervised objective replaces human annotation and task-specific prompting.
2. The filter is a **loss-based admission test** (`keep iff result reduces loss ≥ τ`) — a label-free automated eval that admits/rejects each candidate action.
3. API calls are a **typed in-band text contract**: `<API> name(input) → result </API>`, generated mid-stream, paused for real execution, then resumed → [[structured-output-contracts]], [[agent-action]].
4. Tool-use is **additive** — base LM perplexity unchanged when calls disabled.
5. **Cost-blind by the authors' own admission** — "does not take into account the tool-dependent computational cost" → motivates [[open-questions]] #4.
6. Limitations: **no tool chaining, no interactive/iterative use** — stops exactly at the orchestration boundary the control plane must own.

## Mechanism contributed
The self-supervised [[tool-learning]] loop — **sample** candidate calls → **execute** against the real tool → **filter** by loss reduction → **finetune** on surviving calls — plus the self-delimiting API-call format.

## Concepts
[[tool-learning]] · [[tool-calling]] · [[capability-acquisition]] · [[structured-output-contracts]] · [[agent-action]] · [[grounding-vs-hallucination]] · [[eval-harness]] · [[agents-environment-interface]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
- **#1** *Refine* — the loss-filter is a **build-time** admission gate, not a runtime guardrail → argues for two tiers: an offline "does this action help?" eval feeding a [[tool-registry]], plus a separate runtime guardrail. No mid-run answer.
- **#3** *Refine (slightly)* — the annotate→execute→filter pipeline is offline batch replay; **tools must be reproducible to be loss-filterable** → supports treating tool calls as cacheable/replayable units.
- **#4** *Touches (as a gap)* — explicit cost-blindness motivates a cost/latency-aware admission policy.
- **#5** *Strong* — the pipeline IS a thin reconciler-shaped loop: sample → execute → measure utility → keep/discard. A POC can adopt the `<API>…→…</API>` contract + pause/execute/resume as the entire tool mechanism, deferring chaining.
- **#2** *Barely* — single-agent; explicitly cannot even chain tools.
