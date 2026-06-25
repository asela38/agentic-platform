---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, platform, multi-tenancy, aaas, positioning]
---

# Agent-as-a-Service (AaaS)

Offering managed LLM agents on-demand, like cloud XaaS (Xi et al. §6.5). The framing that turns "an agent framework" into **a platform with a control plane** — and the home of [[open-questions]] #4.

## Key points
- Raises the exact multi-tenant platform concerns: **data security, privacy, visibility, controllability**.
- Implies the platform is a **service provider**: admission, quotas, isolation, billing/metering across tenants.
- Cost scales with LLM-call count per step and with agent count → needs **token/cost budgeting**, agent-count admission control, early-stopping, and shared-model multiplexing (Guo et al., Xi et al.).

## Control-plane relevance
AaaS is the positioning that justifies a control plane at all: lifecycle + governance + metering + tenant isolation are first-class, not afterthoughts. Differentiator vs raw frameworks (LangGraph/AutoGen) ties to risk **R1** in [[open-questions]]. Directly answers #4: tenancy + cost are control-plane concerns by definition here.

## Appears in
- [[rise-of-llm-agents-survey]] · [[llm-multi-agent-survey]]
- [[control-plane]] · [[guardrails]] · [[agent-observability]]
