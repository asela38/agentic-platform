---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, sop, declarative-workflow, orchestration]
---

# Standard Operating Procedure (SOP-as-spec)

A **human-authored, declarative workflow specification** — role responsibilities, handover ordering, and required intermediate-output formats — encoded as the program that governs agent orchestration (MetaGPT). The closest agentic analog to a **Kubernetes manifest / desired-state spec**.

## Key points
- Distinct from [[agent-coordination]] (the *what* — agents working together) and [[communication-topology]] (the *how* messages flow): SOP is the **declarative workflow definition** itself.
- Operationalized as prompts: the SOP decomposes a complex task into per-role procedures with typed deliverables.
- Realized over a [[communication-topology|shared message pool]] with dependency-based activation (declare the workflow; let activation be event-driven).
- Contrast: [[conversation-programming]] is the *imperative/emergent* alternative (AutoGen).

## Control-plane relevance
SOP ≈ a **declarative workflow/desired-state spec** the reconciler drives toward ([[desired-vs-actual-state]], [[reconciliation-loop]]). This is one of the most transferable ideas in the corpus: the control plane should let users *declare* the procedure (roles, ordering, output contracts) and reconcile execution against it, rather than hand-coding control flow. Pairs with [[structured-output-contracts]] at handover boundaries.

## Appears in
- [[metagpt-sop]]
- [[desired-vs-actual-state]] · [[agent-coordination]] · [[orchestration-vs-choreography]] · [[communication-topology]] · [[structured-output-contracts]]
