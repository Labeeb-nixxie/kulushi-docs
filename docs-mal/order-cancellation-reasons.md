# Order Cancellation Reason Tracking & Display

Checkouts, orders, കൂടാതെ supplier bookings (ഉദാ: XS2Event) എന്നിവയിലുടനീളം cancellation reasons എങ്ങനെയാണ് Kulushi track ചെയ്യുകയും, categorize ചെയ്യുകയും, display ചെയ്യുകയും ചെയ്യുന്നതെന്ന് ഈ document വിശദീകരിക്കുന്നു.

---

## 1. Background & Problem

മുൻപ്, ഒരു checkout അല്ലെങ്കിൽ order cancel ചെയ്യുമ്പോൾ, admins-ന് വെറുമൊരു `CANCELLED` status അല്ലെങ്കിൽ ഒഴിഞ്ഞ "Last problem" field മാത്രമാണ് കാണാൻ കഴിഞ്ഞിരുന്നത്. ഇതിലൂടെ താഴെ പറയുന്നവ തിരിച്ചറിയാൻ പ്രയാസമായിരുന്നു:
- Customer checkout ഉപേക്ഷിച്ചു പോയതാണോ (payment-ന് ശ്രമിക്കാതെ browser leave ചെയ്യുകയോ close ചെയ്യുകയോ ചെയ്തത്).
- Card payment attempt fail ആയതാണോ (ഉദാ: card declined, insufficient funds, 3DS failure).
- Customer page-ൽ നിൽക്കുമ്പോൾ തന്നെ reservation timer expire ആയതാണോ.
- Ticket supplier (ഉദാ: XS2Event) booking reject ചെയ്യുകയോ confirm ചെയ്യാൻ കഴിയാതിരിക്കുകയോ ചെയ്തതാണോ.
- Staff അല്ലെങ്കിൽ customer cancellation request ചെയ്തതാണോ.

---

## 2. Cancellation Lifecycle & Reason Classification

ഒരു checkout അവസാനിക്കുമ്പോഴോ order cancel ചെയ്യുമ്പോഴോ, system checkout-ന്റെയും reservation-ന്റെയും ഏതെങ്കിലും Stripe PaymentIntent-ന്റെയും state പരിശോധിക്കുന്നു.

### Reason Types (`OrderCancellationReasonType`)

| Reason Enum | Display Label | Condition / Cause |
|---|---|---|
| `CUSTOMER_ABANDONED` | Customer abandoned checkout | Card payment failure ഒന്നും record ചെയ്യപ്പെടാതെ customer checkout page leave/close ചെയ്തു. |
| `PAYMENT_FAILED` | Payment failed: *[Decline message]* | Customer payment-ന് ശ്രമിക്കുകയും Stripe ഒരു decline (`last_payment_error`) report ചെയ്യുകയും ചെയ്തു. |
| `PAYMENT_TIMED_OUT` | Payment timed out | Card decline ഒന്നും record ചെയ്യപ്പെടാതെ തന്നെ, checkout complete ആകുന്നതിന് മുമ്പ് reservation hold expire ആയി. |
| `BANK_TRANSFER_TIMED_OUT` | Bank transfer timed out | Customer bank transfer തിരഞ്ഞെടുത്തു, പക്ഷേ deadline-ന് മുമ്പ് funds ലഭിച്ചില്ല. |
| `BANK_TRANSFER_CANCELLED` | Bank transfer cancelled | Payment confirm ചെയ്യുന്നതിന് മുമ്പ് bank transfer order cancel ചെയ്തു. |
| `SUPPLIER_CANCELLED` | Cancelled by ticket supplier | Ticket supplier (ഉദാ: XS2Event) booking reject ചെയ്യുകയോ finalization സമയത്ത് error return ചെയ്യുകയോ ചെയ്തു. |
| `CUSTOMER_REQUESTED` | Cancelled at customer request | Buyer-ന്റെ വ്യക്തമായ request പ്രകാരം order cancel ചെയ്തു. |
| `STAFF_CANCELLED` | Cancelled by Kulushi staff | Admin portal-ൽ ഒരു Kulushi administrator manual ആയി order cancel ചെയ്തു. |
| `OTHER` | Other cancellation reason | Custom notes ഉള്ള, തരംതിരിക്കാത്ത മറ്റേതെങ്കിലും cancellation reason. |

---

## 3. Stripe PaymentIntent Inspection

ഒരു order abandon ചെയ്യുമ്പോഴോ (`abandonCheckout`) time out ആകുമ്പോഴോ (`expireCheckouts`):
1. System `inspectAndCancelPaymentIntent(order.stripePaymentIntentId)` call ചെയ്യുന്നു.
2. Stripe-ന്റെ `intent.last_payment_error` പരിശോധിക്കുന്നു:
   - ഉണ്ടെങ്കിൽ (ഉദാ: `intent.last_payment_error.message`), Stripe-ൽ നിന്നുള്ള കൃത്യമായ message സഹിതം (ഉദാ: *"Your card has insufficient funds"*, *"Your card was declined"*) order `PAYMENT_FAILED` ആയി mark ചെയ്യുന്നു.
   - ഇല്ലെങ്കിൽ, അതിനെ `CUSTOMER_ABANDONED` (presence വഴി abandon ചെയ്തതാണെങ്കിൽ) അല്ലെങ്കിൽ `PAYMENT_TIMED_OUT` (cron വഴി time out ആയതാണെങ്കിൽ) ആയി mark ചെയ്യുന്നു.

---

## 4. Admin UI Displays

Cancellation reasons എല്ലാ admin views-ലും ഒരേപോലെ render ചെയ്യുന്നു:

1. **Recent XS2Event Orders** (`/admin/suppliers/xs2event`):
   - **Order Column**: `StatusPill`-നോടൊപ്പം secondary text ആയി cancellation reason display ചെയ്യുന്നു.
   - **Last Problem Column**: Supplier error അല്ലെങ്കിൽ order cancellation reason കാണിക്കുന്നു; cancelled rows ഒരിക്കലും empty cell കാണിക്കില്ല എന്ന് ഇത് ഉറപ്പാക്കുന്നു.

2. **Checkouts** (`/admin/checkouts?state=ended`):
   - *"Tickets released"* state pill-ന് താഴെ cancellation reason display ചെയ്യുന്നു.

3. **Orders** (`/admin/orders`):
   - *"Cancelled"* status pill-ന് താഴെ cancellation reason display ചെയ്യുന്നു.

4. **Order Detail** (`/admin/orders/[id]`):
   - Order എന്തുകൊണ്ട്, എപ്പോൾ cancel ചെയ്തു എന്ന് വിശദീകരിക്കുന്ന ഒരു പ്രധാന alert banner order detail page-ന്റെ മുകളിൽ കാണിക്കുന്നു.
   - Order Summary definition list-ലും status stat tile-ലും reason-ഉം timestamp-ഉം ഉൾപ്പെടുത്തിയിട്ടുണ്ട്.
