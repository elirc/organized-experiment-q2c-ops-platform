# Flow Traces

## Flow: Create opportunity from the UI
1. `src/app/opportunities/page.tsx` — renders `OpportunitiesBoard`.
2. `src/components/opportunities-board.tsx` — form submit calls `useCreateOpportunity().mutate()`.
3. `src/hooks/use-opportunities.ts` — `useCreateOpportunity()` fires `POST /api/opportunities` via `demoFetch()`.
4. `src/lib/api/demo-fetch.ts` — `demoFetch()` attaches demo auth headers and sends JSON.
5. `src/app/api/opportunities/route.ts` — `POST()` delegates to `withRouteContext()`, parses the body, and calls `createOpportunity()`.
6. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves session and permission.
7. `src/lib/auth/session.ts` — `getSessionFromHeaders()` and `requireTenantContext()` create the request context.
8. `src/lib/auth/permissions.ts` — `assertCan()` checks `"opportunity:create"`.
9. `src/lib/http/parse-json.ts` — `parseJson()` reads the request body.
10. `src/lib/validation/opportunity-schemas.ts` — `createOpportunitySchema.parse()` validates shape and types.
11. `src/services/opportunity-service.ts` — `createOpportunity()` verifies account ownership, sets `ownerUserId`, and opens a transaction.
12. `src/repositories/customer-account-repository.ts` — `getCustomerAccountById()` confirms the tenant owns the target account.
13. `src/repositories/opportunity-repository.ts` — `createOpportunity()` inserts the row.
14. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records `opportunity.created`.
15. Returns `{ data: opportunity }`

## Flow: Submit quote and route to deal desk or approvers
1. `src/app/quotes/[quoteId]/page.tsx` — renders `QuoteDetailClient`.
2. `src/components/quote-detail-client.tsx` — submit button calls `useSubmitQuote().mutate()`.
3. `src/hooks/use-quotes.ts` — `useSubmitQuote()` fires `POST /api/quotes/[quoteId]/submit`.
4. `src/lib/api/demo-fetch.ts` — `demoFetch()` sends auth headers plus JSON note payload.
5. `src/app/api/quotes/[quoteId]/submit/route.ts` — `POST()` wraps the request with auth, validates the note, and calls `submitQuote()`.
6. `src/lib/http/with-route-context.ts` — `withRouteContext()` enforces session, role, and tenant.
7. `src/lib/validation/quote-schemas.ts` — `submitQuoteSchema.parse()` validates the payload.
8. `src/services/quote-service.ts` — `submitQuote()` reloads the quote and evaluates the draft with `evaluateQuoteDraft()`.
9. `src/repositories/quote-repository.ts` — `getQuoteById()` loads the aggregate including lines, product rules, approvals, and deal desk state.
10. `src/domain/quote-policy.ts` — `evaluateQuoteDraft()` computes pricing reasons and `ensureQuoteTransition()` guards the next status.
11. `src/repositories/quote-repository.ts` — either `createDealDeskCase()` plus `updateQuoteStatus()` or `createApprovals()` plus `updateQuoteStatus()` persists the route.
12. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records `quote.routed_to_deal_desk` or `quote.routed_to_approval`.
13. Returns `{ data: { quoteId, status, ... } }`

## Flow: Permission rejection on payment application
1. `src/app/api/invoices/[invoiceId]/apply-payment/route.test.ts` — constructs a `Request` as the `SALES` user and calls `POST()`.
2. `src/app/api/invoices/[invoiceId]/apply-payment/route.ts` — `POST()` delegates immediately to `withRouteContext()`.
3. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves session before any body parsing.
4. `src/lib/auth/session.ts` — `getSessionFromHeaders()` resolves the user.
5. `src/lib/auth/permissions.ts` — `assertCan()` rejects `"invoice:applyPayment"` for `SALES`.
6. `src/lib/errors.ts` — `getErrorResponse()` turns the thrown `AppError` into a `403` response.
7. Returns `{ error: "Role SALES cannot perform invoice:applyPayment." }`

## Flow: Final approval converts quote into order
1. `src/app/quotes/[quoteId]/page.tsx` — renders `QuoteDetailClient`.
2. `src/components/quote-detail-client.tsx` — approve button calls `useApproveQuote().mutate()`.
3. `src/hooks/use-quotes.ts` — `useApproveQuote()` fires `POST /api/quotes/[quoteId]/approve`.
4. `src/app/api/quotes/[quoteId]/approve/route.ts` — `POST()` authenticates, validates the decision payload, and calls `decideQuoteApproval()`.
5. `src/lib/validation/quote-schemas.ts` — `decideApprovalSchema.parse()` validates the approval decision.
6. `src/services/quote-service.ts` — `decideQuoteApproval()` verifies the caller has a pending approval row and updates that row. **From the UI this step fails with 403**, because `demoFetch()` always sends the `ORG_ADMIN` identity and only `FINANCE`/`LEGAL` rows exist; steps 7-14 describe a call made as `finance@acme.io` or `legal@acme.io` (see "Correction to the flows above" at the end of this file).
7. `src/repositories/quote-repository.ts` — `updateApprovalDecision()` writes the decision and `getQuoteById()` reloads the aggregate.
8. `src/services/quote-service.ts` — `finalizeApprovedQuote()` advances the quote to `APPROVED`.
9. `src/repositories/quote-repository.ts` — `updateQuoteStatus()` writes the status.
10. `src/services/order-service.ts` — `createOrderFromApprovedQuote()` creates the order snapshot from quote lines.
11. `src/repositories/order-repository.ts` — `createOrderAggregate()` inserts the order and order lines; `createOrderFromApprovedQuote()` then records `order.created_from_quote` in the audit log.
12. `src/repositories/quote-repository.ts` — `updateQuoteStatus()` moves the quote to `CONVERTED_TO_ORDER`.
13. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records `quote.approved_and_converted`.
14. Returns `{ data: { quoteId, orderId } }`

## Flow: Activate order and enqueue async provisioning handoff
1. `src/app/api/orders/[orderId]/activate/route.ts` — `POST()` authenticates the request and calls `activateOrder()`.
2. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves the request context and checks `"order:activate"`.
3. `src/services/order-service.ts` — `activateOrder()` loads the order, rejects non-draft orders, updates order status, creates a provisioning request, creates an invoice, and enqueues a workflow job in one transaction.
4. `src/repositories/order-repository.ts` — `getOrderById()`, `updateOrderStatus()`, and `createProvisioningRequest()` persist the fulfillment handoff.
5. `src/repositories/invoice-repository.ts` — `createInvoice()` creates the first invoice.
6. `src/repositories/workflow-job-repository.ts` — `enqueueWorkflowJob()` creates the `PROVISIONING_HANDOFF` job.
7. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records `order.activated`.
8. Returns `{ data: { orderId, provisioningRequestId, invoiceId } }`

## Flow: Apply payment and enqueue async revenue recognition
1. `src/app/api/invoices/[invoiceId]/apply-payment/route.ts` — `POST()` authenticates the finance request and validates the body.
2. `src/lib/http/with-route-context.ts` — `withRouteContext()` resolves session, role, and tenant.
3. `src/lib/validation/invoice-schemas.ts` — `applyPaymentSchema.parse()` validates the payload.
4. `src/services/invoice-service.ts` — `applyPayment()` opens a transaction, then rejects missing invoices (404), invalid invoice states (409) or overpayment (422) inside it.
5. `src/repositories/invoice-repository.ts` — `getInvoiceById()` loads the invoice, then `createPayment()`, `updateInvoiceBalance()`, and `createRevenueEvent()` persist the billing update.
6. `src/repositories/workflow-job-repository.ts` — `enqueueWorkflowJob()` creates the `REVENUE_RECOGNITION` job.
7. `src/repositories/audit-log-repository.ts` — `createAuditLog()` records the payment application.
8. Returns `{ data: { invoiceId, paymentId, balanceCents, revenueEventId } }`

## Correction to the flows above

- **"Final approval converts quote into order" does not work from the UI as written.** Step 3 sends the request through `demoFetch()`, which always identifies as `ops.admin@acme.io` (`src/lib/api/demo-fetch.ts:23`). In step 6, `decideQuoteApproval()` looks for a `PENDING` row whose `approverRole` is `ORG_ADMIN` (`src/services/quote-service.ts:368`); none exists, so it returns `403 Role ORG_ADMIN has no pending approval for this quote.` (`:371`). Steps 7-14 are what happens when the same endpoint is called with `x-demo-user-email: finance@acme.io` (and then `legal@acme.io` if a legal row exists).
- **Payment step 4 order (now corrected in place):** `applyPayment()` opens the transaction first (`src/services/invoice-service.ts:26`) and performs the status and overpayment checks inside it (`:33-39`).
- **The "async" jobs in the last two flows are never processed.** Nothing in the repository reads `WorkflowJob`.

## Failure flows

### Flow: invalid quote payload
1. `POST /api/quotes` with `contractTermMonths: 72`.
2. `src/app/api/quotes/route.ts:26` calls `parseJson()`; `createQuoteSchema` rejects the term (`src/lib/validation/quote-schemas.ts:25`).
3. The `ZodError` is not an `AppError`, so `src/lib/errors.ts:26-27` returns **500** with the Zod issue list serialized in `error`.
4. Nothing is written. The repository's only schema test (`src/lib/validation/quote-schemas.test.ts`) checks `safeParse` directly, so it never sees the 500.

### Flow: below-floor line
1. `POST /api/quotes` with 5 units at 7000 cents of `prod_demo_core`.
2. `createQuote()` loads products (`quote-service.ts:156-160`) and calls `evaluateQuoteDraft()` (`:161`).
3. The rule for 1-99 units applies; 7000 < 7200 so `quote-policy.ts:67-68` throws **422** "Line for CORE-PLATFORM falls below the configured floor price." (Reproduced, C6a, with 100 cents.)
4. Nothing is written; the transaction at `:163` was never opened.

### Flow: deal desk denies the exception
1. `POST /api/quotes/[quoteId]/deal-desk` with `{ "status": "DENIED_EXCEPTION", "resolutionNote": "..." }` (`resolutionNote` needs at least 5 characters, `src/lib/validation/deal-desk-schemas.ts:16`).
2. `resolveDealDeskCase()` checks `PENDING_DEAL_DESK` outside the transaction (`quote-service.ts:290-292`).
3. Inside the transaction (`:294`) the case becomes `DENIED_EXCEPTION`, the quote `REJECTED`, and `quote.exception_denied` is audited (`:295-313`).
4. **200** `{ quoteId, status: "REJECTED" }`. `REJECTED` has no outgoing transitions, so the only way forward is a new quote.

### Flow: one approver rejects
1. `FINANCE` posts `{ "decision": "REJECTED" }` on a quote that needs `FINANCE` and `LEGAL`.
2. Its row is updated and the quote becomes `REJECTED` (`quote-service.ts:375-386`).
3. The `LEGAL` row stays `PENDING` forever; if `LEGAL` later calls the endpoint it gets **409** "This quote is not waiting on approvers." (`:364-366`).

### Flow: second activation of the same order
1. `OPS` posts `/api/orders/[orderId]/activate` twice, one after the other.
2. The first call commits `ACTIVE`, a provisioning request, an invoice and a job.
3. The second reads `ACTIVE` and gets **409** "Only draft orders can be activated. Current status: ACTIVE." (`src/services/order-service.ts:71-73`). Sent concurrently instead, both can pass that check (README F7).

## Debugging scenarios (symptom to line)

| Symptom | First place to look | Why |
| --- | --- | --- |
| Approve button shows "Role ORG_ADMIN has no pending approval" | `src/lib/api/demo-fetch.ts:23`, `quote-service.ts:368-372` | UI identity is fixed to `ORG_ADMIN`; only `FINANCE`/`LEGAL` rows exist |
| Any bad request returns 500 | `src/lib/errors.ts:26-27` | Only `AppError` keeps its status; Zod and JSON errors fall through |
| Quote stuck in `PENDING_APPROVAL` but every approval row is `APPROVED` | `quote-service.ts:402-415` | Two approvers committed concurrently; neither saw the other (README F2) |
| Invoice balance higher than total minus sum of payments | `src/services/invoice-service.ts:49-52` | Lost update between two concurrent payments (README F1) |
| Two invoices for one order | `src/services/order-service.ts:71-95`, `prisma/schema.prisma:344` | Concurrent activation; `Invoice.orderId` is not unique |
| A 10.4 % discount was not routed to finance | `src/lib/money.ts:17`, `src/domain/quote-policy.ts:92` | Rounded to 10 before a strict `>` comparison |
| Setting `legalApprovalForNonStandardTerm: false` still sends quotes to legal | `quote-policy.ts:96` | The flag is never read; any matching rule with a non-listed term triggers legal |
| A 100-unit line far below the floor was accepted | `quote-policy.ts:44-50,67` | No rule covers 100 units, so no floor applies |
| Duplicate `FINANCE` approval rows on one quote | `quote-service.ts:208-256` | Two submits passed the status check before either transaction committed |
| Workflow jobs pile up in `PENDING` | `src/repositories/workflow-job-repository.ts:21` | Insert-only; there is no worker |
| Platform admin sees an empty app | `src/lib/auth/session.ts:38-47` | Any `x-active-tenant-id` is accepted, including a mistyped one |
