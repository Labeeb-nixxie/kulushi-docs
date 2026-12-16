# UAE VAT (Model A), Ledger & Financial Accounting

> **Regulatory Jurisdiction:** Federal Tax Authority (FTA), United Arab Emirates  
> **Statutory Basis:** UAE Federal Decree-Law No. 8 of 2017 & Cabinet Decision No. 52 of 2017  
> **Compliance Baseline:** WE Accounting UAE VAT Treatment Report (Model A)  
> **Source Directory:** `packages/domain/src/tax/`, `packages/domain/src/ledger/`, `apps/api/src/tax/`  
> **Last Updated:** November 17, 2026

---

## 1. Regulatory Framework & Model A (Intermediary Treatment)

Kulushi operates under **Model A (Disclosed Intermediary)** as validated in the WE Accounting UAE VAT Treatment Report:

```
┌────────────────────────────────────────────────────────┐
│                        BUYER                           │
└───────────────┬────────────────────────▲───────────────┘
  Pays Total    │                        │ Receives Service
  Purchase Price│                        │ Fee Invoice (5% VAT)
                ▼                        │
┌────────────────────────────────────────┴───────────────┐
│              KULUSHI PLATFORM (Agent)                  │
└───────────────┬────────────────────────▲───────────────┘
  Remits Net    │                        │ Invoices Commission
  Proceeds      │                        │ Fee (+ 5% VAT)
                ▼                        │
┌────────────────────────────────────────┴───────────────┐
│                    SELLER / BROKER                     │
└────────────────────────────────────────────────────────┘
```

### Commercial & Legal Invariants of Model A
1. **Principal Supply:** The underlying admission ticket or service is supplied directly by the **Broker/Seller** to the **Buyer**. Kulushi acts as an intermediary facilitating the transaction.
2. **Platform Services:** Kulushi provides digital marketplace intermediation services to both parties:
   - To the Buyer: A platform booking/service fee.
   - To the Seller: A marketplace commission fee.
3. **Invoicing Separation:**
   - **Customer Tax Invoice:** Kulushi issues an official tax invoice to the buyer solely for Kulushi's Buyer Service Fee and applicable VAT.
   - **Broker Commission Tax Invoice:** Kulushi issues an official tax invoice to the broker for the agreed commission and applicable VAT.
   - **Settlement Statement:** Kulushi issues a transaction resale confirmation detailing the gross supply price, tax treatments, and net remittance.

---

## 2. UAE VAT Tax Treatment Matrix

The domain engine (`packages/domain/src/tax/vat.ts`) evaluates every line item against place of supply rules:

| Category & Scenario | Place of Supply | VAT Treatment | Rate | Tax Invoice Presentation |
|---|---|---|---|---|
| **Domestic UAE Event** (e.g., Abu Dhabi GP, Dubai Concert) | United Arab Emirates | `STANDARD` | 5% | 5% UAE VAT printed with Kulushi TRN (15 digits). |
| **International Overseas Event** (e.g., Monaco GP, Wimbledon) | Outside the UAE | `OUTSIDE_SCOPE` | 0% | Explicitly printed as *"Outside the scope of UAE VAT per Article 27/29"*. |
| **UAE Passenger Transport: Point-to-Point** (e.g., DXB to Abu Dhabi Hotel) | United Arab Emirates | `EXEMPT` | 0% | Local passenger transport exempt under Executive Regulations Art 45. |
| **UAE Passenger Transport: Cross-Border** (e.g., Dubai to Muscat / Bahrain) | Cross-Border | `ZERO_RATED` | 0% | International passenger transport zero-rated under Decree-Law Art 31. |
| **Private Hire, Chauffeur Hourly & Tours** | United Arab Emirates | `STANDARD` | 5% | Standard 5% VAT applies. |

### TRN Verification & Seller Registration Safeguards
- A valid UAE Tax Registration Number (TRN) must consist of **exactly 15 digits** starting with `100`.
- **Overseas Sellers:** An overseas seller without a UAE TRN cannot list a taxable UAE event. The system blocks listing creation (`VAT_REGISTRATION` error) unless the seller provides a verified UAE TRN or the supply is non-taxable / exempt.
- **Overseas Sellers with No-Establishment Declaration:** If an overseas seller provides a verified declaration that they have no fixed establishment in the UAE, commission is zero-rated, unless Kulushi concluded the contract on their behalf (`ServiceQuote.confirmedByKulushi`), which triggers 5% standard VAT per Decree-Law Art 33.

### Commission Base Calculation (`commissionBaseOf`)
To ensure full compliance with UAE FTA audit requirements, commission is calculated strictly on the **net supply price excluding the underlying VAT**:
$$\text{Supply Base} = \frac{\text{Gross Price}}{1 + \text{Supply VAT Rate}}$$
$$\text{Commission Base} = \text{Supply Base}$$
$$\text{Commission Amount} = \text{Commission Base} \times \text{Commission Rate}$$

---

## 3. Internal Double-Entry General Ledger

Kulushi operates an autonomous, double-entry general ledger (`packages/domain/src/ledger/journals.ts` and `apps/api/src/ledger/`). Every financial state change generates balanced debit and credit entries.

### Chart of Accounts

| Account Code | Account Name | Type | Description |
|---|---|---|---|
| `1010` | `PLATFORM_CASH` | ASSET | Corporate bank account balance in UAE. |
| `1020` | `STRIPE_CLEARING` | ASSET | Funds held in transit by Stripe before bank payout. |
| `2010` | `BROKER_PAYABLE` | LIABILITY | Net funds owed to brokers for fulfilled orders. |
| `2020` | `DISPUTE_SUSPENSE` | LIABILITY | Funds frozen during active customer disputes. |
| `2030` | `VAT_OUTPUT_COMMISSION` | LIABILITY | 5% VAT collected on broker commission fees, owed to FTA. |
| `2040` | `VAT_OUTPUT_BUYER_FEE` | LIABILITY | 5% VAT collected on buyer service fees, owed to FTA. |
| `4010` | `REVENUE_COMMISSION` | REVENUE | Net platform commission earned from sellers. |
| `4020` | `REVENUE_BUYER_FEE` | REVENUE | Net platform service fees earned from buyers. |
| `4030` | `REVENUE_FX_SPREAD` | REVENUE | Margin spread earned on multi-currency conversions. |

### Journal Entry Examples

#### 1. On Order Payment (e.g., AED 10,000 Order with 10% Commission + 5% Fee)
```
Debit:   STRIPE_CLEARING          AED 10,500.00
Credit:  BROKER_PAYABLE           AED  8,950.00
Credit:  REVENUE_COMMISSION       AED  1,000.00
Credit:  VAT_OUTPUT_COMMISSION    AED     50.00
Credit:  REVENUE_BUYER_FEE        AED    476.19
Credit:  VAT_OUTPUT_BUYER_FEE     AED     23.81
(Total Debits = AED 10,500.00 | Total Credits = AED 10,500.00)
```

#### 2. On Broker Payout Release via Bank Wire
```
Debit:   BROKER_PAYABLE           AED  8,950.00
Credit:  PLATFORM_CASH            AED  8,950.00
(Total Debits = AED 8,950.00 | Total Credits = AED 8,950.00)
```

#### 3. On Customer Dispute Freeze
```
Debit:   BROKER_PAYABLE           AED  8,950.00
Credit:  DISPUTE_SUSPENSE         AED  8,950.00
```

---

## 4. Zoho Books Integration

The BullMQ `zoho-sync` worker continuously drains the transactional `IntegrationEvent` table to synchronize financial operations with Zoho Books:
1. **Contacts:** Buyers are mapped to Zoho Customers; Brokers are mapped to Zoho Vendors.
2. **Invoices:** Generates customer tax invoices for buyer service fees.
3. **Bills:** Generates broker commission tax bills.
4. **Credit Notes:** Automatically creates credit notes on approved refunds, referencing the original tax invoice number.
