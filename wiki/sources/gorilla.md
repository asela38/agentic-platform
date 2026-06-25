---
type: source
paper: true
arxiv: "2305.15334"
authors: "Patil, Zhang, Wang, Gonzalez (UC Berkeley & Microsoft Research)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, tool-use, tool-registry, hallucination, retrieval]
---

# Source — Gorilla: LLM Connected with Massive APIs

> `raw/papers/tool-use/2305.15334-gorilla.pdf` · [arXiv:2305.15334](https://arxiv.org/abs/2305.15334)

## Summary
A retrieve-aware finetuned LLaMA-7B built to emit **correct, fully-qualified API calls** when selecting from a **massive, overlapping, continually-changing** API space. The thesis: LLMs (incl. GPT-4) fail at tool use mainly by **hallucinating non-existent APIs** or misusing arguments, and prompt-stuffing the whole catalog doesn't scale. Gorilla builds **APIBench** (HuggingFace/TorchHub/TensorHub model cards → JSON), trains with **retrieved API docs appended to the prompt** ("retriever-aware training"), and at inference retrieves the most up-to-date doc — letting it **adapt to API changes without retraining**. Hallucination is measured via **AST sub-tree matching** against the API graph. Beats GPT-4 on API accuracy while cutting hallucination.

## Takeaways
1. The hard problem is **selection from a large, changing [[tool-registry|registry]]**, not generating one call from a small set.
2. **Hallucination is a first-class, separately-defined failure** ([[api-hallucination]]): a call that is *not a sub-tree of any known API* (imagined) — distinct from an *error* (real API, bad args). Different failures → different reconciliation responses.
3. **Test-time doc retrieval tracks changing APIs without retraining** — appending fresh docs is [[config-propagation]] of capability definitions to the agent.
4. Retrieval is **double-edged**: a weak/stale retriever can *hurt* → treat registry/retriever freshness as a **health-checked dependency**.
5. **Constraint-aware selection** (e.g. "model <10M params, ≥70% accuracy") = scheduling predicates over the registry.

## Mechanism contributed
Retriever-aware training; **APIBench**; **AST sub-tree matching** as a hallucination/correctness metric; two-mode (zero-shot vs retrieval-augmented) inference with no extra prompt tuning.

## Concepts
[[tool-registry]] · [[tool-selection]] · [[api-hallucination]] · [[tool-calling]] · [[grounding-vs-hallucination]] · [[structured-output-contracts]] · [[config-propagation]] · [[guardrails]] · [[eval-harness]] · [[capability-acquisition]]

## Entities
[[rapidapi]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Refine* — a cheap deterministic guardrail: **AST/schema membership in the registry catches hallucinated calls before execution**. Separate "hallucination (unknown tool → hard block)" from "error (known tool, bad args → repair/retry)".
- **#4** *Refine* — the full catalog can't fit context; **per-request retrieval of only relevant tool docs bounds context cost** regardless of registry size.
- **#5** *Refine* — minimal POC = {JSON tool registry} + {retriever} + {LLM emits a call} + {validator rejecting non-registry calls} — a thin reconciler loop.
- **#3** *Touches* — AST-canonicalized calls give a stable **dedup/replay key** for tool actions.

## Notable for control-plane design
**THE key angle:** the **[[tool-registry]] is a managed control-plane object** (versioned tool specs, like the API-server's resource registry); **retrieval-based routing** = the scheduler/admission step (never load the whole catalog); **keeping defs fresh = [[config-propagation]]**; **hallucination detection = a deterministic admission [[guardrails|guardrail]]** (reject calls to non-existent capabilities, like admission webhooks rejecting unknown kinds).
