---
type: concept
created: 2026-06-25
updated: 2026-06-25
tags: [concept, hitl, human-oversight, escalation]
---

# HITL / HOTL / HIC — Human Oversight Spectrum

The three patterns for inserting humans into agent workflows — the ultimate safety net for stochasticity. The agent escalates here when confidence is low or a guardrail trips.

## The spectrum
| Pattern | How it works | Example |
|---|---|---|
| **Human-in-the-Loop (HITL) 🔄** | Agent *cannot proceed* without explicit human approval | Drafts a €10k wire; a human must click Approve |
| **Human-on-the-Loop (HOTL) 🔍** | Agent acts autonomously; human monitors & can interrupt | Auto-processes small refunds; manager can hit Cancel |
| **Human-in-Command (HIC) 🎛️** | Human runs the process, AI is a sub-task tool | Human handles a dispute, asks AI to summarize history |

## Routing by risk
High-value / high-risk → HITL (e.g. >$100k transfer); low-value / high-volume → HOTL (e.g. <$10 refund). The control plane packages context into a clean ticket for the human, then **resumes** the agent on response — which requires durable, resumable run-state ([[state-graph]], [[open-questions]] #3).

## Role in the control plane
HITL approval is part of the [[guardrails]] / admission layer ([[architecture]]) and one terminal branch of the [[self-correction-loop]] and [[reconciliation-loop]] on mid-run failure ([[open-questions]] #1).

## Appears in
- [[understanding-ai-agents-and-workflows]]
- [[guardrails]] · [[eval-harness]] · [[self-correction-loop]] · [[reconciliation-loop]] · [[state-graph]]
- [[architecture]]
