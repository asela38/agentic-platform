---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, scheduling, preemption, resource-management]
---

# Agent Scheduling

The dispatch policy over decomposed agent [[llm-system-call|syscalls]] across a **shared, capacity-limited LLM** (AIOS): decide what runs when, including preemptive time-slicing. The agentic counterpart of the OS process scheduler / kube-scheduler.

## Key points
- AIOS uses deliberately simple strategies: **FIFO** and **Round-Robin**.
- **Round-Robin preemption is only feasible because of [[context-snapshot-restore]]** — you can't time-slice a generation you can't suspend and resume. Scheduler and context manager are tightly coupled.
- Scheduling on a shared LLM prevents the "flooding the LLM" failure mode (frameworks loading the GPU by trial-and-error).
- Routing/placement can consider capability, cost, and latency (the "scheduler" row of [[architecture]]).

## Control-plane relevance
The scheduler is where **fairness and cost budgeting** ([[open-questions]] #4) are enforced — fair RR keeps one tenant from starving others. Preemption + checkpoint is also a lever for **mid-run intervention** ([[open-questions]] #1): suspend a misbehaving run rather than kill it. Scheduling is also **which model** runs each step, not just where — see [[model-routing]] (route by capability/cost/latency over a heterogeneous SLM/LLM fleet).

## Appears in
- [[aios]]
- [[context-snapshot-restore]] · [[llm-system-call]] · [[agent-operating-system]] · [[agent-coordination]] · [[model-routing]]
