---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, planning, search, backtracking, dfsdt]
---

# Decision-Tree Reasoning (DFSDT)

Multi-step agent reasoning structured as a **searchable tree** where the agent assesses multiple candidate paths and **backtracks from dead ends** — ToolLLM's DFSDT (Depth-First Search Decision Tree). Distinct from the linear [[react-loop]]; a deliberate-search form of [[agent-planning]].

## Key points
- Fixes ReAct's two failure modes: **error propagation** (trapped looping on a faulty path) and **limited exploration**.
- Node taxonomy: **Normal / Error / Finish / Give-Up** — a ready-made run-state machine with explicit termination + abandonment.
- **DFS over BFS for cost**: stop once one valid path is found (BFS burns excessive API calls) → cost-aware search ([[open-questions]] #4).
- Generalizes Reflexion ([[self-correction-loop]]) and resembles Tree-of-Thoughts, but targets an *infinite* action space, not a brute-forceable puzzle.

## Control-plane relevance
A template for the **reconciler's planning + recovery** pattern: expand candidate [[agent-action|actions]], evaluate, and on a guardrail/eval failure **prune and backtrack to the last good node** rather than retry-in-place ([[open-questions]] #1). The tree **is durable run-state** — each node captures thought + action + real observation; snapshot/resume via [[context-snapshot-restore]] (#3). This is the K8s reconcile loop refined: convergence toward desired state, but with *deliberate path search* because the actuators (LLMs) are unreliable.

## Lineage
**[[tree-of-thoughts|Tree of Thoughts]]** (Yao et al. 2023) is the conceptual parent — generic propose/evaluate/search over a thought tree; **DFSDT** (ToolLLM) is the tool-calling-specialized DFS-with-backtracking instance. The control plane should treat "tree search over candidate plans/tool-calls with LM evaluation + backtracking" as **one shared reconciler capability**.

## Appears in
- [[toolllm]] · [[tree-of-thoughts]]
- [[agent-planning]] · [[state-graph]] · [[self-correction-loop]] · [[react-loop]] · [[context-snapshot-restore]]
