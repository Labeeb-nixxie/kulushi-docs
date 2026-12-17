# Kulushi Platform — സമഗ്ര Technical Documentation

> **Status:** November 30, 2026 പ്രകാരം up to date  
> **Platform Version:** 1.0.0 Production  
> **Headquarters & Regulatory Jurisdiction:** Dubai, United Arab Emirates (Nixxie International DMCC)

---

## 1. Executive Summary

**Kulushi.ae** എന്നത് Dubai, UAE ആസ്ഥാനമായി പ്രവർത്തിക്കുന്ന ഒരു ultra-premium ticketing, hospitality, and luxury concierge e-commerce platform ആണ്. High-net-worth individuals, corporate clients, കൂടാതെ global sports/entertainment enthusiasts എന്നിവർക്ക് വേണ്ടിയാണ് ഈ platform നിർമ്മിച്ചിരിക്കുന്നത്. Premier events-ലേക്ക് (Formula 1, football, tennis, combat sports, concerts) guaranteed, white-glove access-ഉം bespoke concierge services-ഉം (chauffeur transport, yacht charter, VIP nightlife, security details) Kulushi നൽകുന്നു.

Kulushi ഒരു hybrid inventory marketplace model ആണ് follow ചെയ്യുന്നത്:
1. **Direct Platform Inventory ("Kulushi House"):** Kulushi നേരിട്ട് own ചെയ്യുകയും curate ചെയ്യുകയും fulfill ചെയ്യുകയും ചെയ്യുന്ന stock.
2. **Authorized Broker Inventory ("Providers"):** കർശനമായ SLAs-നും automated compliance controls-നും വിധേയമായി pre-vetted tickets-ഉം luxury packages-ഉം list ചെയ്യുന്ന verified secondary market brokers-ഉം event promoters-ഉം.
3. **B2B Wholesale API Syndication ("XS2Event"):** Global wholesale ticket supplier ആയ XS2Event-മായി real-time API integration. ഇതിലൂടെ ആയിരക്കണക്കിന് live international ticket allocations, instant reservation holds, supplier fulfilment tracking എന്നിവ synchronize ചെയ്യുന്നു.

Financial and tax compliance ഏറ്റവും ഉയർന്ന standard-ലാണ് engineer ചെയ്തിരിക്കുന്നത്:
- UAE Federal Decree-Law No. 8 of 2017 (Model A intermediary treatment) പ്രകാരമുള്ള **WE Accounting UAE VAT Treatment Report** പൂർണ്ണമായും പാലിക്കുന്നു.
- Live FX feeds, automated margin spread, ceiling rounding എന്നിവയോടുകൂടിയ strict dual-currency & multi-currency pricing.
- External banking statements-ഉം Stripe balance statements-ഉം match ചെയ്യുന്ന internal double-entry transaction ledger.
- **Zoho Suite**-മായി നേരിട്ടുള്ള synchronization (GAAP/IFRS accounting-നായി Zoho Books, digital broker contracts-നായി Zoho Sign, real-time security alerts-നായി Zoho Cliq).

---

## 2. Monorepo Architecture Overview

**pnpm workspaces** ഉപയോഗിച്ച് manage ചെയ്യുന്നതും **Turborepo** വഴി orchestrate ചെയ്യുന്നതുമായ ഒരു modern, high-performance monorepo ആയാണ് repository structure ചെയ്തിരിക്കുന്നത്.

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
└── docs/                      # Complete platform technical documentation (ഈ directory)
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

താഴെ കൊടുത്തിരിക്കുന്ന ഓരോ section-ഉം `docs-mal/` folder-ലുള്ള വിശദമായ technical manual-ലേക്ക് link ചെയ്യുന്നു:

1. **[System Architecture & Technology Stack](./architecture/system-overview.md)**
   - Nixxie CMS core, Prisma ORM, GraphQL schema generation, access control matrix (RBAC).
   - Next.js 15 architecture, server actions, route handlers, state caching, hydration.
   - BullMQ worker topology, Redis caching, job concurrency, queue failure handling.
   - Dynamic platform settings override registry (`packages/config`).

2. **[Core Business Domain & Invariants](./domain/business-logic.md)**
   - `@kulushi/domain`-ലുള്ള pure domain rules (100% unit-tested, zero external runtime dependencies).
   - Ticket split constraints (`ANY`, `PAIRS`, `AVOID_ONE`, `NONE`) കൂടാതെ quantity validation.
   - Admission policies, sales window closures, service window constraints, attendee validations.
   - Exclusive event tier clustering-ഉം automatic category hierarchy resolution-ഉം.

3. **[Complete Database Schema & Data Dictionary](./database/schema-and-models.md)**
   - എല്ലാ 72 Prisma models-ന്റെയും വിശദമായ breakdown, relational diagrams, field types, unique constraints.
   - Enums: Order status, Fulfilment status, Payout status, Split types, Access types, VAT categories.
   - Double-entry ledger schema, integration outboxes, audit log tables.

4. **[Commerce, Checkout & Order State Machine](./commerce/checkout-and-orders.md)**
   - End-to-end checkout pipeline: Listing lock -> Reservation (15-min hold) -> Payment -> Fulfilment.
   - Order state transition graph (`PENDING` -> `PAID` -> `FULFILLING` -> `DELIVERED` -> `CONFIRMED`).
   - Instant booking vs On-Request service quotation workflows.
   - Mobile ticket transfer workflows, encrypted app credential vault (AES-256-GCM), delivery verification.
   - ഇതും കാണുക: [Offline Orders & Stock Allocation](./commerce/offline-orders-and-stock-allocation-plan.md), [Order Cancellation Reasons](./order-cancellation-reasons.md).

5. **[Payments, Multi-Currency FX & Banking](./finance/payments-fx-and-banking.md)**
   - Stripe credit/debit card processing, PaymentIntent lifecycle, webhook idempotency (`WebhookEvent`).
   - Platform bank transfers: Platform bank accounts, payment instructions, statement reconciliation (`BankStatementLine`).
   - Foreign Exchange engine (`@kulushi/fx`): AED functional base, live rate table synchronization, platform margin spread, epsilon ഉപയോഗിച്ചുള്ള ceiling rounding (`Math.ceil(amount * rate - 1e-6)`).

6. **[UAE VAT (Model A), Ledger & Financial Accounting](./finance/tax-vat-and-accounting.md)**
   - WE Accounting UAE VAT Treatment Report (Federal Decree-Law No. 8 of 2017) പൂർണ്ണമായ implementation.
   - Model A intermediary treatment: Customer fee invoice vs Broker commission bill.
   - Domestic UAE supplies (5%), International supplies (`OUTSIDE_SCOPE`), Passenger transport (Exempt domestic vs Zero-rated cross-border).
   - Internal double-entry general ledger: എല്ലാ financial transitions-ലും automated debit/credit balancing journals.

7. **[XS2Event B2B Integration](./integrations/xs2event-integration.md)**
   - XS2Event B2B wholesale API integration-ന്റെ സമ്പൂർണ്ണ architectural overview.
   - Catalogue synchronization: Sports, tournaments, events, venues, category placement mapping.
   - Live ticket polling, inventory mirroring, pricing markups, currency translation.
   - Supplier holds (15-min sync), guest detail capture, order booking, asset ingestion.

8. **[Zoho Suite Integrations](./integrations/zoho-suite.md)**
   - Zoho Books: Automated customer/vendor synchronization, invoices, credit notes, bills, account chart mapping.
   - Zoho Sign: Broker onboarding agreements-നുള്ള digital contract workflow, legal signature webhooks.
   - Zoho Cliq: Security signals, high-risk orders, infrastructure alerts എന്നിവയ്ക്കുള്ള real-time operational channels.

9. **[Admin Operations Portal (`/admin`)](./admin-and-portals/admin-portal.md)**
   - 36 admin management modules-ന്റെയും വിശദമായ walk-through.
   - Listings management: Zone/Section formatting, Source/Provider discrimination, Seller attribution, 3,000-char descriptions.
   - Orders, Fulfilments, Disputes, Broker approvals, Tax administration, Dynamic Platform Settings.

10. **[Seller & Broker Portal (`/sell`)](./admin-and-portals/seller-portal.md)**
    - Broker onboarding, identity verification (KYC), banking information, legal agreement execution.
    - Single and bulk listing management (dynamic validation ഉള്ള CSV/Excel import wizard).
    - Order fulfilment, ticket upload, mobile transfer completion, earnings dashboard, payout tracking.

11. **[Storefront, Luxury Services & Experiences](./storefront-and-services/storefront-and-services.md)**
    - Storefront UI components, event browser, interactive circuit & stadium seating maps.
    - Exclusive event tiers-ഉം collapsing group rows-ഉം (`exclusive-event-tiers.ts`).
    - Bespoke service verticals: Chauffeur transport, Yacht charter, VIP nightlife, Security, Concierge.

12. **[Infrastructure, DevOps & Runbooks](./operations/deployment-and-runbooks.md)**
    - Docker Compose local environment setup.
    - Google Cloud Platform (GCP) production deployment architecture (Cloud Run, Cloud SQL, Cloud Memorystore, Cloud Build).
    - Database backup and recovery drills (`backup.sh`).
    - On-call engineers-നുള്ള emergency operational runbooks.

---

## 5. Key Architecture Principles

1. **Framework-Free Core Domain:**  
   എല്ലാ business logic, tax rules, commission formulas, splitting algorithms എന്നിവയും `@kulushi/domain`-ൽ pure TypeScript functions ആയിട്ടാണ് ഉള്ളത്. ഇവയ്ക്ക് Prisma, Next.js, അല്ലെങ്കിൽ external network services എന്നിവയിൽ യാതൊരു dependencies-ഉം ഇല്ല. ഇത് 100% testability, വേഗതയേറിയ execution, deterministic behaviour എന്നിവ ഉറപ്പാക്കുന്നു.

2. **Zero-Leakage Financial Arithmetic:**  
   പണവുമായി ബന്ധപ്പെട്ട കണക്കുകളിൽ floating-point arithmetic കർശനമായി നിരോധിച്ചിരിക്കുന്നു. എല്ലാ currency amounts-ഉം integer minor units (ഉദാ: cents, fils, pence) ആയിട്ടാണ് store ചെയ്യുന്നതും calculate ചെയ്യുന്നതും. Platform margins സംരക്ഷിക്കുന്നതിനായി Foreign exchange rate conversions-ൽ controlled platform spread apply ചെയ്യുകയും fractional minor units round up (`Math.ceil(amount * rate - 1e-6)`) ചെയ്യുകയും ചെയ്യുന്നു.

3. **Double-Entry Ledger Integrity:**  
   Balance-നെ ബാധിക്കുന്ന ഓരോ event-ഉം (card charge, fee deduction, commission booking, bank transfer, refund, broker payout) external books-മായി synchronize ചെയ്യുന്നതിന് മുമ്പ് തന്നെ internal `LedgerEntry` table-ൽ debit, credit lines-ന്റെ ഒരു balancing pair generate ചെയ്യുന്നു.

4. **Idempotent Background Jobs & Webhooks:**  
   എല്ലാ inbound Stripe, Zoho, XS2Event webhooks-ഉം unique database transaction records (`WebhookEvent`) വഴി deduplicate ചെയ്യുന്നു. Multi-instance Cloud Run deployments-ൽ race conditions ഒഴിവാക്കാൻ BullMQ-ലെ background cron jobs atomic Redis locking ഉപയോഗിക്കുന്നു.

5. **Multi-Tenant Security & Separation:**  
   Brokers-ന് അവരുടെ സ്വന്തം listings, orders, payouts എന്നിവയിലേക്ക് മാത്രമേ access ഉള്ളൂ. Staff members-നെ granular roles (`STAFF`, `ADMIN`) ഉപയോഗിച്ച് നിയന്ത്രിച്ചിരിക്കുന്നു. Buyer mobile transfer app credentials പോലുള്ള sensitive data AES-256-GCM ഉപയോഗിച്ച് encrypt ചെയ്താണ് സൂക്ഷിക്കുന്നത്.
