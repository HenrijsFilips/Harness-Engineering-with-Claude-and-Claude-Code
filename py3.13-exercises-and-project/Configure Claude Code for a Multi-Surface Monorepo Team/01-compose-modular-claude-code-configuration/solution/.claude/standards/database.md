# Database Standards

All database access is mediated through the repository pattern in `src/db/`.

## Repository pattern

- Each table has a corresponding repository module; no raw SQL outside `src/db/`.
- Repository functions accept a `PoolClient` so callers can pass a transaction.
- Never return raw `pg.QueryResult`; map rows to typed objects before returning.

## Queries

- Use parameterised queries only; string interpolation in SQL is forbidden.
- Use `$1`, `$2` positional parameters, not named parameters.
- Select only the columns you need; `SELECT *` is forbidden in production queries.

## Transactions

- Use `src/db/tx.ts` for all multi-statement mutations.
- Keep transactions as short as possible; never await an HTTP call inside a transaction.
- Rollback on any exception; never swallow errors inside a transaction.

## Migrations

- Migrations live in `db/migrations/` and are run with `node-pg-migrate`.
- Each migration is one `.ts` file with an `up` and `down` export.
- Never modify an already-applied migration; create a new one to amend schema.

## Connection management

- The shared pool is defined in `src/db/pool.ts`; acquire connections only through it.
- In tests, use a transaction-scoped connection and roll it back after each test.
