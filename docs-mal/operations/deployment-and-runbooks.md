# Infrastructure, DevOps & Incident Runbooks

> **Deployment Target:** Google Cloud Platform (GCP) & Docker Compose  
> **Source Directory:** `infra/`, `RUNBOOKS.md`  
> **Last Updated:** November 17, 2026

---

## 1. Infrastructure Topology & Cloud Architecture

Low-latency access-ഉം കർശനമായ local data residency compliance-ഉം ഉറപ്പാക്കിക്കൊണ്ട് Middle East / UAE region (`me-central1`)-ൽ Google Cloud Platform (GCP)-ലാണ് Kulushi deploy ചെയ്തിരിക്കുന്നത്:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Google Cloud Platform (GCP)                     │
│                                                                        │
│   Cloud DNS / Cloud CDN ──> Cloud Load Balancing (SSL Termination)     │
│                                      │                                 │
│                ┌─────────────────────┴─────────────────────┐           │
│                ▼                                           ▼           │
│     ┌──────────────────────┐                   ┌─────────────────────┐ │
│     │ Cloud Run Service    │                   │ Cloud Run Service   │ │
│     │ Frontend Web App     │                   │ Backend CMS & API   │ │
│     │ (@kulushi/web)       │                   │ (@kulushi/api)      │ │
│     └──────────┬───────────┘                   └──────────┬──────────┘ │
│                │                                          │            │
│                └─────────────────────┬────────────────────┘            │
│                                      ▼ (Serverless VPC Connector)      │
│                ┌───────────────────────────────────────────┐           │
│                │ Cloud SQL (MySQL 8.0 Enterprise HA)       │           │
│                │ Cloud Memorystore (Redis 7.0 In-Memory)   │           │
│                │ Cloud Storage (Private & Public Buckets)  │           │
│                └───────────────────────────────────────────┘           │
└────────────────────────────────────────────────────────────────────────┘
```

### Local Development Stack (`infra/docker-compose.yml`)
Offline local development-നായി, cloud infrastructure-ന്റെ കൃത്യമായ mirrors Docker Compose provision ചെയ്യുന്നു:
- **MySQL 8.0:** Port `3307`-ലേക്ക് map ചെയ്തിരിക്കുന്നു.
- **Redis 7.0:** Port `6380`-ലേക്ക് map ചെയ്തിരിക്കുന്നു.
- **Mailpit:** Port `1025` (SMTP), `8025` (Web UI) എന്നിവയിൽ local SMTP server-ഉം web inbox-ഉം.

---

## 2. CI/CD & Deployment Pipeline

**Cloud Build**, GitHub Actions എന്നിവ വഴിയാണ് deployments automate ചെയ്തിരിക്കുന്നത്:
1. **Pull Request Validation:**
   - എല്ലാ workspaces-ലും Typecheck: `pnpm typecheck`
   - കർശനമായ ESLint checks: `pnpm lint`
   - Vitest automated test suites: `pnpm test` (domain, fx, config, web, api)
   - Production bundle build: `turbo run build`
2. **Release Deployment:**
   - `main`-ലേക്കുള്ള merges `infra/gcp/cloudbuild.yaml` trigger ചെയ്യുന്നു.
   - Multi-stage Docker containers build ചെയ്ത് Google Artifact Registry-യിലേക്ക് push ചെയ്യുന്നു.
   - `prisma migrate deploy` വഴി database migrations automatic ആയി apply ആകുന്നു.
   - Zero-downtime rolling traffic switches-ഓടുകൂടി Cloud Run revisions deploy ചെയ്യുന്നു.

---

## 3. Database Backups & Restore Procedures

### Automated Daily Dumps (`infra/backup.sh`)
```bash
# Automated cron script dumps MySQL to compressed, timestamped files
mysqldump --single-transaction --quick --routines --triggers \
  -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" | gzip > "backup_$(date +%Y%m%d_%H%M%S).sql.gz"
```

### Restore Drills
- Live traffic-നെ ബാധിക്കാതെ schema-യും data integrity-യും verify ചെയ്യുന്നതിന് backups ഇടയ്ക്കിടെ isolated scratch databases-ലേക്ക് restore ചെയ്യുന്നു.

---

## 4. Emergency Operational Runbooks

On-call engineering team-നുള്ള step-by-step procedures താഴെ പറയുന്ന runbooks നൽകുന്നു:

---

### Runbook 1: Broker Payout Due (Manual Bank Transfer)

**Symptom:** `releaseAt` കഴിഞ്ഞിട്ടും payout status `SCHEDULED` ആണ്; payment ലഭിച്ചില്ല എന്ന് broker report ചെയ്യുന്നു.

1. **Locate Payout:** `/admin/payouts`-ലേക്ക് പോയി record ID കണ്ടെത്തുക.
2. **Verify Dispute State:** Linked order-ൽ open disputes ഒന്നുമില്ല എന്ന് ഉറപ്പാക്കുക. ഒരു dispute active ആയിരിക്കുമ്പോൾ payout `HELD` status-ൽ ഇരിക്കുന്നത് ശരിയാണ്.
3. **Execute Wire:** Payout currency-യിൽ `netMinor`-ന് വേണ്ടി broker-ന്റെ verified IBAN-ലേക്ക് corporate bank transfer നടത്തുക.
4. **Mark Released:** `/admin/payouts`-ൽ, കൃത്യമായ bank payment reference enter ചെയ്തുകൊണ്ട് `markPayoutPaid(payoutId, reference)` mutation execute ചെയ്യുക.
   - *ഒരിക്കലും* database row നേരിട്ട് manual ആയി edit ചെയ്യരുത്; balancing double-entry ledger entries (`BROKER_PAYABLE` debit / `PLATFORM_CASH` credit) post ചെയ്യപ്പെടുന്നുവെന്ന് ഉറപ്പാക്കാൻ mutation call ചെയ്യേണ്ടത് നിർബന്ധമാണ്.
5. **Audit Trail:** Staff actor-ന്റെ ID-യും timestamp-ഉം സഹിതം ഈ action `AuditLog`-ൽ stamp ചെയ്യപ്പെടുന്നു.

---

### Runbook 2: Stuck Ticket Fulfilment

**Symptom:** Ticket deliver ചെയ്യാതെ തന്നെ delivery SLA കഴിഞ്ഞ് order `PAID` അല്ലെങ്കിൽ `FULFILLING` അവസ്ഥയിലാണ്; tickets നഷ്ടപ്പെട്ടതായി buyer report ചെയ്യുന്നു.

1. **Inspect SLA:** `/admin/orders/[id]`-ലേക്ക് പോയി `remindDueAt`, `slaDueAt` എന്നിവ പരിശോധിക്കുക.
2. **Re-Notify Broker:** Broker-ന് ഒരു urgent notification-ഉം SMS/email-ഉം അയക്കാൻ "Send Delivery Reminder" click ചെയ്യുക.
3. **Escalate to Support:** Event gates-ന് 2 മണിക്കൂറിനുള്ളിൽ broker പ്രതികരിക്കുന്നില്ലെങ്കിൽ:
   - Kulushi House inventory-ൽ നിന്ന് alternative tickets നൽകുക, അല്ലെങ്കിൽ
   - Order-ൽ ഒരു dispute open ചെയ്യുക (ഇത് ഉടനടി broker-ന്റെ payout `HELD`-ലേക്ക് മാറ്റുന്നു), കൂടാതെ Stripe വഴി buyer-ക്ക് full refund issue ചെയ്യുക.

---

### Runbook 3: Financial Reconciliation Drift (Ledger vs Stripe)

**Symptom:** `#kulushi-alerts`-ൽ nightly reconciliation alert; internal ledger balance Stripe balance transactions-മായി match ചെയ്യുന്നില്ല.

1. **Pull Drift Report:** Reconciliation worker report ചെയ്ത affected order, payout IDs എന്നിവ പരിശോധിക്കുക.
2. **Identify Cause:**
   - Double-processed webhook (`WebhookEvent` idempotency ഇത് block ചെയ്യേണ്ടതാണ്).
   - താൽക്കാലിക network outage സമയത്ത് നഷ്ടപ്പെട്ട webhook.
   - Authorized mutations-ന് പുറത്തുള്ള manual database edit.
3. **Remediation:**
   - ഒരു webhook നഷ്ടപ്പെട്ടതാണെങ്കിൽ, Stripe Dashboard-ൽ നിന്ന് നേരിട്ട് ഒരു replay trigger ചെയ്യുക.
   - ഒരു ledger entry നഷ്ടപ്പെട്ടതാണെങ്കിൽ, ഒരു correcting double-entry journal pair post ചെയ്യുക (Debits Credits-ന് തുല്യമായിരിക്കണം). **നിലവിലുള്ള `LedgerEntry` rows ഒരിക്കലും delete ചെയ്യുകയോ modify ചെയ്യുകയോ അരുത്**.

---

### Runbook 4: Compromised Broker Account

**Symptom:** അസാധാരണമായ inventory spike, അസ്വാഭാവികമായ price reductions, അല്ലെങ്കിൽ സംശയാസ്പദമായ banking detail മാറ്റങ്ങൾ.

1. **Immediate Suspension:** `/admin/brokers`-ലേക്ക് പോയി profile കണ്ടെത്തി **Suspend Broker** click ചെയ്യുക (അല്ലെങ്കിൽ `riskScore = 100` set ചെയ്യുക).
   - ഇത് ഉടനടി broker-ന്റെ session invalidate ചെയ്യുകയും, എല്ലാ active listings-ഉം block ചെയ്യുകയും, pending payouts freeze ചെയ്യുകയും ചെയ്യുന്നു.
2. **Audit Inspection:** Modify ചെയ്ത listings അല്ലെങ്കിൽ bank account edits കണ്ടെത്തുന്നതിന് actor-ന്റെ സമീപകാല `AuditLog` entries review ചെയ്യുക.
3. **Re-verify Identity:** Suspension നീക്കുന്നതിന് മുമ്പ് credentials verify ചെയ്യുന്നതിനായി authorized corporate signatory-യെ out-of-band ആയി ബന്ധപ്പെടുക.

---

### Runbook 5: Stripe Webhook Failure

**Symptom:** Stripe webhook delivery error alerts; Stripe-ൽ payments വിജയിക്കുന്നുണ്ടെങ്കിലും orders `PENDING` അവസ്ഥയിൽ തന്നെ തുടരുന്നു.

1. **Verify Signature:** Signature verification errors-നായി `/api/webhooks/stripe` server logs പരിശോധിക്കുക. `STRIPE_WEBHOOK_SECRET` Stripe dashboard-ലുള്ള endpoint secret-മായി match ചെയ്യുന്നു എന്ന് ഉറപ്പാക്കുക.
2. **Check Cloud Run Logs:** CMS instance ഒരു cold-start timeout നേരിടുകയായിരുന്നോ എന്ന് പരിശോധിക്കുക.
3. **Dashboard Replay:** Endpoint health പുനഃസ്ഥാപിച്ചു കഴിഞ്ഞാൽ, Stripe Dashboard-ൽ fail ആയ events select ചെയ്ത് "Resend event" click ചെയ്യുക. Events സുരക്ഷിതമായി ഒരിക്കൽ മാത്രമേ process ചെയ്യുന്നുള്ളൂ എന്ന് idempotency checks ഉറപ്പാക്കുന്നു.

---

### Runbook 6: Pausing Sales & Emergency Maintenance Mode

**Symptom:** വലിയ pricing error, upstream supplier outage, അല്ലെങ്കിൽ platform maintenance.

1. **Stop New Checkouts (Soft Pause):**
   - `/admin/settings` -> **Checkout & payments**-ലേക്ക് പോകുക.
   - **"Accept new orders"** switch off ചെയ്ത് customer-facing message set ചെയ്യുക.
   - പുതിയ checkouts ഉടനടി block ചെയ്യപ്പെടുന്നു; നിലവിലുള്ള orders സാധാരണ പോലെ fulfilment-ലൂടെ മുന്നോട്ട് പോകുന്നു.
2. **Full Site Maintenance (Hard Pause):**
   - `/admin/settings` -> **Storefront & access**-ലേക്ക് പോകുക.
   - **"Maintenance mode"** switch on ചെയ്യുക.
   - Public storefront branded maintenance screen display ചെയ്യുന്നു; staff sessions-ഉം `/admin`-ഉം പൂർണ്ണമായും accessible ആയി തുടരും.
3. **Announcement Banner:**
   - Sales നിർത്താതെ തന്നെ advisory notices display ചെയ്യുന്നതിന്, അതേ settings panel-ൽ **Announcement Banner** toggle ചെയ്യുക.
