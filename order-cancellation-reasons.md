# Order Cancellation Reason Tracking & Display

This document explains how Kulushi tracks, categorizes, and displays cancellation reasons across checkouts, orders, and supplier bookings (such as XS2Event).

---

## 1. Background & Problem

Previously, when a checkout or order was cancelled, admins only saw a generic `CANCELLED` status or a blank "Last problem" field. It was difficult to determine whether:
- A customer abandoned the checkout (left or closed the browser without attempting payment).
- A card payment attempt failed (e.g. card declined, insufficient funds, 3DS failure).
- The reservation timer expired while the customer was still on the page.
- The ticket supplier (e.g. XS2Event) rejected or could not confirm the booking.
- Staff or customer requested cancellation.

---

## 2. Cancellation Lifecycle & Reason Classification

When a checkout ends or an order is cancelled, the system evaluates the state of the checkout, the reservation, and any Stripe PaymentIntent.

### Reason Types (`OrderCancellationReasonType`)

| Reason Enum | Display Label | Condition / Cause |
|---|---|---|
| `CUSTOMER_ABANDONED` | Customer abandoned checkout | Customer left/closed the checkout page without any recorded card payment failure. |
| `PAYMENT_FAILED` | Payment failed: *[Decline message]* | Customer attempted payment and Stripe reported a decline (`last_payment_error`). |
| `PAYMENT_TIMED_OUT` | Payment timed out | The reservation hold expired before checkout was completed, with no card decline recorded. |
| `BANK_TRANSFER_TIMED_OUT` | Bank transfer timed out | Customer chose bank transfer, but funds were not received before the deadline. |
| `BANK_TRANSFER_CANCELLED` | Bank transfer cancelled | The bank transfer order was cancelled before payment was confirmed. |
| `SUPPLIER_CANCELLED` | Cancelled by ticket supplier | The ticket supplier (e.g. XS2Event) rejected the booking or returned an error during finalization. |
| `CUSTOMER_REQUESTED` | Cancelled at customer request | Order was cancelled upon the buyer's explicit request. |
| `STAFF_CANCELLED` | Cancelled by Kulushi staff | A Kulushi administrator cancelled the order manually in the admin portal. |
| `OTHER` | Other cancellation reason | Any other unclassified cancellation reason with custom notes. |

---

## 3. Stripe PaymentIntent Inspection

When an order is abandoned (`abandonCheckout`) or timed out (`expireCheckouts`):
1. The system calls `inspectAndCancelPaymentIntent(order.stripePaymentIntentId)`.
2. Stripe's `intent.last_payment_error` is inspected:
   - If present (e.g. `intent.last_payment_error.message`), the order is marked `PAYMENT_FAILED` with the exact message from Stripe (e.g. *"Your card has insufficient funds"*, *"Your card was declined"*).
   - If absent, it is marked as `CUSTOMER_ABANDONED` (if abandoned via presence) or `PAYMENT_TIMED_OUT` (if timed out via cron).

---

## 4. Admin UI Displays

Cancellation reasons are rendered consistently across admin views:

1. **Recent XS2Event Orders** (`/admin/suppliers/xs2event`):
   - **Order Column**: Displays the `StatusPill` with the cancellation reason displayed as secondary text.
   - **Last Problem Column**: Shows either the supplier error or the order cancellation reason, ensuring cancelled rows never show an empty cell.

2. **Checkouts** (`/admin/checkouts?state=ended`):
   - Displays the cancellation reason under the *"Tickets released"* state pill.

3. **Orders** (`/admin/orders`):
   - Displays the cancellation reason under the *"Cancelled"* status pill.

4. **Order Detail** (`/admin/orders/[id]`):
   - A prominent alert banner appears at the top of the order detail page detailing why the order was cancelled and when.
   - The Order Summary definition list and status stat tile include the reason and timestamp.
