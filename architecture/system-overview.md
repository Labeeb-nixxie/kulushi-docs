# System Architecture & Technology Overview

> **Package:** `@kulushi/api`, `@kulushi/web`, `@kulushi/config`  
> **Last Updated:** November 17, 2026

---

## 1. Monorepo Structure & Package Graph

Kulushi is architected as an enterprise TypeScript monorepo using **pnpm workspaces** and **Turborepo** for optimal dependency management, caching, and build parallelization.

```
                  ┌────────────────────────┐
                  │    Turborepo Engine    │
                  └───────────┬────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          │                                       │
┌─────────▼──────────┐                 ┌──────────▼─────────┐
│     @kulushi/web   │                 │    @kulushi/api    │
│  (Next.js 15 App)  │                 │    (Nixxie CMS)    │
└─────────┬──────────┘                 └──────────┬─────────┘
          │                                       │
          ├───────────────────┬───────────────────┤
          │                   │                   │
┌─────────▼──────────┐ ┌──────▼─────────┐ ┌───────▼────────┐
│  @kulushi/domain   │ │  @kulushi/fx   │ │ @kulushi/config│
│  (Business Logic)  │ │  (FX & Rates)  │ │   (Settings)   │
└─────────┬──────────┘ └──────┬─────────┘ └────────────────┘
          │                   │
          └─────────┬─────────┘
                    │
          ┌─────────▼──────────┐
          │   @kulushi/money   │
          │ (Minor Units Math) │
          └────────────────────┘
```

### Workspace Dependencies

1. **`@kulushi/money`**: The leaf package. Exports currency types, minor-unit money arithmetic, basis points (BPS) math, and formatting helpers. Zero external runtime dependencies.
2. **`@kulushi/fx`**: Depends on `@kulushi/money` and `@kulushi/config`. Handles live currency table parsing, cross-rates computation, platform margin spreads, and ceiling rounding.
3. **`@kulushi/domain`**: Depends on `@kulushi/money`, `@kulushi/config`, and `@kulushi/fx`. Contains all pure domain logic: UAE VAT calculation (Model A), ticket split constraints, inventory reservations, commission formulas, and sales window rules.
4. **`@kulushi/config`**: Houses Zod schemas for all environment variables and the dynamic platform settings registry.
5. **`@kulushi/api`**: The backend CMS and GraphQL server. Depends on all packages, Prisma 6, BullMQ, Redis, MySQL, and external SDKs (Stripe, Zoho, XS2Event).
6. **`@kulushi/web`**: Next.js 15+ frontend application. Consumes the GraphQL API, domain utilities, and platform settings.

---

## 2. Backend Architecture (`@kulushi/api`)

The backend is built on **Nixxie CMS**, a robust headless content and commerce management system powered by **Prisma ORM** and **GraphQL**.

### Core Engine & Database Layer
- **ORM:** Prisma 6 with MySQL 8.0. The schema is defined declaratively across 30+ modular collection files in `apps/api/src/collections/`, compiling down into a unified `schema.prisma` containing 72 models.
- **Data Access:** All database queries and mutations pass through the CMS `listApi(context, 'ModelName')` layer or standard Prisma clients, ensuring field-level access control, hooks, and audit logging.
- **Connection Pooling:** Built-in connection pooling configured for Cloud SQL with SSL encryption in production.

### Authentication & Role-Based Access Control (RBAC)
Session state is managed using secure, HTTP-only JWT cookies:
- **`PUBLIC` / `GUEST`:** Unauthenticated visitors. Can browse active events, listings, and service categories. Can initiate a guest checkout (associated with a transient guest token).
- **`BUYER`:** Authenticated customers. Access to order history, mobile ticket credentials, concierge enquiries, and saved payment methods.
- **`BROKER`:** Authorized sellers and promoters. Restrained to the `/sell` portal with access strictly partitioned to their own listings, fulfilments, payouts, and compliance documents.
- **`STAFF`:** Internal Kulushi operations personnel. Can view administrative dashboards, review listings, manage customer service, and inspect orders.
- **`ADMIN`:** Superusers with unrestricted access: payout release, bank reconciliation, platform settings mutation, user suspension, and tax configuration.

### Custom GraphQL Schema & Mutations
In addition to automated CRUD operations provided by Nixxie CMS, `apps/api/src/graphql/` provides specialized GraphQL mutations for critical commerce flows:
- `createCheckout(listingId, quantity, chargeCurrency)`: Atomically reserves inventory and generates an active order.
- `markTicketTransferred(fulfilmentId, reference)`: Finalizes mobile app transfer delivery with customer notification.
- `markPayoutPaid(payoutId, reference)`: Records manual bank disbursement, balancing internal ledger accounts.
- `submitOrderAppDetails(orderId, values, saveForFuture)`: Safely encrypts and stores buyer ticketing app account details.
- `previewListingImport` & `commitListingImport`: Bulk spreadsheet parsing, validation, and batch persistence.

---

## 3. Frontend Architecture (`@kulushi/web`)

The web tier is built with **Next.js 15+** utilizing the React 19 **App Router**.

### Rendering Strategy & Data Fetching
- **Server Components (RSC):** The default for all pages. Fetches data directly via GraphQL or database helpers at the server edge, minimizing client bundle sizes and eliminating client-side loading waterfalls.
- **Client Components (`'use client'`):** Reserved strictly for interactive UI elements: checkout forms, accordion panels, dynamic filter bars, modal drawers, and interactive seat maps.
- **Server Actions:** All mutations and form submissions utilize Next.js Server Actions with strict Zod validation, ensuring type safety from form submission to backend execution.
- **Route Handlers (`app/api/`):** Dedicated endpoints for webhooks (Stripe, Zoho Sign, XS2Event) and file streams (PDF ticket downloads, invoice exports).

### State Management & URL-Driven Filtering
To guarantee shareable URLs, seamless back-button support, and SSR compatibility, all catalog search and filter state (sport, venue, price range, split type, date filters) is stored directly in URL query parameters (`searchParams`).

---

## 4. Asynchronous Queue & Background Worker Architecture (BullMQ)

Background processing, scheduled synchronizations, and SLA monitoring are driven by **BullMQ** running on top of **Redis 7.0**.

The worker host (`apps/api/src/jobs/index.ts`) operates a unified `fulfilment` queue that executes 16 distinct scheduled and event-driven jobs:

| Job Identifier | Frequency / Trigger | Description |
|---|---|---|
| `auto-confirm` | Every 60 seconds | Auto-confirms delivered tickets after buyer review SLA expires without dispute. |
| `delivery-reminders` | Every 60 seconds | Sends urgent notifications and emails to brokers approaching delivery deadlines. |
| `expire-checkouts` | Every 60 seconds | Releases expired 15-minute checkout holds and restores inventory stock. |
| `reconcile-orders` | Every 60 seconds | Reconciles paid Stripe sessions against internal order records to capture missed webhooks. |
| `fx-refresh` | Every 60 seconds | Polls live foreign exchange rate tables and stores updated currency matrices in Redis. |
| `xs2event-sync` | Scheduled / On-demand | Polls XS2Event B2B API for live ticket availability, prices, and stock deltas. |
| `xs2event-orders` | Every 60 seconds | Verifies status of pending wholesale orders and supplier reservations. |
| `zoho-sync` | Continuous outbox | Drains `IntegrationEvent` outbox table, creating customers, invoices, and bills in Zoho Books. |
| `zoho-payout-detect` | Every 15 minutes | Detects manual vendor payments in Zoho Books and mirrors them to internal payouts. |
| `zoho-bank-detect` | Every 15 minutes | Scans Zoho banking feeds for incoming bank transfers matching pending orders. |
| `bank-transfer-reminders` | Scheduled | Alerts buyers with pending bank transfer orders before payment window expires. |
| `platform-pricing` | Scheduled | Recalculates dynamic retail margins for auto-priced inventory. |
| `seller-document-expiry` | Daily | Checks broker trade licenses and passport documents, notifying of upcoming expirations. |
| `booking-requests` | Scheduled | Automates follow-ups for unresolved VIP concierge service enquiries. |
| `search-reindex` | Daily | Rebuilds the search index and facet counts across events, venues, and services. |
| `review-ratings` | Scheduled | Aggregates external and internal verified buyer ratings for brokers. |

---

## 5. Dynamic Platform Settings Subsystem (`@kulushi/config`)

Kulushi features a resilient, multi-tiered configuration architecture that eliminates hardcoded constants while protecting production stability:

```
[Default Baseline Constants] 
           ▼
[Environment Variables (.env / GCP Secrets)] 
           ▼
[Database Overrides (PlatformSetting Table in Admin)]
```

### Hierarchy & Priority
1. **Database Override:** Highest priority. Staff can adjust fees, time limits, feature flags, and thresholds directly from `/admin/settings`.
2. **Environment Variable:** Fallback if no database override exists (e.g., `BUYER_FEE_BPS`, `FX_SPREAD_BPS`).
3. **Baseline Constant:** Absolute fallback defined in `@kulushi/config` to guarantee system boots even with an empty environment.

### Near-Instant Cache Synchronization
- Settings are cached in-memory inside each API instance.
- A rolling 15-second cache invalidator (`SETTINGS_REFRESH_MS = 15_000`) checks for updates.
- Every setting mutation is recorded in `AuditLog` with the staff actor's ID, old value, new value, and timestamp.

---

## 6. Notifications & Staff Email Routing (`notify.ts`)

- **In-App + Email Delivery:** `notify` creates an in-app `Notification` record and sends a Handlebars email via `sendMessage` (`apps/api/src/lib/email.ts`) using `env.EMAIL_FROM`, unless that `NotificationType` is muted in `settings().emailDisabledTypes` (`/admin/settings` → **Emails & alerts**).
- **Staff Notification Fan-Out (`notifyStaff`):** Notifies all `ACTIVE` users with role `ADMIN` or `SUPPORT` (in-app + email) **and** also emails `settings().supportEmail` (**Brand & contact → Support email**, deduplicated if a staff user already holds that email).
- **Booking Request Routing (`ServiceEnquiry`):** Both 3rd-party provider requests (`REQUEST_RECEIVED_STAFF`) and Kulushi House requests (`SERVICE_ENQUIRY_RECEIVED` via `notifyProvider`) route through `notifyStaff`, with House requests also firing a Zoho Cliq alert (`HOUSE_REQUEST_RECEIVED`).
