---
type: register
created: 2026-06-25
updated: 2026-06-25
tags: [open-questions, risk-register]
---

# Open Design Questions & Risk Register

The spine of the vault. Every ingest and design session is tested against this list — does it *answer / refine / kill* one? Update in place, cited.

## Open design questions

- [ ] **#1 — Mid-run eval failure.** How does the reconciler handle an agent that fails a guardrail/eval *mid-run*? Roll back, compensate (saga), checkpoint-resume, or escalate to HITL? This is the core determinism-break vs K8s. _2026-06-25_
- [ ] **#2 — Orchestration vs choreography.** Central manager-agent (predictable, bottleneck) vs event-driven publish/subscribe (scalable, hard to debug) for the control loop — or hybrid (orchestrated control plane + choreographed workers)? _2026-06-25_
- [ ] **#3 — Idempotency & replay.** How are agent-runs made idempotent and replayable? Event-source the state graph? What is the durable run-state model? _2026-06-25_
- [ ] **#4 — Multi-tenancy & cost.** Tenant isolation + token/cost budgeting as first-class control-plane concerns — quotas, admission, per-tenant routing? _2026-06-25_
- [ ] **#5 — The thinnest POC.** What single agent-workflow, reconciled end-to-end with one guardrail + one HITL gate, proves the core loop? (Definition of done for v0.) _2026-06-25_

## Risk register

- [ ] **R1 — General-workflow-engine drift.** Risk: the platform becomes "Temporal/LangGraph but worse." Mitigation: hold the non-goals; differentiate on the **eval/guardrail/HITL-native** control plane. _2026-06-25_
- [ ] **R2 — Apparatus-as-substitute.** Risk: this vault (or "platform-building") becomes the thing built *instead of* the POC. Mitigation: definition-of-done = a thin working reconciler; flag sessions that end with wiki-but-no-build. _2026-06-25_
- [ ] **R3 — Prior-art overlap.** Risk: much of this already exists (kagent, Dapr Agents, Restate, Temporal). Mitigation: ingest the landscape early; write a `competitive-positioning` view *before* building. _2026-06-25_
