---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, multi-agent, topology, orchestration, choreography]
---

# Communication Topology

The network architecture connecting agents — the concrete refinement of [[orchestration-vs-choreography]]. Guo et al. identify four canonical forms; Masterman et al. add a vertical/horizontal lens.

## The four topologies (Guo et al., Fig. 3)
- **Centralized** — one coordinator routes all traffic ≈ pure **orchestration** (control-plane-mediated; auditable).
- **Layered** — hierarchical, delegated authority per tier (DyLAN) ≈ orchestration with tiers.
- **Decentralized** — peer-to-peer ≈ **choreography** (emergent; dominant in world-simulation; harder to govern).
- **Shared Message Pool** — pub/sub by profile (MetaGPT) ≈ event-driven choreography; the **most directly implementable** durable agent event bus.

## Vertical vs horizontal (Masterman et al.)
- **Vertical** — leader + reporting agents; clean responsibility isolation for tool calling.
- **Horizontal** — equal peers on a shared thread; suits collaboration/consulting.
- Most real systems are **hybrid** and reorganize per phase.

## Control-plane relevance
Design guidance: **problem-solving favors centralized/layered** (predictable, auditable — orchestration); **world-simulation favors decentralized** (emergent — choreography). Empirically a designated leader is ~10% faster and far cheaper in communication (Masterman) → favors a **central orchestrator** for lifecycle/scheduling, with phase-scoped dynamic membership. Likely answer to [[open-questions]] #2: orchestrated control plane + (optionally choreographed) workers over a [[config-propagation|message bus]].

## Appears in
- [[llm-multi-agent-survey]] · [[emerging-agent-architectures-survey]]
- [[orchestration-vs-choreography]] · [[multi-agent-communication]] · [[agent-coordination]] · [[metagpt]] · [[dylan]]
