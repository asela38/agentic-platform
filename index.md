# Agentic Control Plane — Second Brain · Index

LLM-maintained design wiki for an **Agentic Platform Control Plane** — Kubernetes-control-plane-analogous orchestration/governance for distributed LLM agents. See `CLAUDE.md` for the schema.

**North star:** idea → architecture → spec → **thin working reconciler POC**.

## Start here
- [[architecture]] — the load-bearing design view (K8s↔agentic mapping + break-points).
- [[open-questions]] — design questions + risk register (drives the next ingests).

## Sections
- `wiki/sources/` — ingested papers / repos / docs / transcripts.
- `wiki/concepts/` — domain vocabulary (control plane, reconciler, guardrails, …).
- `wiki/entities/` — tools, projects, people, orgs.
- `wiki/decisions/` — ADRs.
- `wiki/views/` — architecture · data-state-model · failure-modes-and-recovery · competitive-positioning · roadmap.

## Sources (ingested)
- [[understand-control-plane]] — control/data-plane split, K8s reference model, building a control plane, agentic mapping.
- [[understanding-ai-agents-and-workflows]] — agent loop, agent types, multi-agent workflows, managing stochasticity.

## Concept map
- **Control-plane core:** [[control-plane]] · [[data-plane]] · [[reconciliation-loop]] · [[desired-vs-actual-state]]
- **Distributed-systems primitives:** [[health-checks-heartbeats]] · [[leases-and-fencing]] · [[config-propagation]] · [[retry-backoff-jitter]]
- **Agents:** [[agent-lifecycle]] · [[agent-types]] · [[react-loop]] · [[state-graph]] · [[orchestration-vs-choreography]]
- **Safety & governance:** [[guardrails]] · [[eval-harness]] · [[structured-output-contracts]] · [[self-correction-loop]] · [[hitl-hotl-hic]]
- **Entities:** [[kubernetes]] · [[pydantic]] · [[gemini]]
