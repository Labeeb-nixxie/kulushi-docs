# Kulushi Platform — Comprehensive Technical Documentation

> **Status:** Up to date as of November 30, 2026  
> **Platform Version:** 1.0.0 Production  
> **Headquarters & Regulatory Jurisdiction:** Dubai, United Arab Emirates (Nixxie International DMCC)

---

## 1. Executive Summary

**Kulushi.ae** is an ultra-premium ticketing, hospitality, and luxury concierge e-commerce platform headquartered in Dubai, UAE. The platform caters to high-net-worth individuals, corporate clients, and global sports/entertainment enthusiasts, providing guaranteed, white-glove access to premier events (Formula 1, football, tennis, combat sports, concerts) and bespoke concierge services (chauffeur transport, yacht charter, VIP nightlife, security details).

Kulushi operates a hybrid inventory marketplace model:
1. **Direct Platform Inventory ("Kulushi House"):** Stock owned, curated, and fulfilled directly by Kulushi.
2. **Authorized Broker Inventory ("Providers"):** Verified secondary market brokers and event promoters listing pre-vetted tickets and luxury packages subject to strict SLAs and automated compliance controls.
3. **B2B Wholesale API Syndication ("XS2Event"):** Real-time API integration with global wholesale ticket supplier XS2Event, synchronizing thousands of live international ticket allocations, instant reservation holds, and supplier fulfilment tracking.

Financial and tax compliance is engineered to the highest standard:
- Full adherence to the **WE Accounting UAE VAT Treatment Report** under UAE Federal Decree-Law No. 8 of 2017 (Model A intermediary treatment).
- Strict dual-currency and multi-currency pricing with live FX feeds, automated margin spread, and ceiling rounding.
- Internal double-entry transaction ledger matching external banking and Stripe balance statements.
- Direct synchronization with the **Zoho Suite** (Zoho Books for GAAP/IFRS accounting, Zoho Sign for digital broker contracts, and Zoho Cliq for real-time security alerts).

---

## 2. Monorepo Architecture Overview

The repository is structured as a modern, high-performance monorepo managed with **pnpm workspaces** and orchestrated by **Turborepo**.

```
kulushi.ae/
├── apps/
│   ├── api/                   # Backend CMS, GraphQL API, Prisma ORM, BullMQ workers
│   └── web/                   # Frontend Next.js 15+ App Router, Storefront & Portals
├── packages/
│   ├── config/                # Central configuration, env schema, dynamic platform settings
│   ├── domain/                # Pure business logic, VAT rules, commissions, checkout invariants
│   ├── fx/                    # Foreign exchange calculation, table parsing, spread & ceiling rounding
│   └── money/                 # Money arithmetic, currency codes, BPS math, zero-leakage formatting
├── infra/                     # Docker Compose local stack, GCP Cloud Run manifests, backup scripts
└── docs/                      # Complete platform technical documentation (this directory)
```

### Monorepo Workspaces & Package Matrix

| Workspace | Target Runtime | Primary Stack | Purpose |
|---|---|---|---|
| `@kulushi/web` (`apps/web`) | Node.js 22 / Edge | Next.js 15+, React 19, TypeScript, CSS Modules | Public storefront, buyer account, `/sell` portal, `/admin` suite |
| `@kulushi/api` (`apps/api`) | Node.js 22 | Nixxie CMS, Prisma 6, GraphQL, BullMQ, Redis, MySQL 8 | GraphQL core, 72 database models, background queues, integrations |
| `@kulushi/domain` (`packages/domain`) | Isomorphic | Pure TypeScript (Zero Dependencies) | UAE VAT calculation, ticket split invariants, sales closures, reservations |
| `@kulushi/config` (`packages/config`) | Isomorphic | Zod, TypeScript | Environment validation, dynamic runtime settings registry |
| `@kulushi/fx` (`packages/fx`) | Isomorphic | TypeScript | FX cross-rate arithmetic, margin spread, ceiling rounding |
| `@kulushi/money` (`packages/money`) | Isomorphic | TypeScript | Minor units currency arithmetic, BPS math, formatting |

---

## 3. Systems Topology & Integration Architecture

```mermaid
flowchart TD
    subgraph Clients["Client Access Layers"]
        Buyer[Storefront Buyer Desktop/Mobile]
        Broker[Broker / Seller Portal '/sell']
        Staff[Admin & Operations Portal '/admin']
    end

    subgraph WebTier["Frontend: Next.js 15+ App Router (@kulushi/web)"]
        Pages[Server Components & Pages]
        Actions[Server Actions & Route Handlers]
        ClientUI[Interactive Client Components]
    end

    subgraph APITier["Backend API: Nixxie CMS (@kulushi/api)"]
        GQL[GraphQL API Engine]
        Prisma[Prisma 6 ORM]
        Auth[JWT & Session Security Layer]
        BullMQ[BullMQ Background Workers]
    end

    subgraph DataTier["Data & Cache Persistence"]
        MySQL[(Cloud SQL / MySQL 8.0)]
        Redis[(Cloud Memorystore / Redis 7.0)]
        GCS[(Google Cloud Storage - Media & Assets)]
    end

    subgraph External["External Services & APIs"]
        Stripe[Stripe Payments & Webhooks]
        XS2[XS2Event B2B Ticketing API]
        ZohoBooks[Zoho Books Accounting API]
        ZohoSign[Zoho Sign Digital Contracts]
        ZohoCliq[Zoho Cliq Operational Alerts]
        Exchange[Live FX Rates Feed]
    end

    Buyer --> WebTier
    Broker --> WebTier
    Staff --> WebTier

    WebTier -->|GraphQL / Server Actions| APITier
    APITier --> Prisma
    Prisma --> MySQL
    APITier --> Redis
    BullMQ --> Redis
    APITier --> GCS

    APITier --> Stripe
    APITier --> XS2
    BullMQ --> ZohoBooks
    BullMQ --> ZohoSign
    BullMQ --> ZohoCliq
    BullMQ --> Exchange
```

---

## 4. Documentation Directory & Roadmap

Each section below links to a dedicated, highly detailed technical manual within the `docs/` folder:

1. **[System Architecture & Technology Stack](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/architecture/system-overview.md)**
   - Nixxie CMS core, Prisma ORM, GraphQL schema generation, access control matrix (RBAC).
   - Next.js 15 architecture, server actions, route handlers, state caching, and hydration.
   - BullMQ worker topology, Redis caching, job concurrency, and queue failure handling.
   - Dynamic platform settings override registry (`packages/config`).

2. **[Core Business Domain & Invariants](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/domain/business-logic.md)**
   - Pure domain rules in `@kulushi/domain` (100% unit-tested, zero external runtime dependencies).
   - Ticket split constraints (`ANY`, `PAIRS`, `AVOID_ONE`, `NONE`) and quantity validation.
   - Admission policies, sales window closures, service window constraints, and attendee validations.
   - Exclusive event tier clustering and automatic category hierarchy resolution.

3. **[Complete Database Schema & Data Dictionary](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/database/schema-and-models.md)**
   - Detailed breakdown of all 72 Prisma models, relational diagrams, field types, and unique constraints.
   - Enums: Order status, Fulfilment status, Payout status, Split types, Access types, VAT categories.
   - Double-entry ledger schema, integration outboxes, and audit log tables.

4. **[Commerce, Checkout & Order State Machine](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/commerce/checkout-and-orders.md)**
   - End-to-end checkout pipeline: Listing lock -> Reservation (15-min hold) -> Payment -> Fulfilment.
   - Order state transition graph (`PENDING` -> `PAID` -> `FULFILLING` -> `DELIVERED` -> `CONFIRMED`).
   - Instant booking vs On-Request service quotation workflows.
   - Mobile ticket transfer workflows, encrypted app credential vault (AES-256-GCM), and delivery verification.
   - Also see: [Offline Orders & Stock Allocation](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/commerce/offline-orders-and-stock-allocation.md) and [Order Cancellation Reasons](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/order-cancellation-reasons.md).

5. **[Payments, Multi-Currency FX & Banking](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/finance/payments-fx-and-banking.md)**
   - Stripe credit/debit card processing, PaymentIntent lifecycle, and webhook idempotency (`WebhookEvent`).
   - Platform bank transfers: Platform bank accounts, payment instructions, statement reconciliation (`BankStatementLine`).
   - Foreign Exchange engine (`@kulushi/fx`): AED functional base, live rate table synchronization, platform margin spread, ceiling rounding with epsilon (`Math.ceil(amount * rate - 1e-6)`).

6. **[UAE VAT (Model A), Ledger & Financial Accounting](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/finance/tax-vat-and-accounting.md)**
   - Complete implementation of the WE Accounting UAE VAT Treatment Report (Federal Decree-Law No. 8 of 2017).
   - Model A intermediary treatment: Customer fee invoice vs Broker commission bill.
   - Domestic UAE supplies (5%), International supplies (`OUTSIDE_SCOPE`), Passenger transport (Exempt domestic vs Zero-rated cross-border).
   - Internal double-entry general ledger: automated debit/credit balancing journals across all financial transitions.

7. **[XS2Event B2B Integration](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/integrations/xs2event-integration.md)**
   - Complete architectural overview of the XS2Event B2B wholesale API integration.
   - Catalogue synchronization: Sports, tournaments, events, venues, and category placement mapping.
   - Live ticket polling, inventory mirroring, pricing markups, and currency translation.
   - Supplier holds (15-min sync), guest detail capture, order booking, and asset ingestion.

8. **[Zoho Suite Integrations](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/integrations/zoho-suite.md)**
   - Zoho Books: Automated customer/vendor synchronization, invoices, credit notes, bills, and account chart mapping.
   - Zoho Sign: Digital contract workflow for broker onboarding agreements and legal signature webhooks.
   - Zoho Cliq: Real-time operational channels for security signals, high-risk orders, and infrastructure alerts.

9. **[Admin Operations Portal (`/admin`)](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/admin-and-portals/admin-portal.md)**
   - Comprehensive walk-through of all 36 admin management modules.
   - Listings management: Zone/Section formatting, Source/Provider discrimination, Seller attribution, 3,000-char descriptions.
   - Orders, Fulfilments, Disputes, Broker approvals, Tax administration, and Dynamic Platform Settings.

10. **[Seller & Broker Portal (`/sell`)](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/admin-and-portals/seller-portal.md)**
    - Broker onboarding, identity verification (KYC), banking information, and legal agreement execution.
    - Single and bulk listing management (CSV/Excel import wizard with dynamic validation).
    - Order fulfilment, ticket upload, mobile transfer completion, earnings dashboard, and payout tracking.

11. **[Storefront, Luxury Services & Experiences](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/storefront-and-services/storefront-and-services.md)**
    - Storefront UI components, event browser, interactive circuit and stadium seating maps.
    - Exclusive event tiers and collapsing group rows (`exclusive-event-tiers.ts`).
    - Bespoke service verticals: Chauffeur transport, Yacht charter, VIP nightlife, Security, and Concierge.

12. **[Infrastructure, DevOps & Runbooks](file:///c:/Users/User/Desktop/Projects/NIXXIE%20INTERNATIONAL%20DMCC/kulushi.ae/docs/operations/deployment-and-runbooks.md)**
    - Docker Compose local environment setup.
    - Google Cloud Platform (GCP) production deployment architecture (Cloud Run, Cloud SQL, Cloud Memorystore, Cloud Build).
    - Database backup and recovery drills (`backup.sh`).
    - Emergency operational runbooks for on-call engineers.

---

## 5. Key Architecture Principles

1. **Framework-Free Core Domain:**  
   All business logic, tax rules, commission formulas, and splitting algorithms reside in `@kulushi/domain` as pure TypeScript functions. They have zero dependencies on Prisma, Next.js, or external network services, ensuring 100% testability, lightning-fast execution, and deterministic behaviour.

2. **Zero-Leakage Financial Arithmetic:**  
   Floating-point arithmetic is strictly forbidden for money. Every currency amount is stored and calculated as integer minor units (e.g., cents, fils, pence). Foreign exchange rate conversions apply a controlled platform spread and round up fractional minor units (`Math.ceil(amount * rate - 1e-6)`) to safeguard platform margins.

3. **Double-Entry Ledger Integrity:**  
   Every balance-affecting event (card charge, fee deduction, commission booking, bank transfer, refund, broker payout) generates a balancing pair of debit and credit lines in the internal `LedgerEntry` table before synchronizing with external books.

4. **Idempotent Background Jobs & Webhooks:**  
   All inbound Stripe, Zoho, and XS2Event webhooks are deduplicated via unique database transaction records (`WebhookEvent`). Background cron jobs in BullMQ utilize atomic Redis locking to prevent race conditions across multi-instance Cloud Run deployments.

5. **Multi-Tenant Security & Separation:**  
   Brokers have access only to their own listings, orders, and payouts. Staff members are constrained by granular roles (`STAFF`, `ADMIN`). Sensitive data such as buyer mobile transfer app credentials are encrypted at rest with AES-256-GCM.
