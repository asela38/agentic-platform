---
type: source
paper: true
arxiv: "2401.03568"
authors: "Durante, Huang, Wake, Gong, ... Fei-Fei, Gao (Stanford / Microsoft Research / UCLA / UW)"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, survey, multimodal, embodied, agent-foundation-model, broad-scope]
---

# Source — Agent AI: Surveying the Horizons of Multimodal Interaction

> `raw/papers/surveys/2401.03568-agent-ai-horizons-survey.pdf` · [arXiv:2401.03568](https://arxiv.org/abs/2401.03568)
> **Scope caveat:** the broadest, most embodiment/multimodal-oriented survey. Most domain content (robotics, gaming, AR/VR) is **out of scope** for a text/LLM control plane — ingested selectively.

## Summary
Defines **"Agent AI"** as interactive systems that perceive multimodal stimuli and produce *grounded, embodied actions* in physical/virtual worlds. Core thesis: large foundation models (LLMs/VLMs) are the cognitive **"brain"** bootstrapped/specialized into agents, and **grounding** agents in environments with closed-loop feedback mitigates hallucination. Proposes a 5-module paradigm (Environment+Perception, Learning, Memory, Action, Cognition) and an "Agent Transformer" (agent tokens + visual + language tokens) as an end-to-end alternative to chaining frozen models.

## Takeaways
1. "Agent AI" = perception → cognition → action in a **closed interactive loop** grounded in an environment, not a pure text predictor.
2. Foundation models are *building blocks*, not agents; an agent is a [[agent-foundation-model|foundation model specialized]] with a domain action-space, memory, and tools.
3. **Grounding mitigates hallucination** — agents on pure pretrained knowledge are especially prone to hallucinate and lose world-state; RAG/external retrieval is the mitigation → [[grounding-vs-hallucination]].
4. **Pre-execution verification under human guidance** — a layer that lets a human inspect/modify the planned action *before* it executes → a HITL gate at the **action boundary** ([[hitl-hotl-hic]]).
5. LLMs/VLMs are treated as **black boxes producing unpredictable output**; constrain via prompt engineering + environmental context.
6. Governance is first-class: dedicated treatment of hallucination, bias/inclusivity, data privacy (GDPR/CCPA), interpretability, regulation, continuous monitoring → [[guardrails]], [[agent-observability]].

## Taxonomy contributed
The **Agent AI paradigm** (Theory → Data → Infrastructure → Application, unified by an interactive closed loop); a 5-module generalist-agent architecture; the [[agent-foundation-model]] framing (compose frozen submodels vs train a unified Agent Transformer with **agent tokens** = a typed action-space subspace); categories of Agent AI (generalist/multimodal, embodied, simulation, generative/XR, knowledge/logic).

## Concepts
[[agent-foundation-model]] · [[grounding-vs-hallucination]] · [[multimodal-perception]] · [[react-loop]] · [[self-correction-loop]] · [[reconciliation-loop]] · [[hitl-hotl-hic]] · [[guardrails]] · [[agent-observability]] · [[structured-output-contracts]] · [[agent-types]]

## Entities
(Foundation/embodied models — mostly out of scope, referenced not paged:) GPT-4V, CLIP, Gato, Flamingo, BLIP-2, RT-2, MindAgent.

## Out-of-scope flag
Robotics/low-level control, gaming/NPC, AR/VR generative XR, sim-to-real transfer, and the multimodal/video benchmarks are **out of scope** for a text/LLM-agent control plane. Keep: the governance subsections, the closed-loop + action-boundary verification idea, and the foundation-model-as-brain framing.

## Tested against open questions
- **#1** *Refine (strongest transfer)* — guardrail/eval belongs at the **action boundary**: pause before the next *action* (not token), inject corrective context, optionally escalate to HITL; grounding/RAG as hallucination mitigation.
- **#2** *Lightly touches* — MindAgent gestures at centralized scheduling; does not engage the distinction — don't over-cite.
- **#3** *Mostly absent* — covers learned/episodic memory, not durable/replayable/idempotent run-state. Honest gap.
- **#4** *Weak* — a smaller specialized Agent Transformer is cheaper than a proprietary LLM (a cost lever, not a tenancy mechanism).
- **#5** *Indirectly informs* — minimal loop = Perception → Cognition (LLM) → Action with a feedback/verification gate.
- **K8s analogy:** validates the *reconciliation/feedback* half but is **imperative/closed-loop, not declarative** — the declarative desired-state + idempotent-convergence half ([[open-questions]] #3) remains our contribution.
