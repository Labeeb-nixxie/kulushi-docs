# XS2Event B2B API & Catalogue Synchronization

> **Integration Partner:** XS2Event B.V. (Netherlands)  
> **API Version:** v1 REST / OpenAPI  
> **Source Directory:** `apps/api/src/integrations/xs2event/`, `packages/domain/src/suppliers/xs2event/`  
> **Last Updated:** November 17, 2026

---

## 1. Integration Purpose & Overview

**XS2Event** is a premier global B2B sports and entertainment ticketing consolidator. Kulushi integrates with XS2Event to provide real-time wholesale access to global Tier-1 events:
- **Formula 1 World Championship:** Monaco, British (Silverstone), Italian (Monza), Abu Dhabi (Yas Marina), Singapore, Belgian (Spa), Spanish, and Brazilian Grands Prix.
- **European Football:** UEFA Champions League, Premier League, La Liga, Serie A.
- **Tennis & Concerts:** Roland Garros, Wimbledon, international arena tours.

The integration provides automated catalogue ingestion, live inventory mirroring, pricing markup transformations, atomic 15-minute wholesale holds, guest validation, and digital asset ingestion.

---

## 2. API Architecture & Client Configuration

The integration client lives in `apps/api/src/integrations/xs2event/client.ts`.

### Endpoints & Environments
- **Staging / Test:** `https://testapi.xs2event.com`
- **Production:** `https://api.xs2event.com`
- **Production Guardrail (`xs2TestHostInProduction`):** The system explicitly blocks booting in production if `XS2EVENT_API_HOST` points to the test API, preventing test bookings from appearing on live storefronts.

### Authentication
Every request includes:
- `X-Api-Key: <SECRET>`
- `Content-Type: application/json`
- `Accept: application/json`

---

## 3. Catalogue Synchronization & Placement Mapping

XS2Event models venues and seat categories differently from Kulushi. The integration translates XS2Event structures into the standard Kulushi taxonomy:

```
XS2Event Sport (e.g. Formula 1) ──> Kulushi Vertical
XS2Event Tournament (e.g. F1 World Championship) ──> Kulushi Series
XS2Event Event (e.g. Monaco GP 2027) ──> Kulushi Event
XS2Event Venue (e.g. Circuit de Monaco) ──> Kulushi Venue
XS2Event Category (e.g. Grandstand N - Piscine) ──> Kulushi Zone & Section
```

### Placement & Zone Resolution (`placement.ts`)
1. **Direct Match:** Matches XS2Event `category_name` against existing venue zones (e.g., "North Grandstand" -> Zone `North Grandstand`).
2. **Sub-Category Parsing:** Resolves ticket sub-categories (`weekend`, `singleday_sun`, `generaladmission`, `hospitality`).
3. **Champions Club Exclusion Guard:** Categories whose name contains `"Champions Club"` explicitly exclude `PADDOCK_CLUB` sections during placement so Champions Club suites (e.g., West Straight) never auto-map to Paddock Club.
4. **Legacy Unmapped Fallback & Backfills (`placement-backfill.ts`):**  
   If an XS2Event category cannot be matched automatically to a pre-existing zone, it assigns it to a clean unmapped zone and records the external ID in `ExternalRef`. When staff or backfill jobs create the proper zone, `placement-backfill.ts` re-points all active listings to the correct named zone.

---

## 4. Ticket Synchronization & Inventory Mirroring (`tickets.ts`)

The background job `xs2event-sync` runs periodically to synchronize thousands of wholesale ticket allocations:

### Endpoint: `GET /v1/tickets`
- Filter params: `page_size=50`, `ticket_status=available`, `stock=gt:0` (only active, in-stock tickets are fetched).
- Attributes ingested: `ticket_id`, `category_id`, `stock`, `face_value`, `ticket_type`, `ticket_validity`, `vat_category`, `description_supplier`.
- **Unavailable / Missing Ticket Handling (`pauseMissing`):** Previously imported XS2Event `ACTIVE` or `DRAFT` listings not returned in the `available` & `stock > 0` response are automatically marked **`SOLD_OUT`** (rather than `PAUSED`) so they do not clutter manual `Paused` filters while still allowing automatic reactivation if XS2Event stock returns.

### Pricing Transformation Engine (`supplierRetailPrice`)
Wholesale supplier tickets are transformed into retail customer prices:
1. Wholesale Cost: Base face value in EUR + supplier booking fees.
2. Platform Currency Translation: Converted from EUR into retail currencies (AED, USD, GBP) using `@kulushi/fx`.
3. Retail Margin & VAT Uplift: Applies platform markup and destination VAT rules:
   $$\text{Retail Price} = \text{Converted Cost} \times (1 + \text{Platform Markup}) \times (1 + \text{VAT Uplift})$$

### B2B Supplier Notes (`description_supplier`)
- XS2Event provides a `description_supplier` string containing supplier-specific logistics notes.
- **Security Rule:** This field is strictly internal for staff reference. It is **never displayed** to public storefront buyers, as it often contains broker contact details, wholesale terms, or internal codes.

---

## 5. Checkout & Wholesale Reservation Holds (`orders.ts`)

To ensure tickets are not sold to another buyer while a customer completes payment:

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
Certain events (e.g., Italian Grand Prix at Monza, Champions League matches) mandate personalized attendee registration under local police/security laws.
- The integration validates guest details against XS2Event's strict schema:
  - `title`: `Mr`, `Mrs`, `Ms`
  - `first_name` & `last_name`: Alpha characters only, no special symbols.
  - `date_of_birth`: `YYYY-MM-DD`
  - `passport_number` or national ID.
  - `nationality`: ISO 3166-1 alpha-2 or alpha-3 standard.

---

## 6. Fulfilment & Asset Ingestion (`deliveries.ts`)

1. When the wholesale supplier issues tickets (typically 1 to 5 days prior to event start), XS2Event dispatches a webhook or marks tickets available on `GET /v1/orders/{order_id}`.
2. The `deliveries.ts` worker:
   - Downloads the high-resolution PDF e-ticket assets.
   - Computes an SHA-256 checksum to prevent corruption.
   - Uploads the asset to Kulushi's secure Google Cloud Storage bucket.
   - Connects the file to `TicketAsset` and updates `Fulfilment.status = DELIVERED`.
   - Sends the buyer an immediate notification that their e-tickets are ready for download.
