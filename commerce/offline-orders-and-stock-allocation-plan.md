# Offline Orders & Stock Allocation — Implementation Plan

**Source Requirements:** Offline orders and stock allocation (Draft v1, 24 November 2026)

---

## 1. Current State & Key Gaps

| Area | Current State | Gap vs. Requirements |
| :--- | :--- | :--- |
| **Stock allocation** | `Listing` has `quantityTotal`, `quantityAvailable` (storefront), and `offlineQuantity` (`apps/api/src/collections/commerce.ts`). `createOfflineOrder` (`apps/api/src/offline/offline-orders.ts`) only deducts from `offlineQuantity`, and `adjustOfflineStock` (`apps/api/src/inventory/offline.ts`) adds to `quantityTotal` instead of moving from `quantityAvailable`. | Offline orders and manual transfers must immediately deduct from storefront `quantityAvailable` (without changing `quantityTotal`), block moves that would dip below open web reservations, and return stock to `quantityAvailable` on cancellation/reversal. |
| **Payment status** | `createOfflineOrder` hardcodes `Order.status = 'COMPLETED'`. | Must support `Pending`, `Part-paid`, `Paid`, and `Cancelled`, with follow-up payments (amount, method, date, reference) and cancellation with a reason—without recreating the order. |
| **Customer & VAT details** | `Order` only stores `offlineBuyerName`, `offlineBuyerEmail`, and `offlineBuyerPhone`. `clientParty()` in `apps/api/src/tax/order-source.ts` only reads `order.buyer` (which is `null` for offline orders). | Must capture optional `companyName`, `billingAddress`, and `TRN` on offline orders, and render full customer/VAT details, payment status, amount received, and balance due on invoices. |
| **Manual stock transfer & log** | `apps/web/src/admin/stock.ts` adjusts online and offline totals independently; changes only write generic `AuditLog` JSON. | Need explicit **Storefront ↔ Offline** transfers with quantity, direction, reason, and optional external invoice/document reference, backed by a dedicated `StockMovement` log. |

---

## 2. Schema & Data Model (`apps/api/src/collections/commerce.ts`)

1. **Extend `Order` fields (for `source = 'OFFLINE'`):**
   - `offlineBuyerCompanyName`: `text({ db: { isNullable: true } })`
   - `offlineBuyerAddress`: `text({ ui: { displayMode: 'textarea' }, db: { nativeType: 'Text', isNullable: true } })`
   - `offlineBuyerTrn`: `text({ db: { isNullable: true } })`
   - `offlinePaymentStatus`: `select` (`PENDING` | `PART_PAID` | `PAID` | `CANCELLED`, nullable for non-offline orders)
   - `offlineAmountReceivedMinor`: `integer({ defaultValue: 0, validation: { min: 0 } })`
   - `offlinePaymentDate`: `timestamp({ db: { isNullable: true } })`
   - `offlineHoldExpiresAt`: `timestamp({ db: { isNullable: true } })` *(optional, if Kulushi enables auto-release for `Pending` offline orders)*

2. **Add `OfflinePayment` collection (child of `Order`):**
   - `order`: `relationship({ ref: 'Order.offlinePayments', many: false })`
   - `amountMinor`: `integer({ validation: { isRequired: true, min: 1 } })`
   - `method`: `select` (`CASH` | `BANK_TRANSFER` | `CARD` | `CHEQUE` | `OTHER`)
   - `paidAt`: `timestamp({ validation: { isRequired: true } })`
   - `reference`: `text({ db: { isNullable: true } })`
   - `recordedBy`: `relationship({ ref: 'User', many: false })`

3. **Add `StockMovement` collection:**
   - `listing`: `relationship({ ref: 'Listing.stockMovements', many: false })`
   - `order`: `relationship({ ref: 'Order', many: false })` *(nullable; populated for offline order allocations/returns)*
   - `actor`: `relationship({ ref: 'User', many: false })`
   - `quantity`: `integer({ validation: { isRequired: true, min: 1 } })`
   - `direction`: `select` (`STOREFRONT_TO_OFFLINE` | `OFFLINE_TO_STOREFRONT` | `OFFLINE_SALE` | `OFFLINE_CANCEL_RETURN`)
   - `reason`: `text({ validation: { isRequired: true } })`
   - `documentReference`: `text({ db: { isNullable: true } })` *(e.g. external/manual invoice number)*
   - `beforeAvailable`, `afterAvailable`, `beforeOffline`, `afterOffline`: `integer`

---

## 3. Stock Transfer & Safeguards (`apps/api/src/inventory/offline.ts`, `reservation.ts`)

1. **Implement `transferStockPool`:**
   - Acquires `withListingLock(listingId, ...)` (Redis distributed lock).
   - **`STOREFRONT_TO_OFFLINE`**:
     - Atomically executes `UPDATE Listing SET quantityAvailable = quantityAvailable - ?, offlineQuantity = offlineQuantity + ? WHERE id = ? AND quantityAvailable >= ?`.
     - Because `quantityAvailable` already excludes `HELD` online reservations, any transfer that would encroach on open web holds is automatically rejected.
     - Calls `reconcileStockStatus(context, listingId)` (`ACTIVE` ↔ `SOLD_OUT`).
   - **`OFFLINE_TO_STOREFRONT`**:
     - Checks `offlineRemaining = offlineQuantity - offlineSoldOf(listingId)` (including open `PENDING` / `PART_PAID` / `PAID` offline orders).
     - Atomically executes `UPDATE Listing SET offlineQuantity = offlineQuantity - ?, quantityAvailable = quantityAvailable + ? WHERE id = ? AND offlineQuantity >= ?` (only up to `offlineRemaining`).
     - Calls `reconcileStockStatus(context, listingId)`.
   - Writes a `StockMovement` record and `AuditLog` entry inside the flow.

---

## 4. Offline Order Lifecycle (`apps/api/src/offline/offline-orders.ts`)

1. **`createOfflineOrder`:**
   - Inputs: `listingId`, `quantity`, `unitPriceMinor`/`totalPriceMinor`, `buyerName`, `buyerEmail`, `buyerPhone`, optional `buyerCompanyName`, `buyerAddress`, `buyerTrn`, `paymentStatus` (`PENDING` | `PART_PAID` | `PAID`), optional `amountReceivedMinor`, `paymentMethod`, `paymentDate`, `paymentReference`.
   - **Validation:**
     - `PENDING`: `amountReceivedMinor` must be `0` (or omitted).
     - `PART_PAID`: `0 < amountReceivedMinor < totalMinor`.
     - `PAID`: `amountReceivedMinor == totalMinor` (default if omitted).
   - **Stock removal:** Inside `withListingLock`, checks total sellable stock (`offlineRemaining + quantityAvailable`). If `offlineRemaining < quantity`, transfers the shortfall from `quantityAvailable` → `offlineQuantity` first, then creates the `Order` and `OrderItem` and logs `StockMovement` (`OFFLINE_SALE`).
   - **Order status mapping:**
     - `PENDING` or `PART_PAID` → `Order.status = 'PENDING'`
     - `PAID` → `Order.status = 'COMPLETED'`
   - Creates an `OfflinePayment` record if `amountReceivedMinor > 0`.
   - Queues invoice generation (`enqueueOrderIntegrationEvents`).

2. **`recordOfflineOrderPayment`:**
   - Validates `order.source === 'OFFLINE'` and `order.status !== 'CANCELLED'`.
   - Validates `amountMinor > 0` and `offlineAmountReceivedMinor + amountMinor <= totalMinor`.
   - Creates `OfflinePayment`, updates `offlineAmountReceivedMinor`, and transitions:
     - `offlinePaymentStatus = newTotal >= totalMinor ? 'PAID' : 'PART_PAID'`
     - If `PAID`, transitions `Order.status` from `'PENDING'` to `'COMPLETED'`.
   - Writes `AuditLog` and triggers invoice/Zoho sync update.

3. **`cancelOfflineOrder`:**
   - Requires `cancellationReason` (e.g. `STAFF_CANCELLED` / `CUSTOMER_REQUESTED` / `OTHER`) and `cancellationDetail`.
   - Inside `withListingLock`, transitions `Order.status = 'CANCELLED'`, `offlinePaymentStatus = 'CANCELLED'`, `cancelledAt = now`.
   - Returns the order’s `quantity` from `offlineQuantity` back to `quantityAvailable` (`OFFLINE_TO_STOREFRONT` / `OFFLINE_CANCEL_RETURN`) and logs `StockMovement` + `AuditLog`.

---

## 5. Invoices & Tax Documents (`apps/api/src/tax/order-source.ts`, `apps/api/src/integrations/zoho/outbox.ts`)

1. **Update `clientParty()` in `apps/api/src/tax/order-source.ts`:**
   - Query `offlineBuyerName`, `offlineBuyerEmail`, `offlineBuyerPhone`, `offlineBuyerCompanyName`, `offlineBuyerAddress`, `offlineBuyerTrn`, `offlinePaymentStatus`, `offlineAmountReceivedMinor`, `totalMinor`.
   - When `order.buyer` is `null` (`source === 'OFFLINE'`), build `DocumentParty` from `offlineBuyerCompanyName || offlineBuyerName`, `offlineBuyerAddress`, `offlineBuyerTrn`, and `offlineBuyerEmail`.
2. **Invoice PDF rendering (`apps/api/src/tax/`):**
   - Display customer company name, billing address, TRN (when present), payment status (`Pending` / `Part-paid` / `Paid`), amount received, and balance due (`totalMinor - offlineAmountReceivedMinor`).
3. **Zoho Books sync (`apps/api/src/integrations/zoho/outbox.ts`):**
   - Update `withOfflineBuyer()` to include `offlineBuyerCompanyName`, `offlineBuyerAddress`, and `offlineBuyerTrn` when creating/updating Zoho Books contacts and invoices.

---

## 6. GraphQL API & Admin UI

1. **GraphQL (`apps/api/src/graphql/offline-order-mutations.ts`):**
   - Update `createOfflineOrder` with VAT + payment status/amount/date args.
   - Add `recordOfflineOrderPayment(orderId, amountMinor, method, paidAt, reference)`.
   - Add `cancelOfflineOrder(orderId, reason, detail)`.
   - Add `transferListingStock(listingId, quantity, direction, reason, documentReference)`.
   - Add `stockMovements(listingId)` query.

2. **Admin UI (`apps/web/`):**
   - **New Offline Order (`apps/web/src/components/offline-order-form.tsx`):**
     - Add optional Company Name, Billing Address, and TRN fields.
     - Add Payment Status (`Pending` / `Part-paid` / `Paid`), Amount Received (shown for `Part-paid`), Payment Method, Payment Date, and Reference.
     - Show combined availability (`offlineRemaining + quantityAvailable`) so staff can sell from storefront stock directly.
   - **Order Detail (`apps/web/app/admin/orders/[id]/page.tsx`):**
     - Display offline customer + VAT details, payment status badge, amount received, balance due, and `OfflinePayment` history.
     - Add **Record payment** form (for `Pending` / `Part-paid` orders) and **Cancel order** modal/form with reason.
   - **Listing Stock Management (`apps/web/app/admin/listings/listing-form.tsx`, `apps/web/src/admin/stock.ts`):**
     - Add **Transfer stock (Storefront ↔ Offline)** form with quantity, direction, reason, and invoice/document reference.
     - Add **Stock Movement Log** table showing who, when, direction, quantity, and reason/invoice reference.

---

## 7. Open Decisions & Verification

- **Open Point (Kulushi to confirm):** Whether `Pending` offline orders should auto-release stock after a configurable timeout (e.g. 24–48 hours via a scheduled job in `apps/api/src/jobs/index.ts`), or remain held until manually paid or cancelled.
- **Verification (Acceptance Checks):**
  1. `Pending` offline order removes stock from storefront `quantityAvailable` immediately.
  2. Order transitions `Pending` → `Part-paid` → `Paid` via `recordOfflineOrderPayment` without recreating the order.
  3. Company offline order invoice renders company name, billing address, TRN, payment status, amount received, and balance due.
  4. Manual `STOREFRONT_TO_OFFLINE` transfer reduces `quantityAvailable` by exact quantity, blocks if it would breach open web `HELD` reservations, and logs `StockMovement` with external invoice reference.
  5. Cancelling an offline order restores quantity to `quantityAvailable` and logs the reason.
