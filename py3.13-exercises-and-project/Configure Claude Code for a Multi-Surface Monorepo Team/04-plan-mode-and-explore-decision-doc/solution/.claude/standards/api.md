# API Standards

All Node.js API handlers under `src/api/` follow these conventions.

## Input validation

- Use Zod schemas defined in `src/api/_schemas/` for every request body and query param.
- Call `.parse()` (throws on failure) in handlers; never read `req.body` without validating.
- Return HTTP 400 with `{ error: string }` for validation failures.

## Error responses

- All error responses are `{ error: string }` shaped — no stack traces in responses.
- Use the `createError` helper from `src/api/_lib/error.ts` for consistent construction.
- 4xx for client errors, 5xx for infrastructure failures; never swap them.

## Handler structure

- One handler per file under `src/api/<resource>/<verb>.ts`.
- Export a single default async function with signature `(req, res, next) => Promise<void>`.
- Delegate all database work to repository functions in `src/db/`; no raw SQL in handlers.

## Idempotency

- POST endpoints that mutate state must accept and honour an `Idempotency-Key` header.
- Use `src/db/tx.ts` wrapper for all multi-step operations that must be atomic.

## Logging

- Log at `info` level on every request and `error` on every caught exception.
- Include `request_id` from the request context in every log line.
