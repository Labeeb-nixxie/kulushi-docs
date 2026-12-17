# Zoho Suite Integrations

> **Ecosystem:** Zoho Corporation  
> **Integrated Apps:** Zoho Books (Accounting), Zoho Sign (Contracts), Zoho Cliq (ChatOps)  
> **Source Directory:** `apps/api/src/integrations/zoho/`, `apps/api/src/integrations/cliq/`  
> **Last Updated:** November 26, 2026

---

## 1. Architectural Strategy: The Transactional Outbox Pattern

External Zoho cloud APIs-മായുള്ള എല്ലാ ആശയവിനിമയങ്ങളും **Transactional Outbox Pattern** (`IntegrationEvent`) ഉപയോഗിച്ച് synchronous customer requests-ൽ നിന്ന് വേർതിരിച്ചിരിക്കുന്നു:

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
- Zoho-യിൽ rate limits (429) അല്ലെങ്കിൽ താൽക്കാലിക API downtime ഉണ്ടായാൽ, checkout ഒരിക്കലും fail ആകില്ല.
- Exponential backoff (`retryCount`) ഉപയോഗിച്ച് events automatic ആയി retry ചെയ്യുന്നു.
- Zoho Books-ൽ duplicate invoices അല്ലെങ്കിൽ bills ഉണ്ടാകുന്നത് idempotency keys തടയുന്നു.

---

## 2. Zoho Books Integration (GAAP/IFRS Accounting)

Corporate tax, VAT filing എന്നിവയ്ക്കായി പൂർണ്ണമായ audit records സൂക്ഷിച്ചുകൊണ്ട്, UAE-യിലെ Kulushi-യുടെ statutory general ledger ആയി Zoho Books പ്രവർത്തിക്കുന്നു.

### OAuth2 Token Management
Integration ഒരു automated OAuth2 token lifecycle നിലനിർത്തുന്നു:
- `refresh_token`, `client_id`, `client_secret` എന്നിവ environment secrets-ൽ സുരക്ഷിതമായി store ചെയ്യുന്നു.
- In-memory access token cache expire ആകുന്നതിന് മുമ്പ് automatic ആയി refresh ചെയ്യുന്നു.
- EU/UAE regional data residency-ക്കായി multi-datacenter support configure ചെയ്തിട്ടുണ്ട്.

### Entity Synchronization Rules

#### 1. Customers (Buyers)
- ഒരു buyer അവരുടെ ആദ്യ order നൽകുമ്പോൾ, ആ email ഉള്ള ഒരു customer Zoho Books-ൽ ഉണ്ടോ എന്ന് outbox worker പരിശോധിക്കുന്നു.
- ഇല്ലെങ്കിൽ, താഴെ പറയുന്നവ ഉപയോഗിച്ച് ഒരു പുതിയ Zoho Customer create ചെയ്യുന്നു:
  - Display Name: `buyer.name` അല്ലെങ്കിൽ `offlineBuyerCompanyName` / `offlineBuyerName`
  - Currency: `AED`
  - Tax Registration Number (TRN): Verified 15-digit UAE TRN (`tax_reg_no`, corporate buyer / `offlineBuyerTrn` ആണെങ്കിൽ).
  - Billing Address (`billing_address`) & Contact Information (`first_name`, `last_name`, `email`, `phone` എന്നിവയോടുകൂടിയ `contact_persons`).
- Offline orders-ൽ, ആ email ഉള്ള ഒരു Zoho Books customer ഇതിനകം നിലവിലുണ്ടെങ്കിൽ, offline details (`companyName`, `address`, `trn`, `phone`, `contactName`) നൽകിയിട്ടുണ്ടെങ്കിൽ `PUT /books/v3/contacts/{id}` വഴി നിലവിലുള്ള contact update ചെയ്യുകയും `phone` Zoho CRM-ലേക്കും pass ചെയ്യുകയും ചെയ്യുന്നു.

#### 2. Vendors (Brokers / Sellers)
- Verified brokers-നെ Zoho Vendors ആയി create ചെയ്യുന്നു.
- Legal company name, banking IBAN details, country of tax establishment എന്നിവ ഇതിൽ populate ചെയ്യുന്നു.

#### 3. Invoices (Buyer Service Fees)
- Model A പ്രകാരം, **platform service fee**-ക്കും applicable VAT-നും വേണ്ടി Kulushi buyer-ക്ക് ഒരു ഔദ്യോഗിക Tax Invoice issue ചെയ്യുന്നു.
- Line items, tax codes (`Standard Rate 5%`, `Zero Rate 0%`, അല്ലെങ്കിൽ `Out of Scope`), reference numbers എന്നിവ internal `Order` ID-യുമായി match ചെയ്യുന്നു.

#### 4. Vendor Bills (Broker Commission)
- Seller-ൽ നിന്ന് ലഭിച്ച marketplace commission record ചെയ്തുകൊണ്ട് Kulushi Zoho Books-ൽ ഒരു Vendor Bill create ചെയ്യുന്നു.
- Broker payable balance-ൽ നിന്ന് automatic ആയി debit ചെയ്യുന്നു.

#### 5. Credit Notes (Refunds)
- ഒരു order (പൂർണ്ണമായോ ഭാഗികമായോ) refund ചെയ്യുമ്പോൾ, balanced ledger journals ഉറപ്പാക്കുന്നതിനായി യഥാർത്ഥ invoice number reference ചെയ്തുകൊണ്ട് ഒരു Zoho Credit Note issue ചെയ്യുന്നു.

#### 6. Offline Order Sync & Payment Status
- **Invoice Suppression:** `Order.offlineSuppressInvoice` `true` ആയിരിക്കുമ്പോൾ, externally issue ചെയ്ത invoices duplicate ആകാതിരിക്കാൻ `enqueueOrderIntegrationEvents`-ഉം offline reconciliation-ഉം Zoho invoice events queue ചെയ്യുന്നത് ഒഴിവാക്കുന്നു.
- **Payment Status Handling:**
  - `PENDING` offline orders Zoho Books-ൽ ഒരു **unpaid (Sent)** invoice create ചെയ്യുന്നു (`recordInvoicePayment` skip ചെയ്യുന്നു).
  - `PART_PAID` offline orders `offlineAmountReceivedMinor` മാത്രമേ record ചെയ്യുന്നുള്ളൂ.
  - `PAID` offline orders map ചെയ്ത Zoho payment mode (`banktransfer`, `creditcard`, `cash`, അല്ലെങ്കിൽ `others`) ഉപയോഗിച്ച് മുഴുവൻ `totalMinor`-ഉം record ചെയ്യുന്നു.
- **Follow-Up Payments:** `recordOfflineOrderPayment` call ചെയ്യുന്നത് നിലവിലുള്ള `zohoInvoiceId`-യിൽ payment record ചെയ്യുന്നതിനായി ഒരു payment-only `CLIENT_INVOICE` event (`enqueueOfflinePaymentIntegrationEvent`) enqueue ചെയ്യുന്നു.

---

## 3. Zoho Sign Integration (Broker Legal Onboarding)

ഏതൊരു broker-ക്കും tickets list ചെയ്യാനോ payouts സ്വീകരിക്കാനോ കഴിയുന്നതിന് മുമ്പ്, അവർ നിയമപരമായി പ്രാബല്യമുള്ള ഒരു **Marketplace Vendor Agreement** execute ചെയ്യണം:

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
- Request forgery തടയുന്നതിന് എല്ലാ Zoho Sign webhook callbacks-ഉം `ZOHO_SIGN_WEBHOOK_SECRET` verify ചെയ്യുന്നു.
- Cryptographic timestamp certificates അടങ്ങിയ signed PDF private cloud storage-ൽ store ചെയ്യുന്നു.
- Verified ആയ `SIGNED` agreement record ഇല്ലാതെ ഒരു broker profile-ന് `ACTIVE`-ലേക്ക് മാറാൻ കഴിയില്ല.

---

## 4. Zoho Cliq Integration (ChatOps & Incident Alerting)

Kulushi operational telemetry നേരിട്ട് staff Zoho Cliq channels-ലേക്ക് stream ചെയ്യുന്നു (`apps/api/src/integrations/cliq/`):

### Automated Channel Streams

| Channel | Trigger Events | Content |
|---|---|---|
| `#kulushi-sales` | Order `PAID`-ലേക്ക് മാറി | Order total, event title, ticket quantity, buyer tier, commission earned. |
| `#kulushi-ops` | Bank transfer ആരംഭിച്ചു; Ticket deliver ചെയ്തു | Wire matching-നുള്ള payment reference code; SLA tracking-നുള്ള delivery confirmation. |
| `#kulushi-fraud` | Risk signal trigger; Account suspension | Broker risk score threshold (`>= 100`) കടന്നു; Buyer dispute open ചെയ്തു. |
| `#kulushi-alerts` | System exceptions; Worker errors | Redis disconnects, Stripe webhook failures, Zoho API rate limits, reconciliation drift. |

### Rich Message Formatting
Action buttons (ഉദാ: *"View in Admin"*, *"Inspect Dispute"*) ഉപയോഗിച്ചാണ് Cliq messages format ചെയ്തിരിക്കുന്നത്; ഇത് ഒറ്റ click-ൽ പ്രസക്തമായ record-ലേക്ക് നേരിട്ട് പോകാൻ staff-നെ സഹായിക്കുന്നു.
