# Testing Standards

Tests in this codebase use Vitest and React Testing Library.

## Co-location

- Tests are co-located with the source file: `Foo.tsx` has `Foo.test.tsx` beside it.
- API handler tests live beside the handler: `src/api/orders/handler.test.ts`.
- Shared test utilities live in `tests/helpers/`.

## React Testing Library

- Query by role and accessible name first: `getByRole('button', { name: /add to cart/i })`.
- Avoid `getByTestId`; it couples tests to implementation details.
- Use `userEvent` from `@testing-library/user-event` for interactions, not `fireEvent`.
- Wrap async updates in `waitFor`; never call `act` manually.

## Assertions

- Prefer `expect(element).toBeVisible()` over `toBeInTheDocument()`.
- Use `toMatchInlineSnapshot()` for small rendered outputs.

## Mocking

- Mock at the module boundary: `vi.mock('src/db/orders')` not individual function mocks.
- Never mock React hooks; test through the component's public interface.
- Reset all mocks in `afterEach`; never rely on mock state from a sibling test.

## Coverage

- Aim for 80% branch coverage per file.
- Write a test for every non-trivial conditional: null checks, error branches, loading states.
