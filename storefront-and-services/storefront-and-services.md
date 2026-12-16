# Storefront, Luxury Services & Experiences

> **Package:** `@kulushi/web`  
> **Source Directory:** `apps/web/app/`, `apps/web/src/components/`, `apps/web/src/storefront/`  
> **Last Updated:** November 17, 2026

---

## 1. Storefront Design Language & Philosophy

The Kulushi storefront is engineered for discerning luxury clientele:
- **Visual Identity:** Sophisticated dark-theme aesthetic (`#0a0f1d` deep obsidian canvas with `#1e293b` frosted slate card containers).
- **Accents:** Muted champagne gold, deep royal indigo, and vibrant cyan indicators.
- **Micro-Interactions:** Smooth spring physics (`od-float`), fluid height accordions, and responsive hover elevations.
- **Performance:** Near-zero layout shifts (CLS < 0.01), sub-second First Contentful Paint (FCP) powered by Next.js 15 Server Components and optimized image edge routing.

---

## 2. Event Browser & Interactive Listing Architecture

The core customer booking journey centres around the Event Browser (`event-browser.tsx`):

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ [FRI 04 DEC]  Main Grandstand                                                                        │
│               Yas Marina Circuit · Row 12 · Seats 101-110 · Main Grandstand                          │
│                                                                                                      │
│  [10 Available]   [Full weekend]   [More info ▾]                    AED 4,850    [ - 2 + ]  [ Buy ]  │
│                                                                     PER TICKET                       │
├──────────────────────────────────────────────────────────────────────────────────────────────────────┤
│  ▼ EXPANDED "MORE INFO" ACCORDION PANEL:                                                             │
│  "Enjoy prime views of the starting grid, pit lane exit, and post-race podium ceremony from the      │
│   comfort of the shaded Main Grandstand. Ticket includes 3-day access, giant screen view, and        │
│   evening access to the Yasalam After-Race Concerts at Etihad Park."                                 │
└──────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Key Listing Card Invariants
1. **Clear Placement Breadcrumbs:** Displays `Venue · Row · Seats · Zone/Section`.
2. **Dynamic Stock & Split Indicators:** Real-time badge showing remaining tickets (e.g. `10 Available`) and split requirements (e.g. `Pairs only`, `Full weekend`).
3. **Pill-Styled "More Info" Accordion:**
   - Rendered as a dedicated, bordered pill button (`.lr-more`).
   - **Conditional Visibility:** The button is rendered **only** when the listing contains a non-empty `description`.
   - **Single-Accordion Expand/Collapse:** Clicking "More info" on a card smoothly expands its description beneath the row while automatically closing any previously open card across the list.
4. **Interactive Seat & Circuit Maps (`venue-map-dialog.tsx`):**
   - High-resolution SVG vector maps (`VenueMap`).
   - Interactive SVG zones that highlight on hover and filter the active listing view to that specific grandstand or paddock lounge upon click.

---

## 3. Exclusive Event Tiers & Collapsing Groups

For premier fixtures with hundreds of active listings (e.g., Abu Dhabi Grand Prix or UEFA Champions League Final), displaying every ticket individually can overwhelm the buyer. Kulushi implements an intelligent tier grouping system (`exclusive-event-tiers.ts`, `ticket-groups.ts`):

```mermaid
flowchart TD
    Listings[Raw Listings Array] --> GroupEngine[ticket-groups.ts Grouping Engine]
    
    subgraph Tiering["Tier Aggregation"]
        Paddock[VIP Paddock Club & Team Garages]
        Hospitality[Luxury Suites & Lounges]
        Grandstand[Reserved Grandstands: North, West, Main]
        General[General Admission & Roaming Grounds]
    end
    
    GroupEngine --> Tiering
    Tiering --> Collapse[Collapsed Group Row: 'From AED X,XXX']
    Collapse --> Interactive[User Clicks: Expands into Individual Rows & Split Options]
```

### Key Grouping Features
- **Price Aggregation:** Collapsed rows display the lowest starting price (`"From AED X,XXX"`).
- **Unified Group & Single-Listing Sorting (`sortBrowserItems`):** Collapsed section groups (sorted by their minimum `from` price or total `quantity`) and ungrouped single listings are interleaved into a single sorted list across `Price: Low to High` (`price-asc`), `Price: High to Low` (`price-desc`, with `On request` listings placed last), and `Most available` (`avail-desc`).
- **Area Selection Chips:** Instant pills allowing buyers to filter by track or stadium section (e.g., *"Starting Grid"*, *"Pit Lane"*, *"Hairpin Turns"*).
- **Exclusive Badges:** Automatically marks premier tiers with visual tags (`VIP Access`, `All-Inclusive Champagne`, `Paddock Walk Included`).

---

## 4. Bespoke Concierge & Luxury Services (`/services`)

Beyond admission tickets, Kulushi operates five dedicated high-touch concierge verticals:

### 1. Chauffeur & VIP Airport Transfers
- Fleet of ultra-luxury vehicles: Mercedes-Maybach S680, Rolls-Royce Phantom, Cadillac Escalade ESV.
- Route options: Airport airport pick-up (DXB/AUH) to hotels, circuit shuttle, or full-day private disposal.
- VAT compliant: Local point-to-point transfers marked `EXEMPT`, hourly disposals marked `STANDARD` (5%).

### 2. Private Mega-Yacht Charters
- Exclusive vessels ranging from 50ft luxury cruisers to 150ft+ mega-yachts.
- Abu Dhabi F1 trackside berths (Yas Marina) with direct circuit views, sound systems, and onboard catering.

### 3. Close Protection & VIP Security
- Licensed personal protection officers (Emirates / international close protection credentials).
- Armored vehicle convoys and discreet venue escorts.

### 4. VIP Nightlife & Beach Club Lounges
- Prime table reservations at premier Dubai and Abu Dhabi nightlife venues.
- Minimum spend credit coordination and direct concierge host meet-and-greet.

### 5. Curated Multi-Day Hospitality Itineraries
- End-to-end bespoke weekend packages pairing F1 Paddock Club access with luxury penthouse accommodations, private helicopter transfers, and Michelin-starred dining.

---

## 5. Dynamic Questionnaires & Service Quotations

Services feature dynamic form schemas (`ServiceFieldDefinition`) embedded directly into the enquiry flow:
- **Chauffeur:** Flight number, arrival terminal, vehicle preference, luggage count.
- **Yacht Charter:** Number of guests, duration, catering requirements (seafood banquet, champagne bar), berth preference.
- **Close Protection:** Detail level (discreet vs high-profile), motorcade requirements, itinerary duration.

Enquiries enter the staff inbox, allowing immediate generation of official `ServiceQuote` payment links that seamlessly integrate into the standard order state machine. Each `Listing` (`listingKind: 'SERVICE'`) stores a single `priceEachMinor`, `pricingUnit`, `city`/`country`, and descriptive `serviceDetailValues` JSON; multi-area or multi-vehicle rate cards are represented either as individual imported rows (`/sell/listings/import` with `Detail:` columns) or via `REQUEST` mode + custom `ServiceQuote`.
