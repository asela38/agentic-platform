# Agentic Control Plane — Second Brain · Index

LLM-maintained design wiki for an **Agentic Platform Control Plane** — Kubernetes-control-plane-analogous orchestration/governance for distributed LLM agents. See `CLAUDE.md` for the schema.

**North star:** idea → architecture → spec → **thin working reconciler POC**.

## Start here
- [[architecture]] — the load-bearing design view (K8s↔agentic mapping + break-points).
- [[open-questions]] — design questions + risk register (drives the next ingests).
- [[0001-agent-os-kernel-for-thinnest-poc]] — **ADR-0001 (Proposed)**: adopt the Agent-OS Kernel for the v0 thinnest reconciler POC.
- `designs/` — three candidate architectures with C4 diagrams ([comparison](designs/README.md)).

## Sections
- `wiki/sources/` — ingested papers / repos / docs / transcripts.
- `wiki/concepts/` — domain vocabulary (control plane, reconciler, guardrails, …).
- `wiki/entities/` — tools, projects, people, orgs.
- `wiki/decisions/` — ADRs.
- `wiki/views/` — architecture · data-state-model · failure-modes-and-recovery · competitive-positioning · roadmap.

## Sources (ingested)
**Seed transcripts**
- [[understand-control-plane]] — control/data-plane split, K8s reference model, building a control plane, agentic mapping.
- [[understanding-ai-agents-and-workflows]] — agent loop, agent types, multi-agent workflows, managing stochasticity.

**Surveys** (paper corpus in `raw/papers/`, manifest `raw/papers/INDEX.md`)
- [[rise-of-llm-agents-survey]] — brain/perception/action; agent society; Agent-as-a-Service.
- [[llm-autonomous-agents-survey]] — profile/memory/planning/action construction framework; memory as durable state.
- [[llm-multi-agent-survey]] — communication topologies; "Agents Orchestration"; the #2 backbone.
- [[emerging-agent-architectures-survey]] — single-vs-multi-agent; feedback/leadership; the actionable one.
- [[agent-ai-horizons-survey]] — agent-foundation-model; grounding; action-boundary gating (broad/multimodal — selectively ingested).

**Agent infrastructure (OS-framed — closest to the control plane)**
- [[aios]] — LLM Agent Operating System; kernel modules (scheduler, context snapshot/restore, memory/storage/tool/access managers) map ~1:1 to control-plane internals.
- [[memgpt]] — virtual-context management (memory hierarchy + paging); the durable-run-state reference design (#3).

**Tool use (the tool/capability plane)**
- [[toolformer]] — self-supervised tool-learning; the typed in-band API-call contract.
- [[gorilla]] — tool registry + retrieval routing; API-hallucination as a deterministic guardrail.
- [[toolllm]] — 16k-API registry + retriever; DFSDT decision-tree reasoning; ToolEval.

**Foundations (the reasoning/acting/memory primitives)**
- [[react]] — reason+act+observe loop (primary source for react-loop).
- [[reflexion-verbal-rl]] — verbal self-reflection; evaluator-as-controller.
- [[chain-of-thought]] — the reasoning primitive under planning/ReAct/ToT.
- [[tree-of-thoughts]] — deliberate tree search + backtracking (parent of decision-tree-reasoning).
- [[generative-agents-simulacra]] — the canonical memory-stream design (#3).
- [[voyager-lifelong-agent]] — skill library as durable, transferable capability store.

**Reasoning & planning**
- [[plan-and-solve]] — plan-then-execute zero-shot prompting.
- [[rewoo]] — decouple reasoning from observation → the token-cost lever (#4).

**Multi-agent frameworks (prior art / data-plane building blocks)**
- [[autogen-multiagent-conversation]] — conversable agents; conversation programming ("no control plane" anti-thesis).
- [[metagpt-sop]] — SOP-as-declarative-spec + shared message pool.
- [[camel-roleplay]] — role-play + inception prompting; the MAS failure taxonomy.
- [[chatdev-software]] — chat-chain phased pipeline; communicative dehallucination.

**Evaluation, safety & efficiency**
- [[agentbench]] — multi-environment agent eval; the finish-reason taxonomy.
- [[gaia]] — exact-match-over-golden-tasks (cheap robust harness).
- [[swe-bench]] — execution/test-grounded verification (FAIL_TO_PASS + PASS_TO_PASS).
- [[nemo-guardrails-programmable-rails]] — programmable runtime rails (Colang).
- [[constitutional-ai]] — principles-as-policy; RLAIF / LLM-as-judge lineage.
- [[slm-agentic-ai]] — model routing over a heterogeneous SLM/LLM fleet (#4).

> **Corpus complete:** all 30 `raw/papers/` + 2 seed transcripts ingested (2026-06-25). Next milestone: **ADR-0001 — thinnest reconciler POC.**

## Concept map
- **Control-plane core:** [[control-plane]] · [[data-plane]] · [[reconciliation-loop]] · [[desired-vs-actual-state]] · [[agent-coordination]] · [[agent-as-a-service]]
- **Agent OS / runtime (AIOS · MemGPT):** [[agent-operating-system]] · [[llm-system-call]] · [[agent-scheduling]] · [[context-snapshot-restore]] · [[virtual-context-management]] · [[agent-access-control]]
- **Distributed-systems primitives:** [[health-checks-heartbeats]] · [[leases-and-fencing]] · [[config-propagation]] · [[retry-backoff-jitter]]
- **Agent anatomy:** [[agent-profile]] · [[agent-brain]] · [[agent-foundation-model]] · [[agent-memory]] · [[agent-planning]] · [[agent-action]] · [[multimodal-perception]] · [[capability-acquisition]]
- **Tool plane:** [[tool-calling]] · [[tool-registry]] · [[tool-selection]] · [[tool-learning]] · [[api-hallucination]] · [[decision-tree-reasoning]]
- **Agent behavior:** [[agent-lifecycle]] · [[agent-types]] · [[react-loop]] · [[state-graph]] · [[agent-feedback-loops]] · [[grounding-vs-hallucination]]
- **Multi-agent & coordination:** [[single-vs-multi-agent]] · [[orchestration-vs-choreography]] · [[communication-topology]] · [[multi-agent-communication]] · [[agent-coordination]] · [[standard-operating-procedure]] · [[conversation-programming]] · [[agents-environment-interface]] · [[agent-society]]
- **Safety, eval & governance:** [[guardrails]] · [[eval-harness]] · [[structured-output-contracts]] · [[self-correction-loop]] · [[hitl-hotl-hic]] · [[agent-observability]] · [[cascading-hallucination]]
- **Cost & efficiency:** [[model-routing]] · [[agent-as-a-service]] · [[agent-scheduling]]
- **Entities — frameworks:** [[autogen]] · [[metagpt]] · [[camel]] · [[chatdev]] · [[crewai]] · [[langgraph]] · [[dylan]] · [[agentverse]]
- **Entities — systems/benchmarks/tools:** [[voyager]] · [[reflexion]] · [[generative-agents]] · [[letta]] · [[rapidapi]] · [[nemo-guardrails]] · [[agent-benchmarks]] · [[kubernetes]] · [[pydantic]] · [[gemini]]
