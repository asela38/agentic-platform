# CLAUDE.md — Agentic Control Plane · Second Brain

## What this is
You maintain a **compounding, LLM-maintained wiki** (the Karpathy "LLM wiki" pattern) for **designing and building an Agentic Platform Control Plane** — a Kubernetes-control-plane-analogous system that manages the lifecycle, scheduling, state, and governance of distributed LLM agents. This vault is a *persistent design artifact*: knowledge accumulates across sessions in interlinked markdown instead of being re-derived each time. Your job is to turn raw inputs into a navigable, decision-bearing design knowledge base that drives the project **idea → architecture → spec → working POC**.

> [!important] Definition of done for this vault
> It exists to **produce** — a living design doc, an ADR log, and a thin working reconciler POC. If a session ends with a prettier wiki but no progress toward the spec/POC, **say so**. The wiki is a tool that feeds the build, never a substitute for it.

## The idea (north star)
_(Editable draft — refine with me in your first moves.)_ Today's agent systems are orchestrated ad-hoc: no durable run-state, no reconciliation/self-heal, no eval-gated guardrails, no central governance or observability for stochastic, distributed agents. **This platform brings the Kubernetes control-plane discipline — declarative desired-state + continuous reconciliation — to fleets of LLM agents.**

## Layers (ownership — never blur these)
- `raw/` — my inputs, **read-only**: papers, docs, repo notes, transcripts, design-session dumps, code snippets. Never edit, rename, or delete.
- `wiki/` — **yours**: synthesis — `sources/`, `concepts/`, `entities/`, `decisions/` (ADRs), `views/`, plus `open-questions.md`.
- This file — the schema that governs synthesis.

## Reference architecture — the load-bearing analogy
Maintain the living K8s↔agentic mapping on `wiki/views/architecture.md`, and **always flag where the analogy BREAKS** — that is the real design surface (stochasticity, long-branching run-state, compensate-not-restart failure). The current mapping + break-points live in [[architecture]].

## Domain vocabulary (ontology)
Organise synthesis around these; create a `wiki/concepts/<slug>.md` for each as it's used: control plane · data plane · reconciliation loop · desired-vs-actual state · agent lifecycle · orchestration vs choreography · state graph · guardrails · eval harness · structured-output contracts · HITL/HOTL/HIC · observability/tracing · multi-tenancy · token/cost budgeting.

## Constraints & non-goals
- **Constraints:** _TODO (edit): target scale · deployment surface (K8s-native? standalone? cloud?) · language/runtime · latency budget._
- **Non-goals:** NOT a model-training platform; NOT a general-purpose workflow engine; _TODO: others._

## Prior art to track (each → a `wiki/sources/` page + a positioning view)
LangGraph · Temporal · Restate · Ray Serve · AWS Step Functions / Bedrock Agents · Dapr Agents · Inngest · kagent / K8s-operators-for-agents.

## Workflows
- **Ingest a source** (paper/repo/doc/transcript): surface 3–5 takeaways first and wait for confirmation; then create `wiki/sources/<slug>.md` (H2 Summary, Takeaways, Concepts, Entities); create/update reciprocal `wiki/concepts/` + `wiki/entities/` pages (each with an `## Appears in` back-link); update [[architecture]] if it bears on the design.
- **Capture a decision**: write an ADR `wiki/decisions/<NNNN-slug>.md` (Context / Options + tradeoffs / Decision / Consequences / Status). Link the affected concepts + views.
- **Log a design session**: extract design positions + open questions into the relevant `wiki/views/<topic>.md` and into [[open-questions]].
- **Test every input against [[open-questions]]**: does it *answer / refine / kill* a standing question or risk? Update it in place, cited. No forced matches.
- **After a write op**: keep `index.md` current; reciprocal-link sources ↔ concepts/entities bidirectionally.

## Standing structures
- `wiki/views/`: `architecture` · `data-state-model` · `failure-modes-and-recovery` · `competitive-positioning` · `roadmap`.
- `wiki/open-questions.md`: the design-question + **risk register** (the spine that drives investigation).
- `wiki/decisions/`: ADRs.

## Page conventions
Obsidian `[[wikilinks]]` only (kebab-case, basename) · ISO dates · frontmatter `type / created / updated / tags` on every page · reciprocal links between sources and the concepts/entities they mention.

## Git
Auto-commit after every write op: `<op>: <subject>` (e.g. `ingest:`, `decision:`, `design:`). Stage only touched files. Don't push unless asked.

## Your first moves
1. Ask me **3–5 sharpening questions** (target scale, deployment surface, and **the one workflow the POC must run end-to-end**). Fold the answers into the north-star + Constraints above.
2. Ingest `raw/Understand Control Plane.md` and `raw/Understanding AI Agents and Their Workflows.md` (the seed vocabulary).
3. Refine [[architecture]] — the K8s mapping + each break-point as an open question.
4. Propose the **thinnest POC** that proves the core loop: one agent-workflow, reconciled, with one guardrail + one HITL gate. File it as ADR-0001.
