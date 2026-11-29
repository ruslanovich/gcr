# gcr — Google-inspired Code Review

An Agent Skill for autonomous, evidence-based review of code changes, adapted from [Google's Code Review Guidelines](https://google.github.io/eng-practices/review/reviewer/).

GCR investigates the change and its surrounding system, resolves applicable project standards, evaluates engineering quality, verifies suspected defects, and produces an actionable verdict. It preserves reasonable author choices and avoids speculative findings and unnecessary refactoring.

## Installation

Install the repository as a directory named `gcr`. Keep `SKILL.md` and `references/` together.

### Codex (all projects)

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/ruslanovich/gcr.git ~/.agents/skills/gcr
```

### Claude Code (all projects)

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/ruslanovich/gcr.git ~/.claude/skills/gcr
```

For project-specific installation use `.agents/skills/gcr` or `.claude/skills/gcr` in the project root. Authenticate Git if the repository is private. Restart or refresh the agent session if needed. Update with `git pull` inside the installed directory.

## Usage

Codex: invoke `$gcr` or ask explicitly to use the gcr skill. Claude Code: invoke `/gcr` or ask explicitly to use it.

Examples:

- Review my current changes using gcr.
- Review the current branch against main using gcr.
- Review commit abc123 using gcr, focusing on security and compatibility.
- Re-review the fixes against the previous gcr report.

If no target is given, GCR reviews local changes if present; otherwise it attempts to infer an unambiguous branch comparison.

## Results

- **APPROVED** — adequate coverage and no confirmed blocking findings.
- **CHANGES REQUIRED** — confirmed blocking findings.
- **INCONCLUSIVE** — material evidence or coverage is missing, with no confirmed blocker.

Findings are classified as Critical, Major, Minor or Nit, with evidence, impact and acceptance criteria. Unresolved risks and pre-existing issues are separate from findings attributable to the change.

Review-only by default: no modification of reviewed code, external comments, PR approval or merge without separate authorization. No mandatory scripts, MCP servers, subagents or external style-guide downloads.

## Structure

- `SKILL.md`: workflow and mandatory rules.
- `references/review-standard.md`: decision principles.
- `references/review-checks.md`: review categories.
- `references/style-guides.md`: dynamic standards resolution.
- `references/verification.md`: evidence and autonomous dispute resolution.
- `references/report-format.md`: report and verdict contract.

Uses the [Agent Skills specification](https://agentskills.io/specification). Runtime behavior in Codex and Claude Code has not yet been empirically validated.

## Attribution

Adapted from Google's Engineering Practices documentation, specifically the [Code Reviewer's Guide](https://google.github.io/eng-practices/review/reviewer/), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Changes include autonomous context discovery, evidence verification, dynamic style selection, coverage accounting, and explicit verdicts. This is an independent adaptation and is not endorsed by Google. See [LICENSE](LICENSE).
