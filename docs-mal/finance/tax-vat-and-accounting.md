# UAE VAT (Model A), Ledger & Financial Accounting

> **Regulatory Jurisdiction:** Federal Tax Authority (FTA), United Arab Emirates  
> **Statutory Basis:** UAE Federal Decree-Law No. 8 of 2017 & Cabinet Decision No. 52 of 2017  
> **Compliance Baseline:** WE Accounting UAE VAT Treatment Report (Model A)  
> **Source Directory:** `packages/domain/src/tax/`, `packages/domain/src/ledger/`, `apps/api/src/tax/`  
> **Last Updated:** November 17, 2026

---

## 1. Regulatory Framework & Model A (Intermediary Treatment)

WE Accounting UAE VAT Treatment Report-ൽ validate ചെയ്തിട്ടുള്ള **Model A (Disclosed Intermediary)** പ്രകാരമാണ് Kulushi പ്രവർത്തിക്കുന്നത്:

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
1. **Principal Supply:** അടിസ്ഥാനപരമായ admission ticket അല്ലെങ്കിൽ service **Broker/Seller** നേരിട്ട് **Buyer**-ക്ക് നൽകുന്നതാണ്. Transaction സുഗമമാക്കുന്ന ഒരു intermediary ആയിട്ടാണ് Kulushi പ്രവർത്തിക്കുന്നത്.
2. **Platform Services:** Kulushi ഇരു കക്ഷികൾക്കും digital marketplace intermediation services നൽകുന്നു:
   - Buyer-ക്ക്: ഒരു platform booking/service fee.
   - Seller-ക്ക്: ഒരു marketplace commission fee.
3. **Invoicing Separation:**
   - **Customer Tax Invoice:** Kulushi-യുടെ Buyer Service Fee-ക്കും applicable VAT-നും മാത്രമായി Kulushi buyer-ക്ക് ഒരു ഔദ്യോഗിക tax invoice issue ചെയ്യുന്നു.
   - **Broker Commission Tax Invoice:** സമ്മതിച്ച commission-നും applicable VAT-നും വേണ്ടി Kulushi broker-ക്ക് ഒരു ഔദ്യോഗിക tax invoice issue ചെയ്യുന്നു.
   - **Settlement Statement:** Gross supply price, tax treatments, net remittance എന്നിവ വിശദമാക്കുന്ന ഒരു transaction resale confirmation Kulushi issue ചെയ്യുന്നു.

---

## 2. UAE VAT Tax Treatment Matrix

Domain engine (`packages/domain/src/tax/vat.ts`) ഓരോ line item-ഉം place of supply rules അനുസരിച്ച് evaluate ചെയ്യുന്നു:

| Category & Scenario | Place of Supply | VAT Treatment | Rate | Tax Invoice Presentation |
|---|---|---|---|---|
| **Domestic UAE Event** (ഉദാ: Abu Dhabi GP, Dubai Concert) | United Arab Emirates | `STANDARD` | 5% | Kulushi TRN (15 digits) സഹിതം 5% UAE VAT print ചെയ്യുന്നു. |
| **International Overseas Event** (ഉദാ: Monaco GP, Wimbledon) | Outside the UAE | `OUTSIDE_SCOPE` | 0% | *"Outside the scope of UAE VAT per Article 27/29"* എന്ന് വ്യക്തമായി print ചെയ്യുന്നു. |
| **UAE Passenger Transport: Point-to-Point** (ഉദാ: DXB to Abu Dhabi Hotel) | United Arab Emirates | `EXEMPT` | 0% | Executive Regulations Art 45 പ്രകാരം local passenger transport exempt ആണ്. |
| **UAE Passenger Transport: Cross-Border** (ഉദാ: Dubai to Muscat / Bahrain) | Cross-Border | `ZERO_RATED` | 0% | Decree-Law Art 31 പ്രകാരം international passenger transport zero-rated ആണ്. |
| **Private Hire, Chauffeur Hourly & Tours** | United Arab Emirates | `STANDARD` | 5% | Standard 5% VAT ബാധകമാണ്. |

### TRN Verification & Seller Registration Safeguards
- സാധുവായ ഒരു UAE Tax Registration Number (TRN)-ൽ `100`-ൽ തുടങ്ങുന്ന **കൃത്യം 15 digits** ഉണ്ടായിരിക്കണം.
- **Overseas Sellers:** UAE TRN ഇല്ലാത്ത ഒരു overseas seller-ന് taxable UAE event list ചെയ്യാൻ കഴിയില്ല. Seller verified ആയ UAE TRN നൽകുകയോ അല്ലെങ്കിൽ supply non-taxable / exempt ആയിരിക്കുകയോ ചെയ്താലല്ലാതെ system listing creation block (`VAT_REGISTRATION` error) ചെയ്യുന്നു.
- **Overseas Sellers with No-Establishment Declaration:** ഒരു overseas seller തങ്ങൾക്ക് UAE-യിൽ fixed establishment ഇല്ലെന്ന verified declaration നൽകിയാൽ, commission zero-rated ആണ്; എന്നാൽ Kulushi അവർക്ക് വേണ്ടി contract conclude ചെയ്തിട്ടുണ്ടെങ്കിൽ (`ServiceQuote.confirmedByKulushi`), Decree-Law Art 33 പ്രകാരം 5% standard VAT ബാധകമാകും.

### Commission Base Calculation (`commissionBaseOf`)
UAE FTA audit requirements പൂർണ്ണമായും പാലിക്കുന്നുവെന്ന് ഉറപ്പാക്കാൻ, **അടിസ്ഥാന VAT ഒഴികെയുള്ള net supply price**-ലാണ് commission കൃത്യമായി calculate ചെയ്യുന്നത്:
$$\text{Supply Base} = \frac{\text{Gross Price}}{1 + \text{Supply VAT Rate}}$$
$$\text{Commission Base} = \text{Supply Base}$$
$$\text{Commission Amount} = \text{Commission Base} \times \text{Commission Rate}$$

---

## 3. Internal Double-Entry General Ledger

Kulushi ഒരു autonomous, double-entry general ledger (`packages/domain/src/ledger/journals.ts`, `apps/api/src/ledger/`) പ്രവർത്തിപ്പിക്കുന്നു. ഓരോ financial state മാറ്റവും balanced ആയ debit, credit entries generate ചെയ്യുന്നു.

### Chart of Accounts

| Account Code | Account Name | Type | Description |
|---|---|---|---|
| `1010` | `PLATFORM_CASH` | ASSET | UAE-യിലെ corporate bank account balance. |
| `1020` | `STRIPE_CLEARING` | ASSET | Bank payout-ന് മുമ്പ് Stripe transit-ൽ hold ചെയ്തിട്ടുള്ള funds. |
| `2010` | `BROKER_PAYABLE` | LIABILITY | Fulfil ചെയ്ത orders-നായി brokers-ന് നൽകാനുള്ള net funds. |
| `2020` | `DISPUTE_SUSPENSE` | LIABILITY | Active customer disputes സമയത്ത് freeze ചെയ്ത funds. |
| `2030` | `VAT_OUTPUT_COMMISSION` | LIABILITY | Broker commission fees-ൽ നിന്ന് പിരിച്ചെടുത്ത, FTA-യ്ക്ക് നൽകാനുള്ള 5% VAT. |
| `2040` | `VAT_OUTPUT_BUYER_FEE` | LIABILITY | Buyer service fees-ൽ നിന്ന് പിരിച്ചെടുത്ത, FTA-യ്ക്ക് നൽകാനുള്ള 5% VAT. |
| `4010` | `REVENUE_COMMISSION` | REVENUE | Sellers-ൽ നിന്ന് ലഭിച്ച net platform commission. |
| `4020` | `REVENUE_BUYER_FEE` | REVENUE | Buyers-ൽ നിന്ന് ലഭിച്ച net platform service fees. |
| `4030` | `REVENUE_FX_SPREAD` | REVENUE | Multi-currency conversions-ൽ നിന്ന് ലഭിച്ച margin spread. |

### Journal Entry Examples

#### 1. On Order Payment (ഉദാ: 10% Commission + 5% Fee ഉള്ള AED 10,000 Order)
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

Zoho Books-മായി financial operations synchronize ചെയ്യുന്നതിന് BullMQ `zoho-sync` worker തുടർച്ചയായി transactional `IntegrationEvent` table drain ചെയ്യുന്നു:
1. **Contacts:** Buyers-നെ Zoho Customers ആയും, Brokers-നെ Zoho Vendors ആയും map ചെയ്യുന്നു.
2. **Invoices:** Buyer service fees-നായി customer tax invoices generate ചെയ്യുന്നു.
3. **Bills:** Broker commission tax bills generate ചെയ്യുന്നു.
4. **Credit Notes:** Approve ചെയ്ത refunds-ൽ, യഥാർത്ഥ tax invoice number reference ചെയ്തുകൊണ്ട് automatic ആയി credit notes create ചെയ്യുന്നു.
