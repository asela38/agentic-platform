---
type: source
paper: true
arxiv: "2307.07924"
authors: "Qian, Liu, Liu, Chen, Dang, ... Sun"
year: 2023
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, multi-agent, chat-chain, software-dev]
---

# Source — ChatDev: Communicative Agents for Software Development

> `raw/papers/multi-agent/2307.07924-chatdev.pdf` · [arXiv:2307.07924](https://arxiv.org/abs/2307.07924) · source paper for entity [[chatdev]]

## Summary
A chat-powered software-dev framework where role-specialized agents (CEO, CTO, programmer, reviewer, tester) collaborate across **design → coding → testing** to turn a one-line requirement into a runnable program. The lifecycle is a **chat chain**: phases → subtasks → each subtask a two-agent (instructor↔assistant) dialogue whose extracted solution bridges to the next. **Communicative dehallucination** — a deliberate role-reversal where the assistant asks for a concrete missing detail *before committing* — combats coding hallucinations. Beats GPT-Engineer and MetaGPT on completeness/executability/quality at ~148s, ~23k tokens per artifact.

## Takeaways
1. **Chat chain** = a sequential/layered [[communication-topology|topology]] of dual-agent nodes; deliberately avoids complex topologies for simpler consensus.
2. **Solution-only long-term memory** — only each phase's *extracted solution* (not the full transcript) passes forward → bounds context growth ([[virtual-context-management]]).
3. **Communicative dehallucination** = an inter-agent **request-clarification-before-commit** guardrail at high-risk stages ([[self-correction-loop]], [[cascading-hallucination]]).
4. **Termination**: ≤2 unchanged code modifications or ≤10 rounds — built-in convergence criteria.

## Concepts
[[communication-topology]] · [[agent-coordination]] · [[agent-profile]] · [[self-correction-loop]] · [[cascading-hallucination]] · [[structured-output-contracts]] · [[agent-memory]] · [[multi-agent-communication]]

## Entities
[[chatdev]] · [[metagpt]] · [[camel]] · [[agent-benchmarks]]

## Tested against open questions
- **#2** *Strong (orchestration)* — a fixed, declarative, sequential pipeline with predetermined phases/roles; no emergent choreography. Prior art for a phased declarative domain workflow.
- **#1** *In-loop guardrail* — communicative dehallucination interrupts the forward flow to solicit a missing fact before committing; termination caps stop run-away.
- **#5** *Thin* — a small fixed chain of dual-agent dialogues with `<SOLUTION>` extraction is cheaply replicable.
- **#4** *Cost envelope* — ~23k tokens / ~148s per artifact.

## Notable for control-plane design
**Chat chain = a declarative phased workflow** where only typed "solutions" propagate between stages (bounded-context handoff ≈ [[config-propagation]] between reconcilers). **Communicative dehallucination = an inter-agent guardrail** (request-clarification-before-commit) pairing with a `<SOLUTION>` contract. **Solution-only handoff** is a concrete answer to context blowup. ChatDev (chat choreography) vs [[metagpt|MetaGPT]] (static SOP orchestration) frames the **static-instructions vs communicative-refinement** design axis.
