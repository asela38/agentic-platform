---
type: source
paper: true
arxiv: "2402.01680"
authors: "Guo, Chen, Wang, Chang, Pei, Chawla, Wiest, Zhang (Notre Dame, KAUST, SUSTech, UMass Boston)"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, survey, multi-agent, orchestration, communication-topology]
---

# Source — LLM based Multi-Agents: A Survey of Progress and Challenges

> `raw/papers/surveys/2402.01680-llm-multi-agent-survey.pdf` · [arXiv:2402.01680](https://arxiv.org/abs/2402.01680)
> **The most directly relevant survey to [[open-questions]] #2 (orchestration vs choreography).**

## Summary
A positioning schema for LLM-based multi-agent (LLM-MA) systems along four axes: **agents-environment interface, agent profiling, agent communication, capability acquisition**. It argues MAS extend single agents by (1) specializing LLMs into distinct-capability roles and (2) enabling interactions that simulate complex environments. It catalogs communication **paradigms** (cooperative, debate, competitive) and four **topologies** (layered, decentralized, centralized, shared-message-pool), and elevates **"Agents Orchestration"** to a first-class emerging discipline. Notably, the paper's own architecture figure badges its management layer with a **Kubernetes logo** — the K8s↔agentic analogy is reinforced by the source itself.

## Takeaways
1. LLM-MA decomposes into four orthogonal aspects — a separation-of-concerns lens for a control plane: [[agents-environment-interface]], [[agent-profile]], [[multi-agent-communication]], [[capability-acquisition]].
2. Communication = "the critical infrastructure supporting collective intelligence", split into **paradigm × structure × content** — exactly the [[orchestration-vs-choreography]] axis.
3. Four canonical [[communication-topology]] forms: **Layered** (hierarchical), **Decentralized** (peer-to-peer), **Centralized** (one coordinator), **Shared Message Pool** (pub/sub by profile, from MetaGPT).
4. **Agents Orchestration** (§6.4) — "optimize workflows, task assignments, communication patterns... minimizing conflicts and redundancies" — is literally the control plane's mission statement; prior art: crewAI, Dibia's review.
5. Hallucination is **cascading** in MAS: one agent's error is accepted and propagated → mitigate at *information-flow boundaries*, not just per-agent → [[cascading-hallucination]].
6. Capability acquisition uses feedback (env / agent / human / none) + adjustment (memory, self-evolution, **dynamic generation** of agents at runtime) → [[capability-acquisition]].

## Taxonomy contributed
Four-aspect architecture: [[agents-environment-interface]] (sandbox / physical / none) · [[agent-profile]] (pre-defined / model-generated / data-derived) · [[multi-agent-communication]] (paradigms × [[communication-topology]] × content) · [[capability-acquisition]]. Plus application split: problem-solving vs world-simulation.

## Concepts
[[multi-agent-communication]] · [[communication-topology]] · [[orchestration-vs-choreography]] · [[agent-coordination]] · [[cascading-hallucination]] · [[agents-environment-interface]] · [[agent-profile]] · [[capability-acquisition]] · [[single-vs-multi-agent]] · [[state-graph]] · [[agent-observability]] · [[guardrails]] · [[hitl-hotl-hic]] · [[structured-output-contracts]]

## Entities
[[metagpt]] · [[camel]] · [[autogen]] · [[chatdev]] · [[crewai]] · [[agent-benchmarks]] · [[kubernetes]]

## Tested against open questions
- **#1** *Refine* — failure = **cascading hallucination**; intercept at message boundaries; **debate/voting** is a built-in runtime eval gate.
- **#2** *Strongly answered + vocabulary* — Centralized/Layered = orchestration (auditable; favored for problem-solving); Decentralized/Shared-Message-Pool = choreography (emergent; favored for world-simulation). Shared Message Pool = the most implementable choreography substrate; Centralized = scheduler/reconciler model.
- **#3** *Touches* — memory + communication logs imply a persisted run log; **Shared Message Pool** is a natural durable-state primitive; no fencing/exactly-once → our contribution.
- **#4** *Refine* — each agent is a full LLM → agent-count admission control + early-stopping (DyLAN) as budget levers; per-tenant quotas + shared-model multiplexing motivated.
- **#5** *Informs* — thinnest MAS = Centralized topology, 2–3 pre-defined roles, one Shared Message Pool, memory as durable state, one HITL gate.
