# Domain Model

```mermaid
erDiagram
  Tenant ||--o{ User : has
  Tenant ||--o{ CustomerAccount : owns
  Tenant ||--o{ Product : owns
  Tenant ||--o{ PriceRule : owns
  Tenant ||--o{ Opportunity : owns
  Tenant ||--o{ Quote : owns
  Tenant ||--o{ DealDeskCase : owns
  Tenant ||--o{ SalesOrder : owns
  Tenant ||--o{ Invoice : owns
  Tenant ||--o{ Payment : owns
  Tenant ||--o{ RevenueEvent : owns
  Tenant ||--o{ WorkflowJob : owns
  Tenant ||--o{ AuditLog : owns

  CustomerAccount ||--o{ Opportunity : pipeline_for
  CustomerAccount ||--o{ Quote : commercial_for
  CustomerAccount ||--o{ SalesOrder : contract_for
  Product ||--o{ PriceRule : priced_by
  Product ||--o{ QuoteLine : quoted_as
  Opportunity ||--o{ Quote : converts_to
  Quote ||--o{ QuoteLine : contains
  Quote ||--o{ QuoteApproval : routes_to
  Quote ||--o| DealDeskCase : may_create
  Quote ||--o| SalesOrder : converts_to
  SalesOrder ||--o{ OrderLine : contains
  SalesOrder ||--o| ProvisioningRequest : hands_off
  SalesOrder ||--o{ Invoice : bills
  Invoice ||--o{ Payment : applies
  Invoice ||--o{ RevenueEvent : triggers
  Payment ||--o{ RevenueEvent : sources
```

Entities and ownership:

- `Tenant`
  Schema: `prisma/schema.prisma` model `Tenant`
  Primary service owner: tenant scope is enforced from `src/lib/auth/session.ts` and then consumed across all service files
- `CustomerAccount`
  Schema: `prisma/schema.prisma` model `CustomerAccount`
  Primary service owner: `src/services/opportunity-service.ts` and `src/services/quote-service.ts`
- `Product`
  Schema: `prisma/schema.prisma` model `Product`
  Primary service owner: `src/services/catalog-service.ts`
- `PriceRule`
  Schema: `prisma/schema.prisma` model `PriceRule`
  Primary service owner: `src/services/catalog-service.ts`
- `Opportunity`
  Schema: `prisma/schema.prisma` model `Opportunity`
  Primary service owner: `src/services/opportunity-service.ts`
- `Quote`
  Schema: `prisma/schema.prisma` model `Quote`
  Primary service owner: `src/services/quote-service.ts`
- `QuoteLine`
  Schema: `prisma/schema.prisma` model `QuoteLine`
  Primary service owner: `src/services/quote-service.ts`
- `QuoteApproval`
  Schema: `prisma/schema.prisma` model `QuoteApproval`
  Primary service owner: `src/services/quote-service.ts`
- `DealDeskCase`
  Schema: `prisma/schema.prisma` model `DealDeskCase`
  Primary service owner: `src/services/quote-service.ts`
- `SalesOrder`
  Schema: `prisma/schema.prisma` model `SalesOrder`
  Primary service owner: `src/services/order-service.ts`
- `OrderLine`
  Schema: `prisma/schema.prisma` model `OrderLine`
  Primary service owner: `src/services/order-service.ts`
- `ProvisioningRequest`
  Schema: `prisma/schema.prisma` model `ProvisioningRequest`
  Primary service owner: `src/services/order-service.ts`
- `Invoice`
  Schema: `prisma/schema.prisma` model `Invoice`
  Primary service owner: `src/services/invoice-service.ts`
- `Payment`
  Schema: `prisma/schema.prisma` model `Payment`
  Primary service owner: `src/services/invoice-service.ts`
- `RevenueEvent`
  Schema: `prisma/schema.prisma` model `RevenueEvent`
  Primary service owner: `src/services/invoice-service.ts`
- `WorkflowJob`
  Schema: `prisma/schema.prisma` model `WorkflowJob`
  Primary service owner: enqueue points live in `src/services/order-service.ts` and `src/services/invoice-service.ts`; there is no consumer (nothing reads, claims or completes a job)
- `AuditLog`
  Schema: `prisma/schema.prisma` model `AuditLog`
  Primary service owner: called from `src/services/catalog-service.ts`, `src/services/opportunity-service.ts`, `src/services/quote-service.ts`, `src/services/order-service.ts`, and `src/services/invoice-service.ts`

## Constraints the schema actually declares (and what they buy you)

Every row is from `prisma/schema.prisma`. The right-hand column is the practical consequence for the services.

| Constraint | Line | Consequence |
| --- | --- | --- |
| `User.email @unique` | 146 | Unused at runtime: identity comes from the static `DEMO_SESSIONS` map, not from `User` rows. |
| `Product @@unique([tenantId, sku])` | 184 | Two tenants may reuse a SKU; a duplicate inside one tenant fails the insert and surfaces as a 500 (see README F8). |
| `Opportunity`, `Quote`, `SalesOrder`, `Invoice` `@@unique([id, tenantId])` | 219, 248, 315, 358 | **Never used.** No relation references `[id, tenantId]` and no query uses the generated `id_tenantId` selector (`grep -rn id_tenantId src prisma` finds nothing). Tenant safety comes entirely from `where: { tenantId, ... }` in the repositories. |
| `DealDeskCase.quoteId @unique` and `@@unique([quoteId, tenantId])` | 284, 293 | One case per quote. `createDealDeskCase()` upserts on `quoteId` (`src/repositories/quote-repository.ts:151-165`), so a re-submission overwrites the earlier case instead of failing. |
| `SalesOrder.quoteId @unique` | 299 | One order per quote. This is the only thing that stops a double finalize; the second attempt surfaces as a 500. |
| `ProvisioningRequest.orderId @unique` | 332 | One provisioning request per order; `createProvisioningRequest()` upserts on it (`src/repositories/order-repository.ts:79-91`). |
| `Invoice.orderId` (no unique) | 344 | Nothing in the schema stops a second invoice for the same order (README F7). |
| `QuoteApproval` (no unique on `quoteId` + `approverRole`) | 266-279 | Duplicate approval rows are possible under a double submit (README F10). |
| `Payment.reference` (no unique) | 367 | The same bank reference can be applied twice; there is no idempotency. |
| `Quote.amendmentOfOrderId String?` with no `@relation` | 228 | No foreign key: any string is stored (README F12). |
| `PriceRule.allowedTermMonths Json` | 196 | Only the API enforces "non-empty array of integers" (`src/lib/validation/catalog-schemas.ts:32`). The policy casts it with `as number[]` (`src/domain/quote-policy.ts:96`); a row edited directly in the database to a non-array would make `.includes` throw and return a 500. |
| All money columns are `Int` | e.g. 173, 234-236, 349-350, 365 | PostgreSQL `integer`, max 2,147,483,647 cents (about $21.4M). Quantity has no upper bound in `quoteLineInputSchema` (`src/lib/validation/quote-schemas.ts:16`), so 1,000,000 units at 9599 cents produces a total of 9,599,000,000 (Reproduced, C13), which the insert cannot store. |
| No `CHECK` constraints | none | `balanceCents >= 0`, `amountCents > 0` and `floorPriceCents <= basePriceCents` are enforced only (if at all) in Zod and service code. |

## Enum values the code never produces

Found by searching `src/` for each value outside `prisma/schema.prisma`.

| Enum | Values written by the code | Never written |
| --- | --- | --- |
| `OpportunityStage` | `DISCOVERY` (`src/services/opportunity-service.ts:45`) | `PROPOSAL`, `NEGOTIATION`, `COMMIT`, `CLOSED_WON`, `CLOSED_LOST` (no endpoint changes a stage) |
| `QuoteStatus` | all six | `APPROVED` is written but never committed as a final state (README F13) |
| `ApprovalType` | `FINANCE`, `LEGAL` | `DEAL_DESK` |
| `OrderStatus` | `DRAFT`, `ACTIVE` | `CANCELLED` (allowed by the `updateOrderStatus()` signature, `src/repositories/order-repository.ts:61`, but no caller) |
| `ProvisioningStatus` | `QUEUED` | `HANDED_OFF`, `FAILED` |
| `InvoiceStatus` | `ISSUED`, `PARTIALLY_PAID`, `PAID` | `DRAFT`, `VOID` |
| `RevenueEventType` | `PAYMENT_RECEIVED` | `PROVISIONING_COMPLETE`, `MANUAL_ADJUSTMENT` |
| `RevenueEventStatus` | `PENDING`, `READY_FOR_RECOGNITION` | `RECOGNIZED` |
| `WorkflowJobStatus` | `PENDING` | `RUNNING`, `SUCCEEDED`, `FAILED` |

## Fields that are written but never read (or never written)

- `PriceRule.financeApprovalDiscountPct`, `PriceRule.legalApprovalForNonStandardTerm`: validated and seeded, never read (README F5).
- `Product.standardTermMonths`, `Product.billingCadence`: stored (the catalog UI hard-codes them in its create payload, `src/components/catalog-workbench.tsx:42,44`), never read by pricing or display code.
- `Quote.exceptionReason`: stored, never read by any service or policy. The deal desk case `reason` is built from the computed reasons instead (`src/services/quote-service.ts:228`).
- `Quote.amendmentType`, `Quote.amendmentOfOrderId`: stored and written to the audit log, never read.
- `WorkflowJob.runAt`, `WorkflowJob.attempts`: `runAt` is written, nothing reads it; `attempts` is never mentioned outside the schema.
- `ProvisioningRequest.externalReference`, `RevenueEvent.recognizedAt`, `Payment.appliedAt`: never written by code (`appliedAt` only gets its default).
- `DealDeskCase.resolutionNote` is overloaded: at submit time it receives the *submitter's* note (`quote-service.ts:230`), and on resolution it is overwritten by the deal desk note (`src/repositories/quote-repository.ts:193-201`).
- `QuoteApproval.note` is overloaded the same way: the routing explanation written at creation is replaced by the approver's note when one is supplied (`quote-repository.ts:138-142`).

## Exercise

**Goal:** prove to yourself which tables are guarded by the database and which only by code.

1. For each of `SalesOrder`, `ProvisioningRequest`, `Invoice`, `QuoteApproval`, `Payment`, write down the column(s) that would have to be unique for a double request to fail safely.
2. Compare with the table above.

**Check:** you should find that only `SalesOrder.quoteId` and `ProvisioningRequest.orderId` are protected. For each of the other three, name the endpoint whose double submission creates a duplicate (`activate`, `submit`, `apply-payment`) and the line in `prisma/schema.prisma` where the missing constraint would go (344, 266-279, 367).
