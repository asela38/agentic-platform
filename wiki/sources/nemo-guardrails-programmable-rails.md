---
type: source
paper: true
arxiv: "2310.10501"
authors: "Rebedea, Dinu, Sreedhar, Parisien, Cohen (NVIDIA)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, safety, guardrails, runtime-rails]
---

# Source — NeMo Guardrails: Programmable Rails for LLM Apps

> `raw/papers/safety-guardrails/2310.10501-nemo-guardrails.pdf` · [arXiv:2310.10501](https://arxiv.org/abs/2310.10501) · toolkit entity [[nemo-guardrails]]

## Summary
An open-source toolkit for adding **programmable rails** — runtime-enforced, developer-defined constraints — to LLM apps **without retraining**. Unlike *embedded* rails (alignment/RLHF baked into the model), NeMo's rails are defined at runtime in **Colang**, a DSL for dialogue flows. The runtime is a **proxy/dialogue manager between user and LLM**: intercept input → map to a canonical form (k-NN over few-shot examples) → match a Colang flow → execute it (incl. Python actions/tool calls) → produce output. Demonstrates topical, fact-checking, hallucination, and moderation (jailbreak) rails.

## Takeaways
1. **Embedded (training-time) vs programmable (runtime) rails** — the latter are hot-reloadable config applied to live traffic, model-agnostic, interpretable → [[guardrails]], [[config-propagation]].
2. **Colang** = a rail DSL (declare allowed flows/policies) — analogous to a CRD/policy language for agent behavior.
3. Runtime = an **inline per-turn proxy** with explicit remediation verbs: deflect / abstain / **remove last message** → concrete actions for the [[reconciliation-loop]].
4. Rail types: **topical** (allowed topics/policy) + **execution** (fact-check entailment, hallucination self-consistency, input/output moderation).
5. **Cost caveat**: the 3-step sequential CoT can't batch → ~3× latency/cost; rails should be **defense-in-depth**, not a standalone safety solution.

## Concepts
[[guardrails]] · [[structured-output-contracts]] · [[self-correction-loop]] · [[hitl-hotl-hic]] · [[config-propagation]] · [[grounding-vs-hallucination]] · [[agent-access-control]] · [[tool-calling]]

## Entities
[[nemo-guardrails]] · [[langgraph]]

## Tested against open questions
- **#1** *Strong (its home turf)* — rails are the **live enforcement layer**: per-turn input/output moderation, fact-check entailment, hallucination self-consistency → detect a bad/ungrounded/malicious turn and deflect/abstain/rewrite/remove before it propagates.
- **#5** *Strong* — a single rail in a few lines of Colang is a cheap, high-signal POC of declarative-policy + runtime-reconciliation (the rail *is* the desired-state; the runtime *is* the reconciler).
- **#2** *Moderate* — the runtime is a **centralized orchestrator/proxy** mediating user↔LLM↔tools (argues orchestration for the enforcement/admission path).
- **#4** *Cost data* — ~3× overhead from non-batchable sequential CoT.

## Notable for control-plane design
The clearest existing instantiation of **"guardrails = the declarative, runtime enforcement layer of the control plane"** — the admission/enforcement mechanism inline on the data plane (user↔agent↔tools), reconciling each interaction against declared policy. Lessons: (1) separate **embedded vs programmable** controls (runtime rails = hot-reloadable config, like K8s admission webhooks vs baked-in behavior); (2) a **rail DSL** (Colang) ≈ a policy language/CRD for agent behavior; (3) enforcement is **inline + per-turn** with explicit fallback verbs. Caveat: prompting-based, ~3× cost → one layer of defense-in-depth alongside embedded rails + [[eval-harness]].
