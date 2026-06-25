---
type: source
paper: true
arxiv: "2303.17760"
authors: "Li, Hammoud, Itani, Khizbullin, Ghanem (KAUST)"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, multi-agent, role-play, failure-modes]
---

# Source — CAMEL: Communicative Agents for "Mind" Exploration

> `raw/papers/multi-agent/2303.17760-camel.pdf` · [arXiv:2303.17760](https://arxiv.org/abs/2303.17760) · NeurIPS 2023 · source paper for entity [[camel]]

## Summary
Studies whether two LLM agents can cooperate **autonomously from a single human idea**. A **task-specifier** turns a vague idea into a scoped task; then an **AI-User** (instructs) and **AI-Assistant** (executes) converse until a done-token. Agents are kept on-task by **inception prompting** — system prompts set once that pin roles, the counterpart's role, the protocol, output format, and prohibitions. The paper documents the **failure taxonomy of naive autonomous cooperation** (role flipping, instruction repetition, flake replies, infinite loops) and the external guards needed to mitigate them.

## Takeaways
1. **Inception prompting** = a declarative role/protocol spec applied once at admission → [[agent-profile]].
2. **The MAS failure taxonomy** — role-flipping, instruction-repeating, flake replies, infinite loops — is a *detection spec* for the control plane.
3. **Agents are sometimes aware-but-stuck** and cannot self-recover → **liveness detection + forced termination must be external**.
4. **External termination primitives**: done-token, no-instruct-for-3-rounds, role-reversal detector, token/message caps (max 40).
5. **Cost grows quadratically** with conversation length → hard message caps ([[open-questions]] #4).

## Concepts
[[agent-profile]] · [[multi-agent-communication]] · [[single-vs-multi-agent]] · [[orchestration-vs-choreography]] · [[cascading-hallucination]] · [[structured-output-contracts]] · [[guardrails]]

## Entities
[[camel]] · [[autogen]] · [[metagpt]] · [[chatdev]] · [[agent-benchmarks]]

## Tested against open questions
- **#5** *Strongest* — the thinnest viable MAS: task-specifier + two role-prompted agents + done-token + message cap.
- **#2** *Canonical minimal case* — two roles, fixed asymmetric protocol, no central orchestrator; even the thinnest choreography needs explicit role pinning to not collapse.
- **#1** *Strong (failure taxonomy)* — catalogs exactly the divergences a control plane must detect; agents can't self-recover → detection/termination must be **external**.
- **#4** *Cost data* — quadratic cost growth → message caps.

## Notable for control-plane design
**The runtime, not the agent, holds the kill switch**: done-token (success), no-instruct/role-reversal detectors (stall/divergence), token/message caps (quota) are liveness/quota checks the control plane should enforce. Inception prompt = a versioned declarative [[agent-profile]] applied at admission. A **critic-in-the-loop** is an optional [[hitl-hotl-hic]] / [[eval-harness]] hook. Thinnest-MAS reference workload for building the first control-plane primitives.
