---
name: deploy-check
description: "Read-only pre-deployment validation. Runs in a forked context so verbose output stays out of the main session."
context: fork
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git status:*)
  - Bash(git ls-files:*)
---
# /deploy-check — Pre-deployment validation skill

Run this skill before deploying to staging or production. It performs a
read-only audit of the branch and returns a pass/fail summary.

## Why fork?

This skill runs with `context: fork`, which executes it in a branching reality — an
isolated copy of the conversation state. All verbose file enumeration, diff reading,
and intermediate reasoning stays inside the fork and never enters the main session context.
Only the final pass/fail summary surfaces back to the main conversation or main session.

Without `context: fork`, a thorough pre-deploy audit would flood the main session context
window with low-value intermediate detail. The `context: fork` pattern mirrors the
Branching Reality design from Claude Code: forks let the model explore deeply without
committing that exploration to the shared context.

## Skill vs CLAUDE.md

Use a **skill** (like this one) for on-demand, task-specific work that runs forked and
returns a bounded result. Skills are the right choice when the task is bounded, produces
a summary, and would otherwise pollute the main session context.

Use **CLAUDE.md** for conventions that must be always-loaded and applied universally across
every session. CLAUDE.md entries should never be task-specific or on-demand.

For personal workflows that you don't want to share with the team, copy this skill to
`~/.claude/skills/deploy-check/SKILL.md` and modify it. Personal customization via
`~/.claude/skills/` is never committed to version control.

## Checks

### TypeScript compilation

Detect: run `tsc --noEmit` and inspect the exit code and stderr.
Pass: exit code 0 and no diagnostic lines in the output.
Fail: any TypeScript error; block the deploy and report the file, line, and message.

### Schema coverage

Detect: list every file under `src/api/` that reads `req.body`, then check whether the
corresponding schema exists in `src/api/_schemas/`.
Pass: every handler that reads `req.body` has a matching Zod schema imported and called.
Fail: any handler accesses `req.body` without schema validation; block and name the file.

### Test suite

Detect: run `vitest run` and capture the summary line.
Pass: all tests pass with no skipped tests that touch changed files.
Fail: any test failure or changed file with no coverage; block and report.

## Output format

Return a single-paragraph summary: **PASS** or **FAIL**, the check that failed (if any),
and the file and line. Do not include the full diff or file contents in the summary.
