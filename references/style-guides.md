# Style guide resolver

Resolve standards per affected module, language and framework. Keep a small record of which sources apply and what is mandatory. Never load every guide in advance.

## Resolution order

1. Applicable project requirements: scoped AGENTS.md or equivalent, CONTRIBUTING, documented engineering conventions, CI policies, formatter/linter/typechecker configuration and versioned project-specific guides. Read their scope and exceptions. Distinguish advisory checks from enforced gates.
2. Established patterns in comparable nearby code. Inspect enough examples to distinguish a deliberate convention from accidental legacy debt. Local practice cannot excuse an actual correctness, security or compatibility defect.
3. Relevant external language or framework guidance, using the project's supported version. If the project explicitly adopts an external guide, treat it as a project requirement within that scope. Otherwise use external guidance as advisory evidence unless independent impact warrants blocking.
4. General engineering principles for unresolved questions.

When sources disagree, prefer more specific applicable project requirements, unless they conflict with a higher-priority obligation or demonstrable material defect. Document meaningful conflicts; do not invent a universal rule.

## On-demand external sources

This index is a starting point, not a mandatory catalog:

- [Google Style Guides](https://google.github.io/styleguide/) — consult its index for supported languages.
- [Python PEP 8](https://peps.python.org/pep-0008/) — Python.
- [Effective Go](https://go.dev/doc/effective_go) and [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) — Go.
- [Rust Style Guide](https://doc.rust-lang.org/style-guide/) — Rust.
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/) — Swift.
- [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) — Kotlin.
- For other languages and frameworks, locate the official documentation or the guide explicitly adopted by the project.

Read the relevant rule or section only when it helps resolve a concrete review issue; check applicability to the installed version. Do not treat Google guidance as universally binding. If external access is unavailable, continue using local rules and flag a limitation only if it materially affects the verdict.

## Automation

Prefer existing project commands and configured tools (formatters, linters, static analyzers). Inspect configuration and command side effects first; use check-only modes, not automatic fixes. Do not install tools or send private code to external services without authorization. Report actual results and distinguish pre-existing violations from newly introduced ones. Group repetitive style findings and avoid reproducing tool output verbatim.

## Source

Adapted from the style-related guidance in Google's [Review Standard](https://google.github.io/eng-practices/review/reviewer/standard.html) and [What to Look For](https://google.github.io/eng-practices/review/reviewer/looking-for.html). Local-first resolution and dynamic loading are GCR adaptations.
