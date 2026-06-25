---
type: source
paper: true
arxiv: "2307.16789"
authors: "Qin, Liang, Ye, Zhu, Yan, Lu, ... Sun (Tsinghua / OpenBMB)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, tool-use, planning, dfsdt, evaluation]
---

# Source — ToolLLM: Mastering 16000+ Real-world APIs

> `raw/papers/tool-use/2307.16789-toolllm.pdf` · [arXiv:2307.16789](https://arxiv.org/abs/2307.16789)

## Summary
A full framework (data + training + eval) for tool use at scale. **ToolBench**: an instruction-tuning dataset auto-built with ChatGPT over **16,464 real REST APIs** (49 categories, from RapidAPI), with **solution paths annotated by actually executing APIs**. **DFSDT** (Depth-First Search Decision Tree) lets the model explore multiple reasoning paths, abandon dead ends, and backtrack — fixing CoT/ReAct's error-propagation and limited exploration. A neural **API retriever** (Sentence-BERT) selects relevant APIs from the 16k+ pool. **ToolEval** is a ChatGPT-backed auto-evaluator (pass rate + win rate, ~87% human agreement). The finetuned **ToolLLaMA** rivals ChatGPT and generalizes to unseen APIs and OOD (APIBench/Gorilla).

## Takeaways
1. **DFSDT is the central contribution** → [[decision-tree-reasoning]]: multi-step tool use as a *searchable tree* (Normal / Error / Finish / Give-Up nodes), not a linear chain. Beats ReAct on pass rate (avg 63.8 vs 35.3); gap widens on harder multi-tool tasks.
2. DFS over BFS **purely for cost** (stop once one valid path is found) → cost-aware search; budget is first-class ([[open-questions]] #4).
3. **API retriever solves selection-at-scale** ([[tool-selection]]): dense bi-encoder ≫ BM25 / ada-002; retrieved APIs sometimes *beat* the ground-truth set.
4. **Real API execution is first-class** (469k recorded calls): true observations feed planning → grounding.
5. **ToolEval makes eval scalable + replayable** — because RapidAPI responses are *temporally variable*, no fixed ground-truth path exists; judge on pass/win rate, averaged over runs → [[eval-harness]].
6. **Explicit termination actions** — typed "Finish with Final Answer" / "Finish by Giving Up" give the control plane clean lifecycle signals.

## Mechanism contributed
**ToolBench** (3-stage ChatGPT pipeline: collect+filter APIs → diverse single/multi-tool instructions → executed solution paths); **API retriever** over 16k+ APIs; **DFSDT** decision-tree reasoning with backtracking; **ToolEval** auto-evaluator.

## Concepts
[[decision-tree-reasoning]] · [[tool-selection]] · [[tool-registry]] · [[tool-calling]] · [[agent-planning]] · [[state-graph]] · [[self-correction-loop]] · [[eval-harness]] · [[structured-output-contracts]] · [[react-loop]] · [[cascading-hallucination]] · [[context-snapshot-restore]]

## Entities
[[rapidapi]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Refine (strong)* — DFSDT template: on a failed/error node, **backtrack to last-good node and re-expand**, don't retry-in-place. Guardrail failures are **tree-prune events**.
- **#3** *Refine* — the decision tree **IS durable run-state** (each node = thought+action+real observation; tried/abandoned branches recorded) → snapshot/resume ([[context-snapshot-restore]]). Caveat: RapidAPI responses are non-idempotent → must **store observations**, not re-call, for reproducibility (#3's core).
- **#4** *Touches* — pass rate defined "within limited budgets"; DFS-over-BFS chosen to bound API/token cost — precedent for cost-aware search-strategy selection.
- **#5** *Strong* — the **retriever + DFSDT-execute-with-backtrack + ToolEval-check** is a ready thin slice; retriever-beats-oracle makes [[tool-selection|routing]] a high-leverage first component.
- **#2** *Leans orchestration* — one central model drives the whole tree.
