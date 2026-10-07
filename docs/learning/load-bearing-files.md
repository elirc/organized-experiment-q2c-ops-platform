# Load-Bearing Files

## src/lib/http/with-route-context.ts
- What it does: Wraps route handlers with session resolution, RBAC, tenant resolution, and error-to-response translation.
- What calls it: Protected route files such as `src/app/api/opportunities/route.ts`, `src/app/api/quotes/[quoteId]/submit/route.ts`, and `src/app/api/invoices/[invoiceId]/apply-payment/route.ts`.
- What it calls: `src/lib/auth/session.ts`, `src/lib/auth/permissions.ts`, and `src/lib/errors.ts`.
- What would break or become insecure if this file were wrong: Routes could skip auth or skip tenant context. (Note: it already returns raw exception messages for every non-`AppError`, as a 500, via `src/lib/errors.ts:26-27`; see the review notes at the end of this file.)
- What a junior engineer would likely miswrite here: Parsing the body before auth or duplicating try/catch and role checks in each route instead of centralizing them.

## src/lib/auth/session.ts
- What it does: Converts incoming headers into a trusted `Session` and `RequestContext`.
- What calls it: `src/lib/http/with-route-context.ts`.
- What it calls: `src/lib/auth/demo-users.ts` and `src/lib/errors.ts`.
- What would break or become insecure if this file were wrong: Cross-tenant access could slip through at the very first boundary.
- What a junior engineer would likely miswrite here: Trusting any tenant id presented by the caller without checking whether the user may act in that tenant.

## prisma/schema.prisma
- What it does: Defines the persistent domain model and the foreign-key graph for the entire product.
- What calls it: Prisma Client generation and every repository file.
- What it calls: PostgreSQL through Prisma's engine.
- What would break or become insecure if this file were wrong: Tenant boundaries, order-to-invoice relations, and workflow durability would all degrade.
- What a junior engineer would likely miswrite here: Omitting tenant ownership fields on “child” tables because the parent already has them.

## src/domain/quote-policy.ts
- What it does: Encodes quote pricing evaluation and legal state transitions as pure functions.
- What calls it: `src/services/quote-service.ts` and `src/domain/quote-policy.test.ts`.
- What it calls: `src/lib/errors.ts` and `src/lib/money.ts`.
- What would break or become insecure if this file were wrong: Invalid discounts, skipped deal desk routing, or illegal status jumps would become possible.
- What a junior engineer would likely miswrite here: Hiding these rules inside route conditionals where they cannot be reused or tested cleanly.

## src/services/quote-service.ts
- What it does: Owns the commercial workflow from draft quote through approvals and order conversion.
- What calls it: `src/app/api/quotes/route.ts`, `src/app/api/quotes/[quoteId]/submit/route.ts`, `src/app/api/quotes/[quoteId]/approve/route.ts`, and `src/app/api/quotes/[quoteId]/deal-desk/route.ts`.
- What it calls: `src/domain/quote-policy.ts`, repositories under `src/repositories`, and `src/services/order-service.ts`.
- What would break or become insecure if this file were wrong: Quote status, deal desk case state, approval state, and order creation could diverge.
- What a junior engineer would likely miswrite here: Updating quote status without thinking through all related side tables that must move with it.

## src/repositories/quote-repository.ts
- What it does: Loads and persists the quote aggregate plus approvals and deal desk cases.
- What calls it: `src/services/quote-service.ts`.
- What it calls: Prisma through the shared db executor.
- What would break or become insecure if this file were wrong: Cross-tenant quote reads or incomplete aggregate loads would create both data leaks and broken workflow logic.
- What a junior engineer would likely miswrite here: Loading only the quote row and then having the service issue several follow-up queries for approvals and cases.

## src/services/order-service.ts
- What it does: Converts approved quotes into orders and activates orders into provisioning + invoicing.
- What calls it: `src/services/quote-service.ts` and `src/app/api/orders/[orderId]/activate/route.ts`.
- What it calls: `src/repositories/order-repository.ts`, `src/repositories/invoice-repository.ts`, `src/repositories/workflow-job-repository.ts`, and `src/repositories/audit-log-repository.ts`.
- What would break or become insecure if this file were wrong: Orders could activate without invoices, provisioning requests, or durable audit state.
- What a junior engineer would likely miswrite here: Calling an external provisioning system inline instead of enqueuing a durable handoff.

## src/services/invoice-service.ts
- What it does: Applies payments and creates revenue-recognition triggers.
- What calls it: `src/app/api/invoices/[invoiceId]/apply-payment/route.ts`.
- What it calls: `src/repositories/invoice-repository.ts`, `src/repositories/workflow-job-repository.ts`, and `src/repositories/audit-log-repository.ts`.
- What would break or become insecure if this file were wrong: Invoice balances, payment auditability, and revenue-event timing would drift from reality.
- What a junior engineer would likely miswrite here: Updating the invoice balance separately from the payment insert and accepting overpayments.

## src/repositories/invoice-repository.ts
- What it does: Persists invoices, payments, and revenue events.
- What calls it: `src/services/order-service.ts` and `src/services/invoice-service.ts`.
- What it calls: Prisma through `src/lib/db.ts`.
- What would break or become insecure if this file were wrong: Finance data could leak across tenants or become internally inconsistent.
- What a junior engineer would likely miswrite here: Treating the invoice row as enough and not preserving child financial events.

## Senior review notes

What a reviewer would flag in each load-bearing file, with the evidence. Labels follow the README: "Reproduced" was run with Node, "Traced" was read.

| File | Note | Evidence | Label |
| --- | --- | --- | --- |
| `src/lib/http/with-route-context.ts` | The ordering claim holds: session, permission and tenant run before the handler. But the shared `catch` hands every non-`AppError` to a 500 that echoes `error.message`, so it *does* leak raw exception text (the description above says the opposite risk). | `:22-31`, `src/lib/errors.ts:26-27` | Reproduced (B5) |
| `src/lib/auth/session.ts` | Fails open: no header means `ORG_ADMIN`. Platform admins are not checked against a list of real tenants. | `:25`, `:38-47` | Reproduced (B1, B2) |
| `src/lib/auth/permissions.ts` | `quote:approve` is granted to three roles that can never approve, and `FINANCE` holds `catalog:manage`, so it can edit the thresholds that decide when finance must approve. | `:30-56` | Reproduced (C12) |
| `prisma/schema.prisma` | The `@@unique([id, tenantId])` keys suggest composite tenant foreign keys, but no relation uses them. `Invoice.orderId`, `Payment.reference` and `QuoteApproval(quoteId, approverRole)` have no uniqueness. No `CHECK` constraints on money. | `:219`, `:248`, `:315`, `:358`, `:344`, `:367` | Traced |
| `src/domain/quote-policy.ts` | Routing flags come from substring matches on reason text; discount is rounded before a strict `>`; floor and term checks silently skip quantities outside every rule; overlapping rules resolve to whichever Prisma returns first (no `orderBy`). | `:108-112`, `:88-96`, `:44-50,67` | Reproduced (C3, C4, C6b, C7, C9) |
| `src/services/quote-service.ts` | Status checks outside the transaction; `updateApprovalDecision()` result count ignored; concurrent approvers can strand a quote; rejection leaves sibling approvals pending. | `:208-220`, `:375-382`, `:402-415`, `:384-399` | Traced |
| `src/repositories/quote-repository.ts` | `updateQuoteStatus()` writes without a `status` condition, so it cannot act as an optimistic lock. The SENIOR NOTE at `:83` is right about tenant filtering, which is all it guarantees. | `:76-91` | Traced |
| `src/services/order-service.ts` | The activation transaction is all-or-nothing, which is good. The `DRAFT` check is not atomic with the update, and the invoice insert has no uniqueness backstop. `getOrderById()` loads `invoices` "to guard against duplicate downstream documents" but `activateOrder()` never looks at them. | `:64-95`, `src/repositories/order-repository.ts:46-47` | Traced |
| `src/services/invoice-service.ts` | Overpayment check is correct for a single request and wrong under concurrency; there is no idempotency key. Its SENIOR NOTE says the balance is computed "after the durable payment insert"; inside one transaction nothing is durable until commit, so the order of these two statements makes no durability difference. | `:26-52`, `:48` | Traced |
| `src/repositories/invoice-repository.ts` | `getInvoiceById()` loads all `payments` "for duplicate-reference checks later" (the SENIOR NOTE at `:38`); no such check exists yet. `updateInvoiceBalance()` takes an absolute value instead of a decrement. | `:36-40`, `:57-73` | Traced |
