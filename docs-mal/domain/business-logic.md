# Core Business Domain & Invariants

> **Package:** `@kulushi/domain`  
> **Source Directory:** `packages/domain/src/`  
> **Test Coverage:** 100% (47 test files, 615+ unit tests)  
> **Last Updated:** November 17, 2026

---

## 1. Domain Design Philosophy

മുഴുവൻ platform-ന്റെയും architectural anchor ആണ് `@kulushi/domain` package. എല്ലാ പ്രധാന business rules, financial invariants, mathematical formulas, state validation algorithms എന്നിവയും ഇതിൽ ഉൾക്കൊള്ളിച്ചിരിക്കുന്നു.

### Key Guiding Invariants
1. **Zero External Runtime Dependencies:** ഈ package Prisma, Next.js, Express, Redis, അല്ലെങ്കിൽ ഏതെങ്കിലും network client എന്നിവ import ചെയ്യുന്നില്ല. ഇത് 100% pure TypeScript ആണ്.
2. **Deterministic & Side-Effect Free:** Functions immutable inputs സ്വീകരിക്കുകയും values അല്ലെങ്കിൽ structured `Result<T, E>` types (`ok(value)` അല്ലെങ്കിൽ `err(error)`) return ചെയ്യുകയും ചെയ്യുന്നു.
3. **Integer Minor-Unit Currency Math:** പണത്തിന്റെ കണക്കുകൾക്ക് floats കർശനമായി നിരോധിച്ചിരിക്കുന്നു. എല്ലാ currency value-ഉം minor units-ന്റെ (fils, cents, pence) integer count ആണ്.

---

## 2. Ticket Split Logic & Allocation Invariants

Secondary ticket markets നേരിടുന്ന ഒരു പ്രധാന പ്രശ്നമാണ് "orphan tickets" (ഉദാ: 4 tickets ഉള്ള ഒരു listing-ൽ നിന്ന് ഒരു buyer 3 tickets വാങ്ങുമ്പോൾ 1 single ticket ബാക്കിയാകുന്നു; ഇത് വിൽക്കാൻ statistically 80% ബുദ്ധിമുട്ടാണ്). Kulushi `packages/domain/src/split/validate.ts`-ൽ കർശനമായ split rules നടപ്പിലാക്കുന്നു:

### Split Types (`SplitType` Enum)

| Split Type | Rule Definition | Allowed Purchase Examples (from stock of 4) | Forbidden Examples |
|---|---|---|---|
| `ANY` | Buyer-ന് 1 മുതൽ ആകെ ലഭ്യമായ stock വരെ ഏത് quantity-യും വാങ്ങാം. | 1, 2, 3, 4 | > 4 |
| `PAIRS` | Buyer 2-ന്റെ even multiples ആയി വേണം വാങ്ങാൻ. | 2, 4 | 1, 3 |
| `AVOID_ONE` | Inventory-യിൽ കൃത്യം 1 ticket മാത്രം ബാക്കിയാകുന്ന രീതിയിൽ buyer-ന് purchase നടത്താൻ കഴിയില്ല. | 2, 4 (leaving 2 or 0) | 3 (leaves 1 orphan) |
| `NONE` | Buyer ബാക്കിയുള്ള മുഴുവൻ quantity-യും ഒന്നിച്ച് വാങ്ങണം. | 4 | 1, 2, 3 |

### Implementation (`validateSplitQuantity`)
```ts
export const validateSplitQuantity = (input: {
  splitType: SplitType;
  available: number;
  requested: number;
}): Result<number, SplitError> => {
  if (input.requested <= 0) return err({ kind: 'INVALID_QUANTITY' });
  if (input.requested > input.available) return err({ kind: 'INSUFFICIENT_STOCK' });

  switch (input.splitType) {
    case 'NONE':
      return input.requested === input.available ? ok(input.requested) : err({ kind: 'ALL_OR_NONE' });
    case 'PAIRS':
      return input.requested % 2 === 0 ? ok(input.requested) : err({ kind: 'PAIRS_ONLY' });
    case 'AVOID_ONE':
      const remainder = input.available - input.requested;
      return remainder !== 1 ? ok(input.requested) : err({ kind: 'LEAVES_SINGLE' });
    case 'ANY':
    default:
      return ok(input.requested);
  }
};
```

---

## 3. Placement, Access Types & Seating Hierarchy

ഒരു standardized taxonomy hierarchy-യിൽ map ചെയ്തിട്ടുള്ള physical & digital admission tickets-നെയാണ് Kulushi listings പ്രതിനിധീകരിക്കുന്നത്:

```
Vertical (e.g. Formula 1, Football)
  └── Series (e.g. FIA Formula One World Championship)
        └── Season (e.g. 2026 Season)
              └── Event (e.g. Abu Dhabi Grand Prix 2026)
                    └── Venue (e.g. Yas Marina Circuit)
                          └── Zone (e.g. North Grandstand)
                                └── Section (e.g. Premium North Section A)
                                      └── Row & Seat Range (e.g. Row 12, Seats 101-104)
```

### Access Types (`AccessType` Enum)
- `VIP`: Highest-tier paddock access, team garages, celebrity lounges, grid walks.
- `HOSPITALITY`: Dedicated luxury suites, all-inclusive gourmet dining, champagne bars, private viewing balconies.
- `GRANDSTAND`: Track/pitch line-of-sight ഉള്ള reserved assigned stadium seating.
- `GENERAL_ADMISSION`: Unreserved grounds admission, hill access, roaming festival zones.

### Admission Days
Storefront-ൽ കൃത്യമായ calendar presentation-ഉം countdown badges-ഉം ഉറപ്പാക്കുന്നതിന് tickets വ്യക്തമായ admission durations (`singleday`, `twoday`, `weekend`, `fourday`) ഉപയോഗിച്ച് tag ചെയ്തിരിക്കുന്നു.

---

## 4. Exclusive Event Tiers & Visual Grouping

ഒരേ grandstand-ലോ hospitality lounge-ലോ ഒരു event-ന് ഡസൻ കണക്കിന് listings ഉണ്ടാകുമ്പോൾ visual clutter ഒഴിവാക്കാൻ, storefront listings-നെ cohesive tiers ആയി group ചെയ്യുന്നു:
- **`exclusive-event-tiers.ts`**: Category, tier level, zone എന്നിവ അനുസരിച്ച് listings aggregate ചെയ്യുന്നു.
- **Area Selection Chips**: പ്രത്യേക track അല്ലെങ്കിൽ stadium sections (ഉദാ: "Starting Grid", "Pit Lane", "Turns 1-3") പ്രകാരം filter ചെയ്യാൻ users-നെ അനുവദിക്കുന്നു.
- **Tier Row Collapsing**: ആ tier-ന് ലഭ്യമായ ഏറ്റവും കുറഞ്ഞ price display ചെയ്യുന്നു; user interact ചെയ്യുമ്പോൾ individual rows, seat ranges, provider credentials എന്നിവ കാണിക്കാനായി expand ചെയ്യുന്നു.

---

## 5. Sales Windows & Service Window Closures

Fulfilment ഉറപ്പാക്കുന്നതിനായി configure ചെയ്തിട്ടുള്ള safety margins അടിസ്ഥാനമാക്കി listings automatic ആയി purchase-ന് ലഭ്യമല്ലാതാകുന്നു:

### Sales Window Closures (`evaluateSaleWindow`)
- **E-Tickets / PDFs:** Event gate തുറക്കുന്നതിന് 2 മുതൽ 4 മണിക്കൂർ മുമ്പ് sales അവസാനിക്കുന്നു.
- **Mobile Transfer Tickets:** Event ticketing app വഴി seller-ന് transfer execute ചെയ്യാനും buyer-ന് invite accept ചെയ്യാനും സാധിക്കുന്നതിനായി event ആരംഭിക്കുന്നതിന് 12 മുതൽ 24 മണിക്കൂർ മുമ്പ് sales അവസാനിക്കുന്നു.
- **Paper / Physical Tickets:** സുരക്ഷിതമായ courier delivery അനുവദിക്കുന്നതിനായി event ആരംഭിക്കുന്നതിന് 72 മുതൽ 96 മണിക്കൂർ മുമ്പ് sales അവസാനിക്കുന്നു.

### Service Window Closures (`evaluateServiceWindow`)
- **Chauffeur Services:** Service സമയത്തിന് 6 മണിക്കൂർ മുമ്പ് instant booking അവസാനിക്കുന്നു; On-request open ആയി തുടരും.
- **Yacht Charters:** Crew provisioning, port clearance, safety briefings എന്നിവയ്ക്കായി 24 മണിക്കൂർ മുമ്പുള്ള confirmation ആവശ്യമാണ്.

---

## 6. Inventory Reservations & Concurrency Protection

Checkout സമയത്ത് double-booking തടയുന്നതിന്:
1. ഒരു buyer "Proceed to Checkout" click ചെയ്യുമ്പോൾ, system `reserveInventory()` call ചെയ്യുന്നു.
2. **15 മിനിറ്റിന് ശേഷമുള്ള expiry timestamp** set ചെയ്തുകൊണ്ട് ഒരു താൽക്കാലിക `Reservation` record create ചെയ്യുന്നു.
3. Listing-ന്റെ `quantityAvailable` real-time-ൽ കുറയ്ക്കുന്നു.
4. Payment പൂർത്തിയായാൽ, reservation ഒരു permanent `OrderItem` ആയി മാറ്റപ്പെടുന്നു.
5. User checkout ഉപേക്ഷിക്കുകയോ 15-minute timer അവസാനിക്കുകയോ ചെയ്താൽ, BullMQ `expire-checkouts` job atomically quantity തിരികെ `quantityAvailable`-ലേക്ക് restore ചെയ്യുന്നു.

---

## 7. Commission Resolution & Net Proceeds Calculation

Order വിജയകരമായി പൂർത്തിയാകുമ്പോൾ seller-ന്റെ gross proceeds-ൽ നിന്ന് platform ഒരു commission കുറയ്ക്കുന്നു.

### Commission Resolution Hierarchy (`resolveCommission`)
1. **Listing Override:** ഒരു high-value listing-നായി negotiate ചെയ്ത പ്രത്യേക promotional commission.
2. **Series / Event Override:** Vertical-specific commission (ഉദാ: F1 Paddock Club vs local football).
3. **Broker Contract Rate:** Broker-ന്റെ profile-ൽ set ചെയ്ത rate (അവരുടെ annual volume tier-ൽ നിന്ന് ലഭിക്കുന്നത്).
4. **Platform Default:** `PlatformSettings`-ൽ configure ചെയ്ത global baseline (സാധാരണയായി 1,000 BPS = 10%).

### Net Proceeds Calculation (`packages/domain/src/commission/proceeds.ts`)
UAE VAT compliance (Model A) പ്രകാരം, **supply VAT ഒഴികെയുള്ള net supply price**-ലാണ് commission compute ചെയ്യുന്നത്:
$$\text{Commission Base} = \text{Gross Supply Price} - \text{Supply VAT}$$
$$\text{Commission Amount} = \text{Commission Base} \times \text{Commission Rate}$$
$$\text{Commission VAT} = \text{Commission Amount} \times 5\%$$
$$\text{Broker Net Proceeds} = \text{Gross Supply Price} - (\text{Commission Amount} + \text{Commission VAT})$$

---

## 8. Listing Text Limits & Constraints (`text-limits.ts`)

- `MAX_LISTING_DESCRIPTION_LENGTH = 3000`: Tickets-ലും bespoke services-ലുമുള്ള listing descriptions-ന് admin, broker portals എന്നിവയിൽ live character counter validation-ഓടുകൂടി 3,000 characters വരെ അനുവദിക്കുന്നു.
- `MAX_TITLE_LENGTH = 120`: Event, service listing headlines.
- `MAX_REFERENCE_LENGTH = 60`: Internal broker SKU, ticket reference numbers.
