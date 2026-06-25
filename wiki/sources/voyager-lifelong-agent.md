---
type: source
paper: true
arxiv: "2305.16291"
authors: "Wang, Xie, Jiang, Mandlekar, Xiao, Zhu, Fan, Anandkumar (NVIDIA, Caltech et al.)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, foundations, lifelong-learning, skill-library]
---

# Source — Voyager: An Open-Ended Embodied Agent with LLMs

> `raw/papers/foundations/2305.16291-voyager.pdf` · [arXiv:2305.16291](https://arxiv.org/abs/2305.16291) · source paper for entity [[voyager]]

## Summary
The first LLM-powered **lifelong-learning** embodied agent (Minecraft, GPT-4, no fine-tuning). Three components: (1) an **automatic curriculum** proposing progressively harder tasks from live state (a scheduler); (2) an ever-growing **skill library** of verified executable-code programs stored in a vector DB (embedding key → code value), retrieved by similarity and **composed** into complex skills; (3) **iterative prompting** refining code via environment feedback + execution errors + a **separate GPT-4 self-verification critic** that gates commit. Obtains 3.3× more unique items and uniquely transfers its skill library zero-shot to a new world.

## Takeaways
1. **Skill library = executable-code procedural memory** — reusable, composable, transferable; compounds capability and curbs forgetting ([[capability-acquisition]], [[agent-memory]]).
2. **Self-verification is a commit gate** — a separate critic confirms success *before* a skill is persisted; the single most important lever (−73% items without it) ([[eval-harness]]).
3. **Automatic curriculum = a desired-vs-actual scheduler** — state- and progress-aware next-task generation.
4. **Code-as-action**: skills invoke control-primitive APIs — programs ARE the [[tool-calling|action interface]]; the library doubles as an agent-authored [[tool-registry]].
5. The skill library is **plug-and-play** — solves novel tasks zero-shot in a new world.

## Concepts
[[capability-acquisition]] · [[agent-memory]] · [[self-correction-loop]] · [[eval-harness]] · [[agent-lifecycle]] · [[tool-calling]] · [[tool-registry]] · [[agents-environment-interface]] · [[agent-feedback-loops]]

## Entities
[[voyager]] · [[reflexion]] · [[agent-benchmarks]]

## Tested against open questions
- **#1** *Strong* — **verify-before-commit**: unverified work is never persisted; on failure the critique feeds the next bounded refinement round, then the curriculum re-tasks. Pattern: verify → bounded retries → reschedule.
- **#3** *Refine* — the skill library is the **durable competence store** surviving across runs/worlds (append-only, retrievable, replayable). Informs durable-capability persistence, not exactly-once in-flight execution.
- **#5** *Refine* — minimal loop = state-conditioned task → codegen → execute → self-verify → store/retrieve from a vector DB.
- **Out of scope:** embodiment (3D perception, motor control, Minecraft mechanics).

## Notable for control-plane design
The **skill library = a managed reusable-capability registry** the control plane could own (verified, embedding-indexed, composable agent-authored capabilities with admission control). **Self-verification = an admission controller / guardrail** gating promotion into the shared store. The **curriculum = a desired-vs-actual-driven scheduler**. The analogy holds at the orchestration/memory/verification layer, not the sensorimotor layer.
