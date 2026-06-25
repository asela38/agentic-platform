---
type: source
paper: true
arxiv: "2305.04091"
authors: "Wang, Xu, Lan, Hu, Lan, Lee, Lim"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, reasoning-planning, prompting]
---

# Source — Plan-and-Solve Prompting

> `raw/papers/reasoning-planning/2305.04091-plan-and-solve.pdf` · [arXiv:2305.04091](https://arxiv.org/abs/2305.04091)

## Summary
A zero-shot CoT method that replaces "Let's think step by step" with **"devise a plan, then carry it out"** — first decompose the task into ordered subtasks, then execute. Motivated by an error analysis of Zero-shot-CoT (calculation 7% / missing-step 12% / semantic 27%); the explicit plan targets missing-step errors. PS+ adds detailed sub-instructions (extract variables, check intermediates). Beats Zero-shot-CoT across 10 datasets, no exemplars, approaching 8-shot Manual-CoT.

## Takeaways
1. A tiny trigger change — plan-then-execute — lifts zero-shot reasoning with **no exemplars** ([[agent-planning]]).
2. The error taxonomy **calculation / missing-step / semantic** is a reusable failure-classification for [[agent-observability]] / [[eval-harness]].
3. Orthogonal to self-consistency; the *plan* instruction carries the gain (ablation).

## Concepts
[[agent-planning]] · [[decision-tree-reasoning]] · [[self-correction-loop]] · [[structured-output-contracts]] · [[agent-observability]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
- **#5** *Strong* — plan-then-execute is the thinnest reconciler reasoning primitive: emit a plan (desired-state delta), then execute it.
- **#1** *Light* — reduces *missing-step* errors (≈ a reconciler dropping part of the diff); the error taxonomy classifies step-failures; no recovery mechanism.
- **#3 / #4** *Light* — the plan is a serializable artifact; single greedy chain is cheap.

## Notable for control-plane design
**Plan-then-execute maps onto the K8s reconcile primitive** (derive plan/diff from intent → act). The plan is an **inspectable, decoupled artifact** → supports a "plan-preview / dry-run" stage (cf. `kubectl diff`) pairing with [[hitl-hotl-hic]] approval. The error taxonomy is an observability schema.
