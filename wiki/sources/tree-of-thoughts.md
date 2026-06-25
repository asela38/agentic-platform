---
type: source
paper: true
arxiv: "2305.10601"
authors: "Yao, Yu, Zhao, Shafran, Griffiths, Cao, Narasimhan"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, foundations, search, planning]
---

# Source — Tree of Thoughts: Deliberate Problem Solving with LLMs

> `raw/papers/foundations/2305.10601-tree-of-thoughts.pdf` · [arXiv:2305.10601](https://arxiv.org/abs/2305.10601) · NeurIPS 2023 · **the conceptual parent of [[decision-tree-reasoning]]**

## Summary
ToT generalizes CoT from a single reasoning path into a **deliberate search over a tree**, where each node is a state `[input, thoughts-so-far]`. Four pluggable parts: thought **decomposition**, a thought **generator** (sample/propose), an LM **state evaluator** (self-score sure/maybe/impossible, or vote across siblings), and a **search** (BFS keep top-b, or DFS with pruning + **backtracking**). It wraps the LM's associative generation in a System-2 search loop with lookahead — no training. Dominates CoT on search-hard tasks (Game of 24: 74% vs 4%).

## Takeaways
1. A "thought" = a tree node sized so the LM can both **generate diverse variants and evaluate** it (granularity is a design knob).
2. The **LM is its own heuristic evaluator** (value or vote prompts) — approximate is enough for pruning/ordering ([[eval-harness]]).
3. **Backtracking is load-bearing** — removing it collapsed crosswords 60%→20%.
4. **Cost is the central tradeoff** — many more LM calls; the authors warn *don't* pay for search on tasks the base model already solves ([[open-questions]] #4).
5. Subsumes IO/CoT/CoT-SC/self-refine as special cases — a **framework**, not a single method.

## Concepts
[[decision-tree-reasoning]] · [[agent-planning]] · [[self-correction-loop]] · [[eval-harness]] · [[state-graph]]

## Entities
[[langgraph]] · [[reflexion]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Strong* — evaluator + pruning + **backtrack to a known-good parent** is a mid-run failure-handling pattern; "60% fail after step 1" argues evaluate-early.
- **#3** *Strong* — the tree of states IS durable, replayable run-state: each node is a checkpoint, backtracking = restore, the frontier/DFS-stack = the resumable cursor → [[context-snapshot-restore]].
- **#4** *Direct + cautionary* — search depth (T) / breadth (b) / eval-sample count must be **budgeted policy knobs**, degradable to plain CoT.
- **#5** *Refine* — even b=1 beat CoT; a thin POC = propose-k → evaluate → keep-best with one backtrack on "impossible".

## Notable for control-plane design
ToT is the **generalization of [[decision-tree-reasoning]]/DFSDT** — tool-calling DFSDT is one specialization. The control plane should treat "tree search over candidate plans/tool-calls with LM evaluation + backtracking" as **one shared reconciler capability**. [[langgraph]] is the natural implementation substrate; [[eval-harness]] supplies the evaluator contract. Headline caveat: deliberate search is a **paid feature** (#4).
