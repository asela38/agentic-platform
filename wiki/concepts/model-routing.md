---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, routing, cost, scheduling, heterogeneous-models]
---

# Model Routing

Routing each agent step to the **cheapest model that is capable of it**, over a **heterogeneous fleet** (small specialist SLMs by default, large LLMs on demand). A first-class control-plane / scheduler concern and the primary mechanism for [[open-questions]] #4 (cost).

## Key points (Belcak et al.)
- Agents decompose goals into modular, narrow, repetitive subtasks (intent, extraction, summarization, tool/code calls, structured output) where a fine-tuned **SLM suffices** — a generalist LLM is a misallocation.
- **Route-by-difficulty**: simple/format-constrained → SLM; open-domain reasoning → LLM. ~40–70% of LLM calls in real agent systems are SLM-replaceable; SLM serving is **10–30× cheaper**.
- A **router model** is a managed, retrainable control-plane component; the LLM→SLM conversion pipeline (log → cluster subtasks → select → PEFT/distill → iterate) is a reconciliation-style loop driving the fleet toward cheaper desired-state.
- Tension: centralized-LLM economy-of-scale vs SLM-endpoint under-utilization → the scheduler must **batch/load-balance** across many models.

## Control-plane relevance
Extends [[agent-scheduling]] beyond "which agent / where" to **"which model"** — decided by the control plane, not hard-coded in agent logic. Feeds on [[agent-observability]] (the per-call `logger`) and is constrained by capability SLOs (the [[eval-harness]] proves a cheaper model still passes). Operationalizes [[agent-as-a-service]] cost budgeting; the heterogeneous fleet is the [[agent-foundation-model]] layer the router selects over.

## Appears in
- [[slm-agentic-ai]]
- [[agent-scheduling]] · [[agent-foundation-model]] · [[agent-as-a-service]] · [[eval-harness]] · [[agent-observability]]
