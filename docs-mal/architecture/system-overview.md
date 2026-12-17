# System Architecture & Technology Overview

> **Package:** `@kulushi/api`, `@kulushi/web`, `@kulushi/config`  
> **Last Updated:** November 17, 2026

---

## 1. Monorepo Structure & Package Graph

മികച്ച dependency management, caching, build parallelization എന്നിവയ്ക്കായി **pnpm workspaces**-ഉം **Turborepo**-ഉം ഉപയോഗിച്ച് ഒരു enterprise TypeScript monorepo ആയാണ് Kulushi നിർമ്മിച്ചിരിക്കുന്നത്.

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

1. **`@kulushi/money`**: Leaf package. Currency types, minor-unit money arithmetic, basis points (BPS) math, formatting helpers എന്നിവ export ചെയ്യുന്നു. External runtime dependencies ഒന്നുമില്ല.
2. **`@kulushi/fx`**: `@kulushi/money`, `@kulushi/config` എന്നിവയെ ആശ്രയിക്കുന്നു. Live currency table parsing, cross-rates computation, platform margin spreads, ceiling rounding എന്നിവ കൈകാര്യം ചെയ്യുന്നു.
3. **`@kulushi/domain`**: `@kulushi/money`, `@kulushi/config`, `@kulushi/fx` എന്നിവയെ ആശ്രയിക്കുന്നു. എല്ലാ pure domain logic-ഉം ഇതിലാണുള്ളത്: UAE VAT calculation (Model A), ticket split constraints, inventory reservations, commission formulas, sales window rules.
4. **`@kulushi/config`**: എല്ലാ environment variables-നുമുള്ള Zod schemas-ഉം dynamic platform settings registry-യും ഇതിൽ അടങ്ങിയിരിക്കുന്നു.
5. **`@kulushi/api`**: Backend CMS-ഉം GraphQL server-ഉം. എല്ലാ packages-നെയും, Prisma 6, BullMQ, Redis, MySQL, external SDKs (Stripe, Zoho, XS2Event) എന്നിവയെയും ആശ്രയിക്കുന്നു.
6. **`@kulushi/web`**: Next.js 15+ frontend application. GraphQL API, domain utilities, platform settings എന്നിവ ഉപയോഗിക്കുന്നു.

---

## 2. Backend Architecture (`@kulushi/api`)

**Prisma ORM**-ഉം **GraphQL**-ഉം ഉപയോഗിച്ച് പ്രവർത്തിക്കുന്ന ശക്തമായ headless content and commerce management system ആയ **Nixxie CMS**-ലാണ് backend നിർമ്മിച്ചിരിക്കുന്നത്.

### Core Engine & Database Layer
- **ORM:** MySQL 8.0-നൊപ്പം Prisma 6. `apps/api/src/collections/`-ലെ 30-ലധികം modular collection files-ൽ schema declaratively define ചെയ്തിരിക്കുന്നു; ഇവ compile ചെയ്ത് 72 models അടങ്ങുന്ന ഒരു ഏകീകൃത `schema.prisma` ആയി മാറുന്നു.
- **Data Access:** എല്ലാ database queries-ഉം mutations-ഉം CMS `listApi(context, 'ModelName')` layer വഴിയോ standard Prisma clients വഴിയോ കടന്നുപോകുന്നു. ഇത് field-level access control, hooks, audit logging എന്നിവ ഉറപ്പാക്കുന്നു.
- **Connection Pooling:** Production-ൽ SSL encryption-നോടുകൂടി Cloud SQL-നായി built-in connection pooling configure ചെയ്തിട്ടുണ്ട്.

### Authentication & Role-Based Access Control (RBAC)
സുരക്ഷിതമായ HTTP-only JWT cookies ഉപയോഗിച്ചാണ് session state manage ചെയ്യുന്നത്:
- **`PUBLIC` / `GUEST`:** Unauthenticated visitors. Active events, listings, service categories എന്നിവ browse ചെയ്യാം. Guest checkout ആരംഭിക്കാം (transient guest token-മായി ബന്ധിപ്പിച്ചിരിക്കുന്നു).
- **`BUYER`:** Authenticated customers. Order history, mobile ticket credentials, concierge enquiries, saved payment methods എന്നിവയിലേക്ക് access ഉണ്ട്.
- **`BROKER`:** Authorized sellers and promoters. `/sell` portal-ലേക്ക് പരിമിതപ്പെടുത്തിയിരിക്കുന്നു; അവരുടെ സ്വന്തം listings, fulfilments, payouts, compliance documents എന്നിവയിലേക്ക് മാത്രമേ access ഉള്ളൂ.
- **`STAFF`:** Internal Kulushi operations personnel. Administrative dashboards കാണാനും, listings review ചെയ്യാനും, customer service manage ചെയ്യാനും, orders inspect ചെയ്യാനും സാധിക്കും.
- **`ADMIN`:** നിയന്ത്രണങ്ങളില്ലാത്ത access ഉള്ള Superusers: payout release, bank reconciliation, platform settings mutation, user suspension, tax configuration.

### Custom GraphQL Schema & Mutations
Nixxie CMS നൽകുന്ന automated CRUD operations-ന് പുറമെ, പ്രധാന commerce flows-നായി `apps/api/src/graphql/` പ്രത്യേക GraphQL mutations നൽകുന്നു:
- `createCheckout(listingId, quantity, chargeCurrency)`: Inventory atomically reserve ചെയ്യുകയും ഒരു active order generate ചെയ്യുകയും ചെയ്യുന്നു.
- `markTicketTransferred(fulfilmentId, reference)`: Customer notification സഹിതം mobile app transfer delivery finalize ചെയ്യുന്നു.
- `markPayoutPaid(payoutId, reference)`: Internal ledger accounts balance ചെയ്തുകൊണ്ട് manual bank disbursement record ചെയ്യുന്നു.
- `submitOrderAppDetails(orderId, values, saveForFuture)`: Buyer ticketing app account details സുരക്ഷിതമായി encrypt ചെയ്ത് store ചെയ്യുന്നു.
- `previewListingImport` & `commitListingImport`: Bulk spreadsheet parsing, validation, batch persistence.

---

## 3. Frontend Architecture (`@kulushi/web`)

React 19 **App Router** ഉപയോഗിച്ച് **Next.js 15+**-ലാണ് web tier നിർമ്മിച്ചിരിക്കുന്നത്.

### Rendering Strategy & Data Fetching
- **Server Components (RSC):** എല്ലാ pages-നും default. GraphQL വഴിയോ database helpers വഴിയോ server edge-ൽ നിന്ന് നേരിട്ട് data fetch ചെയ്യുന്നു; ഇത് client bundle sizes കുറയ്ക്കുകയും client-side loading waterfalls ഒഴിവാക്കുകയും ചെയ്യുന്നു.
- **Client Components (`'use client'`):** Interactive UI elements-ന് മാത്രമായി മാറ്റിവെച്ചിരിക്കുന്നു: checkout forms, accordion panels, dynamic filter bars, modal drawers, interactive seat maps.
- **Server Actions:** എല്ലാ mutations-ഉം form submissions-ഉം കർശനമായ Zod validation-ഓടുകൂടിയ Next.js Server Actions ഉപയോഗിക്കുന്നു; ഇത് form submission മുതൽ backend execution വരെ type safety ഉറപ്പാക്കുന്നു.
- **Route Handlers (`app/api/`):** Webhooks-നും (Stripe, Zoho Sign, XS2Event) file streams-നും (PDF ticket downloads, invoice exports) വേണ്ടിയുള്ള dedicated endpoints.

### State Management & URL-Driven Filtering
Shareable URLs, തടസ്സമില്ലാത്ത back-button support, SSR compatibility എന്നിവ ഉറപ്പാക്കുന്നതിന്, എല്ലാ catalog search & filter state-ഉം (sport, venue, price range, split type, date filters) നേരിട്ട് URL query parameters-ൽ (`searchParams`) ആണ് store ചെയ്യുന്നത്.

---

## 4. Asynchronous Queue & Background Worker Architecture (BullMQ)

Background processing, scheduled synchronizations, SLA monitoring എന്നിവ **Redis 7.0**-ന് മുകളിൽ പ്രവർത്തിക്കുന്ന **BullMQ** വഴിയാണ് നടക്കുന്നത്.

Worker host (`apps/api/src/jobs/index.ts`) ഒരു ഏകീകൃത `fulfilment` queue പ്രവർത്തിപ്പിക്കുന്നു; ഇത് 16 വ്യത്യസ്ത scheduled & event-driven jobs execute ചെയ്യുന്നു:

| Job Identifier | Frequency / Trigger | Description |
|---|---|---|
| `auto-confirm` | Every 60 seconds | Dispute ഇല്ലാതെ buyer review SLA അവസാനിച്ച ശേഷം delivered tickets auto-confirm ചെയ്യുന്നു. |
| `delivery-reminders` | Every 60 seconds | Delivery deadlines അടുക്കുന്ന brokers-ന് urgent notifications-ഉം emails-ഉം അയക്കുന്നു. |
| `expire-checkouts` | Every 60 seconds | Expire ആയ 15-minute checkout holds release ചെയ്യുകയും inventory stock തിരികെ ചേർക്കുകയും ചെയ്യുന്നു. |
| `reconcile-orders` | Every 60 seconds | നഷ്ടപ്പെട്ട webhooks പിടിച്ചെടുക്കുന്നതിനായി paid Stripe sessions-നെ internal order records-മായി reconcile ചെയ്യുന്നു. |
| `fx-refresh` | Every 60 seconds | Live foreign exchange rate tables poll ചെയ്യുകയും updated currency matrices Redis-ൽ store ചെയ്യുകയും ചെയ്യുന്നു. |
| `xs2event-sync` | Scheduled / On-demand | Live ticket availability, prices, stock deltas എന്നിവയ്ക്കായി XS2Event B2B API poll ചെയ്യുന്നു. |
| `xs2event-orders` | Every 60 seconds | Pending wholesale orders-ന്റെയും supplier reservations-ന്റെയും status പരിശോധിക്കുന്നു. |
| `zoho-sync` | Continuous outbox | `IntegrationEvent` outbox table drain ചെയ്യുകയും Zoho Books-ൽ customers, invoices, bills എന്നിവ create ചെയ്യുകയും ചെയ്യുന്നു. |
| `zoho-payout-detect` | Every 15 minutes | Zoho Books-ലെ manual vendor payments കണ്ടെത്തി internal payouts-ലേക്ക് mirror ചെയ്യുന്നു. |
| `zoho-bank-detect` | Every 15 minutes | Pending orders-മായി match ചെയ്യുന്ന incoming bank transfers-നായി Zoho banking feeds scan ചെയ്യുന്നു. |
| `bank-transfer-reminders` | Scheduled | Payment window അവസാനിക്കുന്നതിന് മുമ്പ് pending bank transfer orders ഉള്ള buyers-ന് alert നൽകുന്നു. |
| `platform-pricing` | Scheduled | Auto-priced inventory-ക്കായി dynamic retail margins വീണ്ടും calculate ചെയ്യുന്നു. |
| `seller-document-expiry` | Daily | Broker trade licenses-ഉം passport documents-ഉം പരിശോധിച്ച് വരാനിരിക്കുന്ന expirations-നെക്കുറിച്ച് അറിയിക്കുന്നു. |
| `booking-requests` | Scheduled | പരിഹരിക്കപ്പെടാത്ത VIP concierge service enquiries-നായി follow-ups automate ചെയ്യുന്നു. |
| `search-reindex` | Daily | Events, venues, services എന്നിവയിലുടനീളം search index-ഉം facet counts-ഉം rebuild ചെയ്യുന്നു. |
| `review-ratings` | Scheduled | Brokers-നായി external-ഉം internal-ഉം ആയ verified buyer ratings aggregate ചെയ്യുന്നു. |

---

## 5. Dynamic Platform Settings Subsystem (`@kulushi/config`)

Production stability സംരക്ഷിച്ചുകൊണ്ട് തന്നെ hardcoded constants ഒഴിവാക്കുന്ന ഒരു multi-tiered configuration architecture ആണ് Kulushi-ലുള്ളത്:

```
[Default Baseline Constants] 
           ▼
[Environment Variables (.env / GCP Secrets)] 
           ▼
[Database Overrides (PlatformSetting Table in Admin)]
```

### Hierarchy & Priority
1. **Database Override:** ഏറ്റവും ഉയർന്ന priority. Staff-ന് `/admin/settings`-ൽ നിന്ന് നേരിട്ട് fees, time limits, feature flags, thresholds എന്നിവ adjust ചെയ്യാൻ സാധിക്കും.
2. **Environment Variable:** Database override ഒന്നും ഇല്ലെങ്കിൽ fallback ആയി ഉപയോഗിക്കുന്നു (ഉദാ: `BUYER_FEE_BPS`, `FX_SPREAD_BPS`).
3. **Baseline Constant:** ശൂന്യമായ ഒരു environment-ൽ പോലും system boot ചെയ്യുന്നു എന്ന് ഉറപ്പാക്കാൻ `@kulushi/config`-ൽ define ചെയ്തിട്ടുള്ള absolute fallback.

### Near-Instant Cache Synchronization
- ഓരോ API instance-നുള്ളിലും settings in-memory ആയി cache ചെയ്തിരിക്കുന്നു.
- ഒരു rolling 15-second cache invalidator (`SETTINGS_REFRESH_MS = 15_000`) updates ഉണ്ടോ എന്ന് പരിശോധിക്കുന്നു.
- ഓരോ setting mutation-ഉം staff actor's ID, old value, new value, timestamp എന്നിവ സഹിതം `AuditLog`-ൽ record ചെയ്യുന്നു.

---

## 6. Notifications & Staff Email Routing (`notify.ts`)

- **In-App + Email Delivery:** `settings().emailDisabledTypes` (`/admin/settings` → **Emails & alerts**)-ൽ ആ `NotificationType` mute ചെയ്തിട്ടില്ലെങ്കിൽ, `notify` ഒരു in-app `Notification` record create ചെയ്യുകയും `env.EMAIL_FROM` ഉപയോഗിച്ച് `sendMessage` (`apps/api/src/lib/email.ts`) വഴി ഒരു Handlebars email അയക്കുകയും ചെയ്യുന്നു.
- **Staff Notification Fan-Out (`notifyStaff`):** `ADMIN` അല്ലെങ്കിൽ `SUPPORT` role ഉള്ള എല്ലാ `ACTIVE` users-നെയും (in-app + email) അറിയിക്കുകയും, **കൂടാതെ** `settings().supportEmail` (**Brand & contact → Support email**)-ലേക്ക് email അയക്കുകയും ചെയ്യുന്നു (ഒരു staff user-ന് ഇതിനകം ആ email ഉണ്ടെങ്കിൽ deduplicate ചെയ്യും).
- **Booking Request Routing (`ServiceEnquiry`):** 3rd-party provider requests (`REQUEST_RECEIVED_STAFF`), Kulushi House requests (`SERVICE_ENQUIRY_RECEIVED` via `notifyProvider`) എന്നിവ രണ്ടും `notifyStaff` വഴി route ചെയ്യുന്നു; House requests ഒരു Zoho Cliq alert-ഉം (`HOUSE_REQUEST_RECEIVED`) trigger ചെയ്യുന്നു.
