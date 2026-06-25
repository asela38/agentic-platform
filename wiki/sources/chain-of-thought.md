---
type: source
paper: true
arxiv: "2201.11903"
authors: "Wei, Wang, Schuurmans, Bosma, Ichter, Xia, Chi, Le, Zhou (Google)"
year: 2022
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, foundations, reasoning, prompting]
---

# Source — Chain-of-Thought Prompting Elicits Reasoning in LLMs

> `raw/papers/foundations/2201.11903-chain-of-thought.pdf` · [arXiv:2201.11903](https://arxiv.org/abs/2201.11903) · NeurIPS 2022

## Summary
Introduces **chain-of-thought (CoT) prompting**: few-shot exemplars augmented with **intermediate natural-language reasoning steps** (⟨input, chain-of-thought, output⟩) so a large model decomposes multi-step problems before answering. No fine-tuning — eight hand-written exemplars take PaLM 540B from 18%→57% on GSM8K. The benefit is an **emergent ability of scale** (nothing below ~100B params), and ablations show the gain comes from the *sequential reasoning itself*, not extra compute or knowledge activation. The **foundational primitive under [[react-loop|ReAct]], [[decision-tree-reasoning|ToT]], and [[agent-planning]]**.

## Takeaways
1. Pure prompting — 8 exemplars, off-the-shelf model — more than doubles solve rates on hard tasks.
2. **Emergence with scale**: a capability cliff at ~100B params; below it small models produce "fluent but illogical" chains → input to [[agent-profile|model-selection]].
3. The reasoning trace is **interpretable** ("a window into model behavior") → [[agent-observability]].
4. CoT trades **more output tokens for accuracy** — a tunable cost/correctness knob ([[open-questions]] #4).

## Concepts
[[agent-planning]] · [[agent-observability]] · [[decision-tree-reasoning]] · [[self-correction-loop]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
Mostly **foundational** (a data-plane reasoning primitive, not control-plane machinery):
- **#1** *Indirect* — reasoning traces are the observability/eval substrate to *localize* where a run went wrong; no recovery mechanics.
- **#3** *No bearing* — but greedy CoT is deterministic; the chain is a replayable artifact worth persisting.
- **#4** *Cost knob* — longer generations cost more; expose cheap-direct vs reasoned per task.
- **#5** *Useful* — the cheapest reasoning baseline; a POC's [[agent-brain]] can start as plain CoT before adding tools/loops.

## Notable for control-plane design
A **data-plane capability, not control-plane** — catalog it as a property of the [[agent-brain]]. Most control-plane-relevant takeaway: the **reasoning trace as observability substrate** (debug failed runs, score reasoning quality not just final answers). Emergence-with-scale is a capability-planning input for model selection.
