# Plan Mode vs Direct Execution

Decision guide for this codebase, grounded in the Knight-Webb curriculum anchor-talk
"SWE Is Becoming Plan and Review" (from the Harness Engineering with Claude and Claude Code
curriculum). Use this doc to decide which mode to reach for on any given change.

---

## Plan mode

Use plan mode when a change touches multiple files, crosses a layer boundary, or
introduces a new abstraction. Planning first lets Claude map the full impact and
prevent costly rework caused by discovering mid-edit that the approach is wrong.

**Example — adding a refund endpoint:**

This change requires coordinating:
- `src/api/orders/refund.ts` — the new handler
- `src/api/_schemas/orders.ts` — a `RefundRequest` Zod schema
- `src/db/orders.ts` — a `createRefund` repository function
- `src/services/payment.ts` — integration with the payment gateway

Before writing a line of code, run Claude in plan mode so it can reason about the
transaction boundaries in `src/db/tx.ts`, the error shape from `src/api/_lib/error.ts`,
and whether the new handler needs an idempotency key. Discovering any of these
dependencies after writing the handler means rewriting it; discovering them in the plan
prevents costly rework and costs nothing.

---

## Direct execution

Direct execution is right for well-scoped changes where the blast radius is small and the
intent is clear — for example, fixing a bug in one function inside `src/db/orders.ts`
where the wrong column alias is returned. One handler, one SQL clause, the fix is obvious
from the test failure. No plan needed; just apply the fix.

---

## Explore subagent

Use an Explore subagent when you need broad read-only discovery that would flood the
main session with low-value output — for example, auditing every component under
`src/components/Cart/Cart.tsx` and `src/components/MiniCart/MiniCart.tsx` for
missing `aria-label` attributes.

Explore keeps verbose discovery out of the main conversation by running in an isolated
context. The result is a scratchpad of findings; only the actionable summary reaches
you. This prevents the main session context from filling up with file listings and
intermediate notes before the real work starts.

---

## Combined workflow

The most effective pattern is plan-mode followed by direct execution:

1. **Plan mode** — investigate the blast radius, map dependencies, produce an ordered
   list of files to change and the reason for each.
2. **Direct execution** — apply each change in the planned order.

For large features this combined workflow cuts total edit time by eliminating backtracking.
Plan mode then direct execution is the standard pattern for any cross-layer change.

---

## Quick reference

| Scenario | Mode |
|---|---|
| Multi-file, cross-layer change | Plan mode |
| Single well-scoped function fix | Direct execution |
| Broad read-only audit or discovery | Explore subagent |
| Plan then apply | Combined workflow |
