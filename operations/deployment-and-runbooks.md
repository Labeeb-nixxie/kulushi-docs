# Infrastructure, DevOps & Incident Runbooks

> **Deployment Target:** Google Cloud Platform (GCP) & Docker Compose  
> **Source Directory:** `infra/`, `RUNBOOKS.md`  
> **Last Updated:** November 17, 2026

---

## 1. Infrastructure Topology & Cloud Architecture

Kulushi is deployed on Google Cloud Platform (GCP) in the Middle East / UAE region (`me-central1`), ensuring low-latency access and strict local data residency compliance:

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
For offline local development, Docker Compose provisions exact mirrors of the cloud infrastructure:
- **MySQL 8.0:** Mapped to port `3307`.
- **Redis 7.0:** Mapped to port `6380`.
- **Mailpit:** Local SMTP server and web inbox on port `1025` (SMTP) and `8025` (Web UI).

---

## 2. CI/CD & Deployment Pipeline

Deployments are automated through **Cloud Build** and GitHub Actions:
1. **Pull Request Validation:**
   - Typecheck across all workspaces: `pnpm typecheck`
   - Strict ESLint checks: `pnpm lint`
   - Vitest automated test suites: `pnpm test` (domain, fx, config, web, api)
   - Production bundle build: `turbo run build`
2. **Release Deployment:**
   - Merges into `main` trigger `infra/gcp/cloudbuild.yaml`.
   - Multi-stage Docker containers are built and pushed to Google Artifact Registry.
   - Database migrations apply automatically via `prisma migrate deploy`.
   - Cloud Run revisions deploy with zero-downtime rolling traffic switches.

---

## 3. Database Backups & Restore Procedures

### Automated Daily Dumps (`infra/backup.sh`)
```bash
# Automated cron script dumps MySQL to compressed, timestamped files
mysqldump --single-transaction --quick --routines --triggers \
  -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" | gzip > "backup_$(date +%Y%m%d_%H%M%S).sql.gz"
```

### Restore Drills
- Backups are periodically restored into isolated scratch databases to verify schema and data integrity without impacting live traffic.

---

## 4. Emergency Operational Runbooks

The following runbooks provide step-by-step procedures for the on-call engineering team:

---

### Runbook 1: Broker Payout Due (Manual Bank Transfer)

**Symptom:** Payout status is `SCHEDULED` past its `releaseAt`; broker reports non-payment.

1. **Locate Payout:** Navigate to `/admin/payouts` and identify the record ID.
2. **Verify Dispute State:** Ensure there are no open disputes on the linked order. A payout in `HELD` status is correct while a dispute is active.
3. **Execute Wire:** Make the corporate bank transfer to the broker's verified IBAN for `netMinor` in the payout currency.
4. **Mark Released:** In `/admin/payouts`, execute the `markPayoutPaid(payoutId, reference)` mutation, entering the exact bank payment reference.
   - *Never* manually edit the database row directly; calling the mutation is mandatory to guarantee that the balancing double-entry ledger entries (`BROKER_PAYABLE` debit / `PLATFORM_CASH` credit) are posted.
5. **Audit Trail:** The action is stamped into `AuditLog` with the staff actor's ID and timestamp.

---

### Runbook 2: Stuck Ticket Fulfilment

**Symptom:** Order is `PAID` or `FULFILLING` past the delivery SLA with no ticket delivered; buyer reports missing tickets.

1. **Inspect SLA:** Navigate to `/admin/orders/[id]` and check `remindDueAt` and `slaDueAt`.
2. **Re-Notify Broker:** Click "Send Delivery Reminder" to dispatch an urgent notification and SMS/email to the broker.
3. **Escalate to Support:** If the broker is non-responsive within 2 hours of event gates:
   - Provide alternative tickets from Kulushi House inventory, OR
   - Open a dispute on the order (which immediately moves the broker's payout to `HELD`), and issue a full buyer refund via Stripe.

---

### Runbook 3: Financial Reconciliation Drift (Ledger vs Stripe)

**Symptom:** Nightly reconciliation alert in `#kulushi-alerts`; internal ledger balance does not match Stripe balance transactions.

1. **Pull Drift Report:** Inspect the affected order and payout IDs reported by the reconciliation worker.
2. **Identify Cause:**
   - Double-processed webhook (should be blocked by `WebhookEvent` idempotency).
   - Missed webhook during transient network outage.
   - Manual database edit outside authorized mutations.
3. **Remediation:**
   - If a webhook was missed, trigger a replay directly from the Stripe Dashboard.
   - If a ledger entry is missing, post a correcting double-entry journal pair (Debits must equal Credits). **Never delete or modify existing `LedgerEntry` rows**.

---

### Runbook 4: Compromised Broker Account

**Symptom:** Unusual inventory spike, abnormal price reductions, or suspicious banking detail alterations.

1. **Immediate Suspension:** Go to `/admin/brokers`, find the profile, and click **Suspend Broker** (or set `riskScore = 100`).
   - This immediately invalidates the broker's session, blocks all active listings, and freezes pending payouts.
2. **Audit Inspection:** Review recent `AuditLog` entries for the actor to identify modified listings or bank account edits.
3. **Re-verify Identity:** Contact the authorized corporate signatory out-of-band to verify credentials before lifting suspension.

---

### Runbook 5: Stripe Webhook Failure

**Symptom:** Stripe webhook delivery error alerts; payments succeeding at Stripe but orders remaining in `PENDING`.

1. **Verify Signature:** Check `/api/webhooks/stripe` server logs for signature verification errors. Confirm `STRIPE_WEBHOOK_SECRET` matches the endpoint secret in the Stripe dashboard.
2. **Check Cloud Run Logs:** Inspect whether the CMS instance was undergoing a cold-start timeout.
3. **Dashboard Replay:** Once endpoint health is restored, select failed events in the Stripe Dashboard and click "Resend event". Idempotency checks ensure events are safely processed once.

---

### Runbook 6: Pausing Sales & Emergency Maintenance Mode

**Symptom:** Major pricing error, upstream supplier outage, or platform maintenance.

1. **Stop New Checkouts (Soft Pause):**
   - Go to `/admin/settings` -> **Checkout & payments**.
   - Switch off **"Accept new orders"** and set the customer-facing message.
   - New checkouts are immediately blocked; existing orders proceed through fulfilment as normal.
2. **Full Site Maintenance (Hard Pause):**
   - Go to `/admin/settings` -> **Storefront & access**.
   - Switch on **"Maintenance mode"**.
   - Public storefront displays the branded maintenance screen; staff sessions and `/admin` remain fully accessible.
3. **Announcement Banner:**
   - To display advisory notices without halting sales, toggle the **Announcement Banner** on the same settings panel.
