# Zoho Suite Integrations

> **Ecosystem:** Zoho Corporation  
> **Integrated Apps:** Zoho Books (Accounting), Zoho Sign (Contracts), Zoho Cliq (ChatOps)  
> **Source Directory:** `apps/api/src/integrations/zoho/`, `apps/api/src/integrations/cliq/`  
> **Last Updated:** November 26, 2026

---

## 1. Architectural Strategy: The Transactional Outbox Pattern

All communication with external Zoho cloud APIs is decoupled from synchronous customer requests using the **Transactional Outbox Pattern** (`IntegrationEvent`):

```
[Customer Checkout Succeeded] 
             │
             ▼ (Single Atomic Database Transaction)
┌────────────────────────────────────────┐
│ 1. Order Status -> PAID                │
│ 2. Post Internal LedgerEntry Records   │
│ 3. Insert 'IntegrationEvent' (Pending) │
└────────────────────────────────────────┘
             │
             ▼ (BullMQ Background Worker)
[BullMQ 'zoho-sync' drains IntegrationEvent outbox]
             │
             ├──► Zoho Books API (Invoices, Bills, Customers)
             ├──► Zoho Sign API (Contract Status)
             └──► Zoho Cliq API (Real-Time Ops Alerts)
```

### Why This Matters
- If Zoho experiences rate limits (429) or temporary API downtime, checkout never fails.
- Events retry automatically with exponential backoff (`retryCount`).
- Idempotency keys prevent duplicate invoices or bills in Zoho Books.

---

## 2. Zoho Books Integration (GAAP/IFRS Accounting)

Zoho Books serves as Kulushi's statutory general ledger in the UAE, maintaining complete audit records for corporate tax and VAT filing.

### OAuth2 Token Management
The integration maintains an automated OAuth2 token lifecycle:
- Stores `refresh_token`, `client_id`, and `client_secret` securely in environment secrets.
- In-memory access token cache refreshes automatically before expiration.
- Multi-datacenter support configured for EU/UAE regional data residency.

### Entity Synchronization Rules

#### 1. Customers (Buyers)
- When a buyer places their first order, the outbox worker checks if a customer with that email exists in Zoho Books.
- If not found, it creates a new Zoho Customer populated with:
  - Display Name: `buyer.name` or `offlineBuyerCompanyName` / `offlineBuyerName`
  - Currency: `AED`
  - Tax Registration Number (TRN): Verified 15-digit UAE TRN (`tax_reg_no`, if corporate buyer / `offlineBuyerTrn`).
  - Billing Address (`billing_address`) & Contact Information (`contact_persons` with `first_name`, `last_name`, `email`, `phone`).
- For offline orders, if a Zoho Books customer with that email already exists and offline details (`companyName`, `address`, `trn`, `phone`, `contactName`) are provided, the existing contact is updated via `PUT /books/v3/contacts/{id}` and `phone` is also passed to Zoho CRM.

#### 2. Vendors (Brokers / Sellers)
- Verified brokers are created as Zoho Vendors.
- Populated with legal company name, banking IBAN details, and country of tax establishment.

#### 3. Invoices (Buyer Service Fees)
- Under Model A, Kulushi issues an official Tax Invoice to the buyer for the **platform service fee** plus applicable VAT.
- Line items, tax codes (`Standard Rate 5%`, `Zero Rate 0%`, or `Out of Scope`), and reference numbers match the internal `Order` ID.

#### 4. Vendor Bills (Broker Commission)
- Kulushi creates a Vendor Bill in Zoho Books recording the marketplace commission earned from the seller.
- Automatically debited against the broker payable balance.

#### 5. Credit Notes (Refunds)
- When an order is refunded (in full or in part), a Zoho Credit Note is issued, referencing the original invoice number to ensure balanced ledger journals.

#### 6. Offline Order Sync & Payment Status
- **Invoice Suppression:** When `Order.offlineSuppressInvoice` is `true`, `enqueueOrderIntegrationEvents` and offline reconciliation skip queuing Zoho invoice events to avoid duplicating externally issued invoices.
- **Payment Status Handling:**
  - `PENDING` offline orders create an **unpaid (Sent)** invoice in Zoho Books (`recordInvoicePayment` is skipped).
  - `PART_PAID` offline orders record only `offlineAmountReceivedMinor`.
  - `PAID` offline orders record the full `totalMinor` using the mapped Zoho payment mode (`banktransfer`, `creditcard`, `cash`, or `others`).
- **Follow-Up Payments:** Calling `recordOfflineOrderPayment` enqueues a payment-only `CLIENT_INVOICE` event (`enqueueOfflinePaymentIntegrationEvent`) to record the payment against the existing `zohoInvoiceId`.

---

## 3. Zoho Sign Integration (Broker Legal Onboarding)

Before any broker can list tickets or receive payouts, they must execute a legally binding **Marketplace Vendor Agreement**:

```mermaid
sequenceDiagram
    actor Broker
    participant API as Kulushi API
    participant Sign as Zoho Sign API
    participant Staff as Kulushi Staff

    Broker->>API: Completes KYC Profile & Submits Application
    API->>Sign: Generates Agreement from Template (Company Name, Reg Number, Signatory)
    Sign->>Broker: Emails Secure Signing Link
    Broker->>Sign: Digitally Signs via eIDAS / UAE Pass / Electronic Signature
    Sign->>API: Webhook: document_completed (Signature Verified)
    API->>API: 1. Verify ZOHO_SIGN_WEBHOOK_SECRET<br/>2. Set agreementStatus = SIGNED<br/>3. Download & attach signed PDF to BrokerDocument
    API->>Staff: Notifies Staff: Broker Ready for Final Review
    Staff->>API: Approves Broker -> Status: ACTIVE
```

### Security & Non-Repudiation
- All Zoho Sign webhook callbacks verify `ZOHO_SIGN_WEBHOOK_SECRET` to prevent request forgery.
- The signed PDF containing cryptographic timestamp certificates is stored in private cloud storage.
- A broker profile cannot transition to `ACTIVE` without a verified `SIGNED` agreement record.

---

## 4. Zoho Cliq Integration (ChatOps & Incident Alerting)

Kulushi streams operational telemetry directly into staff Zoho Cliq channels (`apps/api/src/integrations/cliq/`):

### Automated Channel Streams

| Channel | Trigger Events | Content |
|---|---|---|
| `#kulushi-sales` | Order transitioned to `PAID` | Order total, event title, ticket quantity, buyer tier, and commission earned. |
| `#kulushi-ops` | Bank transfer initiated; Ticket delivered | Payment reference code for wire matching; Delivery confirmation for SLA tracking. |
| `#kulushi-fraud` | Risk signal trigger; Account suspension | Broker risk score exceeded threshold (`>= 100`); Dispute opened by buyer. |
| `#kulushi-alerts` | System exceptions; Worker errors | Redis disconnects, Stripe webhook failures, Zoho API rate limits, reconciliation drift. |

### Rich Message Formatting
Cliq messages are formatted with action buttons (e.g., *"View in Admin"*, *"Inspect Dispute"*), allowing staff to jump directly to the relevant record with one click.
