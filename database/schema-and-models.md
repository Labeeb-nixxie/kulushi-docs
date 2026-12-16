# Complete Database Schema & Data Dictionary

> **ORM:** Prisma 6  
> **Database Engine:** MySQL 8.0 (InnoDB, utf8mb4)  
> **Schema Path:** `apps/api/schema.prisma` (116 KB, 72 Models)  
> **Last Updated:** November 17, 2026

---

## 1. Relational Topology & Subsystem Map

The Kulushi database architecture is organized into 13 cohesive subsystems designed for transactional integrity, high read throughput, and auditability:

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
| `User` | `id` (cuid), `email` (unique) | Core identity record. Roles: `BUYER`, `BROKER`, `STAFF`, `ADMIN`. Linked to `BrokerProfile`, `Order`, `Review`, `AuditLog`. |
| `BrokerProfile` | `id`, `user` (1:1), `tradingName` | Legal seller entity. Tracks `status` (`ONBOARDING`, `ACTIVE`, `SUSPENDED`), `isPlatformOwned` (distinguishes Kulushi House from external brokers), `riskScore`, and commission agreements. |
| `BrokerDocument` | `id`, `broker` (N:1) | Uploaded compliance documents: trade license, certificate of incorporation, passport/ID scans, and bank account proofs. |
| `SellerDocumentRequest` | `id`, `broker` (N:1) | Administrative requests for updated KYC/compliance files with automated expiry tracking. |

### Subsystem B: Catalogue, Venues & Taxonomy

| Model | Key Fields | Purpose & Relations |
|---|---|---|
| `Vertical` | `slug` (unique), `name` | Top-level market sector: Formula 1, Football, Tennis, Combat Sports, Music, Luxury Experiences. |
| `Series` | `slug` (unique), `vertical` (N:1) | Championship or league (e.g., FIA Formula One World Championship, Premier League, UEFA Champions League). |
| `Season` | `name`, `series` (N:1) | Annual competition cycle (e.g., 2026 Season). |
| `Venue` | `slug` (unique), `name`, `city`, `country` | Physical stadium or circuit (e.g., Yas Marina Circuit, Etihad Arena, Circuit de Monaco). |
| `VenueMap` | `venue` (N:1), `svgContent` | Interactive SVG vector seating maps rendered in the storefront event browser. |
| `Zone` | `venue` (N:1), `label` | High-level seating perimeter: Paddock Club, Main Grandstand, North Grandstand, Marina Grandstand. |
| `Section` | `zone` (N:1), `label` | Specific seating block or suite: Section 102, Turn 1 Luxury Lounge, West Club A. |
| `Event` | `slug` (unique), `venue` (N:1), `startAt`, `endAt` | The primary ticketable fixture. Linked to sessions, listings, and destination tags. |
| `EventSession` | `event` (N:1), `sessionType` | Multi-day schedule breakdown: Practice, Qualifying, Race Day, Headline Concert. |
| `App` | `slug` (unique), `name` | Mobile ticketing app definitions: F1 Tickets, UEFA Mobile Tickets, Ticketmaster, AXS. |
| `AppFieldDefinition` | `app` (N:1), `fieldType`, `required` | Dynamic fields required from buyer to transfer ticket (e.g., Account Email, Account Name, Phone). |
| `BuyerAppCredential` | `buyer` (N:1), `app` (N:1) | Encrypted (AES-256-GCM) buyer credentials saved for one-click reuse during mobile transfer checkout. |

### Subsystem C: Services, Concierge & Hospitality

| Model | Key Fields | Purpose |
|---|---|---|
| `ServiceCategory` | `slug`, `name`, `vatTreatment` | Curated luxury service verticals: Chauffeur, Yacht Charter, Security, VIP Nightlife, Hospitality. |
| `ServiceFieldDefinition` | `serviceCategory` (N:1), `fieldType` | Category-specific enquiry questions (e.g., Flight Number, Pickup Location, Guest Count, Security Detail Size). |
| `ServiceEnquiry` | `buyer` (N:1), `serviceCategory` (N:1) | Bespoke customer request submitted through the storefront concierge. |
| `ServiceQuote` | `enquiry` (N:1), `priceMinor`, `status` | Official quotation issued by staff/broker, convertible into a direct payment link. |

### Subsystem D: Listings, Inventory & Supplier Mirroring

| Model | Key Fields | Invariants & Purpose |
|---|---|---|
| `Listing` | `id`, `event` (N:1), `section` (N:1), `broker` (N:1) | Core unit of inventory. Contains `listingKind` (`TICKET` vs `SERVICE`), `accessType`, `splitType`, `priceEachMinor`, `currency`, `quantityAvailable`, `offlineQuantity`, `quantityTotal` (`>= 0`), `description` (up to 3,000 chars), `bookingMode` (`INSTANT` vs `ON_REQUEST`). |
| `StockMovement` | `listing` (N:1), `order` (N:1), `direction`, `quantity`, `pool` | Audit trail for stock pool transfers and manual adjustments (`STOREFRONT_TO_OFFLINE`, `OFFLINE_TO_STOREFRONT`, `OFFLINE_SALE`, `OFFLINE_CANCEL_RETURN`, `EXTERNAL_SALE`, `MANUAL_ADD`, `MANUAL_REMOVE`). |
| `ExternalRef` | `entityId`, `provider`, `externalId` | Critical bridge table mapping Kulushi entities to external supplier IDs (e.g., XS2Event ticket/event IDs). |
| `SupplierBooking` | `order` (N:1), `supplier` | Records wholesale reservation reference, supplier cost, and tracking status. |
| `ListingImport` | `broker` (N:1), `status`, `summary` | Tracks batch spreadsheet uploads (CSV/Excel) with row-by-row error logs. |

### Subsystem E: Commerce, Orders & Reservations

| Model | Key Fields | Purpose & Relations |
|---|---|---|
| `Reservation` | `listing` (N:1), `expiresAt`, `quantity` | Temporary 15-minute lock placed on inventory during checkout to guarantee price and stock. |
| `Order` | `id`, `buyer` (N:1), `status`, `totalMinor`, `currency`, `chargeCurrency`, `chargedTotalMinor`, `fxRateUsed` | Master sales transaction. Complete financial snapshot including buyer fees, VAT, FX rate, and payment method. |
| `OrderItem` | `order` (N:1), `listing` (N:1), `quantity`, `unitPriceMinor` | Individual ticket line item in an order. |
| `CheckoutOffer` | `listing` (N:1), `buyer` (N:1), `offeredPriceMinor` | Negotiation offer for high-ticket corporate packages or VIP suites. |

### Subsystem F: Fulfilment, Delivery & Tickets

| Model | Key Fields | Purpose |
|---|---|---|
| `Fulfilment` | `orderItem` (1:1), `status`, `method`, `slaDueAt`, `remindDueAt` | Execution pipeline for ticket delivery. Statuses: `PENDING`, `IN_PROGRESS`, `TRANSFERRED`, `DELIVERED`, `CONFIRMED`. |
| `TicketAsset` | `fulfilment` (N:1), `fileUrl`, `checksum` | Secure uploaded PDF or e-ticket files stored in private cloud buckets. |

### Subsystem G: Finance, Payouts & Double-Entry Ledger

| Model | Key Fields | Purpose |
|---|---|---|
| `Payout` | `broker` (N:1), `netMinor`, `currency`, `status`, `releaseAt` | Broker disbursements. Status: `SCHEDULED`, `HELD`, `RELEASED`. Released via `markPayoutPaid`. |
| `BankTransferPayment` | `order` (N:1), `referenceCode`, `status`, `amountMinor` | Offline wire transfer instructions. Status: `PENDING`, `MATCHED`, `VERIFIED`, `REJECTED`. |
| `BankStatementLine` | `account` (N:1), `statementDate`, `amountMinor`, `matchStatus` | Ingested banking transaction feed lines for manual reconciliation against pending orders. |
| `LedgerAccount` | `code` (unique), `name`, `type` | Chart of accounts: `ASSET`, `LIABILITY`, `EQUITY`, `REVENUE`, `EXPENSE`. |
| `LedgerEntry` | `transactionId`, `account` (N:1), `debitMinor`, `creditMinor` | Double-entry journal entries. Invariant: $\sum \text{Debits} = \sum \text{Credits}$ per `transactionId`. |
| `TaxDocument` | `order` (N:1), `documentType`, `documentNumber`, `vatAmountMinor` | Official tax invoices and credit notes conforming to UAE FTA requirements. |
| `OfflinePayment` | `order` (N:1), `amountMinor`, `method`, `paidAt`, `reference` | Records initial and follow-up payments on manual offline orders (`Order.offlineSuppressInvoice` controls automatic Zoho invoice generation). |

### Subsystem H: Governance, Audit & Integrations

| Model | Key Fields | Purpose |
|---|---|---|
| `PlatformSetting` | `key` (unique), `value` (JSON) | Dynamic runtime configuration overrides set by administrators. |
| `WebhookEvent` | `provider`, `eventId` (unique), `status` | Idempotency guard for inbound webhooks (Stripe, Zoho, XS2Event). Prevents duplicate processing. |
| `IntegrationEvent` | `target`, `payload`, `status`, `retryCount` | Transactional outbox for guaranteed asynchronous delivery to Zoho Books and Zoho Cliq. |
| `AuditLog` | `actorId`, `action`, `resource`, `changes` | Immutable compliance ledger recording every administrative mutation. |
