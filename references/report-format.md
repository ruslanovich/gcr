# Report contract

Use the user's language. Keep the report actionable and proportionate to the change. Lead with verdict and material findings, ordered by severity, then summarize evidence and coverage.

## Severity and blocking status

| Severity | Meaning | Default blocking |
| --- | --- | --- |
| Critical | Credible severe impact, e.g. major security exposure, loss of data, serious outage | Yes |
| Major | Material functional regression, violated requirement, significant engineering or operational risk | Yes |
| Minor | Limited-impact defect or maintainability issue | No |
| Nit | Optional small readability or style improvement | No |

Assign severity from actual impact and trigger, not category. Blocking status is a separate decision: an explicit mandatory project gate may make a confirmed Minor issue blocking. Explain exceptions; subjective preference never blocks. A serious but unverified risk is not a confirmed Critical finding.

## Finding format

For each confirmed finding:

- ID, severity, blocking/non-blocking, category, short title.
- Location: changed file and candidate line range, or the narrowest verifiable equivalent for deleted/non-text content. Link other relevant code if useful.
- Problem and trigger: what happens under which conditions.
- Impact: consequence and affected behavior.
- Evidence: source references, contract, baseline comparison, or actual verification result.
- Acceptance criterion: observable condition that a satisfactory fix must meet. Suggest a fix only if helpful.

Example (illustrative, not an actual finding):

**F1 — Major / blocking — Functionality: cancellation still charges the account**  
Location: billing/checkout.py:42-48  
Trigger and impact: a cancelled order proceeds to the charge call, creating an unwanted payment.  
Evidence: the new branch omits the cancellation guard; the caller accepts cancelled orders; the targeted test reproduces the call.  
Acceptance: cancelled orders never reach the charge call; a regression test exercises this path.

## Report template

- **Verdict**: APPROVED | CHANGES REQUIRED | INCONCLUSIVE, with concise rationale.
- **Scope and intent**: base/head or snapshot, change summary, requirements and assumptions material to the review.
- **Findings**: confirmed findings, blocking first. Explicitly state if none were confirmed.
- **Unresolved risks**: material hypotheses without enough evidence, why they matter, what verification is missing.
- **Pre-existing issues**: relevant baseline problems not caused or worsened by the change. Omit unrelated debt.
- **Verification and coverage**: changed path/group coverage, applicable category status, standards used, commands actually run and results; skipped or unavailable checks and material consequences. Summarize compactly; expand if the change is large.
- **Re-review status** (when applicable): prior findings and their current status.

Omit empty optional sections or state none. Do not duplicate findings in the summary. Do not claim successful execution or full coverage without evidence.

## Verdict algorithm

Apply in order:

1. **CHANGES REQUIRED** if at least one confirmed blocking finding exists. Disclose any material gaps too.
2. **INCONCLUSIVE** if no confirmed blocker exists but the scope, requirements, coverage or evidence is materially insufficient to establish readiness, or no meaningful change could be identified.
3. **APPROVED** otherwise: the reviewed change meets material requirements, has adequate risk-proportionate coverage and no confirmed blockers. Minor or Nit findings may remain. Explicitly disclose nonmaterial limitations.

These verdicts are review recommendations, not external approval or merge actions. Approval is bounded by the reviewed snapshot and evidence.

## Source

Adapted from Google's [How to Write Code Review Comments](https://google.github.io/eng-practices/review/reviewer/comments.html) and [Review Standard](https://google.github.io/eng-practices/review/reviewer/standard.html). Severity levels, evidence fields and verdicts are GCR conventions.
