# Seller & Broker Portal (`/sell`)

> **Package:** `@kulushi/web`  
> **Route Directory:** `apps/web/app/sell/`  
> **Target Audience:** Verified Event Ticket Brokers, Luxury Concierge Partners, and Experience Operators  
> **Last Updated:** November 17, 2026

---

## 1. Broker Onboarding & KYC Compliance Pipeline

Ticket authenticity ഉറപ്പാക്കാനും തട്ടിപ്പുകളിൽ നിന്നോ non-delivery-യിൽ നിന്നോ buyers-നെ സംരക്ഷിക്കാനും Kulushi institutional-grade compliance standards കർശനമായി നടപ്പിലാക്കുന്നു:

```
┌────────────────────────┐
│  1. Registration Form  │  Company Trading Name, Jurisdiction, VAT/TRN Details
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│  2. KYC Verification   │  Upload Trade License, Signatory Passport, Bank IBAN Letter
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│  3. Legal Agreement    │  Automated Digital Contract Signing via Zoho Sign
└───────────┬────────────┘
            │
┌───────────▼────────────┐
│  4. Admin Approval     │  Staff Vets Documents -> Flips Profile to 'ACTIVE'
└────────────────────────┘
```

### Onboarding Steps
1. **Initial Registration (`/become-a-provider`):** Broker അവരുടെ corporate identity, primary contact information, bank account currency, tax residency എന്നിവ submit ചെയ്യുന്നു.
2. **KYC Document Vault (`/sell/verification`):**  
   - Commercial Trade License / Certificate of Incorporation.
   - Bank Account Verification Letter (trading company name-മായി match ചെയ്യണം).
   - Authorized Signatory Passport / Emirates ID.
3. **Automated Contract Execution:** **Zoho Sign** വഴി system Kulushi Marketplace Agreement അയക്കുന്നു. Digitally execute ചെയ്തു കഴിഞ്ഞാൽ, signed PDF cryptographically archive ചെയ്യുന്നു.
4. **Staff Approval Gate:** `/admin/brokers`-ൽ staff compliance verification നടത്തുന്നു. `ACTIVE` ആയ, approve ചെയ്യപ്പെട്ട ഒരു broker profile-ന് മാത്രമേ tickets list ചെയ്യാൻ സാധിക്കൂ.

---

## 2. Inventory & Listing Management (`/sell/listings`)

Professional ticketing desks-ന് ഉയർന്ന കാര്യക്ഷമതയുള്ള inventory controls ആണ് broker listings portal നൽകുന്നത്:

### Single Listing Creation & Editing
- **Placement Attributes:** Event selection, venue zone, section name, row, seat range.
- **Selling Rules:** Split type (`ANY`, `PAIRS`, `AVOID_ONE`, `NONE`), unit price, selling currency (AED, USD, EUR, GBP), quantity.
- **Luxury Descriptions:** Live character counter validation-ഓടുകൂടിയ **3,000 characters** വരെ support ചെയ്യുന്ന വിശദമായ text field. Hospitality perks (gourmet catering, pit walks, parking passes) വിവരിക്കാൻ ഇത് വളരെ അനുയോജ്യമാണ്.
- **Delivery Configuration:** Delivery mechanism select ചെയ്യുന്നു:
  - Mobile App Transfer (target app selection സഹിതം, ഉദാ: F1 Tickets, UEFA Mobile).
  - Electronic PDF Upload.
  - Physical Courier Delivery.

### Browser-Side Filter Engine (`apps/web/src/broker/listing-filters.ts`)
നൂറുകണക്കിന് ticket rows manage ചെയ്യുന്ന brokers-ന് page reloads ഇല്ലാതെ തന്നെ dynamically filter ചെയ്യാൻ സാധിക്കും:
- Status (`ACTIVE`, `PENDING_REVIEW`, `PAUSED`, `SOLD_OUT`), sport, venue, event dates, stock remaining, price ranges എന്നിവ പ്രകാരം filter ചെയ്യാം.
- Filter state URL query string-ൽ സൂക്ഷിക്കുന്നതിനാൽ browser history-യും shareable views-ഉം support ചെയ്യുന്നു.

---

## 3. Spreadsheet Bulk Import Wizard (`/sell/listings/import`)

Enterprise inventory feeds manage ചെയ്യുന്ന high-volume ticket brokers-നായി Kulushi ഒരു intelligent spreadsheet import engine നൽകുന്നു:

### Supported Formats
- **Microsoft Excel (`.xlsx`):** Interactive dropdown menus, reference tabs (active Events, Venues, Category mappings, Guide) എന്നിവ ഉൾക്കൊള്ളുന്ന pre-formatted template.
- **Comma-Separated Values (`.csv`):** Header-ഉം comment `#` hint rows-ഉം ഉള്ള lightweight format.

### Intelligent Ingestion Rules (`packages/domain/src/listings/import-rules.ts`)
1. **Audience-Tagged Field Validation:** Staff-ന് മാത്രമായി മാറ്റിവെച്ചിട്ടുള്ള columns (ഉദാ: custom broker attribution, internal markups) ഒരു broker upload ചെയ്യുമ്പോൾ സുരക്ഷിതമായി ignore ചെയ്യപ്പെടുന്നു.
2. **Safe Re-upload Behavior:** നിലവിലുള്ള ഒരു inventory sheet വീണ്ടും upload ചെയ്യുമ്പോൾ, **blank cells നിലവിലുള്ള values-നെ `null` ആക്കി overwrite ചെയ്യാതെ സംരക്ഷിക്കുന്നു**.
3. **Dry-Run Preview (`previewListingImport`):** Data commit ചെയ്യുന്നതിന് മുമ്പ് തന്നെ engine മുഴുവൻ sheet-ഉം memory-യിൽ validate ചെയ്യുകയും row-by-row syntax errors, invalid split types, അല്ലെങ്കിൽ unrecognized section names എന്നിവ highlight ചെയ്യുകയും ചെയ്യുന്നു.
4. **Batch Commit (`commitListingImport`):** Valid ആയ rows ഒരു atomic database transaction-നുള്ളിൽ create അല്ലെങ്കിൽ update ചെയ്യുന്നു. മാറ്റങ്ങളൊന്നുമില്ലാത്ത rows `UNCHANGED` എന്ന് mark ചെയ്യപ്പെടുന്നു.

---

## 4. Order Fulfilment & Delivery Workflow (`/sell/fulfilments`)

ഒരു order pay ചെയ്തു കഴിഞ്ഞാൽ, വ്യക്തമായ SLA deadlines സഹിതം broker-ന് ഉടനടി notification-ഉം email-ഉം ലഭിക്കുന്നു:

```mermaid
sequenceDiagram
    participant Order as Order Notification
    actor Broker as Seller / Broker
    participant Portal as Broker Portal (/sell/fulfilments)
    participant Buyer as Customer / Buyer

    Order->>Broker: Order PAID Notification (SLA Countdown Active)
    Broker->>Portal: Opens Fulfilment Item
    
    alt Mobile App Transfer
        Portal->>Broker: Displays Decrypted Buyer App Email & Name
        Broker->>Broker: Executes Transfer in Official Event App (e.g. F1 Tickets)
        Broker->>Portal: Enters External Reference & clicks "Mark as Transferred"
        Portal->>Buyer: Sends TICKET_TRANSFERRED Email with Acceptance Guide
    else PDF E-Ticket Upload
        Broker->>Portal: Drags & Drops PDF Ticket File
        Portal->>Portal: Validates PDF & SHA-256 Checksum
        Portal->>Buyer: Ticket Ready for Download in Customer Dashboard
    end

    Note over Portal,Buyer: 48-Hour Buyer Review SLA Begins
    Buyer->>Portal: Confirms Tickets (OR Auto-Confirms after 48h)
    Portal->>Broker: Order COMPLETED -> Funds Moved to 'Available Payout'
```

---

## 5. Financial Dashboard & Payout Tracking (`/sell/payouts`)

Broker financial dashboard earnings-ലേക്കും cash flow-ലേക്കും വ്യക്തവും real-time ആയതുമായ visibility നൽകുന്നു:

### Balance Breakdown
1. **Available for Payout:** Buyer വിജയകരമായി confirm ചെയ്തതോ auto-confirm ആയതോ ആയ orders-ൽ നിന്നുള്ള net funds.
2. **Pending Fulfilment:** Delivery കാത്തിരിക്കുന്ന active fulfilment pipelines-ൽ lock ചെയ്തിട്ടുള്ള gross revenue.
3. **Held in Dispute:** ഒരു open customer enquiry അല്ലെങ്കിൽ dispute കാരണം താൽക്കാലികമായി freeze ചെയ്ത funds.

### Payout Execution & Statements
- Broker-ന്റെ verified IBAN account-ലേക്ക് direct corporate bank wire വഴിയാണ് payouts disburse ചെയ്യുന്നത്.
- പൂർത്തിയായ ഓരോ payout-ലും ഇവ ഉൾപ്പെടുന്നു:
  - Banking payment reference code.
  - Value date, clearing currency.
  - Gross ticket price, കുറച്ച platform commission, applicable VAT, net transferred amount എന്നിവ വിശദമാക്കുന്ന line-by-line itemized breakdown.
  - International tax accounting standards പാലിക്കുന്ന downloadable settlement statement PDF.
