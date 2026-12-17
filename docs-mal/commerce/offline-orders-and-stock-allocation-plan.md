# Offline Orders & Stock Allocation — Implementation Plan

**Source Requirements:** Offline orders and stock allocation (Draft v1, 24 November 2026)

---

## 1. Current State & Key Gaps

| Area | Current State | Gap vs. Requirements |
| :--- | :--- | :--- |
| **Stock allocation** | `Listing`-ന് `quantityTotal`, `quantityAvailable` (storefront), `offlineQuantity` (`apps/api/src/collections/commerce.ts`) എന്നിവയുണ്ട്. `createOfflineOrder` (`apps/api/src/offline/offline-orders.ts`) `offlineQuantity`-ൽ നിന്ന് മാത്രമേ കുറയ്ക്കുന്നുള്ളൂ, കൂടാതെ `adjustOfflineStock` (`apps/api/src/inventory/offline.ts`) `quantityAvailable`-ൽ നിന്ന് മാറ്റുന്നതിന് പകരം `quantityTotal`-ലേക്ക് ചേർക്കുകയാണ് ചെയ്യുന്നത്. | Offline orders-ഉം manual transfers-ഉം ഉടനടി storefront `quantityAvailable`-ൽ നിന്ന് കുറയ്ക്കണം (`quantityTotal` മാറ്റാതെ), open web reservations-ന് താഴെ പോകുന്ന moves block ചെയ്യണം, കൂടാതെ cancellation/reversal സമയത്ത് stock `quantityAvailable`-ലേക്ക് തിരികെ നൽകണം. |
| **Payment status** | `createOfflineOrder` `Order.status = 'COMPLETED'` എന്ന് hardcode ചെയ്തിരിക്കുന്നു. | Order recreate ചെയ്യാതെ തന്നെ follow-up payments (amount, method, date, reference), reason സഹിതമുള്ള cancellation എന്നിവയോടൊപ്പം `Pending`, `Part-paid`, `Paid`, `Cancelled` എന്നിവ support ചെയ്യണം. |
| **Customer & VAT details** | `Order` `offlineBuyerName`, `offlineBuyerEmail`, `offlineBuyerPhone` എന്നിവ മാത്രമേ store ചെയ്യുന്നുള്ളൂ. `apps/api/src/tax/order-source.ts`-ലെ `clientParty()` `order.buyer` മാത്രമേ വായിക്കുന്നുള്ളൂ (offline orders-ന് ഇത് `null` ആണ്). | Offline orders-ൽ optional ആയ `companyName`, `billingAddress`, `TRN` എന്നിവ capture ചെയ്യുകയും, invoices-ൽ മുഴുവൻ customer/VAT details, payment status, amount received, balance due എന്നിവ render ചെയ്യുകയും വേണം. |
| **Manual stock transfer & log** | `apps/web/src/admin/stock.ts` online, offline totals പ്രത്യേകം adjust ചെയ്യുന്നു; മാറ്റങ്ങൾ generic `AuditLog` JSON മാത്രമേ എഴുതുന്നുള്ളൂ. | Dedicated `StockMovement` log-ന്റെ പിന്തുണയോടെ quantity, direction, reason, optional external invoice/document reference എന്നിവയുള്ള വ്യക്തമായ **Storefront ↔ Offline** transfers ആവശ്യമാണ്. |

---

## 2. Schema & Data Model (`apps/api/src/collections/commerce.ts`)

1. **`Order` fields extend ചെയ്യുക (`source = 'OFFLINE'`-ന്):**
   - `offlineBuyerCompanyName`: `text({ db: { isNullable: true } })`
   - `offlineBuyerAddress`: `text({ ui: { displayMode: 'textarea' }, db: { nativeType: 'Text', isNullable: true } })`
   - `offlineBuyerTrn`: `text({ db: { isNullable: true } })`
   - `offlinePaymentStatus`: `select` (`PENDING` | `PART_PAID` | `PAID` | `CANCELLED`, non-offline orders-ന് nullable)
   - `offlineAmountReceivedMinor`: `integer({ defaultValue: 0, validation: { min: 0 } })`
   - `offlinePaymentDate`: `timestamp({ db: { isNullable: true } })`
   - `offlineHoldExpiresAt`: `timestamp({ db: { isNullable: true } })` *(optional, `Pending` offline orders-ന് Kulushi auto-release enable ചെയ്യുകയാണെങ്കിൽ)*

2. **`OfflinePayment` collection ചേർക്കുക (`Order`-ന്റെ child):**
   - `order`: `relationship({ ref: 'Order.offlinePayments', many: false })`
   - `amountMinor`: `integer({ validation: { isRequired: true, min: 1 } })`
   - `method`: `select` (`CASH` | `BANK_TRANSFER` | `CARD` | `CHEQUE` | `OTHER`)
   - `paidAt`: `timestamp({ validation: { isRequired: true } })`
   - `reference`: `text({ db: { isNullable: true } })`
   - `recordedBy`: `relationship({ ref: 'User', many: false })`

3. **`StockMovement` collection ചേർക്കുക:**
   - `listing`: `relationship({ ref: 'Listing.stockMovements', many: false })`
   - `order`: `relationship({ ref: 'Order', many: false })` *(nullable; offline order allocations/returns-നായി populate ചെയ്യുന്നു)*
   - `actor`: `relationship({ ref: 'User', many: false })`
   - `quantity`: `integer({ validation: { isRequired: true, min: 1 } })`
   - `direction`: `select` (`STOREFRONT_TO_OFFLINE` | `OFFLINE_TO_STOREFRONT` | `OFFLINE_SALE` | `OFFLINE_CANCEL_RETURN`)
   - `reason`: `text({ validation: { isRequired: true } })`
   - `documentReference`: `text({ db: { isNullable: true } })` *(ഉദാ: external/manual invoice number)*
   - `beforeAvailable`, `afterAvailable`, `beforeOffline`, `afterOffline`: `integer`

---

## 3. Stock Transfer & Safeguards (`apps/api/src/inventory/offline.ts`, `reservation.ts`)

1. **`transferStockPool` implement ചെയ്യുക:**
   - `withListingLock(listingId, ...)` (Redis distributed lock) acquire ചെയ്യുന്നു.
   - **`STOREFRONT_TO_OFFLINE`**:
     - `UPDATE Listing SET quantityAvailable = quantityAvailable - ?, offlineQuantity = offlineQuantity + ? WHERE id = ? AND quantityAvailable >= ?` atomically execute ചെയ്യുന്നു.
     - `quantityAvailable` ഇതിനകം തന്നെ `HELD` online reservations ഒഴിവാക്കുന്നതിനാൽ, open web holds-നെ ബാധിക്കുന്ന ഏതൊരു transfer-ഉം automatic ആയി reject ചെയ്യപ്പെടും.
     - `reconcileStockStatus(context, listingId)` (`ACTIVE` ↔ `SOLD_OUT`) call ചെയ്യുന്നു.
   - **`OFFLINE_TO_STOREFRONT`**:
     - `offlineRemaining = offlineQuantity - offlineSoldOf(listingId)` (open ആയ `PENDING` / `PART_PAID` / `PAID` offline orders ഉൾപ്പെടെ) പരിശോധിക്കുന്നു.
     - `UPDATE Listing SET offlineQuantity = offlineQuantity - ?, quantityAvailable = quantityAvailable + ? WHERE id = ? AND offlineQuantity >= ?` atomically execute ചെയ്യുന്നു (`offlineRemaining` വരെ മാത്രം).
     - `reconcileStockStatus(context, listingId)` call ചെയ്യുന്നു.
   - Flow-നുള്ളിൽ ഒരു `StockMovement` record-ഉം `AuditLog` entry-യും എഴുതുന്നു.

---

## 4. Offline Order Lifecycle (`apps/api/src/offline/offline-orders.ts`)

1. **`createOfflineOrder`:**
   - Inputs: `listingId`, `quantity`, `unitPriceMinor`/`totalPriceMinor`, `buyerName`, `buyerEmail`, `buyerPhone`, optional `buyerCompanyName`, `buyerAddress`, `buyerTrn`, `paymentStatus` (`PENDING` | `PART_PAID` | `PAID`), optional `amountReceivedMinor`, `paymentMethod`, `paymentDate`, `paymentReference`.
   - **Validation:**
     - `PENDING`: `amountReceivedMinor` `0` ആയിരിക്കണം (അല്ലെങ്കിൽ ഒഴിവാക്കണം).
     - `PART_PAID`: `0 < amountReceivedMinor < totalMinor`.
     - `PAID`: `amountReceivedMinor == totalMinor` (ഒഴിവാക്കിയാൽ default).
   - **Stock removal:** `withListingLock`-നുള്ളിൽ total sellable stock (`offlineRemaining + quantityAvailable`) പരിശോധിക്കുന്നു. `offlineRemaining < quantity` ആണെങ്കിൽ, ആദ്യം `quantityAvailable` → `offlineQuantity`-ലേക്ക് കുറവുള്ളത് transfer ചെയ്യുന്നു, തുടർന്ന് `Order`-ഉം `OrderItem`-ഉം create ചെയ്യുകയും `StockMovement` (`OFFLINE_SALE`) log ചെയ്യുകയും ചെയ്യുന്നു.
   - **Order status mapping:**
     - `PENDING` അല്ലെങ്കിൽ `PART_PAID` → `Order.status = 'PENDING'`
     - `PAID` → `Order.status = 'COMPLETED'`
   - `amountReceivedMinor > 0` ആണെങ്കിൽ ഒരു `OfflinePayment` record create ചെയ്യുന്നു.
   - Invoice generation queue ചെയ്യുന്നു (`enqueueOrderIntegrationEvents`).

2. **`recordOfflineOrderPayment`:**
   - `order.source === 'OFFLINE'`, `order.status !== 'CANCELLED'` എന്നിവ validate ചെയ്യുന്നു.
   - `amountMinor > 0`, `offlineAmountReceivedMinor + amountMinor <= totalMinor` എന്നിവ validate ചെയ്യുന്നു.
   - `OfflinePayment` create ചെയ്യുന്നു, `offlineAmountReceivedMinor` update ചെയ്യുന്നു, കൂടാതെ transition ചെയ്യുന്നു:
     - `offlinePaymentStatus = newTotal >= totalMinor ? 'PAID' : 'PART_PAID'`
     - `PAID` ആണെങ്കിൽ, `Order.status` `'PENDING'`-ൽ നിന്ന് `'COMPLETED'`-ലേക്ക് മാറ്റുന്നു.
   - `AuditLog` എഴുതുകയും invoice/Zoho sync update trigger ചെയ്യുകയും ചെയ്യുന്നു.

3. **`cancelOfflineOrder`:**
   - `cancellationReason` (ഉദാ: `STAFF_CANCELLED` / `CUSTOMER_REQUESTED` / `OTHER`), `cancellationDetail` എന്നിവ ആവശ്യമാണ്.
   - `withListingLock`-നുള്ളിൽ `Order.status = 'CANCELLED'`, `offlinePaymentStatus = 'CANCELLED'`, `cancelledAt = now` എന്നിങ്ങനെ transition ചെയ്യുന്നു.
   - Order-ന്റെ `quantity` `offlineQuantity`-ൽ നിന്ന് തിരികെ `quantityAvailable`-ലേക്ക് (`OFFLINE_TO_STOREFRONT` / `OFFLINE_CANCEL_RETURN`) മാറ്റുകയും `StockMovement` + `AuditLog` log ചെയ്യുകയും ചെയ്യുന്നു.

---

## 5. Invoices & Tax Documents (`apps/api/src/tax/order-source.ts`, `apps/api/src/integrations/zoho/outbox.ts`)

1. **`apps/api/src/tax/order-source.ts`-ൽ `clientParty()` update ചെയ്യുക:**
   - `offlineBuyerName`, `offlineBuyerEmail`, `offlineBuyerPhone`, `offlineBuyerCompanyName`, `offlineBuyerAddress`, `offlineBuyerTrn`, `offlinePaymentStatus`, `offlineAmountReceivedMinor`, `totalMinor` എന്നിവ query ചെയ്യുക.
   - `order.buyer` `null` ആയിരിക്കുമ്പോൾ (`source === 'OFFLINE'`), `offlineBuyerCompanyName || offlineBuyerName`, `offlineBuyerAddress`, `offlineBuyerTrn`, `offlineBuyerEmail` എന്നിവയിൽ നിന്ന് `DocumentParty` നിർമ്മിക്കുക.
2. **Invoice PDF rendering (`apps/api/src/tax/`):**
   - Customer company name, billing address, TRN (ഉണ്ടെങ്കിൽ), payment status (`Pending` / `Part-paid` / `Paid`), amount received, balance due (`totalMinor - offlineAmountReceivedMinor`) എന്നിവ display ചെയ്യുക.
3. **Zoho Books sync (`apps/api/src/integrations/zoho/outbox.ts`):**
   - Zoho Books contacts-ഉം invoices-ഉം create/update ചെയ്യുമ്പോൾ `offlineBuyerCompanyName`, `offlineBuyerAddress`, `offlineBuyerTrn` എന്നിവ ഉൾപ്പെടുത്താൻ `withOfflineBuyer()` update ചെയ്യുക.

---

## 6. GraphQL API & Admin UI

1. **GraphQL (`apps/api/src/graphql/offline-order-mutations.ts`):**
   - VAT + payment status/amount/date args ഉപയോഗിച്ച് `createOfflineOrder` update ചെയ്യുക.
   - `recordOfflineOrderPayment(orderId, amountMinor, method, paidAt, reference)` ചേർക്കുക.
   - `cancelOfflineOrder(orderId, reason, detail)` ചേർക്കുക.
   - `transferListingStock(listingId, quantity, direction, reason, documentReference)` ചേർക്കുക.
   - `stockMovements(listingId)` query ചേർക്കുക.

2. **Admin UI (`apps/web/`):**
   - **New Offline Order (`apps/web/src/components/offline-order-form.tsx`):**
     - Optional ആയ Company Name, Billing Address, TRN fields ചേർക്കുക.
     - Payment Status (`Pending` / `Part-paid` / `Paid`), Amount Received (`Part-paid`-ന് കാണിക്കുന്നത്), Payment Method, Payment Date, Reference എന്നിവ ചേർക്കുക.
     - Staff-ന് storefront stock-ൽ നിന്ന് നേരിട്ട് വിൽക്കാൻ കഴിയുന്ന തരത്തിൽ combined availability (`offlineRemaining + quantityAvailable`) കാണിക്കുക.
   - **Order Detail (`apps/web/app/admin/orders/[id]/page.tsx`):**
     - Offline customer + VAT details, payment status badge, amount received, balance due, `OfflinePayment` history എന്നിവ display ചെയ്യുക.
     - **Record payment** form (`Pending` / `Part-paid` orders-ന്), reason സഹിതമുള്ള **Cancel order** modal/form എന്നിവ ചേർക്കുക.
   - **Listing Stock Management (`apps/web/app/admin/listings/listing-form.tsx`, `apps/web/src/admin/stock.ts`):**
     - Quantity, direction, reason, invoice/document reference എന്നിവയോടുകൂടിയ **Transfer stock (Storefront ↔ Offline)** form ചേർക്കുക.
     - ആര്, എപ്പോൾ, direction, quantity, reason/invoice reference എന്നിവ കാണിക്കുന്ന **Stock Movement Log** table ചേർക്കുക.

---

## 7. Open Decisions & Verification

- **Open Point (Kulushi confirm ചെയ്യേണ്ടത്):** `Pending` offline orders നിശ്ചിത timeout-ന് ശേഷം (ഉദാ: `apps/api/src/jobs/index.ts`-ലെ scheduled job വഴി 24–48 മണിക്കൂറിന് ശേഷം) automatic ആയി stock release ചെയ്യണോ, അതോ manual ആയി pay ചെയ്യുകയോ cancel ചെയ്യുകയോ ചെയ്യുന്നത് വരെ hold ചെയ്തിടണോ എന്ന്.
- **Verification (Acceptance Checks):**
  1. `Pending` offline order ഉടനടി storefront `quantityAvailable`-ൽ നിന്ന് stock നീക്കം ചെയ്യുന്നു.
  2. Order recreate ചെയ്യാതെ തന്നെ `recordOfflineOrderPayment` വഴി `Pending` → `Part-paid` → `Paid` എന്നിങ്ങനെ transition ചെയ്യുന്നു.
  3. Company offline order invoice-ൽ company name, billing address, TRN, payment status, amount received, balance due എന്നിവ render ചെയ്യുന്നു.
  4. Manual `STOREFRONT_TO_OFFLINE` transfer കൃത്യമായ അളവിൽ `quantityAvailable` കുറയ്ക്കുന്നു, open web `HELD` reservations ലംഘിക്കുകയാണെങ്കിൽ block ചെയ്യുന്നു, കൂടാതെ external invoice reference സഹിതം `StockMovement` log ചെയ്യുന്നു.
  5. ഒരു offline order cancel ചെയ്യുന്നത് `quantityAvailable`-ലേക്ക് quantity restore ചെയ്യുകയും reason log ചെയ്യുകയും ചെയ്യുന്നു.
