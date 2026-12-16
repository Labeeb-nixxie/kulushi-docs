# Commerce, Checkout & Order State Machine

> **Package:** `@kulushi/api`, `@kulushi/web`, `@kulushi/domain`  
> **Primary Source:** `apps/api/src/checkout/`, `apps/web/app/checkout/`  
> **Last Updated:** November 17, 2026

---

## 1. End-to-End Checkout Pipeline

The Kulushi checkout is an atomic, multi-stage pipeline designed for high-value luxury transactions where inventory availability must be guaranteed before payment is attempted.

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

The order lifecycle is governed by an explicit finite-state machine enforced at both the domain and database levels:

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
| `PENDING` | Order created; 15-minute inventory reservation is active. | `PAID`, `AWAITING_PAYMENT`, `CANCELLED` |
| `AWAITING_PAYMENT` | Selected Platform Bank Transfer; waiting for wire transfer proof and reconciliation. | `PAID`, `CANCELLED` |
| `PAID` | Payment captured via Stripe or verified via bank transfer. Broker notified to fulfil. | `FULFILLING`, `REFUNDED` |
| `FULFILLING` | At least one item has been transferred or delivered by the seller. | `DELIVERED`, `DISPUTED` |
| `DELIVERED` | All ticket items have been delivered/transferred. 48-hour buyer review SLA countdown starts. | `COMPLETED`, `DISPUTED` |
| `COMPLETED` | Buyer confirmed receipt OR SLA auto-confirmed without dispute. Payout scheduled for broker. | *Terminal State* |
| `DISPUTED` | Buyer reported missing tickets, wrong section, or invalid barcode. Payout moved to `HELD`. | `COMPLETED`, `REFUNDED` |
| `REFUNDED` | Full or partial refund returned to buyer via Stripe or bank reversal. Credit notes posted. | *Terminal State* |
| `CANCELLED` | Abandoned checkout, expired 15-minute timer, or rejected bank transfer. Stock restored. | *Terminal State* |

---

## 3. Booking Modes: Instant vs On-Request

Kulushi listings support two distinct booking patterns based on inventory volatility and exclusivity:

### 1. Instant Booking (`bookingMode: 'INSTANT'`)
- Standard for verified ticket listings with confirmed stock in hand.
- The buyer proceeds directly through payment; inventory is atomically locked, charged, and assigned.

### 2. On-Request Concierge (`bookingMode: 'ON_REQUEST'`)
- Used for high-value VIP services (mega-yacht charters, presidential suites, custom close protection details) where pricing varies by itinerary or group size.
- **Workflow:**
  1. The buyer submits a bespoke enquiry specifying dates, group size, and custom requirements.
  2. Staff and the authorized provider receive the request in the admin/seller inbox.
  3. A formal `ServiceQuote` is generated with guaranteed pricing, payment validity window, and terms.
  4. The buyer receives a secure, one-click checkout link pre-configured with the quote's parameters.
  5. Once paid, it immediately joins the standard order and fulfilment state machine.

---

## 4. Mobile Transfer Ticket Workflow & Security

Over 70% of major modern sporting fixtures (Formula 1, FIFA, UEFA, Wimbledon) use digital mobile app transfers rather than static PDFs:

### Dynamic App Definition Layer
The database stores structured application profiles (`App`) such as "F1 Tickets", "UEFA Mobile Tickets", or "Ticketmaster". Each app defines required dynamic transfer fields (`AppFieldDefinition`):
- `ACCOUNT_EMAIL`: The recipient's email registered in the official ticketing app.
- `ACCOUNT_NAME`: Full legal name matching the app account.
- `ACCOUNT_PHONE`: Mobile number with country calling code.

### Military-Grade Credential Encryption (AES-256-GCM)
When a buyer submits their app credentials during checkout:
- The data is encrypted using **AES-256-GCM** with a master server key (`APP_DETAIL_CIPHER_KEY`).
- Plaintext credentials are **never logged** or stored in plaintext database columns.
- The ciphertext is stored in `Fulfilment.appDetailValues`.
- Buyers can opt to save their credential into `BuyerAppCredential` for 1-click checkout on future purchases.
- Only the order owner and authorized staff (`STAFF`, `ADMIN`) have decryption permissions.

### Transfer Execution (`markTicketTransferred`)
1. The broker opens `/sell/fulfilments` and views the buyer's decrypted transfer email/account name.
2. The broker executes the transfer inside the official external ticketing app.
3. The broker enters the external transfer reference code into Kulushi and clicks **"Mark as Transferred"**.
4. The system executes an atomic compare-and-swap mutation:
   - Sets `Fulfilment.status = DELIVERED`.
   - Sends an immediate `TICKET_TRANSFERRED` email and in-app notification to the buyer with instructions on how to accept the transfer.
   - Disables static PDF download buttons on the buyer order portal.

---

## 5. Fulfilment SLA & Auto-Confirmation Job

To protect buyers while ensuring sellers receive timely disbursements:
- When tickets are delivered, a **48-hour buyer review SLA** (`slaDueAt`) begins.
- If the buyer inspects the tickets and clicks "Confirm Tickets", the order immediately transitions to `COMPLETED`, releasing broker funds.
- If the buyer does not respond and no dispute is opened within 48 hours, the BullMQ background job `autoConfirmDeliveries` automatically transitions the order to `COMPLETED`.
- If a dispute is raised, the countdown freezes and the linked `Payout` transitions to `HELD` until staff complete manual arbitration.
