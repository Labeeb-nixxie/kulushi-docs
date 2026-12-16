# Core Business Domain & Invariants

> **Package:** `@kulushi/domain`  
> **Source Directory:** `packages/domain/src/`  
> **Test Coverage:** 100% (47 test files, 615+ unit tests)  
> **Last Updated:** November 17, 2026

---

## 1. Domain Design Philosophy

The `@kulushi/domain` package is the architectural anchor of the entire platform. It encapsulates all critical business rules, financial invariants, mathematical formulas, and state validation algorithms.

### Key Guiding Invariants
1. **Zero External Runtime Dependencies:** The package does not import Prisma, Next.js, Express, Redis, or any network client. It is 100% pure TypeScript.
2. **Deterministic & Side-Effect Free:** Functions take immutable inputs and return either values or structured `Result<T, E>` types (`ok(value)` or `err(error)`).
3. **Integer Minor-Unit Currency Math:** Floats are strictly prohibited for money calculations. Every currency value is an integer count of minor units (fils, cents, pence).

---

## 2. Ticket Split Logic & Allocation Invariants

Secondary ticket markets face a notorious problem: "orphan tickets" (e.g., a buyer purchasing 3 tickets from a listing of 4 leaves 1 single ticket, which is statistically 80% harder to sell). Kulushi enforces strict split rules in `packages/domain/src/split/validate.ts`:

### Split Types (`SplitType` Enum)

| Split Type | Rule Definition | Allowed Purchase Examples (from stock of 4) | Forbidden Examples |
|---|---|---|---|
| `ANY` | Buyer can purchase any quantity from 1 up to the total available stock. | 1, 2, 3, 4 | > 4 |
| `PAIRS` | Buyer must purchase in even multiples of 2. | 2, 4 | 1, 3 |
| `AVOID_ONE` | Buyer cannot make a purchase that leaves exactly 1 ticket remaining in inventory. | 2, 4 (leaving 2 or 0) | 3 (leaves 1 orphan) |
| `NONE` | Buyer must purchase the entire remaining quantity all at once. | 4 | 1, 2, 3 |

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

Kulushi listings represent both physical and digital admission tickets mapped across a standardized taxonomy hierarchy:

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
- `VIP`: Highest-tier paddock access, team garages, celebrity lounges, and grid walks.
- `HOSPITALITY`: Dedicated luxury suites, all-inclusive gourmet dining, champagne bars, and private viewing balconies.
- `GRANDSTAND`: Reserved assigned stadium seating with track/pitch line-of-sight.
- `GENERAL_ADMISSION`: Unreserved grounds admission, hill access, and roaming festival zones.

### Admission Days
Tickets are tagged with explicit admission durations (`singleday`, `twoday`, `weekend`, `fourday`), ensuring accurate calendar presentation and countdown badges on the storefront.

---

## 4. Exclusive Event Tiers & Visual Grouping

To prevent visual clutter when an event has dozens of listings in the same grandstand or hospitality lounge, the storefront groups listings into cohesive tiers:
- **`exclusive-event-tiers.ts`**: Aggregates listings by category, tier level, and zone.
- **Area Selection Chips**: Allows users to filter by specific track or stadium sections (e.g., "Starting Grid", "Pit Lane", "Turns 1-3").
- **Tier Row Collapsing**: Displays the lowest available price for that tier, expanding on user interaction to show individual rows, seat ranges, and provider credentials.

---

## 5. Sales Windows & Service Window Closures

Listings automatically become unavailable for purchase based on safety margins configured to guarantee fulfilment:

### Sales Window Closures (`evaluateSaleWindow`)
- **E-Tickets / PDFs:** Sales close 2 to 4 hours before event gate opening.
- **Mobile Transfer Tickets:** Sales close 12 to 24 hours prior to event start to allow the seller to execute the transfer via the event ticketing app and the buyer to accept the invite.
- **Paper / Physical Tickets:** Sales close 72 to 96 hours before event start to allow secure courier delivery.

### Service Window Closures (`evaluateServiceWindow`)
- **Chauffeur Services:** Instant booking closes 6 hours before service time; On-request remains open.
- **Yacht Charters:** Requires 24-hour advance confirmation for crew provisioning, port clearance, and safety briefings.

---

## 6. Inventory Reservations & Concurrency Protection

To prevent double-booking during checkout:
1. When a buyer clicks "Proceed to Checkout", the system calls `reserveInventory()`.
2. A temporary `Reservation` record is created with an **expiry timestamp set to 15 minutes** in the future.
3. The listing's `quantityAvailable` is decremented in real-time.
4. If payment completes, the reservation is converted to a permanent `OrderItem`.
5. If the user abandons checkout or the 15-minute timer elapses, the BullMQ `expire-checkouts` job atomically restores the quantity back to `quantityAvailable`.

---

## 7. Commission Resolution & Net Proceeds Calculation

The platform deducts a commission from the seller's gross proceeds upon successful order completion.

### Commission Resolution Hierarchy (`resolveCommission`)
1. **Listing Override:** Specific promotional commission negotiated for a high-value listing.
2. **Series / Event Override:** Vertical-specific commission (e.g., F1 Paddock Club vs local football).
3. **Broker Contract Rate:** Rate set in the broker's profile (derived from their annual volume tier).
4. **Platform Default:** Global baseline configured in `PlatformSettings` (typically 1,000 BPS = 10%).

### Net Proceeds Calculation (`packages/domain/src/commission/proceeds.ts`)
Under UAE VAT compliance (Model A), the commission is computed on the **net supply price excluding supply VAT**:
$$\text{Commission Base} = \text{Gross Supply Price} - \text{Supply VAT}$$
$$\text{Commission Amount} = \text{Commission Base} \times \text{Commission Rate}$$
$$\text{Commission VAT} = \text{Commission Amount} \times 5\%$$
$$\text{Broker Net Proceeds} = \text{Gross Supply Price} - (\text{Commission Amount} + \text{Commission VAT})$$

---

## 8. Listing Text Limits & Constraints (`text-limits.ts`)

- `MAX_LISTING_DESCRIPTION_LENGTH = 3000`: Listing descriptions on tickets and bespoke services allow up to 3,000 characters with live character counter validation in the admin and broker portals.
- `MAX_TITLE_LENGTH = 120`: Event and service listing headlines.
- `MAX_REFERENCE_LENGTH = 60`: Internal broker SKU and ticket reference numbers.
