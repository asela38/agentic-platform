---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, access-control, rbac, multi-tenancy, security]
---

# Agent Access Control

Authorization and isolation for what an agent may touch — AIOS's **Access Manager**: an agentID→**privilege-group** map validates cross-agent reads/writes before execution, and **irreversible operations** (delete, overwrite, privilege change) require explicit user confirmation. A built-in **multi-tenancy** primitive.

## Key points
- **Privilege groups** = the isolation domain; agents only touch resources within their group → tenant isolation ([[open-questions]] #4).
- **HITL scoped to destructive ops** — not everything gated, only irreversible actions ([[hitl-hotl-hic]]). A pragmatic default.
- Enforced at **[[llm-system-call|syscall]] admission**, alongside [[guardrails]] (param validation) and budgeting.

## Control-plane relevance
Maps cleanly onto **K8s RBAC + admission webhooks + a HITL policy gate**. Combined with per-agent resource budgets (memory capacity, tool concurrency) and the syscall metering hook, it is the backbone of the [[agent-as-a-service]] multi-tenant story. Encoding access rights in the [[agent-profile]] makes authz declarative.

## Appears in
- [[aios]]
- [[agent-as-a-service]] · [[guardrails]] · [[hitl-hotl-hic]] · [[agent-profile]] · [[llm-system-call]]
