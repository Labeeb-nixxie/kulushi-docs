# Payments, Multi-Currency FX & Banking

> **Package:** `@kulushi/fx`, `@kulushi/money`, `@kulushi/api`  
> **Source Directory:** `packages/fx/src/`, `apps/api/src/checkout/`, `apps/api/src/banking/`  
> **Last Updated:** November 17, 2026

---

## 1. Supported Payment Methods & Gateways

High-ticket luxury commerce-ന് അനുയോജ്യമായ രണ്ട് പ്രധാന payment rails ആണ് Kulushi support ചെയ്യുന്നത്:

1. **Credit / Debit Cards & Digital Wallets (Stripe):**
   - Visa, Mastercard, American Express, Apple Pay, Google Pay.
   - Fraud prevention-നായി നിർബന്ധിത 3D Secure (3DS) authentication.
   - Real-time confirmation, webhooks, automatic inventory capture.

2. **Platform Bank Transfers (Wire Transfer):**
   - Online card limits കവിയുന്ന purchases നടത്തുന്ന high-net-worth individuals-നും corporate entities-നും വേണ്ടി (ഉദാ: F1 Paddock Club suites-നോ yacht charters-നോ വേണ്ടി AED 50,000 മുതൽ AED 1,000,000+ വരെ).
   - Kulushi-യുടെ regulated UAE bank accounts-ലേക്ക് നേരിട്ടുള്ള bank-to-bank transfer.
   - Unique alphanumeric reference code matching സഹിതമുള്ള offline reconciliation workflow.

---

## 2. Multi-Currency Foreign Exchange Engine (`@kulushi/fx`)

**AED**-യിൽ ഏകീകൃത accounting നിലനിർത്തിക്കൊണ്ട് തന്നെ, **AED, USD, EUR, അല്ലെങ്കിൽ GBP** എന്നിവയിൽ browse ചെയ്യാനും pay ചെയ്യാനും users-നെ അനുവദിക്കുന്ന തടസ്സമില്ലാത്ത international buyer experience Kulushi നൽകുന്നു.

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
- **Functional Base:** IAS 21 പ്രകാരം platform-ന്റെ functional currency United Arab Emirates Dirham (`AED`) ആണ്.
- എല്ലാ Zoho Books accounting records, VAT tax returns, Stripe payouts, internal double-entry ledgers എന്നിവയും AED-യിലാണ് denominate ചെയ്യുന്നതും balance ചെയ്യുന്നതും.

### Live Rate Synchronization & Polling
- `fx-refresh` BullMQ background job വഴി live exchange rates തുടർച്ചയായി refresh ചെയ്യുന്നു.
- Parse ചെയ്ത rate table കൃത്യമായ UTC timestamp (`fetchedAt`) സഹിതം `FX_RATES_KEY`-ന് കീഴിൽ Redis-ൽ cache ചെയ്യുന്നു.
- Live feed-ൽ network disruption ഉണ്ടായാൽ, engine store ചെയ്ത platform baseline rates-ലേക്ക് fallback ചെയ്യുന്നു; അതുവഴി external API timeouts കാരണം checkouts ഒരിക്കലും fail ആകില്ല എന്ന് ഉറപ്പാക്കുന്നു.

### Mathematical Conversion Algorithm
1. **Cross-Rate Calculation (`crossRate`):**
   $$R_{\text{mid}} = \frac{\text{Rate}(\text{to})}{\text{Rate}(\text{from})}$$

2. **Platform Margin Spread Application:**
   Kulushi ഒരു configurable margin spread apply ചെയ്യുന്നു (`FX_SPREAD_BPS` നിയന്ത്രിക്കുന്നത്, default ആയി 100 BPS = 1.00%):
   $$R_{\text{effective}} = R_{\text{mid}} \times \left(1 + \frac{\text{spreadBps}}{10,000}\right)$$

3. **Ceiling Rounding with Floating-Point Epsilon:**
   Platform margins കർശനമായി സംരക്ഷിക്കപ്പെടുന്നുവെന്ന് ഉറപ്പാക്കാനും fractional fils leakage ഒഴിവാക്കാനും, ceiling arithmetic ഉപയോഗിച്ച് engine അടുത്ത minor unit-ലേക്ക് **round up** ചെയ്യുന്നു:
   ```ts
   const FLOAT_EPSILON = 1e-6;
   const amountMinor = Math.ceil(input.amountMinor * effectiveRate - FLOAT_EPSILON);
   ```

---

## 3. Stripe Payment Gateway Architecture

### PaymentIntent Lifecycle
1. `createCheckout` invoke ചെയ്യുമ്പോൾ, backend ഒരു Stripe `PaymentIntent` create ചെയ്യുന്നു:
   - Amount: `chargedTotalMinor` (ആവശ്യപ്പെട്ട currency-യിൽ).
   - Metadata: `orderId`, `buyerId`, `listingId`, `guestToken`.
   - Setup: Automatic payment methods enabled; 3D Secure dynamic challenge.
2. `clientSecret` `@kulushi/web` client-ലേക്ക് അയക്കുന്നു.
3. Buyer അവരുടെ card details Stripe Elements SDK-യിൽ enter ചെയ്യുന്നു.
4. Card authorization വിജയകരമായാൽ, Stripe ഒരു signed webhook അയക്കുന്നു.

### Idempotent Webhook Processing (`WebhookEvent`)
Stripe-ൽ നിന്നുള്ള network retries-ഉം duplicate webhooks-ഉം സാധാരണമാണ്. Double-crediting അല്ലെങ്കിൽ duplicate fulfilment creations തടയുന്നതിന്:
1. ഓരോ inbound webhook signature-ഉം `STRIPE_WEBHOOK_SECRET` ഉപയോഗിച്ച് validate ചെയ്യുന്നു.
2. Event ID (ഉദാ: `evt_1N...`) unique database constraint ഉള്ള `WebhookEvent` table-ൽ insert ചെയ്യുന്നു.
3. Insert fail ആയാൽ (duplicate event), വീണ്ടും process ചെയ്യാതെ തന്നെ endpoint ഉടനടി `HTTP 200 OK` return ചെയ്യുന്നു.
4. ഒരു atomic Prisma database transaction-നുള്ളിൽ business logic execute ചെയ്യുന്നു.

---

## 4. Platform Bank Transfers & Offline Reconciliation

Manual wire transfers തിരഞ്ഞെടുക്കുന്ന VIP clients-ന്:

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
Kulushi വേർതിരിച്ച corporate bank accounts നിലനിർത്തുന്നു:
- UAE Domestic Account (AED): Central Bank UAE Funds Transfer System (UAEFTS) വഴിയുള്ള local transfers-ന്.
- International Multi-Currency Accounts (USD, EUR, GBP): Global SWIFT wire transfers-ന്.

### Bank Statement Matching (`BankStatementLine`)
- Bank feeds CSV വഴി upload ചെയ്യാനോ Zoho Books വഴി automatic ആയി synchronize ചെയ്യാനോ സാധിക്കും.
- Match ചെയ്യാത്ത lines `/admin/bank-transfers`-ൽ display ചെയ്യുന്നു.
- Kulushi-യുടെ corporate account-ൽ funds clear ആയി എന്ന് staff verify ചെയ്തു കഴിഞ്ഞാൽ, അവർ `verifyBankTransferPayment()` execute ചെയ്യുന്നു; ഇത് order-നെ `PAID`-ലേക്ക് മാറ്റുകയും seller notifications trigger ചെയ്യുകയും ചെയ്യുന്നു.
