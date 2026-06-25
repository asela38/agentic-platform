---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, orchestration, coordination, leadership, control-plane]
---

# Agent Coordination (Agents Orchestration)

The discipline of "optimizing agent workflows, task assignments, and communication patterns... minimizing conflicts and redundancies" (Guo et al. §6.4). Elevated by the survey to a first-class emerging challenge — **literally the control plane's mission statement**.

## Key points
- Prior art the surveys point to: **crewAI** ([[crewai]]) and Dibia's multi-agent review.
- **Leadership:** a designated/rotating **leader** role directs task assignment and slashes communication overhead — leaderless teams burn ~50% of communication just issuing orders; dynamic rotating leadership gives lowest time-to-completion (Masterman et al.).
- Coordination spans scheduling (who does what, when), routing (which agent/model), and conflict/redundancy avoidance.

## Control-plane relevance
This is the agentic counterpart of the Kubernetes scheduler + controller-manager. The survey badging its management layer with a **Kubernetes logo** (Guo et al. Fig. 2) confirms the analogy. Coordination is where [[reconciliation-loop]], routing, and [[open-questions]] #2 (orchestration vs choreography) converge.

## Appears in
- [[llm-multi-agent-survey]] · [[emerging-agent-architectures-survey]]
- [[communication-topology]] · [[orchestration-vs-choreography]] · [[reconciliation-loop]] · [[crewai]] · [[kubernetes]]
