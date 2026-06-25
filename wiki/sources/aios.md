---
type: source
paper: true
arxiv: "2403.16971"
authors: "Mei, Zhu, Xu, Jin, Hua, Li, Xu, Ye, Ge, Zhang (Rutgers)"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, agent-infrastructure, operating-system, scheduling, control-plane]
---

# Source — AIOS: LLM Agent Operating System

> `raw/papers/agent-infrastructure/2403.16971-aios-agent-operating-system.pdf` · [arXiv:2403.16971](https://arxiv.org/abs/2403.16971) · COLM 2025
> **The most control-plane-relevant paper in the corpus** — its OS kernel modules map almost 1:1 onto control-plane components.

## Summary
AIOS reframes the LLM-agent runtime as an **operating system**: agent applications live in an application layer; an **AIOS kernel** sits between them and shared resources (LLM endpoints, tools, RAM, disk), so agents never touch resources directly. Agent queries are decomposed into typed **[[llm-system-call|LLM system calls]]** (LLM / memory / storage / tool) that a centralized **[[agent-scheduling|scheduler]]** dispatches to specialized kernel modules. Headline mechanisms: FIFO/Round-Robin scheduling; a **context manager that snapshots & restores in-flight LLM generation** ([[context-snapshot-restore]]) enabling preemption/resume; tiered memory with LRU-K eviction; privilege-group **[[agent-access-control|access control]]**. Empirically: preserved benchmark accuracy with up to 2.1× throughput, ~linear scaling to 2000 concurrent agents on one GPU.

## Takeaways
1. The kernel/application split is an **isolation boundary** — agents request resources via syscalls, preventing one agent from monopolizing the shared LLM ([[agent-operating-system]]).
2. Agent work decomposes into typed, thread-bound **[[llm-system-call|syscalls]]** — the unit of scheduling, metering, authorization, and [[agent-observability|observability]].
3. **[[context-snapshot-restore]] is the standout primitive**: suspend an in-progress generation mid-decode and resume from a saved beam-search tree / decoded text — checkpoint/resume for *stochastic generation*.
4. Round-Robin preemption is only feasible *because* of context interrupt/restore — scheduler and context manager are tightly coupled.
5. Memory is **tiered and per-agent-bounded** (RAM → LRU-K eviction to disk at a configurable threshold); persistent storage via files + vector DB (chromadb).
6. **Access control is privilege-group based** (agentID→group), with **HITL confirmation scoped to irreversible ops** (delete/overwrite/privilege change) — built-in multi-tenant isolation → [[agent-access-control]].
7. Tool calls get **pre-execution parameter validation** + concurrency conflict resolution → [[guardrails]] at syscall admission.
8. The **SDK provides framework adapters** (ReAct, Reflexion, AutoGen, MetaGPT, Open-Interpreter) that redirect framework calls onto AIOS syscalls without changing agent code — a conformance interface.

## Modules contributed (with control-plane analog)
| AIOS module | Responsibility | Control-plane / K8s analog |
|---|---|---|
| LLM Core(s) | wrap each LLM instance as an interchangeable "core" | schedulable compute / model-serving backend |
| Agent Scheduler | decompose → queue → dispatch (FIFO/RR) | kube-scheduler + controller dispatch ([[agent-scheduling]]) |
| Context Manager | snapshot/restore in-flight generation; preemption | checkpoint/restore (CRIU) + pod preemption ([[context-snapshot-restore]]) |
| Memory Manager | per-agent RAM history, LRU-K eviction | kubelet-style ephemeral state + eviction ([[agent-memory]]) |
| Storage Manager | durable files / KB / evicted memories (vector DB) | etcd/PV-class persistence + RAG store |
| Tool Manager | load + validate + concurrency-limit tool calls | admission webhooks + resource quota ([[tool-calling]]) |
| Access Manager | privilege-group RBAC + irreversible-op gating | RBAC + admission + HITL policy gate ([[agent-access-control]]) |
| AIOS SDK | syscall API + framework adapters | client-go/CRI-style conformance layer |

## Concepts
[[agent-operating-system]] · [[llm-system-call]] · [[agent-scheduling]] · [[context-snapshot-restore]] · [[agent-access-control]] · [[agent-memory]] · [[control-plane]] · [[data-plane]] · [[tool-calling]] · [[guardrails]] · [[hitl-hotl-hic]] · [[agent-as-a-service]] · [[agent-observability]]

## Entities
[[autogen]] · [[metagpt]] · [[reflexion]] · [[langgraph]] · [[agent-benchmarks]] · [[kubernetes]]

## Tested against open questions
- **#1** *Strongly informs* — scheduler **preemption + [[context-snapshot-restore]] = checkpoint-resume for a stochastic run**: on a mid-run breach, suspend → snapshot → remediate → resume (or roll back) instead of kill-and-restart. Enforce guardrails at **syscall admission**.
- **#3** *Strongly informs but incomplete* — snapshot/restore + memory→storage persistence give durable state, but this is **checkpointing, not event-sourcing**; deterministic replay unaddressed (decoding stays stochastic). Need an event/command log + idempotency keys *underneath*.
- **#4** *Informs (resource side strong, cost side weak)* — privilege-group isolation, per-agent memory budgets, tool concurrency limits, fair RR scheduling. **No token/dollar accounting** — the syscall queue is the natural metering/throttling hook to add it.
- **#5** *Refines* — thin slice = a kernel intermediating **one shared LLM**: decompose requests → arbitrated queue → schedule (even RR) → persist memory, with snapshot-capable run-state.
- **#2** *Lightly* — AIOS is pure orchestration (centralized scheduler); no inter-agent choreography.

## What AIOS does NOT address (our net-new)
Declarative desired-state + drift reconciliation (AIOS schedules *calls*, K8s reconciles *objects* — **imperative, not declarative**); [[eval-harness]] / [[structured-output-contracts]] as first-class acceptance gates; token/cost budgeting; deterministic replay / event-sourcing; multi-agent coordination & topology ([[open-questions]] #2); [[cascading-hallucination]] / grounding; distributed liveness ([[leases-and-fencing]], [[health-checks-heartbeats]]) — AIOS is single-node. **Use AIOS-style mechanisms for the data-plane runtime; keep the declarative spec + [[reconciliation-loop]] as the actual control plane.**
