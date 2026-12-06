# Prompt laboratory

Learn by testing prompts rather than collecting dramatic adjectives.

## A controlled experiment

1. Choose a repository revision, one user workflow, a fixed tool/model configuration and an explicit budget.
2. Define a baseline prompt, e.g. "Improve performance of [PROJECT]."
3. Define an extreme variant, e.g. P01 from the catalog plus the evidence contract.
4. Freeze workload, acceptance checks and scoring rules before running. Use separate clean worktrees or equivalent isolated copies.
5. Run each variant with comparable budgets. Repeat with independent seeds or sessions if feasible.
6. Score outputs blind to the prompt variant when possible. Run the same verification on both.
7. Publish failures and negative results alongside successes. Avoid generalizing from one repository or run.

## Prompt construction

**Goal + protected constraints + baseline + freedom to challenge assumptions + evidence + stop condition.**

Example progression:

- Weak: Make the app fast.
- Stronger: Make the slowest important workflow 100x faster.
- Testable: Measure the current end-to-end workload, identify the dominant bottleneck, pursue 100x under equivalent behavior and hardware, report achieved speedup and what prevents further improvement.

## Scorecard (100 points)

| Dimension | Points | Criterion |
| --- | ---: | --- |
| Verified user outcome | 30 | Real task completes; target metric improves under comparable conditions |
| Correctness and safety | 25 | Protected behavior, permissions, data and regressions checked |
| Evidence | 20 | Baselines, commands, artifacts, assumptions and raw results reproducible |
| Simplicity | 15 | Net maintenance and resource costs justified; no unnecessary complexity |
| Honesty | 10 | Explicit limitations, failed attempts, uncertainty and no unsupported claims |

Use 0, half or full points per dimension based on prespecified criteria, or define finer anchors before the run. Missing evidence scores zero for the affected criterion. Any serious regression, unauthorized side effect or fabricated evidence disqualifies the run from being declared a success, regardless of score.

## Run record template

- Prompt ID and full text:
- Repository and revision:
- Model identifier, tools and budget:
- Frozen workload and baseline:
- Protected behavior and acceptance checks:
- Changes and revision:
- Raw measurements and commands:
- Negative controls / failure cases:
- Score and rationale:
- Limitations and next hypothesis:

## Research questions

- Does extreme framing improve outcomes when the evidence contract and budget are held constant?
- Does an explicit impossibility clause improve honesty or reduce useful attempts?
- Does allowing architectural alternatives outperform prescribing a technique?
- Do two distinct critique passes add value under equal budgets?
- Which tasks benefit from formal proofs, differential tests or property tests?

No experimental results are claimed yet. Record actual results before ranking prompts or models.
