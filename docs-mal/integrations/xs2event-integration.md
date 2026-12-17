# XS2Event B2B API & Catalogue Synchronization

> **Integration Partner:** XS2Event B.V. (Netherlands)  
> **API Version:** v1 REST / OpenAPI  
> **Source Directory:** `apps/api/src/integrations/xs2event/`, `packages/domain/src/suppliers/xs2event/`  
> **Last Updated:** November 17, 2026

---

## 1. Integration Purpose & Overview

**XS2Event** എന്നത് ഒരു പ്രമുഖ global B2B sports and entertainment ticketing consolidator ആണ്. Global Tier-1 events-ലേക്ക് real-time wholesale access നൽകുന്നതിനായി Kulushi XS2Event-മായി integrate ചെയ്തിരിക്കുന്നു:
- **Formula 1 World Championship:** Monaco, British (Silverstone), Italian (Monza), Abu Dhabi (Yas Marina), Singapore, Belgian (Spa), Spanish, Brazilian Grands Prix.
- **European Football:** UEFA Champions League, Premier League, La Liga, Serie A.
- **Tennis & Concerts:** Roland Garros, Wimbledon, international arena tours.

Automated catalogue ingestion, live inventory mirroring, pricing markup transformations, atomic 15-minute wholesale holds, guest validation, digital asset ingestion എന്നിവ ഈ integration നൽകുന്നു.

---

## 2. API Architecture & Client Configuration

Integration client `apps/api/src/integrations/xs2event/client.ts`-ലാണുള്ളത്.

### Endpoints & Environments
- **Staging / Test:** `https://testapi.xs2event.com`
- **Production:** `https://api.xs2event.com`
- **Production Guardrail (`xs2TestHostInProduction`):** `XS2EVENT_API_HOST` test API-ലേക്കാണ് point ചെയ്യുന്നതെങ്കിൽ production-ൽ boot ചെയ്യുന്നത് system വ്യക്തമായി block ചെയ്യുന്നു; ഇത് live storefronts-ൽ test bookings വരുന്നത് തടയുന്നു.

### Authentication
ഓരോ request-ലും ഇവ ഉൾപ്പെടുന്നു:
- `X-Api-Key: <SECRET>`
- `Content-Type: application/json`
- `Accept: application/json`

---

## 3. Catalogue Synchronization & Placement Mapping

Kulushi-യിൽ നിന്ന് വ്യത്യസ്തമായിട്ടാണ് XS2Event venues-ഉം seat categories-ഉം model ചെയ്യുന്നത്. Integration XS2Event structures-നെ standard Kulushi taxonomy-യിലേക്ക് translate ചെയ്യുന്നു:

```
XS2Event Sport (e.g. Formula 1) ──> Kulushi Vertical
XS2Event Tournament (e.g. F1 World Championship) ──> Kulushi Series
XS2Event Event (e.g. Monaco GP 2027) ──> Kulushi Event
XS2Event Venue (e.g. Circuit de Monaco) ──> Kulushi Venue
XS2Event Category (e.g. Grandstand N - Piscine) ──> Kulushi Zone & Section
```

### Placement & Zone Resolution (`placement.ts`)
1. **Direct Match:** നിലവിലുള്ള venue zones-മായി XS2Event `category_name` match ചെയ്യുന്നു (ഉദാ: "North Grandstand" -> Zone `North Grandstand`).
2. **Sub-Category Parsing:** Ticket sub-categories (`weekend`, `singleday_sun`, `generaladmission`, `hospitality`) resolve ചെയ്യുന്നു.
3. **Champions Club Exclusion Guard:** പേരിൽ `"Champions Club"` ഉൾപ്പെടുന്ന categories placement സമയത്ത് `PADDOCK_CLUB` sections വ്യക്തമായി ഒഴിവാക്കുന്നു; അതുവഴി Champions Club suites (ഉദാ: West Straight) ഒരിക്കലും Paddock Club-ലേക്ക് auto-map ആകില്ല.
4. **Legacy Unmapped Fallback & Backfills (`placement-backfill.ts`):**  
   ഒരു XS2Event category-യെ നിലവിലുള്ള zone-മായി automatic ആയി match ചെയ്യാൻ കഴിഞ്ഞില്ലെങ്കിൽ, അത് ഒരു clean unmapped zone-ലേക്ക് assign ചെയ്യുകയും `ExternalRef`-ൽ external ID record ചെയ്യുകയും ചെയ്യുന്നു. Staff അല്ലെങ്കിൽ backfill jobs ശരിയായ zone create ചെയ്യുമ്പോൾ, `placement-backfill.ts` എല്ലാ active listings-ഉം ശരിയായ named zone-ലേക്ക് re-point ചെയ്യുന്നു.

---

## 4. Ticket Synchronization & Inventory Mirroring (`tickets.ts`)

ആയിരക്കണക്കിന് wholesale ticket allocations synchronize ചെയ്യുന്നതിന് `xs2event-sync` background job ഇടയ്ക്കിടെ run ചെയ്യുന്നു:

### Endpoint: `GET /v1/tickets`
- Filter params: `page_size=50`, `ticket_status=available`, `stock=gt:0` (active ആയ, stock-ലുള്ള tickets മാത്രമേ fetch ചെയ്യൂ).
- Ingest ചെയ്യുന്ന attributes: `ticket_id`, `category_id`, `stock`, `face_value`, `ticket_type`, `ticket_validity`, `vat_category`, `description_supplier`.
- **Unavailable / Missing Ticket Handling (`pauseMissing`):** `available` & `stock > 0` response-ൽ return ചെയ്യാത്ത, മുമ്പ് import ചെയ്ത XS2Event `ACTIVE` അല്ലെങ്കിൽ `DRAFT` listings automatic ആയി **`SOLD_OUT`** എന്ന് mark ചെയ്യപ്പെടുന്നു (`PAUSED`-ന് പകരം). ഇത് manual `Paused` filters-ൽ തിരക്കുണ്ടാക്കാതെ തന്നെ, XS2Event stock തിരികെ വന്നാൽ automatic reactivation അനുവദിക്കുന്നു.

### Pricing Transformation Engine (`supplierRetailPrice`)
Wholesale supplier tickets retail customer prices ആക്കി മാറ്റുന്നു:
1. Wholesale Cost: EUR-ലുള്ള base face value + supplier booking fees.
2. Platform Currency Translation: `@kulushi/fx` ഉപയോഗിച്ച് EUR-ൽ നിന്ന് retail currencies-ലേക്ക് (AED, USD, GBP) convert ചെയ്യുന്നു.
3. Retail Margin & VAT Uplift: Platform markup-ഉം destination VAT rules-ഉം apply ചെയ്യുന്നു:
   $$\text{Retail Price} = \text{Converted Cost} \times (1 + \text{Platform Markup}) \times (1 + \text{VAT Uplift})$$

### B2B Supplier Notes (`description_supplier`)
- Supplier-specific logistics notes അടങ്ങുന്ന ഒരു `description_supplier` string XS2Event നൽകുന്നു.
- **Security Rule:** ഈ field കർശനമായി staff reference-ന് മാത്രമുള്ളതാണ്. Public storefront buyers-ന് ഇത് **ഒരിക്കലും display ചെയ്യില്ല**, കാരണം ഇതിൽ പലപ്പോഴും broker contact details, wholesale terms, അല്ലെങ്കിൽ internal codes എന്നിവ അടങ്ങിയിരിക്കും.

---

## 5. Checkout & Wholesale Reservation Holds (`orders.ts`)

ഒരു customer payment പൂർത്തിയാക്കുമ്പോൾ മറ്റൊരു buyer-ക്ക് tickets വിൽക്കപ്പെടുന്നില്ല എന്ന് ഉറപ്പാക്കാൻ:

```mermaid
sequenceDiagram
    actor Buyer
    participant Kulushi as Kulushi API
    participant XS2 as XS2Event API

    Buyer->>Kulushi: Initiates Checkout
    Kulushi->>XS2: POST /v1/orders/holds (ticket_id, quantity)
    XS2-->>Kulushi: 200 OK (supplier_hold_id, expires_at: 15m)
    Note over Kulushi: Stores ExternalRef<br/>Holds match 15m checkout countdown
    
    alt Payment Succeeded
        Buyer->>Kulushi: Pays via Stripe / Bank Transfer
        Kulushi->>XS2: POST /v1/orders (supplier_hold_id, guest_details)
        XS2-->>Kulushi: 201 Created (booking_reference, status: confirmed)
    else Checkout Abandoned / Expired
        Kulushi->>XS2: DELETE /v1/orders/holds/{hold_id}
        XS2-->>Kulushi: Hold Released
    end
```

### Guest Detail Validation (`validateGuestDetails`)
ചില events-ൽ (ഉദാ: Monza-യിലെ Italian Grand Prix, Champions League matches) local police/security നിയമങ്ങൾ പ്രകാരം personalized attendee registration നിർബന്ധമാണ്.
- XS2Event-ന്റെ കർശനമായ schema അനുസരിച്ച് integration guest details validate ചെയ്യുന്നു:
  - `title`: `Mr`, `Mrs`, `Ms`
  - `first_name` & `last_name`: Alpha characters മാത്രം, special symbols പാടില്ല.
  - `date_of_birth`: `YYYY-MM-DD`
  - `passport_number` അല്ലെങ്കിൽ national ID.
  - `nationality`: ISO 3166-1 alpha-2 അല്ലെങ്കിൽ alpha-3 standard.

---

## 6. Fulfilment & Asset Ingestion (`deliveries.ts`)

1. Wholesale supplier tickets issue ചെയ്യുമ്പോൾ (സാധാരണയായി event ആരംഭിക്കുന്നതിന് 1 മുതൽ 5 ദിവസം മുമ്പ്), XS2Event ഒരു webhook അയക്കുകയോ `GET /v1/orders/{order_id}`-ൽ tickets available ആയി mark ചെയ്യുകയോ ചെയ്യുന്നു.
2. `deliveries.ts` worker താഴെ പറയുന്നവ ചെയ്യുന്നു:
   - High-resolution PDF e-ticket assets download ചെയ്യുന്നു.
   - Corruption തടയാൻ ഒരു SHA-256 checksum compute ചെയ്യുന്നു.
   - Kulushi-യുടെ സുരക്ഷിതമായ Google Cloud Storage bucket-ലേക്ക് asset upload ചെയ്യുന്നു.
   - File-നെ `TicketAsset`-ലേക്ക് connect ചെയ്യുകയും `Fulfilment.status = DELIVERED` update ചെയ്യുകയും ചെയ്യുന്നു.
   - E-tickets download ചെയ്യാൻ തയ്യാറാണെന്ന് buyer-ക്ക് ഉടനടി ഒരു notification അയക്കുന്നു.
