---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, agent-anatomy, profile, role, declarative]
---

# Agent Profile

The declarative **role/persona spec** written into an agent's prompt that conditions its memory, planning, and action behavior — including its skills, constraints, and **access rights**. The agentic analog of a *declarative desired-state spec*.

## Key points
- Contents: role (coder/teacher/domain-expert), traits, skills, constraints, scope/permissions.
- Provenance (Wang et al.; Guo et al.): **pre-defined** (designer-set), **model-generated** (LLM-authored), **data-derived** (from datasets).
- Foundational: the profile drives [[agent-memory]], [[agent-planning]], [[agent-action]].
- Clear per-agent roles + access rights reduce hallucination and keep agents in scope (Masterman et al.).

## Control-plane relevance
The profile is the natural **declarative object** the control plane admits and reconciles toward ([[desired-vs-actual-state]]) — the agentic counterpart of a Kubernetes CRD/spec. Encoding access rights here makes the profile a [[guardrails|guardrail]] surface and a multi-tenancy boundary.

## Appears in
- [[llm-autonomous-agents-survey]] · [[llm-multi-agent-survey]] · [[emerging-agent-architectures-survey]]
- [[desired-vs-actual-state]] · [[agent-types]] · [[communication-topology]] · [[guardrails]]
