---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, workflow-definition, conversation, prior-art]
---

# Conversation Programming

AutoGen's paradigm of defining an LLM application as **multi-agent conversation**, decomposed into conversation-centric **computation** (what an agent does to produce a reply) and conversation-driven **control flow** (which agent is messaged next, under what conditions) — expressed in a fusion of natural language + code, with control flow **emerging** from an auto-reply mechanism.

## Key points
- Workflow-as-conversation: the unit of composition is a message exchange, not an explicit DAG.
- Control flow is **imperative / emergent** ("no extra control plane") — the opposite of a declarative [[standard-operating-procedure|SOP-as-spec]].
- HITL is a parameter on the loop (`human_input_mode`); see [[hitl-hotl-hic]].

## Control-plane relevance — the anti-thesis to position against
AutoGen explicitly avoids a control plane (flow emerges from auto-reply). That is the **anti-thesis** the platform argues against (risk **R1** in [[open-questions]]): once you need **durability, reconciliation, multi-tenancy, and observability** over stochastic agents, a dedicated control plane becomes necessary. Conversation programming tells you *how agents talk*; it never expresses an **intended end-state to converge toward**. The platform's contribution is to make workflow definition **declarative + reconciled** ([[desired-vs-actual-state]]).

## Appears in
- [[autogen-multiagent-conversation]]
- [[standard-operating-procedure]] · [[orchestration-vs-choreography]] · [[hitl-hotl-hic]] · [[control-plane]]
