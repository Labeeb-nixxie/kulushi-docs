# Complete Database Schema & Data Dictionary

> **ORM:** Prisma 6  
> **Database Engine:** MySQL 8.0 (InnoDB, utf8mb4)  
> **Schema Path:** `apps/api/schema.prisma` (116 KB, 72 Models)  
> **Last Updated:** November 17, 2026

---

## 1. Relational Topology & Subsystem Map

Transactional integrity, high read throughput, auditability എന്നിവയ്ക്കായി രൂപകൽപ്പന ചെയ്ത 13 cohesive subsystems ആയാണ് Kulushi database architecture ക്രമീകരിച്ചിരിക്കുന്നത്:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Identity, Auth & Compliance                     │
│  User ──< BrokerProfile ──< BrokerDocument / SellerDocumentRequest    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ owns
┌───────────────────────────────────▼────────────────────────────────────┐
│                         Listings & Inventory                           │
│  Event ──< Zone ──< Section ──< Listing >── BrokerProfile              │
│  ExternalRef (XS2Event sync mapping)                                   │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ reserves / purchases
┌───────────────────────────────────▼────────────────────────────────────┐
│                         Commerce & Checkout                            │
│  Reservation ──< Order ──< OrderItem ──> Listing                       │
│  Order ──< CheckoutOffer / SupplierBooking                             │
└─────────────────┬──────────────────────────────────┬───────────────────┘
                  │ delivers                         │ pays
┌─────────────────▼────────────────┐ ┌───────────────▼───────────────────┐
│       Fulfilment & Delivery      │ │       Finance, Ledger & Tax       │
│  OrderItem ──1:1── Fulfilment    │ │  LedgerEntry ──< LedgerAccount    │
│  Fulfilment ──< TicketAsset      │ │  Payout ──< BrokerProfile         │
│  App / BuyerAppCredential (GCM)  │ │  TaxDocument / BankTransferPayment│
└──────────────────────────────────┘ └───────────────────────────────────┘
```

---

## 2. Core Subsystems & Model Definitions

### Subsystem A: Identity, Users & Broker Governance

| Model | Primary Keys / Indices | Purpose & Key Relations |
|---|---|---|
| `User` | `id` (cuid), `email` (unique) | Core identity record. Roles: `BUYER`, `BROKER`, `STAFF`, `ADMIN`. `BrokerProfile`, `Order`, `Review`, `AuditLog` എന്നിവയുമായി ബന്ധിപ്പിച്ചിരിക്കുന്നു. |
| `BrokerProfile` | `id`, `user` (1:1), `tradingName` | Legal seller entity. `status` (`ONBOARDING`, `ACTIVE`, `SUSPENDED`), `isPlatformOwned` (external brokers-ൽ നിന്ന് Kulushi House-നെ വേർതിരിക്കുന്നു), `riskScore`, commission agreements എന്നിവ track ചെയ്യുന്നു. |
| `BrokerDocument` | `id`, `broker` (N:1) | Upload ചെയ്ത compliance documents: trade license, certificate of incorporation, passport/ID scans, bank account proofs. |
| `SellerDocumentRequest` | `id`, `broker` (N:1) | Automated expiry tracking-നോടുകൂടിയ updated KYC/compliance files-നുള്ള administrative requests. |

### Subsystem B: Catalogue, Venues & Taxonomy

| Model | Key Fields | Purpose & Relations |
|---|---|---|
| `Vertical` | `slug` (unique), `name` | Top-level market sector: Formula 1, Football, Tennis, Combat Sports, Music, Luxury Experiences. |
| `Series` | `slug` (unique), `vertical` (N:1) | Championship അല്ലെങ്കിൽ league (ഉദാ: FIA Formula One World Championship, Premier League, UEFA Champions League). |
| `Season` | `name`, `series` (N:1) | Annual competition cycle (ഉദാ: 2026 Season). |
| `Venue` | `slug` (unique), `name`, `city`, `country` | Physical stadium അല്ലെങ്കിൽ circuit (ഉദാ: Yas Marina Circuit, Etihad Arena, Circuit de Monaco). |
| `VenueMap` | `venue` (N:1), `svgContent` | Storefront event browser-ൽ render ചെയ്യുന്ന interactive SVG vector seating maps. |
| `Zone` | `venue` (N:1), `label` | High-level seating perimeter: Paddock Club, Main Grandstand, North Grandstand, Marina Grandstand. |
| `Section` | `zone` (N:1), `label` | Specific seating block അല്ലെങ്കിൽ suite: Section 102, Turn 1 Luxury Lounge, West Club A. |
| `Event` | `slug` (unique), `venue` (N:1), `startAt`, `endAt` | Primary ticketable fixture. Sessions, listings, destination tags എന്നിവയുമായി ബന്ധിപ്പിച്ചിരിക്കുന്നു. |
| `EventSession` | `event` (N:1), `sessionType` | Multi-day schedule breakdown: Practice, Qualifying, Race Day, Headline Concert. |
| `App` | `slug` (unique), `name` | Mobile ticketing app definitions: F1 Tickets, UEFA Mobile Tickets, Ticketmaster, AXS. |
| `AppFieldDefinition` | `app` (N:1), `fieldType`, `required` | Ticket transfer ചെയ്യാൻ buyer-ൽ നിന്ന് ആവശ്യമായ dynamic fields (ഉദാ: Account Email, Account Name, Phone). |
| `BuyerAppCredential` | `buyer` (N:1), `app` (N:1) | Mobile transfer checkout സമയത്ത് one-click reuse-നായി save ചെയ്ത encrypted (AES-256-GCM) buyer credentials. |

### Subsystem C: Services, Concierge & Hospitality

| Model | Key Fields | Purpose |
|---|---|---|
| `ServiceCategory` | `slug`, `name`, `vatTreatment` | Curated luxury service verticals: Chauffeur, Yacht Charter, Security, VIP Nightlife, Hospitality. |
| `ServiceFieldDefinition` | `serviceCategory` (N:1), `fieldType` | Category-specific enquiry questions (ഉദാ: Flight Number, Pickup Location, Guest Count, Security Detail Size). |
| `ServiceEnquiry` | `buyer` (N:1), `serviceCategory` (N:1) | Storefront concierge വഴി submit ചെയ്ത bespoke customer request. |
| `ServiceQuote` | `enquiry` (N:1), `priceMinor`, `status` | Direct payment link ആക്കി മാറ്റാവുന്ന, staff/broker issue ചെയ്ത official quotation. |

### Subsystem D: Listings, Inventory & Supplier Mirroring

| Model | Key Fields | Invariants & Purpose |
|---|---|---|
| `Listing` | `id`, `event` (N:1), `section` (N:1), `broker` (N:1) | Inventory-യുടെ core unit. `listingKind` (`TICKET` vs `SERVICE`), `accessType`, `splitType`, `priceEachMinor`, `currency`, `quantityAvailable`, `offlineQuantity`, `quantityTotal` (`>= 0`), `description` (3,000 chars വരെ), `bookingMode` (`INSTANT` vs `ON_REQUEST`) എന്നിവ അടങ്ങിയിരിക്കുന്നു. |
| `StockMovement` | `listing` (N:1), `order` (N:1), `direction`, `quantity`, `pool` | Stock pool transfers-നും manual adjustments-നുമുള്ള audit trail (`STOREFRONT_TO_OFFLINE`, `OFFLINE_TO_STOREFRONT`, `OFFLINE_SALE`, `OFFLINE_CANCEL_RETURN`, `EXTERNAL_SALE`, `MANUAL_ADD`, `MANUAL_REMOVE`). |
| `ExternalRef` | `entityId`, `provider`, `externalId` | Kulushi entities-നെ external supplier IDs-മായി (ഉദാ: XS2Event ticket/event IDs) map ചെയ്യുന്ന പ്രധാന bridge table. |
| `SupplierBooking` | `order` (N:1), `supplier` | Wholesale reservation reference, supplier cost, tracking status എന്നിവ record ചെയ്യുന്നു. |
| `ListingImport` | `broker` (N:1), `status`, `summary` | Row-by-row error logs സഹിതം batch spreadsheet uploads (CSV/Excel) track ചെയ്യുന്നു. |

### Subsystem E: Commerce, Orders & Reservations

| Model | Key Fields | Purpose & Relations |
|---|---|---|
| `Reservation` | `listing` (N:1), `expiresAt`, `quantity` | Price-ഉം stock-ഉം ഉറപ്പാക്കാൻ checkout സമയത്ത് inventory-ൽ വെക്കുന്ന താൽക്കാലിക 15-minute lock. |
| `Order` | `id`, `buyer` (N:1), `status`, `totalMinor`, `currency`, `chargeCurrency`, `chargedTotalMinor`, `fxRateUsed` | Master sales transaction. Buyer fees, VAT, FX rate, payment method എന്നിവ ഉൾപ്പെടെയുള്ള സമ്പൂർണ്ണ financial snapshot. |
| `OrderItem` | `order` (N:1), `listing` (N:1), `quantity`, `unitPriceMinor` | ഒരു order-ലെ individual ticket line item. |
| `CheckoutOffer` | `listing` (N:1), `buyer` (N:1), `offeredPriceMinor` | High-ticket corporate packages-നോ VIP suites-നോ വേണ്ടിയുള്ള negotiation offer. |

### Subsystem F: Fulfilment, Delivery & Tickets

| Model | Key Fields | Purpose |
|---|---|---|
| `Fulfilment` | `orderItem` (1:1), `status`, `method`, `slaDueAt`, `remindDueAt` | Ticket delivery-ക്കുള്ള execution pipeline. Statuses: `PENDING`, `IN_PROGRESS`, `TRANSFERRED`, `DELIVERED`, `CONFIRMED`. |
| `TicketAsset` | `fulfilment` (N:1), `fileUrl`, `checksum` | Private cloud buckets-ൽ store ചെയ്തിട്ടുള്ള സുരക്ഷിതമായ upload ചെയ്ത PDF അല്ലെങ്കിൽ e-ticket files. |

### Subsystem G: Finance, Payouts & Double-Entry Ledger

| Model | Key Fields | Purpose |
|---|---|---|
| `Payout` | `broker` (N:1), `netMinor`, `currency`, `status`, `releaseAt` | Broker disbursements. Status: `SCHEDULED`, `HELD`, `RELEASED`. `markPayoutPaid` വഴി release ചെയ്യുന്നു. |
| `BankTransferPayment` | `order` (N:1), `referenceCode`, `status`, `amountMinor` | Offline wire transfer instructions. Status: `PENDING`, `MATCHED`, `VERIFIED`, `REJECTED`. |
| `BankStatementLine` | `account` (N:1), `statementDate`, `amountMinor`, `matchStatus` | Pending orders-മായി manual reconciliation നടത്തുന്നതിനായി ingest ചെയ്ത banking transaction feed lines. |
| `LedgerAccount` | `code` (unique), `name`, `type` | Chart of accounts: `ASSET`, `LIABILITY`, `EQUITY`, `REVENUE`, `EXPENSE`. |
| `LedgerEntry` | `transactionId`, `account` (N:1), `debitMinor`, `creditMinor` | Double-entry journal entries. Invariant: $\sum \text{Debits} = \sum \text{Credits}$ per `transactionId`. |
| `TaxDocument` | `order` (N:1), `documentType`, `documentNumber`, `vatAmountMinor` | UAE FTA requirements പാലിക്കുന്ന ഔദ്യോഗിക tax invoices-ഉം credit notes-ഉം. |
| `OfflinePayment` | `order` (N:1), `amountMinor`, `method`, `paidAt`, `reference` | Manual offline orders-ലെ initial & follow-up payments record ചെയ്യുന്നു (`Order.offlineSuppressInvoice` automatic Zoho invoice generation നിയന്ത്രിക്കുന്നു). |

### Subsystem H: Governance, Audit & Integrations

| Model | Key Fields | Purpose |
|---|---|---|
| `PlatformSetting` | `key` (unique), `value` (JSON) | Administrators set ചെയ്യുന്ന dynamic runtime configuration overrides. |
| `WebhookEvent` | `provider`, `eventId` (unique), `status` | Inbound webhooks-നുള്ള (Stripe, Zoho, XS2Event) Idempotency guard. Duplicate processing തടയുന്നു. |
| `IntegrationEvent` | `target`, `payload`, `status`, `retryCount` | Zoho Books-ലേക്കും Zoho Cliq-ലേക്കും ഉറപ്പായ asynchronous delivery-ക്കുള്ള transactional outbox. |
| `AuditLog` | `actorId`, `action`, `resource`, `changes` | എല്ലാ administrative mutation-ഉം record ചെയ്യുന്ന immutable compliance ledger. |
