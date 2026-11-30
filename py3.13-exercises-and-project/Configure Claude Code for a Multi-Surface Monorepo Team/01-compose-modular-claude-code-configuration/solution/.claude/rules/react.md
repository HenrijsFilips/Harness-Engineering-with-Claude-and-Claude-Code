---
paths:
  - "src/components/**/*"
  - "src/pages/**/*"
---
# React component conventions

Apply these rules when editing any file under `src/components/` or `src/pages/`.

## Functional components only

Use arrow-function components with a named `const` export.
Never use class components or `React.createClass`.
Example: `const MiniCart: React.FC<MiniCartProps> = ({ items }) => { ... }`.

## Props typing

Define a `Props` type local to the file using a `type` alias, not `interface`.
Export it only when parent components need to pass it explicitly.
Avoid `React.FC` for complex generics; annotate the return type as `JSX.Element` instead.

## Hook discipline

Call hooks unconditionally at the top of the component body.
Custom hooks that encapsulate a side-effect must clean up in their `useEffect` return.
Name custom hooks `use<FeatureName>`.

## Co-located tests

Every component must have a `.test.tsx` file beside it.
Test through visible text and ARIA roles; never reach into the DOM with `.querySelector`.

## CSS modules

Import styles as `import styles from './ComponentName.module.css'`.
Reference class names as `styles.className`, not as strings.
Never mix CSS modules with global class names on the same element.
