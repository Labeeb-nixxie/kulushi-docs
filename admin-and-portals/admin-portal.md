# Admin Operations Portal (`/admin`)

> **Package:** `@kulushi/web`  
> **Route Directory:** `apps/web/app/admin/`  
> **Target Audience:** Internal Operations Staff (`STAFF`) and Super-Administrators (`ADMIN`)  
> **Last Updated:** November 17, 2026

---

## 1. Portal Architecture & Security

The Admin Portal is the mission-control centre for Kulushi's operations team. It provides comprehensive control over catalogue inventory, order fulfilment, broker vetting, financial disbursements, and platform governance.

### Access Control Matrix
- Protected by server-side session authentication checks (`session.user.role`).
- **`STAFF` Role:** Can view dashboards, browse orders, inspect fulfilments, manage listings, and review customer tickets. Sensitive financial actions (releasing payouts, altering tax rules, mutating platform settings) are restricted to read-only.
- **`ADMIN` Role:** Full administrative privileges, including manual ledger adjustments, broker suspensions, payout approvals, and dynamic setting overrides.

### Interface Design
- **`AdminDrawer`:** Persistent sidebar navigation with collapsible sections: Commerce, Catalogue, Marketplace, Finance, Content, and Settings.
- **`FilterBar`:** High-performance, URL-synchronized query filter bar supporting text search, dropdown select menus, and expandable multi-field filter trays (`adminListingWhere`).

---

## 2. Core Functional Modules

### A. Listings Management (`/admin/listings`)
The listings table is engineered for maximum operational clarity across thousands of high-value inventory items:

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
1. **Zone / Section Formatting:** Clean, uncluttered presentation displaying the primary zone or section name. Secondary sub-labels are omitted from view, while the browser `title` tooltip retains full breadcrumb details (`Zone · Section · Row · Seats`) on hover.
2. **Source / Provider Distinction:**
   - `Kulushi House`: Direct platform-owned inventory.
   - `XS2Event`: Wholesale B2B syndicated stock.
   - `External Provider`: Third-party secondary marketplace brokers.
3. **Seller Attribution:** Displays the verified broker trading name with an explicit `House inventory` or `Provider` secondary tag.
4. **Rich 3,000-Character Descriptions:**
   - Both ticket and bespoke service listing forms support comprehensive descriptions up to **3,000 characters**.
   - Includes live character counters (`100/3000`) and helpful luxury merchandising placeholder guides.
5. **AED Secondary Price Display:**
   - For non-AED listings, the Price Each column displays the converted AED equivalent (rounded up to the nearest whole AED) as secondary text beneath the primary listing price.
6. **Manual Inventory Adjustment (`/admin/listings/[id]`):**
   - Staff can use the **Adjust stock** drawer (`adjustListingInventory`) to manually add stock, remove stock, or record external sales across the Online (`quantityAvailable`) or Offline (`offlineQuantity`) pools, recording `StockMovement` (`EXTERNAL_SALE`, `MANUAL_ADD`, `MANUAL_REMOVE`) and `AuditLog` entries.

#### Advanced Filter Engine (`apps/web/src/admin/listing-filters.ts`)
Staff can filter across 20+ operational dimensions: Status, Selling Account, Sport, Venue, Event Dates, Review State, Booking Mode (Instant vs On-Request), Ticket Delivery Type, Split Type, Stock Levels, and Currency.

---

### B. Order & Booking Inspection (`/admin/orders`)
- **Default Active View & Filter Preservation:** Defaults to `Active (Excl. Cancelled)` (excluding `CANCELLED`, `REFUNDED`, and `DISPUTED` orders, while `All` and individual statuses remain selectable). Opening an order preserves the active filter/page URL via `returnTo`, so `← Orders` returns to the same filtered view.
- **Offline Orders & Invoice Suppression (`/admin/orders/new`):** Staff can record manual offline orders with payment status (`PAID`, `PART_PAID`, `PENDING`), customer/VAT details, and an option to suppress automatic invoice generation (`offlineSuppressInvoice`) when an external/manual invoice has already been issued.
- **Full Transaction Timeline:** Complete chronological log from initial checkout intent, Stripe payment confirmation, broker notification, to ticket delivery.
- **Mobile Transfer Credentials Viewer:** Decrypts buyer ticketing app credentials (`orderAppContext`) using staff-authorized cryptographic privileges so staff can assist brokers in resolving delivery snags.
- **Manual Status Transitions:** Provides controlled fail-safes to mark orders fulfilled or refunded with mandatory audit reasoning.

---

### C. Fulfilment & Delivery Monitoring
- **SLA Countdown Timers:** Color-coded badges indicating hours remaining until event gate opening or delivery deadline.
- **Ticket Asset Viewer:** In-browser preview for uploaded PDF e-tickets with SHA-256 verification.
- **Dispute Escalation:** When a buyer opens a dispute, the order is flagged red, and linked payouts are automatically frozen (`HELD`).

---

### D. Broker Governance & Risk Scoring (`/admin/brokers`)
- **KYC & Document Review:** Direct inspection of uploaded trade licenses, certificates of incorporation, and authorized signatory IDs.
- **Automated Risk Scoring (`riskScore`):**
  - Late delivery, customer disputes, or unverified bank changes increment the broker's risk score.
  - If a broker's risk score reaches or exceeds the configured threshold (default: `100`), the platform **automatically suspends** the account, blocking new listings and holding pending payouts.
- **Legal Agreement Status:** Tracks digital contract execution status via Zoho Sign.

---

### E. Financial Controls & Disbursements

#### 1. Payout Administration (`/admin/payouts`)
- Displays all scheduled broker disbursements.
- **Manual Bank Transfer Workflow:** Staff disburse funds via corporate banking and execute the `markPayoutPaid(payoutId, reference)` mutation.
- This flips the payout to `RELEASED`, stamps `paidAt`, posts balancing double-entry ledger journals (`BROKER_PAYABLE` debit / `PLATFORM_CASH` credit), and sends an automated remittance advice email to the broker.

#### 2. Bank Wire Reconciliation (`/admin/bank-transfers`)
- Surfaces incoming bank statement lines ingested from Zoho or bank CSVs.
- Staff match the statement amount and reference code against pending `AWAITING_PAYMENT` orders, activating the order with one click.

#### 3. UAE VAT Summary & Tax Configuration (`/admin/tax`)
- Real-time tax reports breaking down domestic standard-rated supplies (5%), exempt local transport, zero-rated exports, and out-of-scope international fixtures.
- Flags sellers attempting to list taxable UAE events without a verified 15-digit UAE TRN.

---

### F. Dynamic Platform Settings (`/admin/settings`)
Provides operational staff with instant control over the platform without requiring code redeployments:
- **Fees & Commissions:** Default buyer fee BPS, baseline commission rates, FX spread BPS.
- **Timing & Thresholds:** Checkout reservation expiry minutes (default: 15), fulfilment SLA hours, automatic suspension risk scores.
- **Emergency Switches:**
  - **Accept New Orders Toggle:** Halts checkout immediately while leaving the storefront browsable.
  - **Maintenance Mode Toggle:** Takes the public storefront offline, showing a branded maintenance screen while keeping `/admin` accessible to staff.
  - **Global Announcement Banner:** Displays persistent notification alerts across all pages.
- **Server Environment Inspector:** Displays configured services (Stripe, Zoho, Redis, MySQL, Mailpit) and environment modes without exposing raw secrets.
- **Audit History:** Full log of every setting change with old value, new value, and acting staff email.
