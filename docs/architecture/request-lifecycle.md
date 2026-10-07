# Request Lifecycle

Request: Create an opportunity
1. `src/app/api/opportunities/route.ts` — `POST()` receives the request and delegates to `withRouteContext()`.
2. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves the session, checks the `"opportunity:create"` permission, and produces a tenant-scoped request context.
3. `src/lib/auth/session.ts` — `getSessionFromHeaders()` validates the demo identity headers and `requireTenantContext()` resolves `tenantId`.
4. `src/lib/auth/permissions.ts` — `assertCan()` verifies that the caller's role may create opportunities.
5. `src/lib/http/parse-json.ts` — `parseJson()` parses the body.
6. `src/lib/validation/opportunity-schemas.ts` — `createOpportunitySchema.parse()` validates the payload shape.
7. `src/services/opportunity-service.ts` — `createOpportunity()` verifies the customer account belongs to the tenant, binds `ownerUserId` from the session, writes the opportunity, and records an audit log.
8. `src/repositories/customer-account-repository.ts` — `getCustomerAccountById()` ensures the parent account exists in the active tenant.
9. `src/repositories/opportunity-repository.ts` — `createOpportunity()` inserts the opportunity row.
10. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records the write.
11. Returns `201` with `{ data: opportunity }`

Request: Submit a quote draft into deal desk or approval routing
1. `src/app/api/quotes/[quoteId]/submit/route.ts` — `POST()` receives the quote id and delegates to `withRouteContext()`.
2. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves the session and checks `"quote:submit"`.
3. `src/lib/http/parse-json.ts` — `parseJson()` parses the optional submission note.
4. `src/lib/validation/quote-schemas.ts` — `submitQuoteSchema.parse()` validates the note payload.
5. `src/services/quote-service.ts` — `submitQuote()` reloads the quote aggregate (outside the transaction), checks that it is `DRAFT`, recomputes pricing exceptions with `evaluateQuoteDraft()`, and decides between deal desk, approval routing, or direct conversion.
6. `src/domain/quote-policy.ts` — `evaluateQuoteDraft()` calculates discounts, floor-price checks, and exception reasons. `ensureQuoteTransition()` protects the state change.
7. `src/repositories/quote-repository.ts` — `getQuoteById()` (before the transaction), then inside one transaction either `updateQuoteStatus()` plus `createDealDeskCase()`, `updateQuoteStatus()` plus `createApprovals()`, or the order-conversion path in `finalizeApprovedQuote()` persist the next workflow state.
8. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records the routing decision.
9. Returns `200` with `{ data: { quoteId, status, ... } }`

Request: Apply a payment to an invoice
1. `src/app/api/invoices/[invoiceId]/apply-payment/route.ts` — `POST()` receives the invoice id and delegates to `withRouteContext()`.
2. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves the session and checks `"invoice:applyPayment"`.
3. `src/lib/http/parse-json.ts` — `parseJson()` parses the payment body.
4. `src/lib/validation/invoice-schemas.ts` — `applyPaymentSchema.parse()` validates amount, method, and reference.
5. `src/services/invoice-service.ts` — `applyPayment()` loads the invoice, rejects invalid states or overpayment, inserts the payment, updates the invoice balance, creates a revenue event, enqueues a workflow job, and writes an audit log in one transaction.
6. `src/repositories/invoice-repository.ts` — `getInvoiceById()`, `createPayment()`, `updateInvoiceBalance()`, and `createRevenueEvent()` persist billing changes.
7. `src/repositories/workflow-job-repository.ts` — `enqueueWorkflowJob()` inserts a `PENDING` `REVENUE_RECOGNITION` row. No code in the repository consumes it.
8. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records the finance event.
9. Returns `200` with `{ data: { invoiceId, paymentId, balanceCents, revenueEventId } }`

Request: Rejection path for unauthorized payment application
1. `src/app/api/invoices/[invoiceId]/apply-payment/route.ts` — `POST()` delegates immediately to `withRouteContext()`.
2. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves the session before reading the body.
3. `src/lib/auth/session.ts` — `getSessionFromHeaders()` resolves the user.
4. `src/lib/auth/permissions.ts` — `assertCan()` rejects a role like `SALES` for `"invoice:applyPayment"`.
5. `src/lib/errors.ts` — `getErrorResponse()` converts the `AppError` into an HTTP response.
6. Returns `403` with `{ error: "Role SALES cannot perform invoice:applyPayment." }`

## Line-numbered trace: apply a payment, with the transaction boundary

| Step | Location | What happens | Inside the transaction? |
| --- | --- | --- | --- |
| 1 | `src/app/api/invoices/[invoiceId]/apply-payment/route.ts:21` | `withRouteContext(request, "invoice:applyPayment", ...)` | no |
| 2 | `src/lib/http/with-route-context.ts:23` | `getSessionFromHeaders()`; a missing email header becomes `ORG_ADMIN` (`src/lib/auth/session.ts:25`) | no |
| 3 | `with-route-context.ts:25` | `assertCan()`; 403 for `SALES`, `DEAL_DESK`, `LEGAL`, `OPS` | no |
| 4 | `with-route-context.ts:26` | `requireTenantContext()` | no |
| 5 | `route.ts:23` | `parseJson(request, applyPaymentSchema)`; bad JSON or a failed schema becomes a 500, not a 400 (README F8) | no |
| 6 | `src/services/invoice-service.ts:26` | `prisma.$transaction(async (tx) => ...)` opens | **begins** |
| 7 | `invoice-service.ts:27` | `getInvoiceById(tx, tenantId, invoiceId)`, a plain `SELECT` with no row lock | yes |
| 8 | `invoice-service.ts:29-39` | 404 if missing, 409 unless `ISSUED`/`PARTIALLY_PAID`, 422 if the amount exceeds the balance read in step 7 | yes |
| 9 | `invoice-service.ts:41-46` | insert `Payment` | yes |
| 10 | `invoice-service.ts:49-52` | compute `newBalance` from step 7 and write it as an absolute value | yes |
| 11 | `invoice-service.ts:54-61` | insert `RevenueEvent` (`READY_FOR_RECOGNITION` only at zero balance) | yes |
| 12 | `invoice-service.ts:63-71` | insert `WorkflowJob` `REVENUE_RECOGNITION`, `PENDING` | yes |
| 13 | `invoice-service.ts:73-83` | insert `AuditLog` | yes |
| 14 | `invoice-service.ts:91` | commit | **ends** |
| 15 | `route.ts:25` | `200 { data: { invoiceId, paymentId, balanceCents, revenueEventId } }` | no |

What a failure at each point leaves behind:

- **Before step 6:** nothing has been written.
- **Between 9 and 14:** the transaction rolls back, so a crash here is clean. This is the strongest guarantee in the codebase: payment, balance, revenue event, job and audit row are all-or-nothing.
- **After 14 but before the client sees step 15** (timeout, dropped connection): the payment is committed. A client that retries posts a second payment, because there is no idempotency key and `Payment.reference` is not unique. If the remaining balance allows it, the retry succeeds and double-applies.
- **Two requests interleaving between 7 and 10:** see README F1. The transaction does not help, because both reads happen before either write and the write is not conditional.

## Line-numbered trace: submit a quote

| Step | Location | What happens | Inside the transaction? |
| --- | --- | --- | --- |
| 1 | `src/app/api/quotes/[quoteId]/submit/route.ts:21-23` | auth, `quote:submit`, `submitQuoteSchema` | no |
| 2 | `src/services/quote-service.ts:208` | `getQuote()` loads the aggregate with `prisma`, not `tx` | no |
| 3 | `quote-service.ts:210-212` | 409 unless `DRAFT` | no |
| 4 | `quote-service.ts:214-218` | `evaluateQuoteDraft()` against the products and rules **as they are now**; may throw 422 if a floor was raised since the quote was created | no |
| 5 | `quote-service.ts:220` | transaction opens | **begins** |
| 6a | `quote-service.ts:221-248` | deal desk branch: status `PENDING_DEAL_DESK`, upsert `DealDeskCase`, audit | yes |
| 6b | `quote-service.ts:251-273` | approval branch: status `PENDING_APPROVAL`, `createApprovals()`, audit | yes |
| 6c | `quote-service.ts:275` | no exceptions: `finalizeApprovedQuote()` writes `APPROVED`, creates the order, writes `CONVERTED_TO_ORDER`, audits | yes |
| 7 | `route.ts:25` | `200 { data: ... }` (note: 200, not 201, even when 6c created an order) | no |

Gaps worth knowing:

- Steps 2-4 happen outside the transaction, so the status check in step 3 is advisory. Two concurrent submits both pass it (README F10).
- Step 4 re-prices against today's catalog but **does not update** `subtotalCents`, `discountCents` or `totalCents` on the quote. If a product's thresholds changed after the quote was drafted, the routing decision and the stored totals were computed at different times. The order is created from the stored `quote.totalCents` (`quote-service.ts:66`).
- `normalizeProductsFromQuote()` (`quote-service.ts:93-100`) uses `line.product` as loaded, so a product deactivated after drafting is still evaluated; `createQuote()` by contrast only accepts active products (`src/repositories/catalog-repository.ts:57`).

## Real HTTP status codes, by source

| Status | Thrown where | Example message |
| --- | --- | --- |
| 200 | route default | submit, approve, deal-desk, activate, apply-payment all return 200 on success |
| 201 | `src/app/api/quotes/route.ts:28`, `opportunities/route.ts:28`, `amendments/route.ts:25`, `catalog/products/route.ts:28`, `catalog/price-rules/route.ts:21` | create endpoints |
| 400 | `src/lib/auth/session.ts:64` | "This action requires an active tenant context." (unreachable with the current demo users, since every non-platform user has a tenant and platform admins are forced to pick one) |
| 401 | `session.ts:35`, `:40` | unknown demo email; platform admin without `x-active-tenant-id` |
| 403 | `session.ts:51`, `src/lib/auth/permissions.ts:68`, `quote-service.ts:371` | tenant switch; role lacks the action; role has no pending approval row |
| 404 | services and `src/domain/quote-policy.ts:61` | quote, invoice, order, account, opportunity or product not found in the tenant |
| 409 | `quote-service.ts:211,291,365`, `quote-policy.ts:128`, `src/services/order-service.ts:72`, `invoice-service.ts:34` | wrong current status |
| 422 | `quote-policy.ts:68`, `invoice-service.ts:38` | below floor price; payment exceeds balance |
| 500 | `src/lib/errors.ts:27` | **any** other error: invalid JSON, Zod validation failure, malformed `x-demo-user-email`, Prisma constraint or foreign-key violation, with the raw message in the body |
