# Payments, Multi-Currency FX & Banking

> **Package:** `@kulushi/fx`, `@kulushi/money`, `@kulushi/api`  
> **Source Directory:** `packages/fx/src/`, `apps/api/src/checkout/`, `apps/api/src/banking/`  
> **Last Updated:** November 17, 2026

---

## 1. Supported Payment Methods & Gateways

Kulushi supports two primary payment rails tailored to high-ticket luxury commerce:

1. **Credit / Debit Cards & Digital Wallets (Stripe):**
   - Visa, Mastercard, American Express, Apple Pay, Google Pay.
   - 3D Secure (3DS) mandatory authentication for fraud prevention.
   - Real-time confirmation, webhooks, and automatic inventory capture.

2. **Platform Bank Transfers (Wire Transfer):**
   - For high-net-worth individuals and corporate entities making purchases exceeding online card limits (e.g., AED 50,000 to AED 1,000,000+ for F1 Paddock Club suites or yacht charters).
   - Direct bank-to-bank transfer into Kulushi's regulated UAE bank accounts.
   - Offline reconciliation workflow with unique alphanumeric reference code matching.

---

## 2. Multi-Currency Foreign Exchange Engine (`@kulushi/fx`)

Kulushi provides a seamless international buyer experience, allowing users to browse and pay in **AED, USD, EUR, or GBP**, while maintaining unified accounting in **AED**.

```mermaid
flowchart TD
    Feed[Live Central Bank / Market FX Feed] -->|Polls every 60s| BullMQ[BullMQ 'fx-refresh' Job]
    BullMQ -->|Stores Table| Redis[(Redis Cache: FX_RATES_KEY)]
    
    OrderRequest[Buyer Checkout: GBP Listing -> Charge in AED] --> FX[convertMinor Engine]
    Redis -->|Fetches Live Table| FX
    Settings[Platform Settings: FX_SPREAD_BPS = 100] --> FX
    
    subgraph Calculation["FX Engine Algorithm"]
        Cross[1. Cross-Rate: Rate_AED / Rate_GBP]
        Spread[2. Apply Spread: CrossRate * 1.01]
        Ceil[3. Ceiling Rounding: Math.ceil with Epsilon]
    end
    
    FX --> Calculation
    Calculation --> ChargedAmount[chargedTotalMinor in AED]
    ChargedAmount --> Stripe[Stripe PaymentIntent in AED]
    ChargedAmount --> Ledger[Posted to Double-Entry Ledger in AED]
```

### Functional Currency Standard (AED)
- **Functional Base:** United Arab Emirates Dirham (`AED`) is the platform's functional currency under IAS 21.
- All Zoho Books accounting records, VAT tax returns, Stripe payouts, and internal double-entry ledgers are denominated and balanced in AED.

### Live Rate Synchronization & Polling
- Live exchange rates are refreshed continuously by the `fx-refresh` BullMQ background job.
- The parsed rate table is cached in Redis under `FX_RATES_KEY` with an exact UTC timestamp (`fetchedAt`).
- If the live feed experiences network disruption, the engine falls back to stored platform baseline rates, ensuring checkouts never fail due to external API timeouts.

### Mathematical Conversion Algorithm
1. **Cross-Rate Calculation (`crossRate`):**
   $$R_{\text{mid}} = \frac{\text{Rate}(\text{to})}{\text{Rate}(\text{from})}$$

2. **Platform Margin Spread Application:**
   Kulushi applies a configurable margin spread (governed by `FX_SPREAD_BPS`, defaulting to 100 BPS = 1.00%):
   $$R_{\text{effective}} = R_{\text{mid}} \times \left(1 + \frac{\text{spreadBps}}{10,000}\right)$$

3. **Ceiling Rounding with Floating-Point Epsilon:**
   To guarantee that platform margins are strictly preserved and avoid fractional fils leakage, the engine rounds **up** to the next minor unit using ceiling arithmetic:
   ```ts
   const FLOAT_EPSILON = 1e-6;
   const amountMinor = Math.ceil(input.amountMinor * effectiveRate - FLOAT_EPSILON);
   ```

---

## 3. Stripe Payment Gateway Architecture

### PaymentIntent Lifecycle
1. When `createCheckout` is invoked, the backend creates a Stripe `PaymentIntent`:
   - Amount: `chargedTotalMinor` (in requested currency).
   - Metadata: `orderId`, `buyerId`, `listingId`, `guestToken`.
   - Setup: Automatic payment methods enabled; 3D Secure dynamic challenge.
2. The `clientSecret` is transmitted to the `@kulushi/web` client.
3. The buyer enters their card details into the Stripe Elements SDK.
4. Upon successful card authorization, Stripe dispatches a signed webhook.

### Idempotent Webhook Processing (`WebhookEvent`)
Network retries and duplicate webhooks from Stripe are common. To prevent double-crediting or duplicate fulfilment creations:
1. Every inbound webhook signature is validated using `STRIPE_WEBHOOK_SECRET`.
2. The event ID (e.g., `evt_1N...`) is inserted into the `WebhookEvent` table with a unique database constraint.
3. If the insert fails (duplicate event), the endpoint returns `HTTP 200 OK` immediately without re-processing.
4. Business logic executes inside an atomic Prisma database transaction.

---

## 4. Platform Bank Transfers & Offline Reconciliation

For VIP clients choosing manual wire transfers:

```
[Buyer Selects Bank Transfer] 
             ▼
[Order Created: Status = AWAITING_PAYMENT (48h Payment Window)]
             ▼
[System Generates Unique Payment Reference (e.g., KUL-7842-AED)]
             ▼
[Buyer Transfers Funds from their Bank via SWIFT / Local UAE Transfer]
             ▼
[Staff / BullMQ Ingests Bank Statement Lines (BankStatementLine)]
             ▼
[Match Reference Code + Amount -> Mark Paid via GraphQL Mutation]
             ▼
[Order Status -> PAID -> Ledger Entries Posted -> Seller Notified]
```

### Platform Bank Accounts (`PlatformBankAccount`)
Kulushi maintains segregated corporate bank accounts:
- UAE Domestic Account (AED): For local transfers via Central Bank UAE Funds Transfer System (UAEFTS).
- International Multi-Currency Accounts (USD, EUR, GBP): For global SWIFT wire transfers.

### Bank Statement Matching (`BankStatementLine`)
- Bank feeds can be uploaded via CSV or synchronized automatically through Zoho Books.
- Unmatched lines display in `/admin/bank-transfers`.
- Once staff verify that the funds have cleared in Kulushi's corporate account, they execute `verifyBankTransferPayment()`, transitioning the order to `PAID` and triggering seller notifications.
