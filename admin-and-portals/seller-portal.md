# Seller & Broker Portal (`/sell`)

> **Package:** `@kulushi/web`  
> **Route Directory:** `apps/web/app/sell/`  
> **Target Audience:** Verified Event Ticket Brokers, Luxury Concierge Partners, and Experience Operators  
> **Last Updated:** November 17, 2026

---

## 1. Broker Onboarding & KYC Compliance Pipeline

Kulushi enforces institutional-grade compliance standards to guarantee ticket authenticity and protect buyers against fraud or non-delivery:

```
┌────────────────────────┐
│  1. Registration Form  │  Company Trading Name, Jurisdiction, VAT/TRN Details
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│  2. KYC Verification   │  Upload Trade License, Signatory Passport, Bank IBAN Letter
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│  3. Legal Agreement    │  Automated Digital Contract Signing via Zoho Sign
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│  4. Admin Approval     │  Staff Vets Documents -> Flips Profile to 'ACTIVE'
└────────────────────────┘
```

### Onboarding Steps
1. **Initial Registration (`/become-a-provider`):** Broker submits corporate identity, primary contact information, bank account currency, and tax residency.
2. **KYC Document Vault (`/sell/verification`):**  
   - Commercial Trade License / Certificate of Incorporation.
   - Bank Account Verification Letter (must match trading company name).
   - Authorized Signatory Passport / Emirates ID.
3. **Automated Contract Execution:** System dispatches the Kulushi Marketplace Agreement via **Zoho Sign**. Once digitally executed, the signed PDF is cryptographically archived.
4. **Staff Approval Gate:** Staff perform compliance verification in `/admin/brokers`. Only an `ACTIVE`, approved broker profile can list tickets.

---

## 2. Inventory & Listing Management (`/sell/listings`)

The broker listings portal provides high-efficiency inventory controls for professional ticketing desks:

### Single Listing Creation & Editing
- **Placement Attributes:** Event selection, venue zone, section name, row, seat range.
- **Selling Rules:** Split type (`ANY`, `PAIRS`, `AVOID_ONE`, `NONE`), unit price, selling currency (AED, USD, EUR, GBP), quantity.
- **Luxury Descriptions:** Comprehensive text field supporting up to **3,000 characters** with live character counter validation, ideal for detailing hospitality perks (gourmet catering, pit walks, parking passes).
- **Delivery Configuration:** Selects delivery mechanism:
  - Mobile App Transfer (with target app selection e.g., F1 Tickets, UEFA Mobile).
  - Electronic PDF Upload.
  - Physical Courier Delivery.

### Browser-Side Filter Engine (`apps/web/src/broker/listing-filters.ts`)
Brokers managing hundreds of ticket rows can filter dynamically without page reloads:
- Filter by status (`ACTIVE`, `PENDING_REVIEW`, `PAUSED`, `SOLD_OUT`), sport, venue, event dates, stock remaining, and price ranges.
- Filter state lives in the URL query string, supporting browser history and shareable views.

---

## 3. Spreadsheet Bulk Import Wizard (`/sell/listings/import`)

For high-volume ticket brokers managing enterprise inventory feeds, Kulushi provides an intelligent spreadsheet import engine:

### Supported Formats
- **Microsoft Excel (`.xlsx`):** Pre-formatted template featuring interactive dropdown menus and reference tabs (active Events, Venues, Category mappings, and Guide).
- **Comma-Separated Values (`.csv`):** Lightweight format with header and comment `#` hint rows.

### Intelligent Ingestion Rules (`packages/domain/src/listings/import-rules.ts`)
1. **Audience-Tagged Field Validation:** Columns reserved for staff (e.g., custom broker attribution, internal markups) are safely ignored when uploaded by a broker.
2. **Safe Re-upload Behavior:** When re-uploading an existing inventory sheet, **blank cells preserve existing values** instead of overwriting them with `null`.
3. **Dry-Run Preview (`previewListingImport`):** The engine validates the entire sheet in memory, highlighting row-by-row syntax errors, invalid split types, or unrecognized section names before any data is committed.
4. **Batch Commit (`commitListingImport`):** Valid rows are created or updated inside an atomic database transaction. Rows with zero changes are marked `UNCHANGED`.

---

## 4. Order Fulfilment & Delivery Workflow (`/sell/fulfilments`)

When an order is paid, the broker receives an immediate notification and email with clear SLA deadlines:

```mermaid
sequenceDiagram
    participant Order as Order Notification
    actor Broker as Seller / Broker
    participant Portal as Broker Portal (/sell/fulfilments)
    participant Buyer as Customer / Buyer

    Order->>Broker: Order PAID Notification (SLA Countdown Active)
    Broker->>Portal: Opens Fulfilment Item
    
    alt Mobile App Transfer
        Portal->>Broker: Displays Decrypted Buyer App Email & Name
        Broker->>Broker: Executes Transfer in Official Event App (e.g. F1 Tickets)
        Broker->>Portal: Enters External Reference & clicks "Mark as Transferred"
        Portal->>Buyer: Sends TICKET_TRANSFERRED Email with Acceptance Guide
    else PDF E-Ticket Upload
        Broker->>Portal: Drags & Drops PDF Ticket File
        Portal->>Portal: Validates PDF & SHA-256 Checksum
        Portal->>Buyer: Ticket Ready for Download in Customer Dashboard
    end

    Note over Portal,Buyer: 48-Hour Buyer Review SLA Begins
    Buyer->>Portal: Confirms Tickets (OR Auto-Confirms after 48h)
    Portal->>Broker: Order COMPLETED -> Funds Moved to 'Available Payout'
```

---

## 5. Financial Dashboard & Payout Tracking (`/sell/payouts`)

The broker financial dashboard provides clear, real-time visibility into earnings and cash flow:

### Balance Breakdown
1. **Available for Payout:** Net funds from orders that have been successfully confirmed or auto-confirmed by the buyer.
2. **Pending Fulfilment:** Gross revenue locked in active fulfilment pipelines awaiting delivery.
3. **Held in Dispute:** Funds temporarily frozen due to an open customer enquiry or dispute.

### Payout Execution & Statements
- Payouts are disbursed via direct corporate bank wire into the broker's verified IBAN account.
- Every completed payout includes:
  - Banking payment reference code.
  - Value date and clearing currency.
  - Line-by-line itemized breakdown detailing gross ticket price, platform commission deducted, applicable VAT, and net transferred amount.
  - Downloadable settlement statement PDF conforming to international tax accounting standards.
