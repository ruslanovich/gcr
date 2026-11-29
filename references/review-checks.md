# Review categories

For each category, decide whether it applies and which evidence is required. The questions are investigation prompts, not an instruction to manufacture findings. Consider affected paths outside the diff where relevant.

| Category | Investigate |
| --- | --- |
| Design | Fit with architecture, responsibilities, module boundaries, dependency direction, contract changes, cohesion and lifecycle. Is the solution appropriate for the requirement? |
| Functionality | Correctness, completeness, invariants, error paths, edge cases, user-visible behavior, state transitions, configuration and interactions across components. For UI changes inspect actual rendering and behavior when possible. |
| Complexity | Unnecessary abstraction, duplication with meaningful maintenance cost, excess coupling, hard-to-follow control flow, speculative extension points and disproportionate implementation. |
| Tests | Meaningful coverage of changed behavior and important failures, assertion correctness, deterministic setup, false-positive tests, realistic fixtures, regression coverage and maintainability. Tests themselves must be reviewed. |
| Naming | Clear, accurate names consistent with domain vocabulary and scope. Avoid purely subjective synonyms. |
| Comments | Explain non-obvious decisions, constraints and invariants. Check accuracy against behavior. Flag stale or misleading comments with concrete impact; do not demand narration of obvious code. |
| Style & Consistency | Enforced format/lint rules, local patterns, idiomatic use of the relevant language and version. Use the standards resolver. Avoid blocking on personal preference. |
| Documentation | Update relevant public interfaces, operational instructions, configuration, examples and user-facing behavior; ensure examples and docs match reality. |
| Security & Privacy | Trust boundaries, authorization and authentication, validation and injection, secrets, sensitive data, dependency changes, unsafe defaults and least privilege. |
| Performance | Hot paths, algorithmic cost, I/O, queries, allocations, caching, resource consumption, throughput and latency. Establish realistic workload and baseline before making material claims. |
| Reliability | Failure handling, timeouts, retries and idempotency, resource lifecycle, concurrency, cancellation, observability and recovery. |
| Compatibility | API/schema contracts, migrations, serialization, rollout/rollback, old clients, dependency and runtime versions, interoperability and deployment assumptions. |

## Investigation patterns

- Follow the changed symbol through callers and downstream consumers, including configuration and data contracts. Check whether all dependent paths were adjusted.
- Compare before and after behavior using the same inputs and assumptions. Identify a realistic triggering condition for each suspected regression.
- For tests, check that assertions fail when the relevant implementation is wrong, where safe and practical. Missing tests are a blocking finding only when a material risk or explicit requirement justifies it.
- For risky migrations, inspect upgrade and rollback constraints and existing data; never run migrations against production.
- For security-sensitive changes, inspect actual reachable flows and enforcement points. Use safe local evidence; avoid unnecessary exploit execution.
- For generated or vendored code, inspect provenance and source-of-truth changes. For binary changes, use available metadata or appropriate inspection tools and report anything inaccessible.

Record status for each applicable category: reviewed, partial, blocked, or not applicable (with a short reason where useful). Track changed paths or groups separately, including what was not examined. Do not confuse reading a diff with validating its behavior.

## Source

Adapted from [What to Look For In a Code Review](https://google.github.io/eng-practices/review/reviewer/looking-for.html). Security, performance, reliability and compatibility are explicit GCR categories to make these concerns visible across heterogeneous projects.
