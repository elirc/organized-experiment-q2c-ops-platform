# Concepts Demonstrated

## Service layer
Where to look: `src/services/quote-service.ts` — `submitQuote()` owns the quote workflow decision instead of the route or React component.
Also see: `src/services/order-service.ts` for a downstream fulfillment service boundary.
Risk if wrong: Business rules leak into routes and components, and the workflow becomes impossible to reuse safely.

## Repository pattern
Where to look: `src/repositories/quote-repository.ts` — `getQuoteById()` loads the quote aggregate and keeps Prisma details out of the service.
Also see: `src/repositories/invoice-repository.ts` for finance persistence boundaries.
Risk if wrong: Services become tightly coupled to query details and tenant scoping becomes harder to audit.

## Zod validation boundary
Where to look: `src/lib/validation/quote-schemas.ts` — `createQuoteSchema` and `submitQuoteSchema` validate incoming quote payloads.
Also see: `src/lib/http/parse-json.ts` for the helper that forces route files to parse through schemas.
Risk if wrong: Invalid or partial payloads reach the service layer and create inconsistent state.

## Auth/session flow
Where to look: `src/lib/auth/session.ts` — `getSessionFromHeaders()` turns headers into a `Session`.
Also see: `src/lib/http/with-route-context.ts` for where the resolved session becomes a `RequestContext`.
Risk if wrong: Users can act without a trusted tenant context.

## Role-based access control
Where to look: `src/lib/auth/permissions.ts` — `assertCan()` enforces the `AppAction` matrix.
Also see: `src/app/api/invoices/[invoiceId]/apply-payment/route.ts` for a protected finance endpoint.
Risk if wrong: Sensitive actions like payment application or catalog changes become callable by the wrong roles.

## Status or state transitions
Where to look: `src/domain/quote-policy.ts` — `ensureQuoteTransition()` prevents illegal quote status jumps.
Also see: `src/services/quote-service.ts` for where those transitions are applied during submit, approval, and deal desk resolution.
Risk if wrong: The system accepts impossible states that downstream code cannot reason about.

## Audit logging
Where to look: `src/repositories/audit-log-repository.ts` — `createAuditLog()` is called after sensitive writes.
Also see: `src/services/invoice-service.ts` and `src/services/order-service.ts` for concrete finance and fulfillment audit events.
Risk if wrong: Investigating who approved a discount or applied a payment becomes guesswork.

## Background job design
Where to look: `src/repositories/workflow-job-repository.ts` — `enqueueWorkflowJob()` persists handoff rows in the same transaction as the business write. Only the enqueue side exists: no worker reads these rows.
Also see: `src/services/order-service.ts` `activateOrder()` and `src/services/invoice-service.ts` `applyPayment()` for the enqueue points.
Risk if wrong: Provisioning and revenue side effects get lost when a synchronous request fails midway.

## Multi-tenancy
Where to look: `src/lib/auth/session.ts` — `requireTenantContext()` guarantees an active tenant context.
Also see: `src/repositories/quote-repository.ts` and `src/repositories/invoice-repository.ts` for tenant-scoped queries.
Risk if wrong: Cross-tenant data leaks occur even when RBAC appears correct.

## CPQ pricing evaluation
Where to look: `src/domain/quote-policy.ts` — `evaluateQuoteDraft()` computes floor-price checks, discount thresholds, and term exceptions.
Also see: `src/services/quote-service.ts` `createQuote()` and `submitQuote()` for how those decisions affect workflow state.
Risk if wrong: Quotes can bypass pricing policy or route to the wrong approvers.

## Transaction boundaries
Where to look: `src/services/order-service.ts` — `activateOrder()` wraps order activation, provisioning request creation, invoice creation, workflow enqueue, and audit logging in one transaction.
Also see: `src/services/invoice-service.ts` `applyPayment()` for the finance equivalent.
Risk if wrong: Requests succeed partially, leaving downstream systems and the database out of sync.

## Mechanism, limit, check

The sections above say where each concept lives. This section says what the code really does, where it stops working, and how to check it yourself. "Reproduced" checks were run with Node (see `docs/learning/testing-rationale.md`); "Traced" ones were read.

### Integer-cent money
- **Mechanism:** every amount is an `Int` of cents; totals are `sumMoney()`, a plain `reduce` of integer products (`src/lib/money.ts:20-22`, `src/domain/quote-policy.ts:79-81`).
- **Limit:** the discount percentage is the one float, and it is rounded with `Math.round` before being compared with integer thresholds (`money.ts:17`). PostgreSQL `integer` columns cap a total at 2,147,483,647 cents and quantity has no maximum.
- **Check (Reproduced):** with the seed product, 9000 cents x 5 gives `subtotalCents` 48000, `totalCents` 45000, `discountCents` 3000 and a 6 % discount (C2). 8602 cents is 10.3958 % off, rounds to 10, and does not trigger finance approval (C3).

### Pure policy function
- **Mechanism:** `evaluateQuoteDraft()` takes products, lines and a term and returns totals plus flags, with no I/O (`quote-policy.ts:52-115`).
- **Limit:** the flags are derived by searching the human-readable reason strings (`:108-112`). A product whose SKU contains the text "deal desk" turns a finance-only reason into a deal desk route.
- **Check (Reproduced, C9):** a product with SKU `deal desk` at a 15 % discount produced the single reason `"deal desk requires finance approval for discounting."` and `requiresDealDesk: true`.

### State machine
- **Mechanism:** a transition table with 9 allowed moves (`quote-policy.ts:117-124`) and `ensureQuoteTransition()` throwing 409 (`:126-130`).
- **Limit:** it validates the status the service *read*, outside the transaction, and `updateQuoteStatus()` writes without a status condition (`src/repositories/quote-repository.ts:82-90`). So it prevents illegal moves in sequential use and does nothing about concurrent ones.
- **Check (Reproduced, C11):** enumerating all 36 pairs yields exactly `DRAFT->PENDING_DEAL_DESK`, `DRAFT->PENDING_APPROVAL`, `DRAFT->APPROVED`, `DRAFT->REJECTED`, `PENDING_DEAL_DESK->PENDING_APPROVAL`, `PENDING_DEAL_DESK->REJECTED`, `PENDING_APPROVAL->APPROVED`, `PENDING_APPROVAL->REJECTED`, `APPROVED->CONVERTED_TO_ORDER`. Note there is no `PENDING_DEAL_DESK->APPROVED`, yet `resolveDealDeskCase()` calls `finalizeApprovedQuote()` when its re-evaluation finds no approvals (`src/services/quote-service.ts:353`). With an unchanged catalog that branch is unreachable, because deal desk always implies finance approval (C5). If the product's thresholds were loosened between submit and resolution, the branch runs, `ensureQuoteTransition("PENDING_DEAL_DESK", "APPROVED")` throws 409, the whole transaction rolls back, and the quote stays in `PENDING_DEAL_DESK` with the case still `OPEN` (Traced).

### Transaction boundaries
- **Mechanism:** every multi-row write is inside one `prisma.$transaction(async (tx) => ...)`; repositories accept `tx` through `DbExecutor` (`src/repositories/types.ts`).
- **Limit:** a transaction gives atomicity, not isolation from other requests. At PostgreSQL's default READ COMMITTED, a read-check-write sequence inside a transaction still races. None of the `updateMany` calls check the returned `count`.
- **Check (Traced):** follow README F1 (payments) and F2 (approvals); both happen with every write inside a transaction.

### Audit logging
- **Mechanism:** `createAuditLog()` is called inside the same transaction as the write it describes, so an audit row cannot exist without its change (for example `src/services/invoice-service.ts:73-83`).
- **Limit:** `actorUserId` is a plain string with no foreign key and comes from the header-trusted session, so the log records who the caller *claimed* to be. Reads are not audited.
- **Check:** count the `createAuditLog(` calls in `src/services` and match each to its transaction (there are 14: 8 in `quote-service.ts`, 2 each in `catalog-service.ts` and `order-service.ts`, 1 each in `invoice-service.ts` and `opportunity-service.ts`; every one takes `tx`).

### Background job design
- **Mechanism:** `WorkflowJob` rows are inserted in the same transaction as the business write (a transactional-outbox shape) for `PROVISIONING_HANDOFF` and `REVENUE_RECOGNITION`.
- **Limit:** there is no consumer. Nothing reads, claims, retries or completes a job, so "retryable" and "durable handoff" describe the table design, not running behaviour.
- **Check:** `grep -rn "workflowJob\." src` returns one line, the `create` in `src/repositories/workflow-job-repository.ts:21`.

### Multi-tenancy
- **Mechanism:** `requireTenantContext()` yields one `tenantId` (`src/lib/auth/session.ts:60-71`) and every repository query includes it.
- **Limit:** relations are joined by id only, and the `@@unique([id, tenantId])` keys are never used as composite foreign keys, so a child row with a foreign id from another tenant is accepted wherever the service forgets to check (price rules, amendments).
- **Check:** README F6 and F12.

### RBAC
- **Mechanism:** one `AppAction` per route, a static role matrix (`src/lib/auth/permissions.ts:29-59`).
- **Limit:** route-level permission and resource-level permission disagree for approvals: five roles pass the route check, two can ever succeed (Reproduced, C12).
- **Check:** see the role matrix in `docs/architecture/auth-and-permissions.md`.

### Snapshot pricing
- **Mechanism:** quote lines store `listPriceCents`, `unitPriceCents`, `discountPct`; orders copy `unitPriceCents` and `totalCents` from the quote (`src/services/order-service.ts:34-48`).
- **Limit:** submission re-evaluates routing against the *current* catalog (`src/services/quote-service.ts:214-218`) but keeps the old stored totals, so the snapshot and the routing decision can come from different catalog versions.
- **Check (Traced):** compare `createQuote()` (`:161`, prices stored) with `submitQuote()` (`:214`, prices recomputed, not stored).
