---
type: source
paper: true
arxiv: "2308.08155"
authors: "Wu, Bansal, Zhang, Wu, Li, Zhu, Jiang, Zhang, et al. (Microsoft Research)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, multi-agent, framework, conversation-programming]
---

# Source — AutoGen: Multi-Agent Conversation Framework

> `raw/papers/multi-agent/2308.08155-autogen.pdf` · [arXiv:2308.08155](https://arxiv.org/abs/2308.08155) · source paper for entity [[autogen]]

## Summary
A framework for building LLM apps as **multi-agent conversations**. Two abstractions: the **conversable agent** (uniform send/receive/`generate_reply`, capabilities composed from {LLM, human, tool} backends) and **[[conversation-programming]]** (decompose an app into conversation-centric *computation* and conversation-driven *control flow*, in NL+code). An **auto-reply mechanism** makes control flow emergent — *"no extra control plane."* Built-ins (`AssistantAgent`, `UserProxyAgent`, `GroupChatManager`) support two-agent, hierarchical, and dynamic group-chat topologies; matches/beats baselines across math, RAG, ALFWorld, and code-with-safeguard.

## Takeaways
1. **Conversable agent** = one uniform abstraction; capabilities = composable {LLM, human, tool}.
2. **HITL is first-class**: `human_input_mode` = NEVER / TERMINATE / ALWAYS maps onto [[hitl-hotl-hic]] (autonomous → on-the-loop → in-the-loop), switchable mid-session.
3. **Control flow is decentralized/emergent** (auto-reply) — [[orchestration-vs-choreography|choreography]]; `GroupChatManager` is the orchestration option (central conductor selects next speaker).
4. **Multi-agent decomposition improves reliability** — grounding agent +15% (ALFWorld), safeguard agent +8–35% F1 (vs one agent doing both).

## Concepts
[[conversation-programming]] · [[multi-agent-communication]] · [[communication-topology]] · [[orchestration-vs-choreography]] · [[agent-coordination]] · [[hitl-hotl-hic]] · [[single-vs-multi-agent]] · [[tool-calling]] · [[self-correction-loop]]

## Entities
[[autogen]] · [[crewai]] · [[langgraph]] · [[metagpt]] · [[camel]] · [[agent-benchmarks]]

## Tested against open questions
- **#2** *Strongest hit* — prior art for **both poles in one framework**: auto-reply = choreography ("no extra control plane"); `GroupChatManager` = orchestration. AutoGen never *reconciles* — flow is one-shot emergent, not driven toward a declared desired state.
- **#1** *Partial* — self-correction via NL feedback, grounding agent, HITL rescue; but **no durable run-state / checkpoint / resume**.
- **#3** *Gap (contrast)* — in-memory conversation context only; nothing on persistence/idempotency/replay → motivates durable run-state.
- **#5** *Strong* — a two-agent Assistant+UserProxy pair is a minimal viable loop; usable as a POC data-plane substrate.

## Notable for control-plane design
AutoGen's explicit **"no extra control plane"** is the **anti-thesis to position against** (risk **R1**): the platform's thesis is that a dedicated control plane is *necessary* once you need durability, reconciliation, multi-tenancy, and observability over stochastic agents. [[conversation-programming]] is *imperative/emergent* workflow definition; our contribution is making it **declarative + reconciled**. The HITL tri-state is a ready interface contract. AutoGen = a **data-plane building block**; the control plane is the missing layer above it.
