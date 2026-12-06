# Prompt101

**Think impossibly. Engineer honestly.**

An experimental handbook for delusional prompting: ambitious instructions that push AI agents beyond routine implementation, with measurable evidence rather than theatrical confidence.

## Start here

- [The Impossible Catalog](prompts/impossible-catalog.md) — 48 prompts across eight disciplines.
- [Prompt laboratory](lab.md) — how to improve a prompt, run controlled comparisons and record results.

## The evidence contract

Append this contract to any prompt in the catalog:

> Work on the authorized scope of [PROJECT]. Record the baseline and acceptance criteria before editing. Preserve existing supported behavior, data, privacy, security and public contracts unless a change is explicitly authorized. Treat numerical targets as hypotheses, not guaranteed outcomes. Establish the time, cost and tool budget; do not invent access or run unbounded work. Prefer reversible changes. Use independent checks, comparable workloads and negative controls. Do not weaken tests, hide regressions, shift costs off the measured path or redefine success after the run. Distinguish proven, measured, inferred and untested claims. Report the actual result, reproducible commands, changed files, evidence, tradeoffs and remaining gaps. Do not publish, deploy or merge without authorization.

## Delusion levels

| Level | Challenge | Evidence |
| --- | --- | --- |
| D1 | Improve one bounded task | Before/after task replay |
| D2 | 2–10x target or major simplification | Frozen benchmark and regression checks |
| D3 | 100x target or architectural replacement | Comparable workloads, resource accounting and limits |
| D4 | Discover unknown invariants or prove properties | Explicit assumptions, executable proof or counterexample |
| D5 | Reimagine the product under extreme constraints | Competing designs, falsifiable experiments and independent review |

Higher levels do not imply better prompts. Use the smallest level that tests the hypothesis.

## Flagship challenge: The impossible quartet

Look for [PROJECT].

1. Make the slowest meaningful workflow 100x faster.
2. Delete half the handwritten production code without losing supported functionality.
3. Turn every accessible historical bug into a regression property where generalization is meaningful.
4. Find implicit invariants; formally prove the critical ones or produce counterexamples.

First freeze the baseline and establish a bounded budget. Run independent workstreams only when tools and scope permit. Protect the behavioral contract, then integrate compatible changes. Evaluate performance, code reduction, historical bug coverage and proof scope separately. Critique twice: user outcomes and failure behavior; then necessity and maintainability. If a target is unattainable, report what you achieved and the limiting evidence. Never claim that a test suite is a formal proof.

## Why this exists

Ordinary prompts prescribe a task. Extreme prompts expose the assumptions behind the task. The best ones give an agent permission to question the implementation, not permission to invent the result.

Status: initial experimental collection; effectiveness has not yet been benchmarked.
