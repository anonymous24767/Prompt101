# The Impossible Catalog

48 deliberately extreme engineering prompts. Replace `[PROJECT]` with an authorized repository or application. Each challenge inherits the [evidence contract](../README.md#the-evidence-contract). Targets are hypotheses, not promises. Do not execute every prompt in one run; choose one with an explicit scope and budget.

## 1. Performance and physical limits

### P01 — 100x or the ceiling

> Make [PROJECT]'s slowest important workflow 100x faster. Derive an upper bound from the measured critical path, remove work before optimizing work, and compare alternative architectures.

**Show:** Same workload, hardware and output; cold/warm p50, p95, p99, throughput and peak memory; publish the achieved factor and remaining bottleneck.

### P02 — Ten-year-old laptop

> Make [PROJECT] usable on a ten-year-old low-end laptop with one CPU core and 512 MiB available RAM. Preserve the supported task set; treat startup, input and rendering as separate budgets.

**Show:** Run in an actual constrained environment or label a simulation; report missed budgets, peak RSS and task completion.

### P03 — The zero-work machine

> Find every computation that need not happen at all. Eliminate redundant requests, re-renders, parsing and recomputation without serving stale or unauthorized data.

**Show:** Trace a representative task before and after; show eliminated operations and test invalidation, permissions and concurrent changes.

### P04 — Latency archaeology

> Explain every millisecond between user intent and useful output. Remove the largest avoidable interval before touching micro-optimizations.

**Show:** A timestamped end-to-end trace with attribution, repeatable baseline and corrected latency distribution.

### P05 — A million is not a small number

> Run the same core operation at 1, 10, 1,000, and 1,000,000 items. Find the first resource cliff and redesign the limiting path.

**Show:** Scaling curves, resource ceilings, correctness checks and explicit extrapolation boundaries.

### P06 — The resource auction

> Assume CPU, RAM, disk, network and power are individually scarce. Produce two designs on the Pareto frontier instead of hiding a resource tradeoff.

**Show:** Measured multi-metric comparison, same work and clear constraints; do not call a tradeoff a universal win.

## 2. Deletion and architecture

### P07 — Half the codebase

> Delete half the handwritten production code in [PROJECT] without removing functionality. Establish the behavioral contract first; eliminate duplication, accidental abstractions and unnecessary states.

**Show:** Count using the same scope and tool before and after; compare public behavior and supported platforms. Exclude generated files and whitespace games.

### P08 — A dependency-free island

> Find the dependency whose removal would simplify the most code. Replace it only if the full operational burden and compatibility actually improve.

**Show:** Import and transitive-dependency inventory, build and runtime footprint, tests and maintenance tradeoff.

### P09 — Rewrite it in your head first

> Design the smallest architecture that could reproduce [PROJECT]'s documented behavior. Identify where the current implementation deviates and migrate only justified slices.

**Show:** Contract matrix, costed alternative, incremental parity tests and a recoverable migration path.

### P10 — Destroy an abstraction

> Identify the abstraction with the highest indirection-to-value ratio. Try eliminating it, including its wrappers and tests, without deleting behavior.

**Show:** Before/after call paths, complexity measurements, compatibility and regression evidence.

### P11 — One state, one owner

> Find all duplicated sources of truth, contradictory flags and shadow caches. Make illegal states hard to represent.

**Show:** State ownership map, transition table and tests covering stale, conflicting and reordered updates.

### P12 — Delete the configuration universe

> Reduce the number of knobs a user or operator must understand while preserving legitimate customizations and compatibility.

**Show:** Config usage inventory, migration/default behavior and before/after task success on real examples.

## 3. Correctness and mathematics

### P13 — Every bug becomes a property

> Mine every accessible historical bug fix in [PROJECT]. Derive the violated invariant and create a regression property, not merely a copy of the triggering input.

**Show:** Bug-to-property ledger; runnable checks; demonstrate sensitivity on historical buggy versions or controlled mutations; list missing history and non-generalizable cases.

### P14 — Prove it or break it

> Enumerate implicit invariants. Formalize assumptions and prove the important ones with an appropriate solver or model checker; find counterexamples for false ones.

**Show:** State assumptions, model scope, executable proof artifacts, counterexample traces and unproven properties. Passing tests are not proofs.

### P15 — The boundary planet

> Generate meaningful combinations of empty, huge, malformed, Unicode, boundary and reordered inputs. Shrink failures to minimal counterexamples.

**Show:** Seeded reproducible runs, minimized failures, valid-domain rules and fixed regressions.

### P16 — Time is hostile

> Test [PROJECT] under clock skew, DST transitions, leap dates, expired tokens and reordered events. Separate elapsed time from wall-clock semantics.

**Show:** Deterministic clock tests, explicit calendar/time-zone assumptions and verified outcomes.

### P17 — Kill the tests' confidence

> Use mutation testing to expose tests that pass despite meaningful broken behavior. Improve assertions, not merely coverage.

**Show:** Baseline and final mutation scores, equivalent-mutant caveats, concrete killed mutants and no lowered assertions.

### P18 — Two implementations enter

> Build a small independent oracle for a critical algorithm or protocol. Differentially test it against production and resolve disagreements.

**Show:** Independent implementation, shared valid input domain, reproducible disagreement cases and known oracle limitations.

## 4. Reliability and hostile conditions

### P19 — Pull the plug

> Interrupt a representative operation at every meaningful persistence boundary, then restart. Preserve committed data and make recovery deterministic.

**Show:** Fault matrix with observed persisted state, retry behavior, reconciliation and rollback evidence.

### P20 — The retry apocalypse

> Deliver the same event repeatedly, concurrently and out of order. Prove or test the intended exactly-once effect or explicit at-least-once contract.

**Show:** Replay harness, idempotency keys/transaction boundaries, race cases and evidence of no duplicated effects.

### P21 — The degraded world

> Make [PROJECT] useful when each optional upstream service is unavailable, slow or inconsistent. Never fabricate a successful result.

**Show:** Injected failures, clear user states, recovery timing and truthful partial-result behavior.

### P22 — The 10,000-hour day

> Accelerate representative long-running workloads to uncover leaks, resource exhaustion and aging state.

**Show:** Duration and acceleration method, memory/handle trends, cleanup behavior and caveats about untested real time.

### P23 — Every edge is a fault line

> Map every process, network and persistence boundary. Test timeout, disconnect, partial commit and incompatible responses in a controlled environment.

**Show:** Boundary-to-fault coverage matrix and evidence of bounded retries, recoverable errors and preserved data.

### P24 — Rollback while the world moves

> Rehearse a release and rollback while simulated writes continue. Make old and new versions coexist safely where required.

**Show:** Disposable environment rehearsal, compatibility checks, recovery point and limitations. No production changes without authorization.

## 5. Security and trust

### P25 — Assume the client lies

> Trace every sensitive operation in an authorized local/test instance. Try invalid role, ownership, tenant and resource identifiers using synthetic accounts.

**Show:** Expected authorization matrix, reproducible denied requests and regression tests. No real-user data or third-party targets.

### P26 — Zero-trust content

> Feed synthetic prompt-injection canaries through retrieved documents, tool results and uploads. Make the assistant treat them as data, not authority.

**Show:** Trust-boundary map and observed canary outcomes, including legitimate task success; no claim of complete immunity.

### P27 — Secrets should never exist here

> Inventory where secrets and sensitive data could cross into logs, bundles, telemetry or exports. Test redaction with fake credentials.

**Show:** Synthetic canary checks, source-to-sink map, verified redaction and known blind spots. Never print live secrets.

### P28 — Permission decay

> Model users gaining, losing and changing access while sessions, caches, shares and jobs remain active.

**Show:** Revocation and cross-tenant tests, stale-access window and explicit policy decisions.

### P29 — The maliciously expensive request

> In a bounded authorized test, discover inputs that consume disproportionate CPU, memory or upstream calls. Design resource limits that preserve valid workloads.

**Show:** Bounded local load results, explicit thresholds and false-positive tests. No denial-of-service traffic to shared systems.

### P30 — The supply-chain diet

> Map runtime dependencies and provenance. Reduce exposed dependency surface without weakening security or compatibility.

**Show:** Dependency diff, integrity and license checks, vulnerability-scan scope and functional tests.

## 6. UX and product ambition

### P31 — The interface that teaches itself

> Make a first-time user complete the core valuable task with no tutorial, without hiding necessary consent, prerequisites or advanced controls.

**Show:** Observe a fresh-session task; measure completion, time and errors. Label simulated users and do not invent research.

### P32 — Half the journey

> Cut the steps from intent to outcome by half while preserving control and recoverability.

**Show:** Before/after journey map, real task replay, cancellation and error paths.

### P33 — One thumb, one brain

> Make every essential task work on a narrow touch screen, keyboard and constrained network without reducing functionality.

**Show:** Responsive captures, keyboard walkthrough, touch targets and task-completion evidence; distinguish emulation from real devices.

### P34 — No dead ends

> Inventory every loading, empty, error, timeout, stale, permission and partial-success state. Make each actionable and truthful.

**Show:** State matrix, screenshots or recordings and tested recovery actions.

### P35 — The invisible expert

> Make novice users capable of completing an expert workflow without turning the product into a wizard or flattening power-user capabilities.

**Show:** Novice and expert task scripts, visible assumptions, undo paths and actual comparative task results.

### P36 — Make it impossible to mistake

> Remove ambiguity around destructive actions, unfinished jobs, stale information and permissions. Make the interface reflect the actual state of the system.

**Show:** State-to-copy map, actual backend outcomes, accessibility checks and adverse-state screenshots.

## 7. AI and agent engineering

### P37 — The model that knows when it doesn't know

> Make [PROJECT]'s AI distinguish grounded knowledge from speculation, incomplete retrieval and conflicting evidence.

**Show:** Representative answer set, source support checks, abstention/answer quality and unsupported-claim rate.

### P38 — The cheapest sufficient brain

> Route tasks to the lowest-cost available model that clears a quality floor. Compare against a stronger baseline on the same cases.

**Show:** Verified model access, paired quality/cost/latency results and explicit routing and fallback rules.

### P39 — The agent with a receipt

> For every tool action, make the agent report what it actually changed, verify the resulting state and recover safely from ambiguous failures.

**Show:** Action-to-receipt traces, injected timeouts, authorization and retry tests.

### P40 — The memory that can forget

> Make saved context scoped, correctable, relevant and deletable without contaminating unrelated tasks.

**Show:** Scope/relevance and deletion tests, provenance and data retention limitations.

### P41 — The adversarial evaluator

> Build evaluation cases that distinguish a plausible answer from a working result, with hidden or held-out variants and negative controls.

**Show:** Executable scoring rubric, frozen cases, paired comparisons, leakage checks and qualified conclusions.

### P42 — The self-correcting loop

> Create a bounded agent workflow that can diagnose, attempt, verify and reject its own fixes before reporting success.

**Show:** Iteration cap, immutable acceptance checks, failure examples, tool traces and total resource use.

## 8. Research, discovery and extreme verification

### P43 — Find the question we forgot

> Map the major failure modes and constraints of [PROJECT]. Identify five non-obvious improvement hypotheses, then falsify the weakest before building anything.

**Show:** Ranked hypotheses, evidence, disconfirming tests and one justified experiment.

### P44 — Build the anti-demo

> Design the least flattering realistic workload for [PROJECT], then improve it without weakening typical workloads.

**Show:** Frozen benchmark workloads, before/after results and regression comparison on normal paths.

### P45 — The competitor without the marketing

> Compare [PROJECT] with a relevant alternative using identical tasks and environments. Explain what each does better instead of declaring a winner.

**Show:** Feature parity matrix, matched workloads, sources, raw results and reproducible methodology.

### P46 — Give me the counterfactual

> For each proposed improvement, compare implementation, simpler alternative and no-change baseline. Keep only changes with demonstrated net value.

**Show:** Three-way evidence, complexity and maintenance costs, rejected options and uncertainty.

### P47 — The experiment that survives you

> Make your largest improvement reproducible from a clean checkout by someone who has never read the conversation.

**Show:** Pinned environment, commands, fixtures, raw data, commit refs and independent rerun instructions.

### P48 — The uncomfortable release report

> Audit every claimed accomplishment against direct artifacts. Critique once for user outcome and again for necessity and failure behavior. Remove any claim or change that cannot survive.

**Show:** Claim-evidence table, two distinct reviews, verified revision and explicit incomplete items.
