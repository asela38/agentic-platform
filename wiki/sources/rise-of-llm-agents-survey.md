---
type: source
paper: true
arxiv: "2309.07864"
authors: "Xi, Chen, Guo, He, Ding, Hong, et al. (Fudan NLP Group)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, survey, agent-architecture, multi-agent, agent-society]
---

# Source — The Rise and Potential of LLM Based Agents: A Survey

> `raw/papers/surveys/2309.07864-rise-of-llm-agents-survey.pdf` · [arXiv:2309.07864](https://arxiv.org/abs/2309.07864)

## Summary
A foundational ~48-page survey arguing LLMs are the missing general-purpose **controller ("brain")** for adaptable agents. Its core contribution decomposes any LLM-based agent into three modules — **brain** (memory, knowledge, reasoning/planning, generalization), **perception** (multimodal input), and **action** (text, tools, embodiment) — running a continuous perceive→think→act→feedback loop. It scales this from single agents to **multi-agent interaction** (cooperative/adversarial) and **human-agent collaboration**, culminating in an **agent society** framing. The discussion chapter is most load-bearing for us: evaluation dimensions, adversarial/trustworthiness risks, scaling agent counts, and explicit **Agent-as-a-Service**.

## Takeaways
1. The perceive→brain→act→feedback cycle is itself a [[reconciliation-loop]] — but the controller is stochastic, so it must tolerate non-determinism rather than assume convergence.
2. The paper separates **plan formulation** from **plan reflection** ([[agent-planning]]): agents revise plans against feedback — the conceptual home for [[self-correction-loop]], but treated as best-effort, not guaranteed rollback.
3. [[agent-memory]] is first-class: *storage* (summarize/compress/vectorize, bounded by context limits) + *retrieval* scored by recency + relevance + importance.
4. Tool use is the bounded, auditable, robustness-improving action surface — agents using [[tool-calling]] are "more interpretable and robust" than free-form generation.
5. Multi-agent cooperation splits into **ordered** (sequential/coordinated ≈ orchestration) vs **disordered** (decentralized/voting ≈ choreography); ordered loops **amplify hallucinations** without cross-validation → see [[cascading-hallucination]], [[orchestration-vs-choreography]].
6. Human interaction splits into **instructor-executor** ([[hitl-hotl-hic]]) vs equal-partnership.
7. §6 names operational concerns as real: efficiency (latency + resource cost), dynamic agent scaling, calibration/uncertainty, and **[[agent-as-a-service]]** with data/privacy/controllability as gating issues.

## Taxonomy contributed
Brain + Perception + Action ([[agent-brain]] / [[multimodal-perception]] / [[agent-action]]) decomposition; applications taxonomy (single / multi / human-agent; cooperative ordered-vs-disordered; adversarial debate); [[agent-society]]; a four-dimension evaluation framework (utility, sociability, values, evolution); static-vs-dynamic agent scaling.

## Concepts
[[agent-brain]] · [[agent-memory]] · [[agent-planning]] · [[tool-calling]] · [[multimodal-perception]] · [[reconciliation-loop]] · [[self-correction-loop]] · [[react-loop]] · [[orchestration-vs-choreography]] · [[cascading-hallucination]] · [[agent-society]] · [[agent-as-a-service]] · [[agent-observability]] · [[eval-harness]] · [[guardrails]] · [[hitl-hotl-hic]] · [[agent-types]]

## Entities
[[voyager]] · [[reflexion]] · [[generative-agents]] · [[metagpt]] · [[camel]] · [[agent-benchmarks]] · [[kubernetes]]

## Tested against open questions
- **#1** *Refine* — mid-run failure handled by plan reflection + self-refine + HITL; **no transactional rollback / checkpoint-resume** — that gap is ours.
- **#2** *Answer+refine* — ordered (orchestration) vs disordered (choreography) cooperation; ordered+cross-validation recommended to stop hallucination amplification.
- **#3** *Refine* — [[agent-memory]] is the durable run-state analog (append-only in spirit) but idempotency/replay unaddressed; context overflow is a hard limit.
- **#4** *Answer (supportive)* — efficiency as a core metric, dynamic scaling to curb waste, **Agent-as-a-Service** raises tenancy/privacy/controllability → first-class.
- **#5** *Refine* — thinnest viable agent = brain + one narrow perception + one tool + reflection loop, single-agent before multi-agent.
