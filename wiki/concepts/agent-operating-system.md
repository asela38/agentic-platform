---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, operating-system, kernel, control-plane, infrastructure]
---

# Agent Operating System (LLM Kernel)

Framing the agent runtime as an **OS kernel** that isolates and arbitrates shared resources (LLM endpoints, tools, memory, storage) between agent "applications" (AIOS, Mei et al.). The agentic analog of "the OS schedules processes onto a CPU."

## Key points
- **Isolation boundary:** agents never touch LLMs/tools directly — all access goes through the kernel via [[llm-system-call|system calls]], preventing one agent from monopolizing the shared LLM.
- Kernel modules: [[agent-scheduling|scheduler]], context manager ([[context-snapshot-restore]]), memory/storage managers ([[agent-memory]]), tool manager ([[tool-calling]]), [[agent-access-control|access manager]].
- A parallel lineage to MemGPT's "[[virtual-context-management|LLM as an OS]]" — both borrow OS abstractions, but at different scopes (AIOS = multi-agent resource kernel; MemGPT = single-agent virtual memory).

## Control-plane relevance — reinforces *and* breaks the analogy
- **Reinforces:** like [[control-plane|K8s]], it's an isolation boundary + centralized scheduling + managed/evictable/quota'd resources.
- **Breaks:** the OS kernel is **imperative / request-response** (dispatch syscalls), NOT **declarative desired-state + continuous reconciliation**. It schedules *calls*; K8s reconciles *objects*. There is no [[desired-vs-actual-state|desired-vs-actual]] loop, no controllers driving convergence, no spec/CRD.
- **Design stance:** adopt OS-kernel mechanisms for the **[[data-plane]] runtime/arbitration**, but keep a declarative spec + [[reconciliation-loop]] as the actual control plane *on top*.

## Appears in
- [[aios]] · [[memgpt]]
- [[control-plane]] · [[agent-scheduling]] · [[llm-system-call]] · [[agent-as-a-service]]
