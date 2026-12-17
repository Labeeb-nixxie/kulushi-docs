# Commerce, Checkout & Order State Machine

> **Package:** `@kulushi/api`, `@kulushi/web`, `@kulushi/domain`  
> **Primary Source:** `apps/api/src/checkout/`, `apps/web/app/checkout/`  
> **Last Updated:** November 17, 2026

---

## 1. End-to-End Checkout Pipeline

Payment-ന് ശ്രമിക്കുന്നതിന് മുമ്പ് തന്നെ inventory availability ഉറപ്പാക്കേണ്ട high-value luxury transactions-ന് വേണ്ടി രൂപകൽപ്പന ചെയ്ത ഒരു atomic, multi-stage pipeline ആണ് Kulushi checkout.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer
    participant Web as Storefront (@kulushi/web)
    participant API as Backend API (@kulushi/api)
    participant Domain as Domain Rules (@kulushi/domain)
    participant Stripe as Stripe Gateway
    participant BullMQ as Job Workers (BullMQ)

    Buyer->>Web: Selects Listing & Quantity
    Web->>Domain: validateSplitQuantity(splitType, available, requested)
    Domain-->>Web: ok(valid)
    Web->>API: createCheckout(listingId, quantity, chargeCurrency)
    API->>API: Atomic Transaction:
    Note over API: 1. Create 15-min Reservation<br/>2. Decrement listing.quantityAvailable<br/>3. Compute UAE VAT & Buyer Fee<br/>4. Calculate FX conversion with spread & ceil<br/>5. Create Order (status: PENDING)
    API-->>Web: Order ID & Client Secret / Presence Token

    Web->>Buyer: Displays Checkout Page (15-min countdown timer)
    
    opt Mobile Transfer Ticket
        Buyer->>Web: Submits Ticketing App Credentials
        Web->>API: submitOrderAppDetails(orderId, values, saveForFuture)
        API->>API: AES-256-GCM Encrypt & store in Fulfilment
    end

    opt Attendee Details (VIP / Named Entry)
        Buyer->>Web: Enters Guest Names & Passports
        Web->>API: saveAttendeeDetails(orderId, guestList)
    end

    Buyer->>Web: Submits Card Payment
    Web->>Stripe: Confirm PaymentIntent
    Stripe-->>Web: Payment Succeeded
    Stripe->>API: Webhook: payment_intent.succeeded
    API->>API: Idempotent Webhook Processing:
    Note over API: 1. Update Order -> PAID<br/>2. Transition Fulfilment -> IN_PROGRESS<br/>3. Commit Reservation to permanent OrderItems<br/>4. Post Double-Entry Ledger Entries<br/>5. Queue Zoho Books Invoice Sync
    API->>BullMQ: Enqueue delivery reminders & SLA timers
    API-->>Web: Order Confirmed
    Web->>Buyer: Order Confirmation & Receipt Screen
```

---

## 2. Order State Machine

Domain level-ലും database level-ലും enforce ചെയ്തിട്ടുള്ള ഒരു വ്യക്തമായ finite-state machine ആണ് order lifecycle നിയന്ത്രിക്കുന്നത്:

```
                  ┌──────────────┐
                  │   PENDING    │
                  └──────┬───────┘
                         │
             ┌───────────┴───────────┐
      Card Payment             Bank Transfer
             │                       │
             ▼                       ▼
      ┌──────────────┐      ┌──────────────────┐
      │     PAID     │      │ AWAITING_PAYMENT │
      └──────┬───────┘      └────────┬─────────┘
             │                       │ Payment Verified
             ├───────────────────────┘
             ▼
      ┌──────────────┐
      │  FULFILLING  │
      └──────┬───────┘
             │ All items marked transferred / PDF uploaded
             ▼
      ┌──────────────┐
      │  DELIVERED   │
      └──────┬───────┘
             │
      ┌──────┴───────────────────────┐
Buyer confirms or SLA auto-confirms  Buyer opens dispute
      │                              │
      ▼                              ▼
┌──────────────┐              ┌──────────────┐
│  COMPLETED   │              │   DISPUTED   │
└──────────────┘              └──────┬───────┘
                                     │
                             ┌───────┴───────┐
                      Dispute Resolved  Refund Issued
                             │               │
                             ▼               ▼
                      ┌──────────────┐┌──────────────┐
                      │  COMPLETED   ││   REFUNDED   │
                      └──────────────┘└──────────────┘
```

### State Definitions & Trigger Events

| Order State | Meaning & Invariants | Next Valid States |
|---|---|---|
| `PENDING` | Order create ചെയ്തു; 15-minute inventory reservation active ആണ്. | `PAID`, `AWAITING_PAYMENT`, `CANCELLED` |
| `AWAITING_PAYMENT` | Platform Bank Transfer select ചെയ്തു; wire transfer proof-ഉം reconciliation-ഉം കാത്തിരിക്കുന്നു. | `PAID`, `CANCELLED` |
| `PAID` | Stripe വഴി payment capture ചെയ്തു അല്ലെങ്കിൽ bank transfer വഴി verify ചെയ്തു. Fulfil ചെയ്യാൻ broker-ന് notification അയച്ചു. | `FULFILLING`, `REFUNDED` |
| `FULFILLING` | കുറഞ്ഞത് ഒരു item എങ്കിലും seller transfer ചെയ്യുകയോ deliver ചെയ്യുകയോ ചെയ്തിട്ടുണ്ട്. | `DELIVERED`, `DISPUTED` |
| `DELIVERED` | എല്ലാ ticket items-ഉം deliver/transfer ചെയ്തു. 48-hour buyer review SLA countdown ആരംഭിക്കുന്നു. | `COMPLETED`, `DISPUTED` |
| `COMPLETED` | Buyer receipt confirm ചെയ്തു അല്ലെങ്കിൽ dispute ഇല്ലാതെ SLA auto-confirm ആയി. Broker-ന് payout schedule ചെയ്തു. | *Terminal State* |
| `DISPUTED` | Tickets നഷ്ടപ്പെട്ടതായോ, തെറ്റായ section ആണെന്നോ, invalid barcode ആണെന്നോ buyer report ചെയ്തു. Payout `HELD` ആക്കി മാറ്റി. | `COMPLETED`, `REFUNDED` |
| `REFUNDED` | Stripe അല്ലെങ്കിൽ bank reversal വഴി buyer-ന് full അല്ലെങ്കിൽ partial refund തിരികെ നൽകി. Credit notes post ചെയ്തു. | *Terminal State* |
| `CANCELLED` | Abandoned checkout, expire ആയ 15-minute timer, അല്ലെങ്കിൽ reject ആയ bank transfer. Stock തിരികെ restore ചെയ്തു. | *Terminal State* |

---

## 3. Booking Modes: Instant vs On-Request

Inventory volatility-യും exclusivity-യും അടിസ്ഥാനമാക്കി Kulushi listings രണ്ട് വ്യത്യസ്ത booking patterns support ചെയ്യുന്നു:

### 1. Instant Booking (`bookingMode: 'INSTANT'`)
- കൈവശം confirmed stock ഉള്ള verified ticket listings-ന് standard ആണ്.
- Buyer നേരിട്ട് payment-ലേക്ക് കടക്കുന്നു; inventory atomically lock ചെയ്യപ്പെടുകയും, charge ചെയ്യപ്പെടുകയും, assign ചെയ്യപ്പെടുകയും ചെയ്യുന്നു.

### 2. On-Request Concierge (`bookingMode: 'ON_REQUEST'`)
- Itinerary അല്ലെങ്കിൽ group size അനുസരിച്ച് pricing മാറുന്ന high-value VIP services-ന് (mega-yacht charters, presidential suites, custom close protection details) ഉപയോഗിക്കുന്നു.
- **Workflow:**
  1. Buyer dates, group size, custom requirements എന്നിവ വ്യക്തമാക്കിക്കൊണ്ട് ഒരു bespoke enquiry submit ചെയ്യുന്നു.
  2. Staff-നും authorized provider-നും admin/seller inbox-ൽ request ലഭിക്കുന്നു.
  3. Guaranteed pricing, payment validity window, terms എന്നിവ സഹിതം ഒരു ഔദ്യോഗിക `ServiceQuote` generate ചെയ്യുന്നു.
  4. Quote-ന്റെ parameters pre-configure ചെയ്ത, സുരക്ഷിതമായ ഒരു one-click checkout link buyer-ന് ലഭിക്കുന്നു.
  5. Pay ചെയ്തു കഴിഞ്ഞാൽ, അത് ഉടനടി standard order & fulfilment state machine-ലേക്ക് ചേരുന്നു.

---

## 4. Mobile Transfer Ticket Workflow & Security

പ്രധാനപ്പെട്ട ആധുനിക sporting fixtures-ൽ (Formula 1, FIFA, UEFA, Wimbledon) 70%-ലധികവും static PDFs-ന് പകരം digital mobile app transfers ആണ് ഉപയോഗിക്കുന്നത്:

### Dynamic App Definition Layer
"F1 Tickets", "UEFA Mobile Tickets", അല്ലെങ്കിൽ "Ticketmaster" പോലുള്ള structured application profiles (`App`) database store ചെയ്യുന്നു. ഓരോ app-ഉം ആവശ്യമായ dynamic transfer fields (`AppFieldDefinition`) define ചെയ്യുന്നു:
- `ACCOUNT_EMAIL`: Official ticketing app-ൽ register ചെയ്തിട്ടുള്ള recipient-ന്റെ email.
- `ACCOUNT_NAME`: App account-മായി match ചെയ്യുന്ന മുഴുവൻ legal name.
- `ACCOUNT_PHONE`: Country calling code സഹിതമുള്ള mobile number.

### Military-Grade Credential Encryption (AES-256-GCM)
Checkout സമയത്ത് ഒരു buyer അവരുടെ app credentials submit ചെയ്യുമ്പോൾ:
- ഒരു master server key (`APP_DETAIL_CIPHER_KEY`) ഉപയോഗിച്ച് **AES-256-GCM** വഴി data encrypt ചെയ്യുന്നു.
- Plaintext credentials **ഒരിക്കലും log ചെയ്യുകയോ** plaintext database columns-ൽ store ചെയ്യുകയോ ഇല്ല.
- Ciphertext `Fulfilment.appDetailValues`-ൽ store ചെയ്യുന്നു.
- ഭാവിയിലെ purchases-ൽ 1-click checkout-നായി buyers-ന് അവരുടെ credential `BuyerAppCredential`-ൽ save ചെയ്യാൻ സാധിക്കും.
- Order owner-ക്കും authorized staff-നും (`STAFF`, `ADMIN`) മാത്രമേ decryption permissions ഉള്ളൂ.

### Transfer Execution (`markTicketTransferred`)
1. Broker `/sell/fulfilments` തുറന്ന് buyer-ന്റെ decrypted transfer email/account name കാണുന്നു.
2. Broker official external ticketing app-നുള്ളിൽ transfer execute ചെയ്യുന്നു.
3. Broker Kulushi-ൽ external transfer reference code enter ചെയ്ത് **"Mark as Transferred"** click ചെയ്യുന്നു.
4. System ഒരു atomic compare-and-swap mutation execute ചെയ്യുന്നു:
   - `Fulfilment.status = DELIVERED` എന്ന് set ചെയ്യുന്നു.
   - Transfer എങ്ങനെ accept ചെയ്യാം എന്ന നിർദ്ദേശങ്ങളോടുകൂടി buyer-ന് ഉടനടി ഒരു `TICKET_TRANSFERRED` email-ഉം in-app notification-ഉം അയക്കുന്നു.
   - Buyer order portal-ലെ static PDF download buttons disable ചെയ്യുന്നു.

---

## 5. Fulfilment SLA & Auto-Confirmation Job

Buyers-നെ സംരക്ഷിക്കുന്നതിനൊപ്പം sellers-ന് കൃത്യസമയത്ത് disbursements ലഭിക്കുന്നു എന്ന് ഉറപ്പാക്കാനും:
- Tickets deliver ചെയ്യുമ്പോൾ, ഒരു **48-hour buyer review SLA** (`slaDueAt`) ആരംഭിക്കുന്നു.
- Buyer tickets പരിശോധിച്ച് "Confirm Tickets" click ചെയ്താൽ, order ഉടനടി `COMPLETED`-ലേക്ക് മാറുകയും broker funds release ആകുകയും ചെയ്യുന്നു.
- 48 മണിക്കൂറിനുള്ളിൽ buyer പ്രതികരിക്കാതിരിക്കുകയും dispute ഒന്നും open ചെയ്യാതിരിക്കുകയും ചെയ്താൽ, BullMQ background job ആയ `autoConfirmDeliveries` automatic ആയി order-നെ `COMPLETED`-ലേക്ക് മാറ്റുന്നു.
- ഒരു dispute ഉന്നയിച്ചാൽ, countdown freeze ആകുകയും staff manual arbitration പൂർത്തിയാക്കുന്നത് വരെ linked `Payout` `HELD` അവസ്ഥയിലേക്ക് മാറുകയും ചെയ്യുന്നു.
