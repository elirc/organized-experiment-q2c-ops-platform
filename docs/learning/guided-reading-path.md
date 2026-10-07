# Guided Reading Path

## Step 1 — src/lib/http/with-route-context.ts
**Why read this:** This is the narrow funnel every protected API request uses.
**What to look for:** How auth, RBAC, and tenant context are enforced before the handler runs.
**What to trace:** Called by `src/app/api/opportunities/route.ts`, `src/app/api/quotes/[quoteId]/submit/route.ts`, and other route files; calls `src/lib/auth/session.ts` and `src/lib/auth/permissions.ts`.
**What a junior would likely miss:** The route wrapper intentionally runs before body parsing to reduce both wasted work and information leakage.

## Step 2 — src/lib/auth/session.ts
**Why read this:** It shows the replaceable boundary between transport credentials and app-level request context.
**What to look for:** `getSessionFromHeaders()` and `requireTenantContext()`.
**What to trace:** Called by `src/lib/http/with-route-context.ts`; feeds `RequestContext` into every service call.
**What a junior would likely miss:** Platform admins are still forced into one active tenant so the rest of the system stays tenant-shaped.

## Step 3 — src/lib/auth/permissions.ts
**Why read this:** This file makes the role model reviewable.
**What to look for:** The `AppAction` vocabulary and the `rolePermissions` matrix.
**What to trace:** Called by `src/lib/http/with-route-context.ts`; conceptually governs every route file under `src/app/api`.
**What a junior would likely miss:** The app action vocabulary is more stable than route paths and is easier to audit during reviews.

## Step 4 — prisma/schema.prisma
**Why read this:** The schema is the real domain map for the entire product.
**What to look for:** Tenant ownership on aggregates, the quote-to-order-to-invoice chain, and durable workflow tables like `QuoteApproval`, `DealDeskCase`, `WorkflowJob`, and `AuditLog`.
**What to trace:** Used indirectly by every repository under `src/repositories`.
**What a junior would likely miss:** Snapshot fields like `Quote.totalCents` and `Invoice.balanceCents` exist to preserve financial history, not just convenience.

## Step 5 — src/domain/quote-policy.ts
**Why read this:** It isolates pure commercial rules from persistence and transport.
**What to look for:** `evaluateQuoteDraft()` and `ensureQuoteTransition()`.
**What to trace:** Called by `src/services/quote-service.ts`; tested in `src/domain/quote-policy.test.ts`.
**What a junior would likely miss:** Status transition rules belong in a reusable domain function, not scattered across buttons and routes.

## Step 6 — src/repositories/quote-repository.ts
**Why read this:** This is the best example of repository-shaped aggregate loading in the project.
**What to look for:** `getQuoteById()` and the included child relations.
**What to trace:** Called by `src/services/quote-service.ts`; calls Prisma through `src/lib/db.ts`.
**What a junior would likely miss:** The include graph is deliberately shaped so the service can make one coherent state decision without several round trips.

## Step 7 — src/services/quote-service.ts
**Why read this:** This is the commercial workflow brain of the application.
**What to look for:** `createQuote()`, `submitQuote()`, `resolveDealDeskCase()`, `decideQuoteApproval()`, and `createAmendmentQuote()`.
**What to trace:** Called by quote and deal desk route files; calls `src/domain/quote-policy.ts`, quote/catalog/account repositories, and `src/services/order-service.ts`.
**What a junior would likely miss:** The service owns the full quote state machine, not the route and definitely not the React component.

## Step 8 — src/services/order-service.ts
**Why read this:** It shows the handoff from approved commercial intent into fulfillment and billing.
**What to look for:** `createOrderFromApprovedQuote()` and `activateOrder()`.
**What to trace:** Called by `src/services/quote-service.ts` and `src/app/api/orders/[orderId]/activate/route.ts`; calls order, invoice, workflow-job, and audit repositories.
**What a junior would likely miss:** Order activation is a transaction boundary because downstream systems begin acting immediately after this step.

## Step 9 — src/services/invoice-service.ts
**Why read this:** It handles the finance side of the lifecycle.
**What to look for:** `applyPayment()`.
**What to trace:** Called by `src/app/api/invoices/[invoiceId]/apply-payment/route.ts`; calls `src/repositories/invoice-repository.ts`, `src/repositories/workflow-job-repository.ts`, and `src/repositories/audit-log-repository.ts`.
**What a junior would likely miss:** Payment application is both a money movement and a revenue event, so the service writes more than just a payment row.

## Step 10 — src/repositories/invoice-repository.ts
**Why read this:** It shows the finance persistence boundary clearly.
**What to look for:** `getInvoiceById()`, `createPayment()`, `updateInvoiceBalance()`, and `createRevenueEvent()`.
**What to trace:** Called by `src/services/order-service.ts` and `src/services/invoice-service.ts`.
**What a junior would likely miss:** Billing state is stored as a snapshot plus child events; relying on one or the other alone is brittle.

## Step 11 — src/app/api/quotes/[quoteId]/submit/route.ts
**Why read this:** It is a clean example of a thin route file in a well-layered system.
**What to look for:** The file does auth, validation, and exactly one service call.
**What to trace:** Calls `src/lib/http/with-route-context.ts`, `src/lib/http/parse-json.ts`, `src/lib/validation/quote-schemas.ts`, and `src/services/quote-service.ts`.
**What a junior would likely miss:** Thin routes are a feature, not a lack of sophistication.

## Step 12 — src/app/api/invoices/[invoiceId]/apply-payment/route.test.ts
**Why read this:** It demonstrates how to test the HTTP boundary without a full browser stack.
**What to look for:** The unauthorized `SALES` request and the expected `403`.
**What to trace:** Imports the route from `src/app/api/invoices/[invoiceId]/apply-payment/route.ts`.
**What a junior would likely miss:** The most important tests often target authorization or workflow invariants, not rendering.

## Corrections to the steps above

- **Step 6:** the include graph does let the service decide from one read, but `submitQuote()`, `resolveDealDeskCase()` and `decideQuoteApproval()` make that read with `prisma`, *before* their transaction opens (`src/services/quote-service.ts:208`, `:288`, `:362`). "One coherent decision" holds for a single request, not for two concurrent ones (README F10).
- **Step 8:** activation is one transaction, but no downstream system "begins acting": the provisioning request and the `PROVISIONING_HANDOFF` job are rows that nothing consumes.
- **Step 12:** the test is a good boundary test, but it is the only HTTP-level test, and it covers a 403 only.

## Goal / Check ladder

Work through these in order. Each has a concrete answer in the code; the expected answer follows **Check**.

1. **Goal:** find out who you are when you send no headers. **Check:** `src/lib/auth/session.ts:25` plus `src/lib/auth/demo-users.ts:78` give `ORG_ADMIN` in `tenant_acme`.
2. **Goal:** list every status code a route can return. **Check:** 200, 201, 400 (unreachable), 401, 403, 404, 409, 422, 500; the full table is in `docs/architecture/request-lifecycle.md`.
3. **Goal:** compute the seed product's routing by hand for 5 units at 7500 cents, 12 months. **Check:** discount `round(2100/9600*100) = 22`; 22 > 20 so deal desk, 22 > 10 so finance; term 12 is allowed so no legal. Reproduced as C5.
4. **Goal:** find the smallest unit price that still needs no approval. **Check:** any price whose rounded discount is at most 10: 8592 cents is exactly 10.5 % and rounds to 11 (finance), 8593 is 10.4896 % and rounds to 10 (no finance). Work it out from `src/lib/money.ts:17` (values confirmed with `node -e`), then confirm the floor of 7200 is irrelevant here.
5. **Goal:** trace which rows a successful no-exception submit writes. **Check:** inside one transaction: `Quote` status twice (`APPROVED`, then `CONVERTED_TO_ORDER`), one `SalesOrder` with its `OrderLine`s, and two `AuditLog` rows (`order.created_from_quote`, `quote.approved_and_converted`) (`quote-service.ts:54-91`, `src/services/order-service.ts:22-61`).
6. **Goal:** find where an invoice is born. **Check:** only in `activateOrder()` (`order-service.ts:88-95`), with `balanceCents = totalCents` and a due date 14 days out.
7. **Goal:** find the read-then-write in payment application. **Check:** read at `src/services/invoice-service.ts:27`, compare at `:37`, absolute write at `:49-52`. Then explain why wrapping it in `$transaction` is not enough (README F1).
8. **Goal:** find a config field that does nothing. **Check:** `PriceRule.legalApprovalForNonStandardTerm` (and `financeApprovalDiscountPct`); `grep -rn legalApprovalForNonStandardTerm src` only hits the Zod schema.
9. **Goal:** find the tenant check that is missing. **Check:** `createPriceRule()` in `src/services/catalog-service.ts:47-64` never loads the product; compare with `createQuote()` at `quote-service.ts:134-154`.
10. **Goal:** design the fix for the stranded-approval race. **Check:** any answer that makes the "are all approvals done?" decision see the other writer: lock the quote row at the start of the transaction (`SELECT ... FOR UPDATE` via `$queryRaw`) so the two approvers run one after the other, or run the transaction at `Serializable` isolation and retry on a serialization failure. A conditional status update on its own is not enough, because in this race neither transaction tries to change the quote status.
