---
type: source
paper: true
arxiv: "2303.11366"
authors: "Shinn, Cassano, Berman, Gopinath, Narasimhan, Yao"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, foundations, self-correction, memory]
---

# Source — Reflexion: Language Agents with Verbal Reinforcement Learning

> `raw/papers/foundations/2303.11366-reflexion.pdf` · [arXiv:2303.11366](https://arxiv.org/abs/2303.11366) · source paper for entity [[reflexion]]

## Summary
Reflexion improves LLM agents through **verbal** reinforcement, not weight updates. After a failed trial, the agent converts a sparse reward into a **free-form natural-language self-reflection** diagnosing *why* it failed and what to change, stores it in episodic memory, and conditions the next trial on it — treating verbal feedback as a "semantic gradient." Modular: **Actor** (generates actions, e.g. ReAct/CoT) · **Evaluator** (scores trajectories) · **Self-Reflection** (turns score+trajectory into a lesson). 91% pass@1 on HumanEval (vs 80% GPT-4) with no fine-tuning.

## Takeaways
1. Learning from failure done **entirely in language/context** — interpretable, auditable, no gradients.
2. **Verbal feedback ≫ scalar reward**: it says which action was wrong and what to do — eases credit assignment ([[agent-feedback-loops]]).
3. The **verbal diagnosis step is load-bearing** (ablation: +8% over memory-alone).
4. Quality is **bounded by the Evaluator** — flaky self-tests cause false positives; prefer false negatives ([[eval-harness]]).
5. Memory is a **tiny sliding window (Ω≈1–3)** — the authors recommend vector DB / SQL for durable memory ([[agent-memory]], [[open-questions]] #3).

## Concepts
[[self-correction-loop]] · [[agent-feedback-loops]] · [[agent-memory]] · [[eval-harness]] · [[react-loop]] · [[agent-planning]] · [[grounding-vs-hallucination]]

## Entities
[[reflexion]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Strong* — the canonical pattern: an in-loop **Evaluator** detects failure and **Self-Reflection** converts it into a rich actionable signal fed into the next attempt. Treat eval/guardrail failures as **feedback, not terminal**. Warns: the signal is only as good as the evaluator.
- **#3** *Moderate* — episodic memory is durable run-state but bounded (Ω≈1–3); trials are clean reset/replay boundaries.
- **#5** *Moderate* — generate→evaluate→reflect→retry over bounded memory is a thin self-correcting-reconciler template.
- **#4** *Weak* — each trial re-runs the full task (multiplicative token cost); Ω is a context/cost knob.

## Notable for control-plane design
**Evaluator-as-controller**: the Evaluator/Self-Reflection pair = a reconciliation controller emitting a *rich corrective signal* (store the *reason* for failure, not a status code). Convergence is **unguaranteed** → enforce a max-trial/backoff budget ([[retry-backoff-jitter]]). **Evaluator integrity is the trust boundary** — guardrails must themselves be validated, and side-effecting actions sandboxed.
