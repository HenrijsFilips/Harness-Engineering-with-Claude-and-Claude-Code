---
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
---
# Test file conventions

Apply these rules when editing any `.test.tsx` or `.test.ts` file.

## Describe/it structure

Group related cases under a `describe` block named after the unit under test.
Use `it('should <verb> <condition>')` phrasing for test names.
One assertion per `it` block where possible; more for closely related state checks.

## No shared mutable state

Each test must be independent.
Use `beforeEach` to reset state and `afterEach` to clear mocks via `vi.clearAllMocks()`.
Never assign test results to a `let` defined outside the test; use `const` inside the test.

## Async tests

Always `await` async assertions; never return a promise without awaiting.
Use `waitFor(() => expect(...).toXxx())` to handle React state updates.
Set explicit timeouts when testing debounced or throttled behaviour.

## Factory helpers

Build test objects with factory functions from `tests/helpers/` rather than inline literals.
Factories accept optional overrides: `makeOrder({ status: 'cancelled' })`.
Never duplicate fixture data between test files; extract to a shared factory.

## Snapshot discipline

Prefer `toMatchInlineSnapshot` for outputs under 20 lines.
Regenerate snapshots intentionally with `--updateSnapshot`;
never commit auto-updated snapshots without reviewing the diff.
