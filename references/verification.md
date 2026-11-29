# Evidence-based verification

## Candidate lifecycle

For every candidate finding:

1. State the suspected defect, affected behavior, realistic trigger and consequence. Identify the applicable requirement or invariant.
2. Locate the change responsible. Trace relevant data/control flow, dependencies, callers and safeguards. Compare with the base when available.
3. Seek the strongest plausible counterargument: intentional trade-off, alternate caller contract, existing validation, framework guarantee, unreachable condition, configuration or baseline behavior. Inspect evidence rather than assuming the author is wrong.
4. Select proportionate verification: direct source reasoning, authoritative contract, targeted static analysis, existing test, isolated reproduction or benchmark. Use independent agent review if available and useful, but verify its claims.
5. Classify: confirmed, refuted, or unresolved. Keep confirmed findings only; discard refuted and weak speculative candidates. Retain material unresolved risks separately with the missing evidence and a feasible next check.

A confirmed finding requires concrete evidence establishing its causal chain and credible impact. Direct static reasoning may suffice; empirical reproduction is preferable where uncertainty is material. Do not equate a hypothesis, a generic best practice, a failed test of unknown origin or a model's confidence with confirmation.

## Running checks

Use project-provided verification procedures where available. Inspect commands, hooks and test setup before executing. Prefer targeted, read-only or isolated checks; use temporary artifacts outside the reviewed tree when needed. Respect permissions, time and resource limits. Never run destructive commands, write to production, expose secrets or bypass isolation. If a safe check is unavailable, record why and use other evidence.

When a check fails, inspect the failure and attribute it to the candidate only if supported. Compare with baseline using an isolated worktree or equivalent when possible, without mutating the user's checkout. Distinguish environmental, baseline and introduced failures. A passing check is evidence for the exercised behavior only.

For performance claims, establish workload, relevant configuration and measurement or an explicit complexity argument. For concurrency claims, trace scheduling assumptions and demonstrate a plausible interleaving. For missing tests, identify the unverified material behavior.

## Resolving disagreements autonomously

Use explicit requirements and applicable constraints first, followed by verified behavior, contracts, architecture and relevant engineering evidence. Requirements define intent; observed behavior establishes what occurs. Do not confuse the two. For equivalent valid options, keep the author choice. If intent is genuinely ambiguous, explore plausible interpretations and their consequences.

If a candidate is unresolved and material to readiness, report the risk and use INCONCLUSIVE unless a separate confirmed blocker already warrants CHANGES REQUIRED. Ordinary uncertainty or optional improvement does not by itself block approval. Do not require the user to mediate or manufacture certainty.

## Re-review

Match prior findings by root cause and location, then verify against the current snapshot. Mark fixed, still open, no longer applicable, or unresolved with evidence. Inspect newly modified paths and downstream regressions. If an authorized repair cycle reaches its limit, stop and report the remaining findings.

## Sources

Inspired by Google's [Handling Pushback](https://google.github.io/eng-practices/review/reviewer/pushback.html) and [How to Write Code Review Comments](https://google.github.io/eng-practices/review/reviewer/comments.html). The verification lifecycle and autonomous uncertainty handling are GCR adaptations.
