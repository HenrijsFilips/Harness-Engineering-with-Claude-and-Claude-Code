---
description: "Run the codified PR review checklist against the current branch or a named PR ref."
argument-hint: "[pr-ref]"
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git show:*)
  - Bash(git status:*)
---
# /review — PR review command

Run this command to perform a structured code review of the current branch
or a named PR reference.

## What you must report

- Correctness bugs: logic errors that change observable behaviour.
- Security issues: SQL injection, XSS, missing auth checks, exposed secrets.
- Contract violations: broken TypeScript types, missing Zod validation, raw SQL in handlers.
- Accessibility regressions: interactive elements without accessible names.
- Test coverage gaps: changed branches with no corresponding test.

## What to skip

- Style and formatting that `eslint` or `prettier` would auto-fix.
- Subjective naming preferences when the current name is unambiguous.
- Performance micro-optimisations with no measured impact.
- Boilerplate that is consistent with the existing codebase pattern.

## Interview pattern

Before writing a finding, ask: "Am I sure this is a bug and not an intentional design
choice?" If not sure, state the assumption in the finding.

### How to check

1. Read the changed files from `git diff` output.
2. For each modified function, trace the call path and check inputs against the schema and types.
3. Look for missing error branches: does every `async` function have a `try/catch` or `.catch()`?
4. Verify that every new API route is covered by a Zod schema in `src/api/_schemas/`.

## Interacting vs independent issues

**Interacting issues** share a root cause or must be fixed together — bundle them into a
single message so the author can address them in one go without blocking on the full set.

**Independent issues** can be fixed one at a time — report them sequentially so the author
can merge partial fixes separately.

## Examples

### Input

```
$ /review main..feature/add-refund-endpoint
```

### Output

```
Finding 1 (critical): src/api/orders/refund.ts:42 — The amount field from req.body is
used directly without schema validation. If validation fails upstream this silently
passes undefined to the database query.

Finding 2 (minor): src/components/Cart/Cart.tsx:88 — The new Remove item button has no
aria-label; screen readers will read the icon glyph name.
```

### Input

```
$ /review (current branch, no PR ref)
```

### Output

```
No findings. All changed paths pass schema validation, type checks, and test coverage criteria.
```
