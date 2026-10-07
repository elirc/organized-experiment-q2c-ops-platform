# Auth And Permissions

Session resolution starts in `src/lib/auth/session.ts`. `getSessionFromHeaders()` reads `x-demo-user-email` and `x-active-tenant-id`, validates them with Zod, and rejects unknown users (401) and tenant switches by non-platform users (403) before a request reaches the service layer. Two caveats, verified below: a request with **no** `x-demo-user-email` header is not rejected but treated as the `ORG_ADMIN` `ops.admin@acme.io`, and a header that fails Zod validation produces a 500, not a 4xx. `requireTenantContext()` then turns that session into a request context with a concrete `tenantId`.

Role-based access control is centralized in `src/lib/auth/permissions.ts`. `assertCan()` checks the `AppAction` requested by a route against the role matrix in `rolePermissions`. Route files do not embed their own role logic; instead they declare the needed action in `src/lib/http/with-route-context.ts`, which calls `getSessionFromHeaders()`, `assertCan()`, and `requireTenantContext()` before invoking the handler.

Examples of permission enforcement:

- Quote creation is guarded in `src/app/api/quotes/route.ts` by `withRouteContext(request, "quote:create", ...)`.
- Deal desk review is guarded in `src/app/api/quotes/[quoteId]/deal-desk/route.ts` by `withRouteContext(request, "dealDesk:review", ...)`.
- Payment application is guarded in `src/app/api/invoices/[invoiceId]/apply-payment/route.ts` by `withRouteContext(request, "invoice:applyPayment", ...)`.
- Additional resource-level authorization happens in `src/services/quote-service.ts` inside `decideQuoteApproval()`, where the service verifies that the caller's role actually has a pending approval row on that specific quote.

Tenant isolation:

- Session-level tenant selection happens in `src/lib/auth/session.ts`. Platform admins must still choose an active tenant, so downstream repository code always receives one tenant context instead of branching on cross-tenant access.
- Repository-level tenant scoping happens in every tenant-owned query. Examples:
  `src/repositories/quote-repository.ts` `getQuoteById()` filters by `{ tenantId, id: quoteId }`
  `src/repositories/catalog-repository.ts` `getProductsForQuote()` filters by `{ tenantId, id: { in: productIds } }`
  `src/repositories/invoice-repository.ts` `getInvoiceById()` filters by `{ tenantId, id: invoiceId }`
- Parent-entity tenant checks happen before aggregate creation. `src/services/quote-service.ts` `createQuote()` verifies both `customerAccountId` and `opportunityId` through tenant-scoped repository lookups before writing the quote. `src/services/opportunity-service.ts` `createOpportunity()` similarly verifies the `customerAccountId`.

What changes if you ever replace demo auth with real auth:

- Keep `src/lib/auth/session.ts` as the only place that knows how to turn a transport credential into a `Session`.
- Keep `src/lib/auth/permissions.ts` and `src/lib/http/with-route-context.ts` unchanged so route files and services do not care whether the identity came from headers, cookies, or an external IdP.

## Verified corrections

The description above is accurate about *where* the checks live. These points were checked against the code and change what you can rely on:

1. **There is no credential.** `getSessionFromHeaders()` trusts `x-demo-user-email` as-is (`src/lib/auth/session.ts:25`). Anyone who can reach the API can be any demo user, including `PLATFORM_ADMIN`, by setting one header.
2. **A missing header is not rejected; it becomes `ORG_ADMIN`.** `parseHeaders()` falls back to `DEFAULT_DEMO_EMAIL` (`session.ts:25`), which is `ops.admin@acme.io` (`src/lib/auth/demo-users.ts:78`). Reproduced: an empty `Headers` object produced `{"role":"ORG_ADMIN","tenant":"tenant_acme"}`. A real implementation must fail closed here.
3. **Platform admins can enter any tenant id, even one that does not exist.** `session.ts:38-47` accepts whatever `x-active-tenant-id` says. Reproduced: `tenant_does_not_exist` was accepted. Reads then return empty lists; writes fail on the `Tenant` foreign key and surface as a 500.
4. **Malformed headers return 500, not 400 or 401.** `sessionHeaderSchema.parse()` (`session.ts:24`) throws a `ZodError`, which `getErrorResponse()` turns into a 500 with the raw message (`src/lib/errors.ts:26-27`). Reproduced with a stand-in `Error` for `ZodError` (Zod's `ZodError` extends `Error`).
5. **"Auth before body parsing" holds.** `withRouteContext()` resolves the session and runs `assertCan()` (`src/lib/http/with-route-context.ts:23-26`) before the handler calls `parseJson()`. The repository's own test asserts the 403 for `SALES` on apply-payment.
6. **The resource-level approval check is real but has a side effect on admins.** `decideQuoteApproval()` requires a `PENDING` row for the caller's exact role (`src/services/quote-service.ts:368-372`). Only `FINANCE` and `LEGAL` rows are ever created (`:32-52`), so `ORG_ADMIN`, `PLATFORM_ADMIN` and `DEAL_DESK` all hold `quote:approve` yet can never approve. That includes the demo UI (README F9).
7. **Tenant scoping has one hole: price rules.** `createPriceRule()` does not check that `productId` belongs to the caller's tenant (`src/services/catalog-service.ts:52`). See README F6.
8. **Amendments do not check the order they amend.** `amendmentOfOrderId` is stored without a tenant-scoped lookup (`quote-service.ts:426-447`). See README F12.

## Role matrix (from `src/lib/auth/permissions.ts:29-59`)

Reproduced: the matrix was copied into Node and every role/action pair enumerated (C12 in `docs/learning/testing-rationale.md`). Counts: `PLATFORM_ADMIN` 10, `ORG_ADMIN` 10, `SALES` 5, `DEAL_DESK` 3, `FINANCE` 4, `LEGAL` 2, `OPS` 2.

| Action (route) | PLATFORM_ADMIN | ORG_ADMIN | SALES | DEAL_DESK | FINANCE | LEGAL | OPS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `opportunity:read` (GET opportunities, quotes, quote by id, catalog products) | yes | yes | yes | yes | yes | yes | yes |
| `opportunity:create` (POST opportunities) | yes | yes | yes | - | - | - | - |
| `quote:create` (POST quotes) | yes | yes | yes | - | - | - | - |
| `quote:submit` | yes | yes | yes | - | - | - | - |
| `quote:amend` | yes | yes | yes | - | - | - | - |
| `quote:approve` | yes\* | yes\* | - | yes\* | yes | yes | - |
| `dealDesk:review` (GET cases, POST decision) | yes | yes | - | yes | - | - | - |
| `order:activate` | yes | yes | - | - | - | - | yes |
| `invoice:applyPayment` | yes | yes | - | - | yes | - | - |
| `catalog:manage` (POST products, price rules) | yes | yes | - | - | yes | - | - |

\* passes the route check but always gets 403 from the service, because no approval row is ever created for that role.

Two things worth noticing: `GET /api/catalog/products` and every quote read use `opportunity:read`, so read access to quotes is not a separate permission; and `FINANCE` can change the catalog that decides when `FINANCE` approval is needed.

## Exercises

1. **Goal:** confirm the fail-open default. **Check:** in `src/lib/auth/session.ts`, find the line where a missing email header is replaced, and name the role that results (line 25; `ORG_ADMIN`).
2. **Goal:** find who can approve a quote. **Check:** list the roles that hold `quote:approve`, then the roles `buildApprovalPlan()` can create rows for, and take the intersection (`FINANCE`, `LEGAL`).
3. **Goal:** find the tenant hole. **Check:** search `src/services` for every write that takes a foreign id from the request body, and for each find the tenant-scoped lookup that precedes it. `createQuote()` and `createOpportunity()` have one; `createPriceRule()` and `createAmendmentQuote()` (for `amendmentOfOrderId`) do not.
4. **Goal:** make malformed auth a 4xx. **Check:** describe the one-line change in `src/lib/errors.ts` (map `ZodError` to 400) and which existing behaviour it would change (every schema failure in every route, not just headers).
