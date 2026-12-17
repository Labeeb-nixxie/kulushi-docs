# Kulushi Admin Reports and Dashboard: Developer Brief (Complete 26 Pages)

> Prepared 9 Dec 2026

---

## Page 1 — Read this first

This brief covers reports, the dashboard and the data behind them. It does not change how VAT works. Kulushi's accountants have set the VAT rules in the UAE VAT Treatment Report, and the platform and every report must follow that report. Where any sentence in this brief appears to differ from it on VAT, the report is right. All VAT detail is in the section **VAT treatment**, aligned to the UAE VAT Treatment Report.

The report defines three ways a sale is made, and each report must treat them differently:

| Kulushi's role | VAT report model | What Kulushi earns and reports |
| :--- | :--- | :--- |
| Seller lists on the platform (Kulushi is disclosed agent) | Model A or Model B | Service Fee and Commission only. The item and its VAT belong to the seller. Customer money for sellers is a liability, not revenue. |
| Kulushi buys and resells in its own name, including own stock, XS2 and Ethara inventory (authorised-seller tickets such as the Abu Dhabi Grand Prix, UFC, NBA), charters and chauffeur services | Model C | The full resale price is revenue, with VAT per the item's treatment. Profit is sale less cost. Kulushi charges no commission to the customer. |
| Supplier pays Kulushi a commission on Kulushi's own purchases (for example Ethara 7%) | Included in every report. Only the VAT treatment of this commission is not covered by the VAT report | Tracked as accrued commission income. Its VAT treatment is a question for the accountant. |

The owner's two pricing settings (commission included and commission added, below) apply as follows. For Model C, commission added is the margin inside the single all-in price, and commission included is the supplier-paid commission. For seller listings, the Service Fee is the amount added on top and the Commission is deducted from the seller's proceeds, both calculated as the VAT report sets out. The Service Fee is 4.5% of the

---

## Page 2 — Purpose and problem & Business rules

Listed Price on every website sale and covers transaction costs. It can be waived or adjusted per sale, and a waived fee carries no VAT. The Commission is what varies by seller (for example 3%, 5% or 10%, as agreed), is calculated on the ex-tax Supply Price and is deducted from the seller's proceeds. Every report includes all sales from every model, online and offline. Whether Kulushi can also add a variable commission on top of the seller's price for the customer, beyond the 4.5% Service Fee, is not covered by the report and is a question for the accountant.

### Purpose and problem
The Settlement statement and Commission detail reports (9 Nov to 9 Dec 2026) must show the true profit, loss and commission position, and export cleanly for reconciliation against Stripe, the bank, invoices and credit notes. Today they do not. The dashboard must then read from the same figures, so the owner knows the exact state of affairs at any moment.

What the current reports get wrong:
- **Commission is a flat 10% applied to every line, including own stock.** The report shows AED 10,005.33 on AED 132,630.00 gross (7.54% effective). For own stock (Model C in the VAT report) Kulushi charges no commission: any commission is paid to Kulushi by the supplier, calculated on the purchase price.
- **"Owed to providers" is AED 122,624.67.** It includes lines where Kulushi is the provider, so the business appears to owe money to itself.
- **No cost basis.** An own-stock ticket bought at AED 2,500 and sold at AED 1,250 is a loss of AED 1,250 before VAT, but the report shows only revenue and commission.
- **Currencies are mixed.** Lines are in AED, EUR and USD with one AED total, and no FX rate or date. This cannot be matched to Stripe payouts.
- **"Items sold: 60" counts orders.** Total ticket quantity is 120.
- **No VAT, no service fee or card fee, no invoice or credit note numbers, no Stripe IDs, no payout references.** The commission report has no order reference at all, so it cannot be tied to the settlement statement.

### Business rules — Two stock types
Every listing has a commercial model, set out in full under Commercial models and pricing rules below. The two simplest cases are shown here, and the reports treat them differently.

---

## Page 3 — Own stock vs Vendor stock & Commission rate / lifecycle

| | Own stock (principal) | Vendor stock (agent) |
| :--- | :--- | :--- |
| Example | Ethara tickets bought and resold by Kulushi | XS2 Events inventory |
| Kulushi cost | Purchase price per ticket | Vendor price per ticket |
| Sale price | Set freely, may be below cost | Set on listing |
| Result shown | Profit or loss on the sale, plus expected supplier commission | Commission earned, plus amount owed to vendor |
| Commission basis | Purchase price paid to supplier | Configurable: % of vendor price, % of sale price, or fixed amount |
| Owed to vendor | None | Vendor price less commission, per order |

For own stock, the sale price is never the commission basis. A ticket bought at AED 2,500 and sold at AED 1,250 is a loss on the sale; the supplier commission (for example 7% of AED 2,500 = AED 175) is a separate expected receipt that offsets it.

### Commission rate and retroactive changes
1. The commission rate and basis are set on the listing when it is created, defaulting from the provider's terms (Ethara default: 7% of purchase price).
2. The rate is editable at any time at provider level, listing level, or per order line. Provider-level changes apply to every unsettled line for that provider, including lines already sold.
3. Changing the rate recalculates expected commission on every affected line immediately. A change from 7% to 8% restates all open lines at 8%, not just future sales.
4. Each change is logged: who, when, old rate, new rate, scope, and a free-text reason (for example "volume tier reached").
5. Rate tiers by volume are supported as a later option, but the manual override is required first.

### Commission lifecycle
This lifecycle applies to commission paid to Kulushi by a supplier on its own purchases (such as Ethara), which is paid after the event and is an accrual until the supplier confirms it. Commission charged to a seller on a seller listing (Models A and B) is instead deducted from the seller's net proceeds at settlement and invoiced to the seller within 14 days. Each supplier-paid line has one status:

---

## Page 4 — Commission statuses, VAT & Data model changes

1. **Accrued:** estimated at the current rate, freely recalculated.
2. **Confirmed:** the supplier has stated the final rate and amount. Locked from rate changes.
3. **Invoiced:** Kulushi has issued its commission invoice. Changes after this point require a credit note.
4. **Received:** matched to a bank receipt.

For supplier-paid commission, which is only invoiced after the event, no credit note is needed when the rate changes while lines are still Accrued or Confirmed, even if the change crosses a tax period. A credit note and re-invoice are needed only for an Invoiced line.

### VAT
VAT follows the UAE VAT Treatment Report (full detail in the section VAT treatment, aligned to the UAE VAT Treatment Report, below). That report governs wherever it differs from anything else in this brief. VAT is not a flat 5% on every sale: it depends on the operating model, where the event or service takes place, and the seller's status.

- **Seller listings (Models A and B):** Kulushi's output VAT is only on its own Service Fee (5%) and Commission (5% for UAE sellers, 0% for overseas sellers with evidence held). VAT on the item belongs to the seller, who declares it.
- **Kulushi's own stock (Model C):** output VAT on the full resale price at the item's rate; input VAT on purchases is recoverable where charged by a UAE registered supplier; reverse charge applies to UAE items bought from overseas suppliers that charge no UAE VAT.
- **Net VAT payable** for a tax period = Kulushi's output VAT less its recoverable input VAT, reported by model.
- **Tax point:** no later than when the customer's payment is received, not the event date or the payout date.
- **VAT is stored on every line** as a treatment code (standard 5%, zero-rated, exempt, outside UAE VAT, no VAT), never assumed.
- **Profit and loss** is shown both ways: including VAT and excluding VAT.

### Data model changes
All money fields store the amount in the original currency, plus the AED equivalent and the FX rate and date used. Nothing is converted silently.

---

## Page 5 — Entity Schema Changes

| Entity | New or changed fields |
| :--- | :--- |
| **Provider** | Type (own or vendor), default commission rate, default commission basis, default VAT treatment, payout terms |
| **Listing** | Stock type, supplier, cost per ticket and currency, supplier invoice ref, commission rate and basis (inherits from provider, overridable), VAT treatment, input VAT recoverable (yes or no) |
| **Order line** | Quantity, unit sale price, cost per unit (snapshot at sale), currency, FX rate and date, output VAT, input VAT, service fee, card fee, gross profit or loss, expected commission, commission status, vendor amount owed |
| **Commission rate history** | Provider or listing or line, old rate, new rate, scope, changed by, changed at, reason |
| **Commission statement** | Provider, period, final rate, final amount, status (accrued, confirmed, invoiced, received), invoice no., bank receipt ref |
| **Payment** | Order ref, Stripe charge ID, Stripe fee, Stripe payout ID, payout date, net amount received |
| **Document** | Invoice no., credit note no., linked order, date, amount, VAT |
| **Payout register** | Payout ref, provider, amount, currency, bank transfer date, orders covered |
| **Tax period** | Start, end, status (open, filed), VAT payable |

Rules:
- Cost per unit is copied onto the order line at the time of sale, so later edits to the listing do not alter past profit.
- Expected commission is derived from the live rate, never stored as a fixed number, until the line is Confirmed.
- Every sale, refund, credit note and payout is an immutable ledger row. Corrections are new rows, not edits.

---

## Page 6 — Report specifications (Reports 1–3)

All reports share: date range and tax-period filter, filter by provider, event, stock type and currency, a currency selector (original or AED), and a full export to CSV and Excel with every column shown on screen plus all reference IDs. Totals are always split by currency and by stock type. Counts show orders and tickets separately.

### 1. Profit and loss by line (new, replaces Commission detail)
One row per order line.

| Column | Notes |
| :--- | :--- |
| Sold date, order ref, event, provider, stock type | |
| Qty, unit sale price, currency, FX rate | |
| Cost per unit, total cost | Own stock only |
| Gross profit or loss | Sale less cost, with and without VAT |
| Expected commission | Live rate and basis shown in the row |
| Commission status | Accrued, confirmed, invoiced, received |
| Net result | Profit or loss plus expected commission |
| Output VAT, input VAT | |

Totals: realised profit or loss, expected commission, net result, by event, provider and stock type. Vendor lines show commission earned and vendor amount owed instead of cost.

### 2. Commission accrual (new)
One row per provider and event: lines sold, cost basis, current rate, expected commission, status, and the rate-change history. Contains the control to change the rate (provider, listing or line) with a preview of the before and after total, then apply. Lines at Confirmed or Invoiced are shown locked.

### 3. Settlement statement (corrected)
One row per order, tied to the line report by order ref. Columns: captured date, order ref, buyer, gross, service fee, card fee, Stripe fee, net received, Stripe charge ID, Stripe payout ID, invoice no., credit note no., refund status. Owed to vendors counts vendor stock only.

---

## Page 7 — Report specifications (Reports 4–5) & Dashboard

Provider payouts show the payout register ref once paid, and an unpaid balance until then.

### 4. VAT report (new)
For a chosen tax period, by payment date and split by operating model: Service Fee and Commission output VAT (Models A and B), full resale output VAT and input VAT (Model C), reverse charge, non-recoverable input VAT on exempt supplies, and net VAT payable or retained, each with a drill-down to the lines and documents behind it. Export lists every supporting document reference so the filing can be audited.

### 5. Reconciliation export (new)
One file per period, built to match against a bank statement and Stripe:
- **Money in:** Stripe payouts, each linked to the orders, fees and refunds it covers, with the expected bank credit amount and date.
- **Money out:** supplier purchases and vendor payouts, each linked to its supplier invoice or payout ref.
- **Commission receipts:** supplier commission invoices and bank receipts.
- **Documents:** invoice and credit note register with number, date, net, VAT and gross.
- **Exceptions:** any order without a Stripe charge, payout, or document; any payout without matching orders; any bank amount unmatched. The page shows a reconciled or unreconciled flag per row and a count of exceptions.

### Dashboard
The dashboard reads from the same ledger as the reports, so no figure can differ between a report and the dashboard. Every tile links to the report line behind it. Default period is the current event; the owner can switch to any range.

| Tile | Definition |
| :--- | :--- |
| Sales | Gross sales, tickets and orders sold, by currency and AED |
| Realised profit or loss | Own-stock sales less cost, ex-VAT |
| Expected commission | Accrued plus confirmed, by provider and status, with the current rate |
| Net position | Realised profit or loss plus expected commission |

---

## Page 8 — Dashboard (continued) & Worked Example

| Tile | Definition |
| :--- | :--- |
| Cash received | Stripe payouts received in the bank, and Stripe balance pending |
| Cash owed out | Vendor payouts due, supplier invoices unpaid |
| VAT position | Output VAT, recoverable input VAT, and VAT payable for the open tax period |
| Unsold stock | Tickets in stock, cost tied up, and the sell-out break-even per listing |
| Reconciliation | Orders and payouts matched versus exceptions, with a link to the exceptions list |
| Alerts | Own-stock lines sold below cost, commission awaiting confirmation, orders missing an invoice, refunds without a credit note |

Sell-out break-even for a listing: the price per remaining ticket needed for that listing to reach zero net result, after profit already made on tickets sold and expected commission.

### Acceptance criteria, worked example and open questions

**Worked example (illustrative, assumes 5% VAT and VAT-inclusive cost)**  
One Abu Dhabi Grand Prix ticket from Ethara, bought at AED 2,500 and sold at AED 1,250.

| Item | Amount (AED) |
| :--- | :--- |
| Sale, VAT-inclusive | 1,250.00 |
| Output VAT on sale | 59.52 |
| Cost, VAT-inclusive | 2,500.00 |
| Input VAT on cost | 119.05 |
| Profit or loss, ex-VAT | -1,190.48 |
| Profit or loss, incl. VAT | -1,250.00 |
| Expected commission at 7% of cost | 175.00 |
| Net result at 7%, ex-VAT | -1,015.48 |
| Expected commission after change to 8% | 200.00 |

---

## Page 9 — Acceptance criteria & Open questions (Owner)

| Item | Amount (AED) |
| :--- | :--- |
| Net result at 8%, ex-VAT | -990.48 |
| VAT retained on this line (input less output) | 59.53 |

The current report would show this line as AED 119.05 commission (10% of the ex-VAT sale price) and no loss.

### Acceptance criteria
1. Changing a provider's rate from 7% to 8% updates expected commission on every Accrued line for that provider, including already sold lines, and the dashboard, within the same page load.
2. Each rate change appears in the history with user, time, old and new value.
3. Own-stock lines show cost, profit or loss, expected commission and net result. Vendor lines show commission earned and amount owed.
4. "Owed to providers" never includes own-stock lines.
5. Orders and tickets are counted separately everywhere.
6. Every line carries its original currency, FX rate and AED amount. Totals are shown per currency and in AED.
7. VAT payable for any tax period equals output VAT less recoverable input VAT, and drills down to the underlying documents.
8. The export contains every on-screen column plus order ref, invoice no., credit note no., Stripe charge ID, Stripe payout ID and payout ref.
9. Settlement and line reports reconcile: totals match for the same filters.
10. Dashboard totals equal the matching report totals for the same period, and each tile links to its source rows.
11. Confirmed and Invoiced commission lines cannot be changed by a rate edit; an Invoiced change requires a credit note.

### Open questions — For the owner:
- Is the supplier commission calculated on the purchase price including or excluding VAT?
- Should the Stripe fee and the service fee appear as a cost against each line or only in the settlement report?
- Should historic EUR and USD sales be restated in AED using the amount Stripe actually settled?

---

## Page 10 — Open questions (Accountant) & Review of current exports

Owner decisions from the VAT report: the operating model for seller listings (Model A or Model B) is set on each listing and defaults to Model B, and the commission rate is set per seller and can be changed at any time. The accountant should confirm that mixing Model A and Model B across listings is acceptable, and how a variable commission added on top of a seller's price for the customer is taxed.

**For the accountant:**
- Ethara and other supplier-paid volume commission on Kulushi's own purchases: is it a reduction of the purchase price (supplier credit note) or a commission invoiced by Kulushi, and how is VAT treated? The VAT Treatment Report does not cover it.
- Own-stock resales of events held outside the UAE (such as the Qatar Grand Prix): any VAT in that country is outside the VAT Treatment Report.
- Which e-invoicing phase applies to Kulushi (see the e-invoicing section).

### Review of the current exports (9 Dec 2026)
Five Excel exports were reviewed: Settlement, Order book, Commission detail, Provider ledger and Payout register. Defects found, in priority order:
1. **Mixed currencies are added as AED.** Commission detail gross is AED 113,304 + EUR 18,521 + USD 805, summed to "AED 132,630". The true AED total is unknown until each line is converted. Every total, commission figure and the dashboard inherit this error.
2. **Currency is lost in Settlement, Order book and Provider ledger.** Only Commission detail formats amounts with a currency code. The other files show bare numbers under an AED summary.
3. **Commission is 10% of the ex-VAT price, not the sale price or cost.** A AED 1,250 line shows AED 119.05 (10% of 1,190.48). The Qatar line shows AED 50.60, 10% of the full price, which fits the VAT report because that event is outside UAE VAT. This rule suits seller listings (Models A and B), but own stock sold by Kulushi is Model C and carries no commission.
4. **"Owed to providers" of AED 122,624.67 is all Kulushi's own stock.** The Provider ledger shows Kulushi as a House provider with 646 listings and all sales. The Payout register has no rows, so the owed figure has no payout behind it.
5. **Status values are inconsistent.** Order book mixes Completed and Paid, and the summary says all 60 are paid with no Stripe reference to confirm it.
6. **No reconciliation keys.** No Stripe charge or payout ID, invoice number, credit note number, VAT amount, card fee or FX rate in any file.
7. **Clutter.** The Provider ledger lists 12 providers, 10 with no sales, including test accounts (Jim Test, Nixxie Test).

---

## Page 11 — Export/PDF format, Why current build fails, Currency handling

8. **Order reference cannot be linked to the Commission detail.** Commission detail has one row per sold line with no order reference.

### Export and PDF format
- **One data model, one query layer.** Every report, export and dashboard tile reads from the same ledger views. No report computes its own totals.
- **Excel and CSV are the master export.** They hold full data, one header row at the top, one row per record, no merged cells, no summary block above the table. A separate Summary sheet holds totals by currency. Each file has a Currency column and an AED equivalent column.
- **PDF is a print view of the same data.** Landscape, scale to fit one page wide, repeating header row, page number and generated timestamp, wrapped text instead of cut-off columns. The PDF must show every column that Excel shows; anything that does not fit is wrapped, not dropped.
- **Hide test and inactive providers by default**, with a toggle to include them.
- **Stable keys on every row:** order ref, line ID, provider ID, Stripe charge ID, payout ID, document number.

### Why the current build does not work for the owner
The developers built a marketplace commission report that follows the seller-listing models in the VAT report (Models A and B): a flat percentage of the ex-VAT supply price, paid out to a provider. Kulushi's model is different, and the report cannot express it:
- Most sales are Kulushi's own stock, bought from a supplier. The question is profit or loss against what was paid, not a share of the sale.
- The supplier's commission (for example 7% of purchase price from Ethara) is paid later, varies with volume, and is not known at the time of sale.
- The money that matters is what reaches Stripe and leaves the bank, in several currencies, with VAT. The report shows none of it.

The fix is to model cost, supplier commission and currency on each line, and make every report and the dashboard read from those lines.

### Currency handling
Principle: record what really happened, convert once, and never add different currencies.
1. Store the original currency amount on every line. A EUR 287 ticket stays EUR 287.

---

## Page 12 — Currency handling (cont.), Filtering, Actual commission & Dashboard layout

2. Store the AED amount Stripe actually settled once the payout lands. That is the true AED value and matches the bank statement.
3. Before payout, show an estimated AED value using the day's rate, flagged "estimated". It is replaced automatically by the settled amount.
4. Never sum across currencies. Every total shows one row per currency plus an AED total built only from converted values.
5. Cost and commission follow their own currency. If Ethara invoices in AED, cost is AED; if a supplier invoices in EUR, it is converted at the rate on the supplier invoice date.
6. FX gain or loss between estimated and settled AED is shown as its own line so it does not distort profit.

On the 9 Dec exports, the AED sales are AED 113,304 and the EUR and USD sales are EUR 18,521 and USD 805. At illustrative rates (EUR 4.20, USD 3.6725) the true AED gross is about AED 194,000, not AED 132,630. The rates must come from Stripe, not from this example.

### Filtering by vendor and supplier
Every report and the dashboard get a persistent filter bar: provider (who lists it), supplier (who you bought from or who pays commission), event, stock type, currency and status. Filters apply to every figure on the page and carry into the Excel, CSV and PDF export. Supplier is a field on each line, so one provider such as Kulushi can still be split into Ethara, XS2 and others.

### Actual commission coming in
A commission page and dashboard tile show three figures per supplier: expected (live rate), confirmed (supplier has stated it), and received (matched to a bank receipt). Outstanding is expected less received. Each received amount links to its bank line and the commission invoice.

### Dashboard layout
Top to bottom, with the filter bar fixed above:
1. **Alerts strip:** red or amber counts that link to the rows. Lines sold below cost, lines with no cost, estimated FX not yet settled, supplier TBC, commission awaiting confirmation, commission invoiced and not received, orders without a Stripe match or invoice, refunds without a credit note, listings without a VAT treatment or service type, and overseas sellers without onboarding evidence.

---

## Page 13 — Dashboard layout (cont.) & Commercial models / Mandatory cost

2. **Position row:** sales by currency and AED, realised profit or loss, expected commission, net position.
3. **Cash row:** received in bank, pending in Stripe, owed out to vendors and suppliers.
4. **Commission row:** expected, confirmed, received and outstanding by supplier.
5. **VAT row:** output VAT, recoverable input VAT, net payable for the open period.
6. **Stock row:** tickets remaining, cost tied up, sell-out break-even per listing.
7. **Reconciliation row:** matched versus exceptions, linking to the exceptions list.

A reference mock-up with live formulas, built from the 9 Dec data, is the Excel file *Kulushi reports mock-up*.

### Commercial models and pricing rules
Kulushi resells for many suppliers and agencies (Ethara, XS2, chauffeur companies, yachts and others), and not only tickets. Each listing therefore carries a commercial model, a mandatory cost, and a pricing rule. These replace any single flat commission.

#### Mandatory cost on every listing
A listing cannot be published, and an order cannot be taken, without a cost basis. This includes Kulushi's own stock. The cost is the baseline for profit and loss, for any built-in commission, and for recalculating when something changes. Required fields:
- Cost per unit and its currency (the amount Kulushi pays or owes the supplier).
- Cost source: manual entry, supplier invoice, or live API feed.
- Supplier invoice reference, when one exists.

For API-fed listings (for example XS2) the cost is filled from the feed and cannot be blank. A listing with no cost is flagged as a dashboard alert and blocked from sale.

#### Common combinations of the two pricing settings

| Model | How the customer price is built | What Kulushi earns | Who collects the money |
| :--- | :--- | :--- | :--- |
| Buy and resell | Cost + markup (percentage or fixed amount), or a price set by hand | Sale price less cost | Kulushi collects, pays supplier |

---

## Page 14 — Commercial models (cont.) & Fields on every listing / sale line

| Model | How the customer price is built | What Kulushi earns | Who collects the money |
| :--- | :--- | :--- | :--- |
| Commission included | Supplier's list price, with Kulushi's commission already inside it | Commission percentage of the base (cost, list price or ex-VAT price, as configured) | Kulushi or supplier, set per supplier |
| Commission added on top | Supplier base price + commission added | The added commission | Kulushi collects, pays supplier base price |
| Fixed fee per booking | Supplier price + a fixed fee | The fixed fee | Per supplier |
| Own stock with supplier commission | Price set freely, may be below cost | Profit or loss on the sale, plus supplier commission on cost (for example Ethara 7%, variable) | Kulushi collects, supplier pays commission later |

A supplier can be configured with a default model and a listing can override it. Chauffeur, yacht, travel and experience listings use the same models as tickets, with a product category field for reporting.

#### Fields recorded on every listing and every sale line
1. Product category (ticket, chauffeur, yacht, travel, experience, other).
2. Supplier and commercial model.
3. Cost per unit and cost currency.
4. Markup type (percentage or fixed) and markup value.
5. Commission type (included, added on top, fixed fee, supplier-paid on cost), commission rate or amount, and commission basis.
6. Sale price and sale currency.
7. Margin (sale less cost), commission amount, and total expected earnings, all in AED and in original currency.

All of these can be altered on the listing and, where the model allows, retrospectively on unsettled lines. Every change is logged.

---

## Page 15 — Live API prices, Different currencies & Owner decisions

### Live prices from supplier APIs
Where a supplier's price changes through an API, the listing stores the pricing rule, not a fixed price. For example, "supplier cost + 12%".
1. When the API cost changes, the listing's sale price is recalculated automatically from the rule, so the markup percentage stays constant.
2. At the moment of sale, the order line stores a snapshot: cost, sale price, markup, commission rate, currency and FX rate. Later price changes never alter a sold line.
3. Rounding rule is configurable per listing (nearest AED 1, 5 or 10).
4. A price change is logged with old cost, new cost, old sale price and new sale price.
5. A listing can be set to fixed price, which ignores API changes, with an alert when the supplier cost moves above the sale price.

### Different currencies for cost and sale
Cost currency and sale currency can differ (for example XS2 cost in EUR, sold to customers in AED). Both are stored on the line. Margin is calculated in AED using the FX rate at the time of sale, and the settled AED from Stripe replaces the estimate once paid. Cost is converted at the rate on the supplier invoice or payment date. The difference is shown as a separate FX line so it does not hide real margin.

### Report impact
Every report gains product category, supplier, commercial model, cost, markup and commission columns. The profit and loss report shows margin, commission and total earnings per line for every model, and the filter bar can split by category, supplier, model and currency.

### Decisions confirmed by the owner
1. **Live pricing:** when a supplier API cost changes, the sale price recalculates automatically to keep the same markup percentage. Sold lines keep their snapshot.
2. **Who collects the money:** set per supplier (Kulushi collects and pays the supplier, or the supplier collects and pays commission), with a per-listing override. The settlement and cash reports follow this setting.
3. **Sale currency:** customers always pay in AED. Cost can be in any currency and is converted to AED when the price is set. The FX risk sits with Kulushi and is reported as a separate line.

---

## Page 16 — Customer prices always display in AED

4. **Commission base:** for commission charged to sellers, the base is the Supply Price less the taxes included in it, as the VAT Treatment Report defines it. For supplier-paid commission on Kulushi's own purchases (Ethara 7%), the base follows the supplier agreement, and whether it is calculated including or excluding VAT is to be confirmed with the accountant.

### Customer prices always display in AED
Supplier prices currently display in the supplier's currency (GBP, USD or EUR). The customer-facing site, basket, checkout, invoice and every report must show and charge AED only. The supplier currency is kept as the cost currency in the background.
1. **Automatic conversion.** Supplier cost in any currency (GBP, USD, EUR, AED and others) converts to AED using a stored FX rate. The listing price shown to customers = converted cost + markup or commission, rounded by the listing's rounding rule.
2. **FX source and refresh.** One configured rate source, refreshed on a schedule (default every hour). Every rate used is stored with its timestamp.
3. **FX buffer.** A configurable percentage added to the converted cost (per currency, default to be set by the owner) to protect margin from rate movement between the sale and the supplier payment. The buffer is shown on the line as its own field.
4. **Price lock at checkout.** The AED price the customer sees is locked for the checkout session and the payment is taken in AED. The order line stores the supplier cost in its original currency, the FX rate used, the AED cost, and the AED sale price.
5. **Booking against the supplier.** The booking is made with the supplier at their price in their currency. The order line records that amount and currency as the commitment Kulushi owes the supplier.
6. **Settlement and FX result.** When Kulushi pays the supplier, the actual AED cost of the transfer is entered. The difference from the AED cost at sale is reported as a realised FX gain or loss, separate from margin.
7. **Price changes.** If a supplier price or the FX rate moves, the displayed AED price recalculates by the listing's rule. Orders already placed keep their locked price.
8. **No customer-facing foreign currency.** Existing EUR and USD sale lines in the current exports are legacy: all new sales are AED. Historic lines remain readable in their original currency.
9. **Dashboard and alerts.** The dashboard shows FX exposure: supplier amounts owed in each currency, their AED value at today's rate, and the gain or loss against the rate at sale. An alert fires when the rate has moved beyond the buffer on any unpaid supplier amount.

Supplier currencies supported at launch: AED, USD, EUR and GBP, with others addable.

---

## Page 17 — Two-setting pricing model & Offline orders

### Pricing model: two settings per listing
Every commercial arrangement is built from two settings on top of the mandatory cost. There are no separate model types.
1. **Commission included (percentage, 0 if none).** The commission already inside the supplier's price, paid to Kulushi by the supplier. Example: Ethara at 7% of purchase price, variable with volume.
2. **Commission added (percentage, or a fixed fee, 0 if none).** An amount Kulushi adds on top of cost. This is the markup. Usually a percentage. Example: a manual XS2 purchase at 10% added.

| Arrangement | Commission included | Commission added |
| :--- | :--- | :--- |
| Buy and resell, no supplier commission (manual XS2) | 0% | 10% (for example) |
| Own stock with supplier commission (Ethara) | 7%, variable | 0% |
| Both | 5% | 10% |
| Pass-through, no earnings | 0% | 0% |

Earnings per line = included commission + added commission. The customer price is built as set out in the section Price build-up and VAT on a listing below. A manual price override is allowed, and the report then shows the real margin against cost. Both settings can be edited on the listing and retrospectively on unsettled lines, with every change logged. The website adds the service fee and VAT automatically; they are separate from these two settings and are shown as their own columns.

### Offline orders and off-platform deals
Offline sales go through the same ledger as website sales, so every report and the dashboard include them.

#### Offline order (stock already listed)
1. The owner creates an offline order, which automatically raises the invoice in Zoho.
2. Stock moves between the online storefront and offline stock, and the order is marked sold. Example: a customer takes two tickets for cash, the two tickets move from online to offline and the order is marked paid.

---

## Page 18 — Offline orders (cont.), Payment links, Off-platform deals & Priority 1

3. The payment method is recorded (cash, bank transfer, card payment link). Cash received goes into a cash register that shows cash held until it is banked.
4. A channel field (online, offline) is on every line and in every filter.

#### Payment link from an offline order
From any offline order the owner can send the client a payment link. The link charges AED, includes the service fee and VAT using the same rules as the website, expires after a set time, and marks the order paid when the client pays. Stripe fees and settlement flow into the normal reconciliation.

#### Off-platform deal (stock not listed)
For stock Kulushi sources on request (for example two seats in a hospitality suite not on the website), the owner creates a one-off deal with a supplier, cost, and the two pricing settings. Three payment flows are supported, chosen per deal:

| Flow | Money | Kulushi records |
| :--- | :--- | :--- |
| Client pays supplier direct | Supplier receives the full price | Commission receivable, commission invoice to the supplier |
| Kulushi takes full payment, pays supplier | Kulushi collects, then pays supplier less commission | Supplier payable, settlement statement, payout |
| Kulushi takes payment on behalf of supplier | Kulushi collects for the supplier and retains commission | Supplier balance, commission retained, settlement statement |

Each deal gets the same trail as a listed sale: order, invoice, payment, commission status and, where relevant, a supplier settlement statement. Offline stock held with other vendors is tracked as vendor stock with its own cost and commission.

### Additional requirements identified in review
**Priority 1 (first release):**
1. **Estimated cost for pre-sales.** A listing can be sold before it is bought with an estimated cost, flagged on the dashboard, and replaced by the real cost when the supplier invoice arrives. The profit and loss report restates when it changes.

---

## Page 19 — Priority 1 (cont.), Priority 2 & Audit trail rules

2. **Service fee against actual card fees.** Fee collected less actual Stripe fee is shown as its own line, including bank-transfer sales where the fee is waived. A waived fee carries no VAT.
3. **Refunds, cancellations and chargebacks.** Record who bears the loss, any supplier refund, the credit note, and Stripe disputes, all flowing into profit and loss.
4. **Manual and offline sales.** Always entered through the ledger with cost, VAT and payment recorded.

**Priority 2:**
5. **Unsold or expired stock.** A write-off after the event, shown as a loss.
6. **Money received before the event.** Shown with a before-event and after-event view for the accountant. For VAT the tax point is the payment date, not the event date.
7. **Referral and agent fees.** A cost field on the line.
8. **Bundles.** Revenue and cost split by component, each with its own supplier and VAT treatment.
9. **Other event costs.** Delivery, hospitality, fuel and staff, attached to the event so profit is true.
10. **Third-party vendors listing on the platform.** Payouts held until after the event, with the liability shown on the dashboard.

### Main focus: an accountant-ready, fully auditable trail
The first release has one test: the accountant opens the reports, sees that every figure matches the bank, Stripe and Zoho Books, and signs off without questions. Everything else waits.

#### Audit trail rules
1. **Every number traces to a source.** Any figure on any report or dashboard tile opens the underlying rows, and each row opens its documents: order, invoice, credit note, Stripe charge, payout, bank line, supplier invoice.
2. **Immutable ledger.** Nothing is edited or deleted. Corrections are new entries that reference the original. Each entry records who, when and why.
3. **Control totals on every report.** Each report prints its own checks and shows pass or fail: sales ledger equals Zoho invoices, Stripe payouts equal bank receipts, line report equals settlement statement, report totals equal dashboard totals.
4. **Sequential document numbers.** Invoices and credit notes have unbroken sequences, and any gap is flagged.

---

## Page 20 — Audit trail (cont.), Zoho Books, E-invoicing & VAT Treatment

5. **Period close.** After a tax period is filed, its figures are locked. Later changes post in the next period with a reference.
6. **Accountant pack.** One download per period containing every report in Excel and PDF, the document register, the reconciliation, the exceptions list and the control totals, all with matching totals.
7. **Plain layout.** One table per sheet, one header row, every column labelled in plain words, currency on every amount.

### Zoho Books integration
Everything is recorded in Zoho Books. Each platform document stores its Zoho ID and sync status (synced, pending, failed). A daily check compares platform totals with Zoho for the period and raises an alert on any difference or failed sync. Covered documents: sales invoices, credit notes, payments received, supplier bills, supplier payments, commission invoices and receipts, and expenses linked to events. Cost of goods and revenue accounts map to product category, so profit by category matches the Zoho profit and loss.

### E-invoicing readiness (to be confirmed)
UAE e-invoicing is being introduced on the Peppol-based PINT AE format, exchanged through an Accredited Service Provider. It is not yet confirmed that Kulushi's current Zoho Books setup supports this for the UAE. Before the brief goes to the developers, the accountant should confirm:
- Which phase Kulushi falls in, and whether free zone status changes this.
- Which Accredited Service Provider to use, and whether Zoho Books connects to it natively or through a connector.
- Which of Kulushi's documents are in scope: corporate invoices, commission invoices to suppliers, and customer sales.

The platform must be able to produce invoice and credit note data with every field e-invoicing requires (seller and buyer details, VAT registration numbers, line detail, VAT per line, currency), so the e-invoicing switch is a configuration change, not a rebuild.

### VAT treatment: aligned to the UAE VAT Treatment Report
The platform and every report implement the Kulushi FZE-LLC UAE VAT Treatment Report, which is based on Seller Agreement v5.2 and the Pricing and VAT Guide v3 (both dated 15 October 2026). This brief makes no VAT decisions of its own. Where anything here differs from that report on VAT, the report governs.

---

## Page 21 — Three operating models & Treatment by item

### Three operating models

| Model | What happens | Kulushi's revenue and output VAT |
| :--- | :--- | :--- |
| A: seller listing, as documented | Seller supplies the customer at the Supply Price. Customer gets two invoices: the seller's item (issued by Kulushi as disclosed agent, or by the seller) and Kulushi's own tax invoice for the Service Fee. Kulushi invoices the seller for the Commission. | Service Fee and Commission only |
| B: seller listing, marketplace | Customer pays the Listed Price for the seller's supply and gets one invoice. Kulushi invoices the seller for the Service Fee and the Commission as separate lines. | Service Fee and Commission only |
| C: Kulushi as principal | Kulushi buys and resells in its own name, issues one tax invoice at one all-in price with no Commission, and the supplier invoices Kulushi. Covers own stock, authorised-seller tickets (Abu Dhabi Grand Prix, UFC, NBA) and charters or chauffeur services bought and resold. | The full resale price, with input VAT on purchases |

Models A and B are alternatives and Model C runs alongside either. For seller listings the item value is a liability to the seller, not Kulushi's revenue, and customer money collected for sellers is held as a liability. The platform must support both A and B as a setting, configured to the model Kulushi chooses.

### Treatment by item

| Item | VAT treatment of the item |
| :--- | :--- |
| Event ticket, event in the UAE | 5% where the seller is registered; no VAT for an unregistered UAE seller; an overseas seller must register before listing and the listing is blocked until it does |

---

## Page 22 — Treatment by item (cont.), Pricing arithmetic & Listing/line fields

| Item | VAT treatment of the item |
| :--- | :--- |
| Event ticket, event outside the UAE | Outside UAE VAT |
| Yacht charter in UAE waters | 5% where the seller is registered; outside UAE waters, outside UAE VAT |
| Chauffeur: point-to-point transfer in the UAE | Exempt (input VAT on related costs is not recoverable) |
| Chauffeur: hourly or daily hire in the UAE | 5% |
| Chauffeur: transfer crossing the UAE border | 0% (international passenger transport) |
| Chauffeur: service wholly outside the UAE | Outside UAE VAT |

Each listing must state its service type, because the type decides the VAT treatment. Kulushi's own charges are fixed: the Service Fee is 5% VAT on every booking, and the Commission is 5% for UAE sellers and 0% for overseas sellers with no UAE establishment where onboarding evidence is held (otherwise 5%).

### Pricing arithmetic
1. `Listed Price = Supply Price / 0.955`, rounded to the whole dirham. The rounding is commercial only and has no VAT effect.
2. `Service Fee = Listed Price - Supply Price`. It includes VAT at 5%.
3. `Commission Base = Supply Price - taxes included in it`. `Commission = rate * Commission Base`, plus VAT where applicable.
4. `Net Proceeds to the seller = amount collected for the seller - Commission - VAT on Commission` (and, in Model B, `- Service Fee`).
5. VAT is calculated to the fils, per line or per invoice, applied consistently.

### Fields on every listing and line
- Operating model (A, B or C) and who issues the item invoice (Kulushi as agent, or the seller).
- Seller VAT status and TRN, residency (UAE or overseas), and whether the no-UAE-establishment evidence is held.
- Event or service location and service type.
- Item VAT treatment code and VAT amount; Service Fee and its VAT; Commission base, rate, VAT and zero-rating reason.

---

## Page 23 — Documents, Credit notes, Tax point & VAT return

- For Model C: purchase VAT, whether input VAT is recoverable, and a reverse charge flag for UAE items bought from overseas suppliers that charge no UAE VAT.

### Documents and credit notes
- Each invoice has one supplier. A customer never receives one invoice that combines the seller's item and Kulushi's Service Fee.
- **Simplified tax invoice:** customer not registered, or registered and the consideration is AED 10,000 or less. **Full tax invoice:** customer registered and consideration above AED 10,000.
- Kulushi invoices each seller once per settlement or per month, within 14 days. Zero-rated Commission lines state 0% and the reason.
- **Item refunded:** credit note for the seller's supply. **Commission reversed:** credit note to the seller. **Service Fee kept:** no credit note, the fee stays taxable. **Service Fee refunded:** credit note for the fee and its VAT. **Model C resale refunded:** credit note to the customer.
- Invoices and credit notes are issued within 14 days.

### Tax point
VAT is due no later than when Kulushi receives the customer's payment. The VAT report is therefore built by payment date, not event date or payout date.

### Kulushi's VAT return and the VAT report
- **Models A and B:** only the Service Fee and Commission are reported.
- **Model C:** the full resale price, the related purchases and any reverse charge (output and input in the same return).
- The VAT report splits by model and shows output VAT, input VAT, reverse charge and net payable, with a drill-down to each document.
- A liability report shows money held for sellers.
- A seller statement per period lets each seller prepare its own return, built from the invoices and settlement statements.
- The profit margin scheme does not apply to tickets, charters or transfers, so Model C VAT is due on the full resale price. For a UAE-registered supplier, net VAT payable is 5% of Kulushi's margin net of VAT.

---

## Page 24 — Model C worked examples, Owner decision & Listing VAT build-up

### Worked examples from the report (Model C)

| Case | Purchase | Resale | Kulushi pays to the FTA |
| :--- | :--- | :--- | :--- |
| P1: UAE registered supplier, UAE event | AED 8,000 including VAT 380.95 | AED 10,500 including VAT 500.00 | AED 119.05 |
| P2: overseas supplier, no VAT, UAE event | AED 8,000, reverse charge output 400 and input 400 | AED 10,500 including VAT 500.00 | AED 500.00 |
| P3: event outside the UAE | AED 8,000 | AED 10,500, outside UAE VAT | Nil |

The earlier worked example (AED 2,500 purchase, AED 1,250 sale) follows case P1: output VAT 59.52 less input VAT 119.05 leaves 59.53 retained.

### Owner decision before build
The report recommends Model B for seller listings. The operating model (A or B) is a setting on each listing, defaulting to Model B, and Model C is set on listings Kulushi buys and resells. Every report includes all sales from every model, online and offline. The accountant should confirm that mixing Model A and Model B across listings is acceptable.

### Outside the VAT report
Supplier-paid volume commission on Kulushi's own purchases (such as Ethara), VAT in other countries on events held abroad, packages, legal questions on keeping a fee after cancellation, and e-invoicing are outside the report and are listed for the accountant.

### Price build-up and VAT on a listing
#### Jurisdiction and VAT treatment, set at listing
1. Event or service country is required on every listing.
2. Event in the UAE: VAT treatment defaults from the service type, as the VAT report sets out (standard 5%, exempt for point-to-point transfers, zero-rated for cross-border transfers). The owner can override it at listing with one of: standard 5%, zero-rated, exempt, outside UAE VAT, or no VAT (unregistered seller).
3. Event outside the UAE: the treatment defaults to outside UAE VAT and the country is recorded. VAT is never added automatically to a listing that has no treatment set.

---

## Page 25 — API buy-and-resell price build-up (e.g. XS2)

4. Any VAT charged in another country is outside UAE VAT and outside the VAT report. How it is handled for events abroad is confirmed with the accountant before those listings go live.

### Price build-up for a buy-and-resell listing fed by an API (for example XS2)
The supplier's price comes from its API through the Kulushi website, and the customer sees one all-in AED price. Under the VAT report this is Model C: Kulushi issues one invoice at one price, and the fee component is part of that price, not a separate Service Fee line. The build-up is:
1. Supplier price from the API, converted to AED.
2. Plus the commission added (markup), set per listing, for example 10%.
3. Plus the 4.5% service component, which covers transaction costs.
4. Plus VAT at 5% on the total, only if the event is in the UAE. The price shown to the customer includes VAT.

**Example for a supplier price of AED 1,000, commission added 10%:**

| Step | UAE event (AED) | Event outside the UAE (AED) |
| :--- | :--- | :--- |
| Supplier price | 1,000.00 | 1,000.00 |
| Plus commission added 10% | 1,100.00 | 1,100.00 |
| Plus 4.5% service component (as 4.5% of the price before VAT, dividing by 0.955) | 1,151.83 | 1,151.83 |
| VAT 5% | 57.59 | none |
| Customer pays | 1,209.42 | 1,151.83 |

The 4.5% is calculated as 4.5% of the price the customer pays, the same way the VAT report derives the Listed Price (Supply Price divided by 0.955). This is because card costs are charged on the amount paid. If the owner instead wants 4.5% added to the price before the fee (multiplying by 1.045), the same example gives AED 1,206.98. The owner confirms which method the developers use. The commission added is applied to the supplier's price, and its percentage is set per listing and can be changed at any time.

The platform stores each step on the order line: supplier price, commission added, service component, VAT treatment and VAT amount, and customer price. XS2 and Ethara are both resold by Kulushi in its own name, so both are Model C, whether the XS2 price arrives by API or the order is placed manually. Every supplier and seller record carries its default model: XS2 and Ethara are Model C, and third parties who list their own products on the

---

## Page 26 — Invoices and money flow by model

website are agent listings (Model A or B, default B), where the seller's price is VAT-inclusive and Kulushi's Commission and Service Fee carry VAT as the VAT report sets out. The invoice always states the source of the ticket, as set out in the section Invoices and money flow by model. The accountant should confirm that API-fed XS2 resale, under the XS2 sales agreement, is treated as Model C.

### Invoices and money flow by model

#### Kulushi resells (Model C): XS2, Ethara and own stock
1. The customer pays Kulushi.
2. Kulushi invoices the customer directly, in its own name and under its own TRN, at one all-in price.
3. **The invoice always states the source of the ticket**, for example `"Source: XS2 Events"` or `"Source: Ethara"`. This is a required field on every resale listing, taken from the supplier record, and it prints on the invoice and credit note. Showing the source does not make the supplier the seller: Kulushi is still the supplier on the invoice.
4. The supplier invoices Kulushi for the purchase, and Kulushi pays the supplier on the agreed terms.

#### Third-party seller lists on the website (agent: Model A or B)
1. The customer pays, and the money goes into Kulushi's account.
2. Kulushi issues the invoice for the item on behalf of the seller, as disclosed agent. It carries the seller's details as the supplier (with its TRN if registered) and Kulushi's details as the issuing agent. The seller's price is VAT-inclusive.
3. In Model A the customer also receives Kulushi's own invoice for the Service Fee.
4. Kulushi issues a settlement statement to the seller showing the amount collected, the Commission and its VAT (and in Model B the Service Fee and its VAT), and the net amount remitted.
5. Kulushi remits the net proceeds to the seller: the amount collected less the Commission including VAT (and in Model B less the Service Fee).
6. Kulushi issues its own tax invoice to the seller for the Commission including VAT, with the settlement and within 14 days of the supply. In Model B this invoice also carries the Service Fee as a separate line.

The settlement statement, the seller invoice and the Kulushi invoice to the seller are linked to each other and to the customer's order, so each can be traced from any one of them.
