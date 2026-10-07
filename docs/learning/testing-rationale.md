# Testing Rationale

`src/app/api/invoices/[invoiceId]/apply-payment/route.test.ts` — `rejects a sales user with 403 before finance logic runs`

This is worth testing because payment application is one of the highest-risk endpoints in the system. If a non-finance role can reach `src/services/invoice-service.ts` `applyPayment()`, the bug is not cosmetic; it is a financial-control failure. A broader production suite would also test `FINANCE` happy paths, malformed auth headers, and platform-admin behavior with and without `x-active-tenant-id`.

`src/lib/validation/quote-schemas.test.ts` — `rejects a contract term outside the supported range`

This is worth testing because contract term errors do not stay local to quote entry. A bad term leaks into approval routing, amendment logic, and billing assumptions. A broader production suite would add more invalid quote shapes, line-level price issues, and amendment-specific validation cases.

`src/domain/quote-policy.test.ts` — `rejects skipping from deal desk review straight to approved`

This is worth testing because state-machine bugs often look harmless in code review and then bypass real human checkpoints in production. This test protects the invariant that quoted commercial exceptions cannot silently jump over required workflow states. A broader suite would cover every legal and illegal transition plus transitions that differ by quote type or amendment type.

`src/repositories/quote-repository.test.ts` — `includes tenantId when loading a quote aggregate`

This is worth testing because missing tenant filters are one of the classic SaaS data-leak bugs. The repository test is intentionally narrow and checks the exact query shape sent to Prisma. A broader production suite would add integration tests against a real test database and would cover list queries, parent lookups, and nested ownership checks.

## Test inventory (counted)

`vitest.config.ts` includes `src/**/*.test.ts`. There are **4 test files with 4 `it` blocks in total**, one each:

| File | `it` | What it touches | Needs a database? |
| --- | --- | --- | --- |
| `src/app/api/invoices/[invoiceId]/apply-payment/route.test.ts` | 1 | real route, real `withRouteContext()` | No: the 403 is thrown before the service runs. It does import `src/lib/db.ts` transitively, so `@prisma/client` must have been generated. |
| `src/lib/validation/quote-schemas.test.ts` | 1 | `createQuoteSchema.safeParse` | No |
| `src/domain/quote-policy.test.ts` | 1 | `ensureQuoteTransition()` | No |
| `src/repositories/quote-repository.test.ts` | 1 | `getQuoteById()` with a `vi.fn()` stand-in for Prisma | No |

Nothing tests `evaluateQuoteDraft()`, `applyPayment()`, `activateOrder()`, any approval path, or any status code other than 403. These tests use Vitest and the `@/` path alias, so they cannot run with plain `node`; they were **not** run for this revision (no dependencies are installed in this checkout).

## A dependency-free check ladder (actually run)

To verify the claims in these docs without installing anything, the pure functions were copied verbatim (TypeScript types removed) into two scratch `.mjs` files and run with `node --test` on Node 22.16.0. All 18 checks passed. Copied: `calculatePercentDiscount`, `sumMoney` (`src/lib/money.ts`), `findApplicableRule`, `evaluateQuoteDraft`, `allowedTransitions`, `ensureQuoteTransition` (`src/domain/quote-policy.ts`), `buildApprovalPlan` (`src/services/quote-service.ts:32-52`), `rolePermissions`/`can` (`src/lib/auth/permissions.ts`), `getErrorResponse` (`src/lib/errors.ts`), and `getSessionFromHeaders` (`src/lib/auth/session.ts`). The one deliberate change: in the session copy, the Zod `parse()` call was replaced with an inline email check, because Zod is not installed. Seed data came from `prisma/seed.ts:76-112`.

Policy checks (product `CORE-PLATFORM`, list 9600, auto 10 %, deal desk 20 %, rule 1-99 units, floor 7200, terms `[12, 24]`):

| # | Input | Real output |
| --- | --- | --- |
| C1 | 5 x 9600, 12 months | `reasons: []`, no deal desk / finance / legal, approval plan length 0 (auto-converts on submit) |
| C2 | 5 x 9000, 12 months | `discountPct 6`, `subtotal 48000`, `total 45000`, `discount 3000`, no reasons |
| C3 | 5 x 8602, 12 months | exact 10.395833333333334 %, `discountPct 10`, `requiresFinanceApproval false` |
| C4 | 7642 vs 7632 | `[20, false]` vs `[21, true]` for `[discountPct, requiresDealDesk]` |
| C5 | 5 x 7500 | `discountPct 22`; reasons "CORE-PLATFORM exceeds the deal desk discount threshold." and "CORE-PLATFORM requires finance approval for discounting."; deal desk and finance both true |
| C6a | 5 x 100 | throws 422 "Line for CORE-PLATFORM falls below the configured floor price." |
| C6b | 100 x 100, 24 months | accepted: `discountPct 99`, `pricingRuleId null`, `legal false`, `requiresDealDesk true`, `total 10000` |
| C7 | 5 units vs 100 units at 36 months | legal required `true` vs `false` (no rule, no term check) |
| C8 | 5 x 12000 | `discountPct -25`, `discountCents -12000` (above-list pricing is accepted silently) |
| C9 | SKU `deal desk`, 15 % off | reasons `["deal desk requires finance approval for discounting."]`, `requiresDealDesk true` |
| C10 | unknown product id | throws with status 404 |
| C11 | all 36 status pairs | 9 legal transitions (listed in `concepts-demonstrated.md`) |
| C12 | role matrix | action counts 10/10/5/3/4/2/2; `quote:approve` passes for 5 roles, rows exist for 2 (`FINANCE`, `LEGAL`) |
| C13 | 1,000,000 x 9599 | `total 9599000000`, a safe JS integer but above the PostgreSQL `integer` maximum 2147483647 |

Boundary checks:

| # | Headers / input | Real output |
| --- | --- | --- |
| B1 | none | `{"ok":true,"role":"ORG_ADMIN","tenant":"tenant_acme"}` |
| B2 | platform admin + `tenant_does_not_exist` | `{"ok":true,"role":"PLATFORM_ADMIN","tenant":"tenant_does_not_exist"}` |
| B3 | sales + `tenant_northstar`; `nobody@acme.io` | 403 "You cannot switch into another tenant."; 401 "Unknown demo session for nobody@acme.io." |
| B4 | `x-demo-user-email: not-an-email` | 500 (stand-in for the `ZodError`) |
| B5 | a real `JSON.parse("{bad")` error passed to `getErrorResponse` | 500 `"Expected property name or '}' in JSON at position 1 (line 1 column 2)"` |

How to rebuild it yourself: create one `.mjs` file, paste the functions listed above, delete the type annotations and the `import type` lines, replace the `@/lib/errors` import with a local `AppError` class, and write `node:test` cases like the rows above.

## Tests worth adding (in priority order)

1. **`evaluateQuoteDraft()` threshold edges:** 8602 and 7642 cents (C3, C4). Decide whether the rule is "rounded" or "exact" and pin it.
2. **Concurrent `applyPayment()` against a real PostgreSQL:** two `Promise.all` payments that together exceed the balance; assert that the sum of payments never exceeds `totalCents`. This fails today (README F1).
3. **Concurrent `FINANCE` + `LEGAL` approvals:** assert that the quote ends `CONVERTED_TO_ORDER`. This fails today (README F2).
4. **Status codes for bad input:** assert 400 for an invalid body; today it is 500.
5. **`createPriceRule()` with another tenant's `productId`:** assert 404. Today it succeeds (README F6).
6. **Double `activateOrder()`:** assert exactly one invoice per order.
7. **The approval route as `ORG_ADMIN`:** pin the current 403 so a change in either the UI or the approval model is deliberate.
