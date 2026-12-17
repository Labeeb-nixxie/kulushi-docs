# Admin Operations Portal (`/admin`)

> **Package:** `@kulushi/web`  
> **Route Directory:** `apps/web/app/admin/`  
> **Target Audience:** Internal Operations Staff (`STAFF`) and Super-Administrators (`ADMIN`)  
> **Last Updated:** November 17, 2026

---

## 1. Portal Architecture & Security

Kulushi-യുടെ operations team-നുള്ള mission-control centre ആണ് Admin Portal. Catalogue inventory, order fulfilment, broker vetting, financial disbursements, കൂടാതെ platform governance എന്നിവയുടെ മേൽ സമ്പൂർണ്ണ നിയന്ത്രണം ഇത് നൽകുന്നു.

### Access Control Matrix
- Server-side session authentication checks (`session.user.role`) ഉപയോഗിച്ചാണ് ഇത് protect ചെയ്തിരിക്കുന്നത്.
- **`STAFF` Role:** Dashboards കാണാനും, orders browse ചെയ്യാനും, fulfilments inspect ചെയ്യാനും, listings manage ചെയ്യാനും, customer tickets review ചെയ്യാനും സാധിക്കും. Sensitive financial actions (payouts release ചെയ്യുക, tax rules മാറ്റുക, platform settings mutate ചെയ്യുക) read-only ആയി പരിമിതപ്പെടുത്തിയിരിക്കുന്നു.
- **`ADMIN` Role:** Manual ledger adjustments, broker suspensions, payout approvals, dynamic setting overrides എന്നിവ ഉൾപ്പെടെയുള്ള സമ്പൂർണ്ണ administrative privileges ഉണ്ട്.

### Interface Design
- **`AdminDrawer`:** Commerce, Catalogue, Marketplace, Finance, Content, Settings എന്നിങ്ങനെ collapsible sections ഉള്ള persistent sidebar navigation.
- **`FilterBar`:** Text search, dropdown select menus, expandable multi-field filter trays (`adminListingWhere`) എന്നിവ support ചെയ്യുന്ന, URL-synchronized query filter bar.

---

## 2. Core Functional Modules

### A. Listings Management (`/admin/listings`)
ആയിരക്കണക്കിന് high-value inventory items-ലുടനീളം ഏറ്റവും മികച്ച operational clarity നൽകുന്നതിനാണ് listings table രൂപകൽപ്പന ചെയ്തിരിക്കുന്നത്:

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  LISTING            ZONE / SECTION        SOURCE / PROVIDER    SELLER          PRICE       STOCK     │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│  Abu Dhabi GP 2026  North Grandstand      Kulushi House        Kulushi House   AED 4,500   10/10     │
│  VIP Paddock Club                         Direct               House inventory                       │
│                                                                                                      │
│  Monaco GP 2027     Piscine               XS2Event             —               AED 7,200   4/4       │
│  Grandstand Single                        Wholesale API                                              │
│                                                                                                      │
│  Champions League   Category 1            External Provider    Apex VIP Conc.  AED 3,800   2/2       │
│  Main Stand                               Marketplace Seller   Provider                              │
└──────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

#### Key Visual & Structural Invariants
1. **Zone / Section Formatting:** Primary zone അല്ലെങ്കിൽ section name കാണിക്കുന്ന വൃത്തിയുള്ള presentation. Secondary sub-labels കാഴ്ചയിൽ നിന്ന് ഒഴിവാക്കിയിരിക്കുന്നു, എന്നാൽ hover ചെയ്യുമ്പോൾ browser `title` tooltip-ൽ പൂർണ്ണമായ breadcrumb details (`Zone · Section · Row · Seats`) കാണാൻ സാധിക്കും.
2. **Source / Provider Distinction:**
   - `Kulushi House`: Platform നേരിട്ട് own ചെയ്യുന്ന inventory.
   - `XS2Event`: Wholesale B2B syndicated stock.
   - `External Provider`: Third-party secondary marketplace brokers.
3. **Seller Attribution:** വ്യക്തമായ `House inventory` അല്ലെങ്കിൽ `Provider` secondary tag-നോടൊപ്പം verified broker trading name display ചെയ്യുന്നു.
4. **Rich 3,000-Character Descriptions:**
   - Ticket, bespoke service listing forms എന്നിവ രണ്ടും **3,000 characters** വരെയുള്ള വിശദമായ descriptions support ചെയ്യുന്നു.
   - Live character counters (`100/3000`)-ഉം സഹായകരമായ luxury merchandising placeholder guides-ഉം ഇതിൽ ഉൾപ്പെടുന്നു.
5. **AED Secondary Price Display:**
   - Non-AED listings-ന്, Price Each column-ൽ primary listing price-ന് താഴെ secondary text ആയി convert ചെയ്ത AED equivalent (അടുത്ത മുഴുവൻ AED-ലേക്ക് round up ചെയ്തത്) display ചെയ്യുന്നു.
6. **Manual Inventory Adjustment (`/admin/listings/[id]`):**
   - Online (`quantityAvailable`) അല്ലെങ്കിൽ Offline (`offlineQuantity`) pools-ൽ manual ആയി stock ചേർക്കാനോ, നീക്കം ചെയ്യാനോ, external sales record ചെയ്യാനോ staff-ന് **Adjust stock** drawer (`adjustListingInventory`) ഉപയോഗിക്കാം. ഇത് `StockMovement` (`EXTERNAL_SALE`, `MANUAL_ADD`, `MANUAL_REMOVE`), `AuditLog` entries എന്നിവ record ചെയ്യുന്നു.

#### Advanced Filter Engine (`apps/web/src/admin/listing-filters.ts`)
Status, Selling Account, Sport, Venue, Event Dates, Review State, Booking Mode (Instant vs On-Request), Ticket Delivery Type, Split Type, Stock Levels, Currency തുടങ്ങി 20-ലധികം operational dimensions-ൽ staff-ന് filter ചെയ്യാൻ സാധിക്കും.

---

### B. Order & Booking Inspection (`/admin/orders`)
- **Default Active View & Filter Preservation:** Default ആയി `Active (Excl. Cancelled)` ആണ് കാണിക്കുക (`CANCELLED`, `REFUNDED`, `DISPUTED` orders ഒഴിവാക്കി; എന്നാൽ `All`-ഉം മറ്റ് individual statuses-ഉം select ചെയ്യാം). ഒരു order open ചെയ്യുമ്പോൾ `returnTo` വഴി active filter/page URL സൂക്ഷിക്കുന്നു, അതുവഴി `← Orders` click ചെയ്യുമ്പോൾ അതേ filtered view-ലേക്ക് തിരികെ പോകാം.
- **Offline Orders & Invoice Suppression (`/admin/orders/new`):** Payment status (`PAID`, `PART_PAID`, `PENDING`), customer/VAT details എന്നിവ സഹിതം manual offline orders record ചെയ്യാൻ staff-ന് സാധിക്കും. External/manual invoice ഇതിനകം issue ചെയ്തിട്ടുണ്ടെങ്കിൽ automatic invoice generation തടയാനുള്ള (`offlineSuppressInvoice`) option-ഉം ഉണ്ട്.
- **Full Transaction Timeline:** Initial checkout intent മുതൽ Stripe payment confirmation, broker notification, ticket delivery വരെയുള്ള പൂർണ്ണമായ chronological log.
- **Mobile Transfer Credentials Viewer:** Delivery തടസ്സങ്ങൾ പരിഹരിക്കുന്നതിൽ brokers-നെ സഹായിക്കാൻ, staff-authorized cryptographic privileges ഉപയോഗിച്ച് buyer ticketing app credentials (`orderAppContext`) decrypt ചെയ്യുന്നു.
- **Manual Status Transitions:** നിർബന്ധിത audit reasoning-നോടുകൂടി orders fulfilled അല്ലെങ്കിൽ refunded ആയി mark ചെയ്യാനുള്ള controlled fail-safes നൽകുന്നു.

---

### C. Fulfilment & Delivery Monitoring
- **SLA Countdown Timers:** Event gate opening അല്ലെങ്കിൽ delivery deadline വരെ ബാക്കിയുള്ള മണിക്കൂറുകൾ കാണിക്കുന്ന color-coded badges.
- **Ticket Asset Viewer:** SHA-256 verification ഉള്ള, upload ചെയ്ത PDF e-tickets-നുള്ള in-browser preview.
- **Dispute Escalation:** ഒരു buyer dispute open ചെയ്യുമ്പോൾ, order ചുവപ്പ് നിറത്തിൽ flag ചെയ്യപ്പെടുകയും linked payouts automatic ആയി freeze (`HELD`) ആകുകയും ചെയ്യുന്നു.

---

### D. Broker Governance & Risk Scoring (`/admin/brokers`)
- **KYC & Document Review:** Upload ചെയ്ത trade licenses, certificates of incorporation, authorized signatory IDs എന്നിവയുടെ നേരിട്ടുള്ള പരിശോധന.
- **Automated Risk Scoring (`riskScore`):**
  - Late delivery, customer disputes, അല്ലെങ്കിൽ unverified bank changes എന്നിവ broker-ന്റെ risk score വർദ്ധിപ്പിക്കുന്നു.
  - ഒരു broker-ന്റെ risk score നിശ്ചിത threshold-ൽ (default: `100`) എത്തുകയോ അതിൽ കൂടുകയോ ചെയ്താൽ, platform automatic ആയി account **suspend** ചെയ്യുകയും, പുതിയ listings block ചെയ്യുകയും, pending payouts hold ചെയ്യുകയും ചെയ്യുന്നു.
- **Legal Agreement Status:** Zoho Sign വഴിയുള്ള digital contract execution status track ചെയ്യുന്നു.

---

### E. Financial Controls & Disbursements

#### 1. Payout Administration (`/admin/payouts`)
- Schedule ചെയ്ത എല്ലാ broker disbursements-ഉം display ചെയ്യുന്നു.
- **Manual Bank Transfer Workflow:** Corporate banking വഴി staff funds disburse ചെയ്യുകയും `markPayoutPaid(payoutId, reference)` mutation execute ചെയ്യുകയും ചെയ്യുന്നു.
- ഇത് payout-നെ `RELEASED` ആക്കി മാറ്റുകയും, `paidAt` stamp ചെയ്യുകയും, balancing double-entry ledger journals (`BROKER_PAYABLE` debit / `PLATFORM_CASH` credit) post ചെയ്യുകയും, broker-ന് automated remittance advice email അയക്കുകയും ചെയ്യുന്നു.

#### 2. Bank Wire Reconciliation (`/admin/bank-transfers`)
- Zoho അല്ലെങ്കിൽ bank CSV-കളിൽ നിന്ന് ingest ചെയ്ത incoming bank statement lines കാണിക്കുന്നു.
- Pending `AWAITING_PAYMENT` orders-മായി statement amount-ഉം reference code-ഉം match ചെയ്ത് staff ഒറ്റ click-ൽ order activate ചെയ്യുന്നു.

#### 3. UAE VAT Summary & Tax Configuration (`/admin/tax`)
- Domestic standard-rated supplies (5%), exempt local transport, zero-rated exports, out-of-scope international fixtures എന്നിവ വേർതിരിച്ചു കാണിക്കുന്ന real-time tax reports.
- Verified ആയ 15-digit UAE TRN ഇല്ലാതെ taxable UAE events list ചെയ്യാൻ ശ്രമിക്കുന്ന sellers-നെ flag ചെയ്യുന്നു.

---

### F. Dynamic Platform Settings (`/admin/settings`)
Code redeployments ഇല്ലാതെ തന്നെ platform-ന് മേൽ instant control operational staff-ന് നൽകുന്നു:
- **Fees & Commissions:** Default buyer fee BPS, baseline commission rates, FX spread BPS.
- **Timing & Thresholds:** Checkout reservation expiry minutes (default: 15), fulfilment SLA hours, automatic suspension risk scores.
- **Emergency Switches:**
  - **Accept New Orders Toggle:** Storefront browse ചെയ്യാൻ അനുവദിച്ചുകൊണ്ട് തന്നെ checkout ഉടനടി നിർത്തിവെക്കുന്നു.
  - **Maintenance Mode Toggle:** Public storefront offline ആക്കുകയും, branded maintenance screen കാണിക്കുകയും ചെയ്യുന്നു; അതേസമയം `/admin` staff-ന് accessible ആയി തുടരും.
  - **Global Announcement Banner:** എല്ലാ pages-ലും persistent notification alerts display ചെയ്യുന്നു.
- **Server Environment Inspector:** Raw secrets expose ചെയ്യാതെ തന്നെ configure ചെയ്ത services-ഉം (Stripe, Zoho, Redis, MySQL, Mailpit) environment modes-ഉം display ചെയ്യുന്നു.
- **Audit History:** Old value, new value, acting staff email എന്നിവ സഹിതം ഓരോ setting മാറ്റത്തിന്റെയും പൂർണ്ണമായ log.
