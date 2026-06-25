---
type: view
topic: architecture
created: 2026-06-25
updated: 2026-06-25
status: draft
tags: [architecture, control-plane, kubernetes-analogy]
sources_ingested: [understand-control-plane, understanding-ai-agents-and-workflows, rise-of-llm-agents-survey, llm-autonomous-agents-survey, llm-multi-agent-survey, emerging-agent-architectures-survey, agent-ai-horizons-survey, aios, memgpt, toolformer, gorilla, toolllm, react, reflexion-verbal-rl, chain-of-thought, tree-of-thoughts, generative-agents-simulacra, voyager-lifelong-agent, plan-and-solve, rewoo, autogen-multiagent-conversation, metagpt-sop, camel-roleplay, chatdev-software, agentbench, gaia, swe-bench, nemo-guardrails-programmable-rails, constitutional-ai, slm-agentic-ai]
---

# Architecture — Agentic Control Plane

> [!note] Status: seed draft
> The load-bearing design view. The K8s↔agentic mapping below is the working analogy; **the open questions are where the analogy breaks** — that's the real design surface. Update this page on every ingest/decision that bears on the architecture.

## The control-plane analogy (living map)

The platform brings the Kubernetes control-plane discipline — *declarative desired-state + continuous reconciliation* — to fleets of stochastic LLM agents.

| Kubernetes | Agentic control plane | Status |
|---|---|---|
| kube-apiserver | declarative Agent/Workflow API (submit desired workflows) | open |
| etcd | durable state store — desired spec + actual run-state ([[state-graph]], event-sourced → replayable) | open |
| scheduler | task/model router (assign steps by capability / cost / latency) | open |
| controller-manager (reconcile loops) | the **reconciler** ([[reconciliation-loop]]) — drive actual→desired (retry, re-prompt on guardrail fail via [[self-correction-loop]], self-heal, escalate) | open |
| kubelet | per-worker **agent runtime** running the [[agent-lifecycle]] (perceive→reason→act, [[react-loop]]) | open |
| CRDs + operators | agent/workflow definitions + lifecycle operators | open |
| admission webhooks | **[[guardrails]]** — [[structured-output-contracts]] validation, policy/eval gates, [[hitl-hotl-hic]] approval | open |
| node leases / liveness | [[health-checks-heartbeats]] + [[leases-and-fencing]] for agent-runtime liveness & exactly-once | open |
| config push (informers/watch) | [[config-propagation]] (push + fail-safe TTL) of policy/budget to runtimes | open |
| *(no clean analog)* | **[[eval-harness]] + tracing** for stochastic behaviour | open |

## Where the analogy breaks (the real design)

- **Determinism.** K8s pods are deterministic; agents are stochastic ([[agent-types]] — LLM-based). The reconciler can't assume same-input→same-output — it must reconcile against *eval-validated* outputs ([[eval-harness]]), not raw outputs. → [[open-questions]] #1.
- **State.** A pod's state is small and observable; an agent-run's state is a long, branching [[state-graph]] (context, tool-calls, partial outputs). Event-sourcing it is likely required for replay/idempotency; [[leases-and-fencing]] is a candidate exactly-once substrate. → #3.
- **Failure.** A failed pod restarts; a failed agent-step may need [[self-correction-loop]] re-prompt, rollback / compensation (saga), or [[hitl-hotl-hic]] escalation, not a restart. → #1.

## Reference primitives carried over from classic control planes
The K8s analogy supplies a toolbox the agentic reconciler reuses: [[health-checks-heartbeats]] (liveness), [[leases-and-fencing]] (anti-split-brain / exactly-once), [[config-propagation]] (push + fail-safe TTL), [[retry-backoff-jitter]] (resilient delivery). The agent-specific additions are [[guardrails]], [[eval-harness]], [[structured-output-contracts]], and [[hitl-hotl-hic]]. Coordination style is [[orchestration-vs-choreography]] (#2).

## The managed object — agent anatomy (from the survey ingest)
The five surveys converge on a modular decomposition of the agent the control plane manages. This is the agentic equivalent of "what's inside a pod" — the thing a declarative spec configures and the reconciler drives:

| Module | Role | Concept |
|---|---|---|
| Profile | declarative role/persona + access rights (the *spec*) | [[agent-profile]] |
| Brain | LLM cognitive core (a specialized foundation model) | [[agent-brain]] · [[agent-foundation-model]] |
| Memory | short-term (context) + long-term (vector/DB) durable state | [[agent-memory]] |
| Planning | task decomposition; with/without feedback | [[agent-planning]] |
| Action | effector — text / tools / (embodied); the side-effect surface | [[agent-action]] · [[tool-calling]] |
| Perception | input/grounding (text now; multimodal later) | [[multimodal-perception]] · [[grounding-vs-hallucination]] |

Capabilities are acquired/evolved orthogonally ([[capability-acquisition]]). The declarative **[[agent-profile]]** is the natural CRD/spec; [[agent-memory]] (esp. DB-backed) is the leading durable-run-state substrate (#3).

## What the surveys add to the analogy
- **Reinforced (loop level):** perceive→reason→act→feedback IS a reconciliation loop ([[agent-feedback-loops]]); [[llm-multi-agent-survey]] even badges its management layer with the **Kubernetes logo** and names **"Agents Orchestration"** ([[agent-coordination]]) as the discipline.
- **Coordination has a vocabulary now:** four [[communication-topology|topologies]] map onto [[orchestration-vs-choreography]] — Centralized/Layered ≈ orchestration (favored, auditable, leader is faster+cheaper); Decentralized/Shared-Message-Pool ≈ choreography. Working answer (#2): orchestrated control plane + choreographed workers over a message pool.
- **The control point is the [[agent-action|action boundary]]:** gate guardrails/eval/HITL *before* the next action side-effects the world (#1) — not just at final output.
- **New break / risk:** [[cascading-hallucination]] + emergent behavior are invisible to per-agent checks → govern the communication graph; build system-level [[agent-observability]] (risk R4).
- **Positioning:** the [[agent-as-a-service]] framing makes lifecycle + governance + **multi-tenancy/cost** (#4) first-class — the reason a control plane exists vs a bare framework ([[langgraph]] / [[autogen]] / [[crewai]]).

> **Break still unowned by the literature:** transactional rollback/checkpoint (#1) and replay-determinism + tool-side-effect idempotency (#3) are *not* solved by any survey — they are the platform's net-new contribution.

## The OS-kernel layer (AIOS + MemGPT) — the runtime *under* the control plane
[[aios]] and [[memgpt]] are the most control-plane-relevant sources, but they're **operating systems, not control planes**: imperative request/response, no declarative desired-state, no reconciliation. The key structural insight: **adopt their mechanisms as the [[data-plane]] runtime; keep the declarative spec + [[reconciliation-loop]] layered on top.**

AIOS kernel modules map almost 1:1 onto control-plane internals:

| AIOS module | Concept | Reconciler use |
|---|---|---|
| Agent Scheduler (FIFO/RR + preemption) | [[agent-scheduling]] | fairness + cost throttling; suspend-not-kill |
| Context Manager (snapshot/restore generation) | [[context-snapshot-restore]] | **checkpoint-resume** for mid-run failure (#1) + durability (#3) |
| Memory + Storage Managers | [[agent-memory]] · [[virtual-context-management]] | durable run-state: event log + queryable store + checkpoint (#3) |
| Tool Manager (validate + concurrency-limit) | [[tool-calling]] · [[guardrails]] | admission/validation + quota |
| Access Manager (privilege groups + irreversible-op gate) | [[agent-access-control]] | RBAC + HITL gate → multi-tenancy (#4) |
| LLM System Call (typed unit) | [[llm-system-call]] | the **chokepoint** to meter/throttle/authorize/observe |

**Two newly-de-risked answers:**
- **#1** now has a concrete mechanism: scheduler preemption + [[context-snapshot-restore]] = *suspend → snapshot → remediate → resume*, the agentic "compensate, don't restart."
- **#3** has a reference shape from [[virtual-context-management]]: **recall = event log · archival = queryable state · working context = checkpoint** — and the context-overflow limit is solved by paging + recursive-summary eviction.

**Still ours to build on top:** declarative spec/CRD + drift reconciliation; **immutable event-sourcing + idempotency keys + [[leases-and-fencing|fencing]]** under the (stochastic, destructive) memory mutations; **token/cost** budgeting (AIOS budgets compute/memory, not dollars); multi-agent coordination (#2); distributed liveness — AIOS is single-node.

## The tool plane — a managed capability registry (tool-use ingest)
Tool use at scale (Gorilla, ToolLLM) adds a control-plane object the surveys/OS papers didn't: a **[[tool-registry]]** — a versioned, structured catalog of tools/APIs the platform serves, the agentic analog of the API-server's resource registry.

| Need | Mechanism | K8s analog |
|---|---|---|
| find the right tool at scale | [[tool-selection]] (retrieval/routing; never prompt-stuff the catalog) | scheduler picking from a node subset |
| keep tool defs fresh as APIs change | [[config-propagation]] (test-time doc retrieval; no retrain) | informers/watch pushing config |
| block calls to non-existent tools | [[api-hallucination]] check (registry membership / AST) — cheap, no LLM | admission webhook rejecting unknown kinds |
| multi-step tool use without looping | [[decision-tree-reasoning|DFSDT]] (expand → evaluate → prune/backtrack) | reconcile with deliberate path search |
| grant a tool to an agent | [[tool-learning]] loss/utility admission test + [[agent-access-control]] | RBAC + admission |

**Refines the analogy:** reconciliation toward desired state but with **deliberate path search** ([[decision-tree-reasoning]]) because the actuators (LLMs) are unreliable; the registry is a first-class **declared resource catalog**. **Sharpens #3:** external tools are **non-idempotent / temporally variable** → *store observations, don't re-call*; AST-canonicalized calls give a stable idempotency key.

## Workflow definition — declarative SOP vs imperative conversation (multi-agent ingest)
The multi-agent frameworks answer "how do you define an agent workflow?" two ways, and the platform's thesis sits on one side:
- **[[standard-operating-procedure|SOP-as-spec]] (MetaGPT)** — a *declarative* workflow manifest (roles, ordering, output contracts) the system executes. **This is the agentic [[desired-vs-actual-state|desired-state]] spec** — the side the control plane builds on.
- **[[conversation-programming]] (AutoGen)** — *imperative/emergent* control flow; explicitly *"no extra control plane."* The **anti-thesis** (risk R1) — tells you how agents talk, never an end-state to converge toward.

So: a declarative **SOP/plan** is the input the [[reconciliation-loop]] drives toward; the frameworks ([[autogen]]/[[metagpt]]/[[crewai]]/[[langgraph]]) are **data-plane building blocks**, and the declarative-spec + reconciler is the platform's net-new layer. Coordination converges on **orchestrated control plane + choreographed pub/sub workers** (#2). Cost lever from [[rewoo|ReWOO]]: support a **plan-then-execute** mode (decouple reasoning from observation → ~64% fewer tokens) and expose [[tree-of-thoughts|search]] depth/breadth as budgeted knobs (#4).

## Eval, guardrails & cost layers (evaluation + safety + efficiency ingest)
- **[[eval-harness]] = the acceptance gate** with graded signal strength: exact-match over golden tasks ([[gaia]], cheap/robust) < execution/test-grounded ([[swe-bench]], strongest, with **PASS_TO_PASS** regression guard) < LLM-as-judge ([[constitutional-ai]] lineage, for open-ended; capability-dependent). Record a typed **finish-reason** per run ([[agentbench]]: Complete / Context-Limit / Invalid-Format / Invalid-Action / Task-Limit).
- **[[guardrails]] = the runtime enforcement layer** (≈ admission webhooks): **programmable rails** ([[nemo-guardrails]]/Colang) are hot-reloadable inline per-turn policy ([[config-propagation]]) with deflect/abstain/remove verbs; **embedded rails** (Constitutional AI's constitution) = a declarative principles-as-policy spec fixed at training. Defense-in-depth (~3× cost for runtime rails).
- **Cost = [[model-routing]]** (the structural #4 answer): route each step to the cheapest *capable* model over a heterogeneous SLM/LLM fleet (10–30× cheaper SLMs; 40–70% of calls replaceable). Extends the **scheduler** from "which agent/where" to **"which model"**, gated by capability SLOs from the eval-harness, with a retrainable router model.

> **Corpus complete (2026-06-25):** all 30 papers in `raw/papers/` + 2 seed transcripts ingested. Every open question now has a working answer or concrete mechanism; the platform's net-new contributions are isolated (declarative spec + reconciliation; event-sourcing + idempotency + fencing under stochastic memory; token/cost budgeting). **Next: ADR-0001 — the thinnest reconciler POC.**

## Open design questions
See [[open-questions]] — the architecture's unknowns live there and drive the next ingests.

## Related
- [[open-questions]] — design-question + risk register.
- (concept pages are created as the vocabulary is first used.)
