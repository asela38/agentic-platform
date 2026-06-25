---
type: source
paper: true
arxiv: "2308.00352"
authors: "Hong, Zhuge, Chen, Zheng, Cheng, Wang, ... Schmidhuber"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, multi-agent, sop, message-pool]
---

# Source — MetaGPT: Meta Programming for Multi-Agent Collaboration

> `raw/papers/multi-agent/2308.00352-metagpt.pdf` · [arXiv:2308.00352](https://arxiv.org/abs/2308.00352) · ICLR 2024 · source paper for entity [[metagpt]]

## Summary
Encodes human **Standardized Operating Procedures (SOPs)** directly into prompt sequences to coordinate a "software company" of role-specialized agents (PM, Architect, Project Manager, Engineer, QA). Agents communicate through **structured deliverables** (PRDs, designs, interface specs, code) on an **assembly line**, over a **shared global message pool** with **role-based publish-subscribe** (each agent pulls only its prerequisite dependencies). An **executive feedback loop** runs code + unit tests and debugs against memory (≤3 retries). SoTA on HumanEval (85.9%) / MBPP (87.7%); beats ChatDev on executability at higher token cost.

## Takeaways
1. **SOPs operationalized as prompts** → [[standard-operating-procedure]]: human workflow standards (roles, handover order, output formats) *become* the orchestration logic — a declarative workflow spec.
2. **Shared global message pool + pub/sub** is the canonical [[communication-topology|shared-message-pool topology]] — agents activate only when prerequisites arrive.
3. **Structured docs/diagrams as inter-agent contracts** ([[structured-output-contracts]]) "significantly increase code-gen success" and curb [[cascading-hallucination]].
4. **Executive (executable) feedback** = bounded self-correction (≤3 retries) → +4–5% Pass@1 ([[self-correction-loop]]).
5. **Trade-off:** higher quality costs more tokens (31k vs ChatDev 19k) — [[open-questions]] #4.

## Concepts
[[standard-operating-procedure]] · [[communication-topology]] · [[structured-output-contracts]] · [[agent-coordination]] · [[agent-profile]] · [[cascading-hallucination]] · [[orchestration-vs-choreography]] · [[self-correction-loop]] · [[agent-memory]]

## Entities
[[metagpt]] · [[chatdev]] · [[autogen]] · [[camel]] · [[agent-benchmarks]]

## Tested against open questions
- **#2** *Strong (hybrid)* — SOP fixes a deterministic pipeline (orchestration) executed over a decentralized message pool with subscription-based activation (choreography mechanics). Lesson: **declare the workflow (SOP), let activation be event/dependency-driven.**
- **#1** *Partial* — structured contracts + executive feedback catch per-step errors before they cascade (≤3 retries); no agent-crash/run-state recovery.
- **#3** *Weak/implicit* — the message pool is an append-only event record (an event-bus substrate) but durability/replay/idempotency unaddressed.
- **#4** *Direct* — reports tokens/time/$; trades more tokens for executability + 3.6× lower human-revision cost.
- **#5** *Strong* — minimal pattern: a few role-profiled agents + shared message pool + structured outputs + one executable-feedback loop (ablation: even 2 roles beat a lone Engineer).

## Notable for control-plane design
**SOPs as declarative workflow specs** = the closest agentic analog to a K8s manifest driving a controller ([[desired-vs-actual-state]]). **Message pool as a durable event bus** (note: the paper does *not* make it durable/replayable — that's the engineering delta). **Structured outputs = typed API contracts** at handover boundaries. **Bounded self-correction** (verify → retry-cap → escalate) is a reusable reconciliation/guardrail pattern. MetaGPT (SOP/orchestration) vs ChatDev (chat choreography) is the **R1** positioning axis.
