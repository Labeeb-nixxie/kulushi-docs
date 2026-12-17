# Storefront, Luxury Services & Experiences

> **Package:** `@kulushi/web`  
> **Source Directory:** `apps/web/app/`, `apps/web/src/components/`, `apps/web/src/storefront/`  
> **Last Updated:** November 17, 2026

---

## 1. Storefront Design Language & Philosophy

വിവേചനാധികാരമുള്ള luxury clientele-ന് വേണ്ടിയാണ് Kulushi storefront നിർമ്മിച്ചിരിക്കുന്നത്:
- **Visual Identity:** Sophisticated dark-theme aesthetic (`#1e293b` frosted slate card containers-നോടുകൂടിയ `#0a0f1d` deep obsidian canvas).
- **Accents:** Muted champagne gold, deep royal indigo, vibrant cyan indicators.
- **Micro-Interactions:** Smooth spring physics (`od-float`), fluid height accordions, responsive hover elevations.
- **Performance:** Near-zero layout shifts (CLS < 0.01), Next.js 15 Server Components-ഉം optimized image edge routing-ഉം നൽകുന്ന sub-second First Contentful Paint (FCP).

---

## 2. Event Browser & Interactive Listing Architecture

പ്രധാന customer booking journey Event Browser (`event-browser.tsx`)-നെ കേന്ദ്രീകരിച്ചാണ്:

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
1. **Clear Placement Breadcrumbs:** `Venue · Row · Seats · Zone/Section` display ചെയ്യുന്നു.
2. **Dynamic Stock & Split Indicators:** ബാക്കിയുള്ള tickets-ഉം (ഉദാ: `10 Available`) split requirements-ഉം (ഉദാ: `Pairs only`, `Full weekend`) കാണിക്കുന്ന real-time badge.
3. **Pill-Styled "More Info" Accordion:**
   - ഒരു dedicated, bordered pill button (`.lr-more`) ആയി render ചെയ്യുന്നു.
   - **Conditional Visibility:** Listing-ൽ empty അല്ലാത്ത `description` അടങ്ങിയിരിക്കുമ്പോൾ **മാത്രമേ** button render ചെയ്യുകയുള്ളൂ.
   - **Single-Accordion Expand/Collapse:** ഒരു card-ൽ "More info" click ചെയ്യുമ്പോൾ list-ൽ മുമ്പ് open ആയിരുന്ന ഏതൊരു card-ഉം automatic ആയി close ചെയ്തുകൊണ്ട്, ആ row-യ്ക്ക് താഴെ അതിന്റെ description സുഗമമായി expand ചെയ്യുന്നു.
4. **Interactive Seat & Circuit Maps (`venue-map-dialog.tsx`):**
   - High-resolution SVG vector maps (`VenueMap`).
   - Hover ചെയ്യുമ്പോൾ highlight ആകുകയും click ചെയ്യുമ്പോൾ active listing view-നെ ആ പ്രത്യേക grandstand-ലേക്കോ paddock lounge-ലേക്കോ filter ചെയ്യുകയും ചെയ്യുന്ന interactive SVG zones.

---

## 3. Exclusive Event Tiers & Collapsing Groups

നൂറുകണക്കിന് active listings ഉള്ള premier fixtures-ൽ (ഉദാ: Abu Dhabi Grand Prix അല്ലെങ്കിൽ UEFA Champions League Final), ഓരോ ticket-ഉം വെവ്വേറെ display ചെയ്യുന്നത് buyer-നെ ആശയക്കുഴപ്പത്തിലാക്കിയേക്കാം. Kulushi ഒരു intelligent tier grouping system (`exclusive-event-tiers.ts`, `ticket-groups.ts`) നടപ്പിലാക്കുന്നു:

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
- **Price Aggregation:** Collapsed rows ഏറ്റവും കുറഞ്ഞ starting price (`"From AED X,XXX"`) display ചെയ്യുന്നു.
- **Unified Group & Single-Listing Sorting (`sortBrowserItems`):** Collapsed section groups-ഉം (അവയുടെ minimum `from` price അല്ലെങ്കിൽ total `quantity` അനുസരിച്ച് sort ചെയ്തത്) group ചെയ്യാത്ത single listings-ഉം `Price: Low to High` (`price-asc`), `Price: High to Low` (`price-desc`, `On request` listings അവസാനം വെച്ചുകൊണ്ട്), `Most available` (`avail-desc`) എന്നിവയിലുടനീളം ഒരൊറ്റ sorted list ആയി interleave ചെയ്യുന്നു.
- **Area Selection Chips:** Track അല്ലെങ്കിൽ stadium section (ഉദാ: *"Starting Grid"*, *"Pit Lane"*, *"Hairpin Turns"*) അനുസരിച്ച് filter ചെയ്യാൻ buyers-നെ അനുവദിക്കുന്ന instant pills.
- **Exclusive Badges:** Premier tiers-നെ visual tags (`VIP Access`, `All-Inclusive Champagne`, `Paddock Walk Included`) ഉപയോഗിച്ച് automatic ആയി mark ചെയ്യുന്നു.

---

## 4. Bespoke Concierge & Luxury Services (`/services`)

Admission tickets-ന് അപ്പുറം, Kulushi അഞ്ച് dedicated high-touch concierge verticals പ്രവർത്തിപ്പിക്കുന്നു:

### 1. Chauffeur & VIP Airport Transfers
- Ultra-luxury vehicles-ന്റെ fleet: Mercedes-Maybach S680, Rolls-Royce Phantom, Cadillac Escalade ESV.
- Route options: Airport pick-up (DXB/AUH) to hotels, circuit shuttle, അല്ലെങ്കിൽ full-day private disposal.
- VAT compliant: Local point-to-point transfers `EXEMPT` ആയും, hourly disposals `STANDARD` (5%) ആയും mark ചെയ്തിരിക്കുന്നു.

### 2. Private Mega-Yacht Charters
- 50ft luxury cruisers മുതൽ 150ft+ mega-yachts വരെയുള്ള exclusive vessels.
- Direct circuit views, sound systems, onboard catering എന്നിവയോടുകൂടിയ Abu Dhabi F1 trackside berths (Yas Marina).

### 3. Close Protection & VIP Security
- Licensed personal protection officers (Emirates / international close protection credentials).
- Armored vehicle convoys, discreet venue escorts.

### 4. VIP Nightlife & Beach Club Lounges
- പ്രമുഖ Dubai, Abu Dhabi nightlife venues-ൽ prime table reservations.
- Minimum spend credit coordination, direct concierge host meet-and-greet.

### 5. Curated Multi-Day Hospitality Itineraries
- F1 Paddock Club access-നെ luxury penthouse accommodations, private helicopter transfers, Michelin-starred dining എന്നിവയുമായി ബന്ധിപ്പിക്കുന്ന end-to-end bespoke weekend packages.

---

## 5. Dynamic Questionnaires & Service Quotations

Services-ൽ enquiry flow-ലേക്ക് നേരിട്ട് embed ചെയ്ത dynamic form schemas (`ServiceFieldDefinition`) ഉണ്ട്:
- **Chauffeur:** Flight number, arrival terminal, vehicle preference, luggage count.
- **Yacht Charter:** Number of guests, duration, catering requirements (seafood banquet, champagne bar), berth preference.
- **Close Protection:** Detail level (discreet vs high-profile), motorcade requirements, itinerary duration.

Enquiries staff inbox-ലേക്ക് പോകുന്നു; ഇത് standard order state machine-ലേക്ക് സുഗമമായി integrate ചെയ്യുന്ന ഔദ്യോഗിക `ServiceQuote` payment links ഉടനടി generate ചെയ്യാൻ സഹായിക്കുന്നു. ഓരോ `Listing`-ഉം (`listingKind: 'SERVICE'`) ഒരൊറ്റ `priceEachMinor`, `pricingUnit`, `city`/`country`, descriptive `serviceDetailValues` JSON എന്നിവ store ചെയ്യുന്നു; multi-area അല്ലെങ്കിൽ multi-vehicle rate cards ഒന്നുകിൽ individual imported rows (`/sell/listings/import` with `Detail:` columns) ആയിട്ടോ അല്ലെങ്കിൽ `REQUEST` mode + custom `ServiceQuote` വഴിയോ പ്രതിനിധീകരിക്കുന്നു.
