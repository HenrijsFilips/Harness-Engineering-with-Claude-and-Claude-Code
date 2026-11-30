# Frontend Standards

This project uses React with TypeScript and follows these conventions
across all components and pages.

## Component architecture

- Use only **functional components**; class components are forbidden throughout.
- Extract reusable logic into custom hooks named `use<Feature>`.
- Keep components under 150 lines; extract sub-components when exceeded.
- Prefer named exports for components; default exports only for page-level files.

## TypeScript

- Enable `strict` mode in `tsconfig.json`; `any` is forbidden without a comment.
- Prefer `type` over `interface` for object shapes that won't be augmented.
- Use `const` assertions for string literal maps rather than enums.

## Styling

- Use CSS modules: `ComponentName.module.css` co-located with the component.
- Class names use camelCase inside the module, kebab-case in the CSS file.
- No inline styles except for dynamic values computed at runtime.

## State management

- Local UI state: `useState` / `useReducer`.
- Server state: React Query with query keys defined in a shared module.
- Avoid prop-drilling deeper than 2 levels; reach for context or query cache.

## Accessibility

- Every interactive element must have an accessible name via `aria-label` or visible text.
- Use semantic HTML (`<button>`, `<nav>`, `<main>`) before reaching for `<div>` with a role.
- Run `axe-core` in tests to catch accessibility regressions automatically.
