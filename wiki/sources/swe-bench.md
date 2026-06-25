---
type: source
paper: true
arxiv: "2310.06770"
authors: "Jimenez, Yang, Wettig, Yao, Pei, Press, Narasimhan (Princeton)"
year: 2024
created: 2026-06-25
updated: 2026-06-25
tags: [source, paper, evaluation, execution-based, benchmark]
---

# Source — SWE-bench: Can LMs Resolve Real-World GitHub Issues?

> `raw/papers/evaluation/2310.06770-swe-bench.pdf` · [arXiv:2310.06770](https://arxiv.org/abs/2310.06770) · ICLR 2024 · in [[agent-benchmarks]]

## Summary
2,294 SE task instances from **real GitHub issues + their merged PRs** across 12 Python repos. The model gets an issue + a full repo snapshot and must produce a patch. Correctness is **execution-based**: apply the patch and run the repo's own tests — resolved only if **FAIL_TO_PASS** tests now pass (issue fixed) **AND PASS_TO_PASS** tests still pass (no regression). Deliberately hard (repo-scale context ~438K lines; patches edit ~1.7 files); solve rates are very low (best ~3.79%), so it's a far-from-saturated frontier benchmark.

## Takeaways
1. **Execution/test-grounded verification** — reward = objective program behavior in a real environment, not textual similarity → the canonical way to verify stochastic code-producing agents.
2. **PASS_TO_PASS = a regression guardrail**: re-verify invariants that already held before accepting a state-mutating change (median 51 guard tests).
3. Difficulty = **repo-scale context exceeding the window** → models must retrieve/localize the small edit region.
4. Continually updatable from new post-cutoff issues → **contamination-resistant**.

## Concepts
[[eval-harness]] · [[agents-environment-interface]] · [[agent-observability]] · [[structured-output-contracts]] · [[grounding-vs-hallucination]] · [[guardrails]]

## Entities
[[agent-benchmarks]]

## Tested against open questions
- **#1** *Strong (verification gate)* — "don't trust the agent's claim of success; run tests." FAIL_TO_PASS / PASS_TO_PASS = *did it do the job* / *did it break anything* — maps onto a [[desired-vs-actual-state]] reconciliation check.
- **#3** *Adjacent* — reproducible sandboxed environments (pinned commit, deterministic install) = a **replayable verification unit**; no agent-side durable run-state.
- **#5** *Hard bar* — thinnest credible POC for a code-acting plane: agent emits patch → apply in sandbox → run a defined test set → gate on result. Sub-2% solve rates → **verification-first, autonomy-later**.
- **#4** *Light* — execution-grounded eval has real infra cost (motivated SWE-bench Lite).

## Notable for control-plane design
**Execution/test-grounded verification is the strongest eval signal** and should be a first-class control-plane primitive: a defined test/check suite is the **acceptance gate** before promoting any agent change. The PASS_TO_PASS regression guard generalizes beyond code to any state-mutating action. **Provision per-task isolated, reproducible environments** (snapshot + test suite = a replayable verification unit).
