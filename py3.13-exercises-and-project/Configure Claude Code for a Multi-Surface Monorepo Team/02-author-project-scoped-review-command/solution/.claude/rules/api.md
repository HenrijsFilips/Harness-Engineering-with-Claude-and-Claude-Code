---
paths:
  - "src/api/**/*"
---
# API handler conventions

Apply these rules when editing any file under `src/api/`.

## Schema-first validation

Import and use the Zod schema from `src/api/_schemas/` before touching `req.body`.
Call `schema.parse(req.body)` to validate; handle `ZodError` and return 400.
Never mutate or access request fields that aren't declared in the schema.

## Error helper

Use `createError` from `src/api/_lib/error.ts` to build error objects.
Never construct `{ error: ... }` responses by hand; they may miss required fields.

## Handler file naming

One handler per file: `src/api/<resource>/<verb>.ts` where verb is one of
`handler`, `create`, `update`, `delete`, `refund`, `issue`.
Export a single default async function with no side-effect imports at module top level.

## No raw SQL

All database access must go through `src/db/`; never import `pg` directly in an API handler.
Use `src/db/tx.ts` wrapper for multi-step mutations.

## Status codes

200 for successful read, 201 for successful create, 204 for successful delete.
400 for bad request, 401 for missing auth, 403 for forbidden, 404 for not found, 409 for conflict.
Never return 200 for an error response.
