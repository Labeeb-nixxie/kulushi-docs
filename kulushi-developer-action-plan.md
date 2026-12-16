# Kulushi Admin Reports & Dashboard — Developer Action Plan

> **Goal in one sentence:** Replace the current flat-10% marketplace reports with a **single immutable, multi-currency, VAT-compliant ledger** that supports both **Principal Resale (Model C)** and **Agent Listings (Models A/B)**, tracks **cost + retroactive supplier commissions + FX**, syncs with **Stripe & Zoho Books**, and powers **5 reports + 1 unified dashboard** for the accountant sign-off.

---

## 0. Stop & Confirm First (Blockers Before Coding)

Do **not** guess these rules — get written confirmation from the **Owner** and **Accountant** first:

### Owner Decisions Needed
1. **Supplier commission VAT base (Page 9):** Is supplier-paid commission (e.g. Ethara 7%) calculated on purchase price **including** or **excluding** VAT?
2. **Stripe & Service fee placement (Page 9):** Should Stripe fee and Service fee appear as a cost against each **order line**, or only in the **Settlement statement**?
3. **Historic EUR/USD orders (Page 9):** Should past EUR/USD sales be restated in AED using the **actual settled Stripe AED amount**?
4. **4.5% Service component formula on Model C (Page 25):** Confirm dividing by `0.955` (4.5% of customer price = `1,209.42`) vs multiplying by `1.045` (`1,206.98`).
5. **Default FX buffer % per currency (Page 16):** Confirm default buffer % for `USD`, `EUR`, `GBP`.

### Accountant Decisions Needed
1. **Model A vs B mixing (Page 10, 24):** Confirm mixing Model A and Model B across seller listings is allowed (default is Model B).
2. **Variable customer commission on seller listings (Page 1, 10):** Can Kulushi add a variable commission on top of seller price beyond 4.5% Service Fee, and how is it taxed?
3. **Supplier-paid volume commission (e.g. Ethara 7%) (Page 10, 24):** Is it a purchase price reduction (supplier credit note) or an invoice from Kulushi, and what is its VAT treatment?
4. **XS2 API resale model (Page 26):** Confirm API-fed XS2 resale is treated as **Model C** under the XS2 agreement.
5. **Foreign-event VAT (Page 10, 25):** How should non-UAE VAT (e.g. Qatar GP) be handled before those listings go live?
6. **UAE E-Invoicing (PINT AE / Peppol) (Page 20):** Confirm Kulushi's phase, Accredited Service Provider, Zoho Books support, and in-scope documents.

---

## 1. Phase 1 — Database & Immutable Ledger Foundation

### Core Architecture Rules
- **Single source of truth:** Dashboard tiles, UI reports, Excel/CSV, and PDF exports must all query the **exact same ledger views** — never calculate totals separately in UI or export code.
- **Immutable ledger:** Never `UPDATE` or `DELETE` financial rows (sales, refunds, credit notes, payouts). Corrections are **new adjustment rows** referencing the original row (`who`, `when`, `why`).
- **Dual-currency storage:** Every money column stores `originalAmount` + `originalCurrency` + `aedAmount` + `fxRate` + `fxDate` + `isEstimatedFx`. **Never sum across currencies.**

### Schema Updates (9 Entities — Page 5)
1. **Provider / Supplier**
   - `type` (`OWN` / `VENDOR`), `operatingModel` (`A` / `B` / `C`), `defaultCommissionIncludedPct`, `defaultCommissionAddedType` (`PCT` / `FIXED`), `defaultCommissionAddedValue`, `defaultCommissionBasis`, `whoCollects` (`KULUSHI` / `SUPPLIER`), `defaultVatTreatment`, `payoutTerms`, `sourceLabel` (e.g. `"XS2 Events"`, `"Ethara"`), `isTest` / `isActive` flags.
2. **Listing**
   - `productCategory` (`TICKET`, `CHAUFFEUR`, `YACHT`, `TRAVEL`, `EXPERIENCE`, `OTHER`)
   - `stockType` (`OWN_STOCK` / `VENDOR_STOCK`), `operatingModel` (`A` / `B` / `C`), `supplierId`
   - **Mandatory cost:** `costPerUnit`, `costCurrency`, `costSource` (`MANUAL` / `SUPPLIER_INVOICE` / `LIVE_API`), `supplierInvoiceRef`, `isEstimatedCost` (for pre-sales) — **block publishing & checkout if cost is missing** (except flagged pre-sales with estimated cost).
   - Pricing: `commissionIncludedPct`, `commissionAddedType`, `commissionAddedValue`, `roundingRule` (`1`, `5`, `10` AED), `isFixedPrice` (ignore API changes).
   - VAT & Jurisdiction: `country` (required), `serviceType` (required for VAT default), `vatTreatmentCode` (`STANDARD_5`, `ZERO_RATED`, `EXEMPT`, `OUTSIDE_UAE`, `NO_VAT`), `inputVatRecoverable` (boolean), `sellerVatStatus`, `sellerTrn`, `sellerResidency`, `noUaeEstablishmentEvidence`.
3. **Order Line (Snapshot at Sale)**
   - `orderRef`, `lineId`, `channel` (`ONLINE` / `OFFLINE`), `quantity` (distinct from order count)
   - Snapshot fields: `unitCost`, `costCurrency`, `costAed`, `unitSalePrice`, `saleCurrency` (AED for all new orders), `fxRate`, `fxDate`, `fxBufferPct`, `isEstimatedFx`
   - Price build-up: `commissionAddedAmount`, `serviceFee`, `serviceFeeWaived`, `cardFee`
   - VAT: `vatTreatmentCode`, `outputVatAed`, `inputVatAed`, `reverseChargeOutputAed`, `reverseChargeInputAed`, `zeroRatingReason`
   - Commission & Payout: **derive `expectedCommission` from live rate while `Accrued`**, freeze on `Confirmed`; `commissionStatus` (`ACCRUED`, `CONFIRMED`, `INVOICED`, `RECEIVED`), `vendorAmountOwed` (`0` for Own Stock!)
   - `grossProfitOrLoss` (with & without VAT), `fxGainOrLoss`
4. **Commission Rate History**
   - `scope` (`PROVIDER` / `LISTING` / `LINE`), `targetId`, `oldRate`, `newRate`, `changedBy`, `changedAt`, `reason`
5. **Commission Statement**
   - `providerId`, `period`, `finalRate`, `finalAmount`, `status` (`ACCRUED` / `CONFIRMED` / `INVOICED` / `RECEIVED`), `invoiceNo`, `bankReceiptRef`
6. **Payment (Stripe + Offline)**
   - `orderRef`, `paymentMethod` (`STRIPE_CARD`, `PAYMENT_LINK`, `CASH`, `BANK_TRANSFER`), `stripeChargeId`, `stripeFee`, `stripePayoutId`, `payoutDate`, `netSettledAed`
7. **Document (Immutable Sequential Register)**
   - `type` (`INVOICE` / `CREDIT_NOTE`), `documentNumber` (unbroken sequence — flag any gaps!), `supplierType` (`KULUSHI` / `SELLER`), `linkedOrderRef`, `date`, `netAmount`, `vatAmount`, `grossAmount`, `zohoId`, `zohoSyncStatus` (`SYNCED` / `PENDING` / `FAILED`)
8. **Payout Register**
   - `payoutRef`, `providerId`, `amount`, `currency`, `bankTransferDate`, `ordersCovered[]`
9. **Tax Period**
   - `startDate`, `endDate`, `status` (`OPEN` / `FILED`), `vatPayable` — **lock figures on `FILED`**, post later adjustments in the next open period with reference.

---

## 2. Phase 2 — Pricing Engine, FX & Checkout Rules

1. **AED-only customer display & checkout (Page 16):**
   - Fetch FX rates on an hourly schedule (`AED`, `USD`, `EUR`, `GBP` + extensible), store every rate with timestamp.
   - Apply configurable **FX buffer %** per currency to converted cost.
   - Apply listing `commissionAdded` + `4.5%` service component + UAE `5%` VAT (only if event is in UAE), then round (`1` / `5` / `10` AED).
   - Lock AED price for the checkout session and store original currency + FX snapshot on the order line.
2. **Live API pricing (e.g. XS2) (Page 15):**
   - Auto-recalculate displayed AED price when supplier API cost changes (unless `isFixedPrice = true`, in which case alert if cost > sale price).
   - Log every price change (`oldCost`, `newCost`, `oldSalePrice`, `newSalePrice`).
3. **FX settlement & Gain/Loss (Page 12, 16):**
   - Replace `estimated` AED on order/settlement when Stripe payout settles (`netSettledAed`), and record the difference as a separate `fxGainOrLoss` line (never distort product margin).
   - Record actual AED bank transfer cost when paying foreign-currency suppliers and report realised FX gain/loss.
4. **Offline Orders & Off-Platform Deals (Page 17–18):**
   - Support creating offline orders on listed stock (moves stock online → offline, records cash/bank/payment link, tracks cash register until banked).
   - Support expiring AED Stripe payment links for offline orders.
   - Support 3 off-platform deal money flows (`Client pays supplier direct`, `Kulushi collects & pays supplier`, `Kulushi collects on behalf of supplier`).
5. **Pre-sales & Refunds (Page 18–19):**
   - Allow pre-sales with `isEstimatedCost = true` (flagged on dashboard) and restate P&L when real supplier invoice cost is entered.
   - Record refunds, cancellations, and Stripe chargebacks/disputes with credit notes and who bears the loss.

---

## 3. Phase 3 — Commission Lifecycle & Retroactive Rate Edits

1. **Live rate recalculation (Page 3–4):**
   - While `commissionStatus === 'ACCRUED'`, compute `expectedCommission` dynamically from the current provider/listing/line rate.
   - Changing a rate at provider level must immediately recalculate **all unsettled (`ACCRUED`) lines** for that provider (including already-sold lines) and update the dashboard on the same page load.
2. **Locking & Credit Notes:**
   - `CONFIRMED` and `INVOICED` lines are **locked** from rate edits.
   - Editing an `INVOICED` line requires issuing a **credit note + re-invoice**.
3. **Rate edit UI (Commission Accrual report):**
   - Add a rate-change control with a **before/after total preview**, mandatory `reason` field, and full audit log.

---

## 4. Phase 4 — VAT, Document Generation & Zoho Books Sync

1. **VAT Calculation Engine (Pages 21–24):**
   - **Tax point = customer payment date** (not event date or payout date).
   - Implement item-level VAT matrix (UAE event 5%/unregistered/blocked overseas seller, outside UAE, yacht waters, chauffeur point-to-point exempt / hourly 5% / cross-border 0% / outside UAE).
   - **Models A & B:** Seller item is a **liability** (not revenue); Kulushi reports output VAT only on Service Fee (5%) and Commission (5% UAE / 0% overseas with onboarding evidence).
   - **Model C:** Full resale price is revenue + output VAT; recoverable input VAT on UAE-registered purchases; reverse charge (`output + input`) on UAE items from overseas suppliers.
2. **Invoices & Credit Notes (Pages 23, 26):**
   - Never combine Seller's item + Kulushi's Service Fee on one customer invoice.
   - Auto-select **Simplified Tax Invoice** (`<= AED 10,000` or unregistered buyer) vs **Full Tax Invoice** (`> AED 10,000` and VAT-registered buyer).
   - Print `"Source: <Supplier Name>"` (e.g. `"Source: XS2 Events"`) on Model C invoices & credit notes.
   - Enforce 14-day issuance window for seller settlements/invoices/credit notes.
   - Include all **PINT AE (Peppol) e-invoicing fields** in the document data model.
3. **Zoho Books Sync & Daily Check (Page 20):**
   - Store `zohoId` + `zohoSyncStatus` on every document; map COGS and revenue accounts by `productCategory`.
   - Run a **daily reconciliation job** comparing platform period totals against Zoho Books and alerting on mismatches/failures.

---

## 5. Phase 5 — Build the 5 Reports, Exports & Dashboard

### Shared Report & Export Requirements (Pages 6, 11–12)
- **Persistent filter bar:** Date range, Tax period, Provider, Supplier, Event, Product category, Stock type, Commercial model, Channel (`ONLINE`/`OFFLINE`), Currency, Status, + **"Include test/inactive providers"** toggle (default OFF).
- **Currency display:** Original currency + AED equivalent; totals grouped **by currency** + converted AED total. Count **orders** and **tickets** separately.
- **Excel / CSV:** One header row, one row per record, no merged cells, no top summary block; separate `Summary` sheet by currency; include all on-screen columns + all reference IDs (`orderRef`, `lineId`, `providerId`, `stripeChargeId`, `stripePayoutId`, `payoutRef`, `invoiceNo`, `creditNoteNo`).
- **PDF:** Landscape, fit-to-1-page-wide, repeating header, page numbers + timestamp, wrap text instead of dropping/truncating columns.
- **Control totals:** Every report must print pass/fail reconciliation checks at the bottom (e.g., `Line report == Settlement`, `Sales ledger == Zoho invoices`, `Stripe payouts == Bank receipts`, `Reports == Dashboard`).

### The 5 Reports
1. **Profit & Loss by Line** (replaces *Commission detail*): P&L per order line (with/without VAT), cost (own stock only), live expected commission, net result, vendor owed (vendor stock only).
2. **Commission Accrual**: Grouped by provider & event, showing expected/confirmed/invoiced/received, rate history, and live rate-override control with preview.
3. **Settlement Statement** (corrected): One row per order, tied by `orderRef`, showing gross, service fee, card fee, Stripe fee, net received, Stripe charge/payout IDs, invoice/credit note numbers, refund status, and true `Owed to vendors` (excluding own stock!).
4. **VAT Report**: By payment date & tax period, split by Model A/B vs Model C, showing output VAT, recoverable input VAT, reverse charge, non-recoverable VAT, net VAT payable/retained, with document drill-down + period close lock + **Accountant Pack** one-click download.
5. **Reconciliation Export**: 5-tab/section period pack (`Money in`, `Money out`, `Commission receipts`, `Documents`, `Exceptions` with reconciled/unreconciled flags).

### Unified Dashboard (Pages 7–8, 12–13)
- Default period: current event (switchable to any range), every tile drills down to its underlying report rows:
  1. **Alerts Strip** (red/amber clickable counts: sold below cost, missing cost, estimated cost pre-sales, estimated FX unsettled, supplier TBC, commission awaiting confirmation/invoiced unpaid, missing Stripe/invoice/credit note, missing VAT treatment, overseas seller missing evidence, FX rate moved beyond buffer).
  2. **Position Row** (Sales by currency & AED, Realised P&L ex-VAT, Expected commission, Net position).
  3. **Cash Row** (Received in bank, Pending in Stripe, Cash in register, Owed out to vendors/suppliers).
  4. **Commission Row** (Expected, Confirmed, Received, Outstanding by supplier).
  5. **VAT Row** (Output, Recoverable input, Net payable for open period).
  6. **Stock Row** (Remaining tickets, Cost tied up, **Sell-out break-even price per listing**).
  7. **Reconciliation Row** (Matched vs Exceptions count).

---

## 6. Priority 2 Backlog (After Accountant Sign-Off on Release 1 — Page 19)
- Unsold / expired stock write-off as loss after event.
- Before-event vs after-event cash view for money received before the event.
- Referral & agent fees cost field per line.
- Bundles (split revenue, cost, supplier, and VAT per component).
- Other event costs (delivery, hospitality, fuel, staff) attached to event P&L.
- Third-party vendor payout holds until after the event (liability tracking).

---

## 7. Release 1 Acceptance Checklist (Page 9 & 19)
- [ ] Changing Ethara rate 7% → 8% restates all `Accrued` lines (including already sold) & dashboard on the same page load; `Confirmed`/`Invoiced` stay locked.
- [ ] `Owed to providers` is `0` for all own-stock lines.
- [ ] Orders and ticket quantities are counted separately everywhere.
- [ ] Zero mixed-currency addition anywhere; every line has original currency, FX rate, and AED.
- [ ] Settlement totals == Line report totals == Dashboard totals == Zoho totals == Bank/Stripe receipts (Control Totals = PASS).
- [ ] Accountant opens the Accountant Pack, matches Bank + Stripe + Zoho Books, and signs off with zero questions.
