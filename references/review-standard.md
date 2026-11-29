# Review standard

## Decision principles

The objective is the sustained engineering health of the system and fulfillment of the intended change. Compare candidate behavior and maintainability with the actual baseline. Review the change's design in the context of the existing system; a useful improvement may leave unrelated debt in place.

A change must satisfy applicable functional, security, privacy, reliability and compatibility requirements. Improvements elsewhere do not offset a material regression. Do not approve merely because a patch is net-positive if it introduces a blocking defect.

Prioritize facts and engineering evidence over taste. Accept the author's choice when alternatives are equivalently correct, understandable and maintainable. Prefer the simplest solution adequate for known requirements; speculative future needs are insufficient grounds to demand extra abstractions. Evaluate added complexity against concrete benefits.

For style, use the project's actual rules and established conventions. Distinguish hard requirements from suggestions. Do not invent policies or use external style conventions to override a valid local practice.

## Scope and proportionality

Assess the design early so major issues are not buried in line comments. Review all relevant changed code at a depth proportionate to consequences; high-risk changes warrant deeper investigation. Read generated output or lockfile changes enough to understand impact, then focus on the source of truth. Investigate existing issues when necessary to establish causality. Keep unrelated defects separate.

Focus on whether the change is ready, not whether it could be made ideal. Optional improvements should be concise and visibly non-blocking. Group repeated manifestations of the same root cause. Avoid demanding a particular fix when multiple solutions meet the same criterion.

## Independent decisions

For disputed interpretations, inspect requirements, contracts, history, callers, tests and relevant standards. Evidence of actual behavior has priority over assertions about behavior, while observed behavior alone does not establish desired behavior. Preserve genuine uncertainty if authoritative intent is missing.

Do not require an author or human expert to settle ordinary disagreement. Consult available artifacts and optional independent agents; escalate material unresolved uncertainty into the verdict rather than inventing a consensus.

## Sources

Adapted from Google Engineering Practices, [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html), [Navigating a CL](https://google.github.io/eng-practices/review/reviewer/navigate.html), and [Speed of Code Reviews](https://google.github.io/eng-practices/review/reviewer/speed.html). The scope, regression gate and autonomous decision procedures are GCR adaptations.
