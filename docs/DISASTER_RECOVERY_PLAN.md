# Medisys HMS — Disaster Recovery Plan (DRP)

> [!IMPORTANT]
> **Scope & Purpose:** This Disaster Recovery Plan covers the full Medisys HMS stack—the Next.js frontend, Express/TypeScript backend, PostgreSQL database (with Row-Level Security and monthly range partitioning), scheduled background jobs, and reverse proxy—to restore clinical, pharmacy, billing, and statutory operations cleanly after an outage or data incident.

---

## 1. System Architecture & Recovery Topology

```mermaid
flowchart LR
    U["Hospital Staff / Browsers"] -->|"HTTPS 443"| N["Nginx Reverse Proxy"]
    N -->|"Proxy / -> 3000"| FE["Next.js Frontend (Webpack)"]
    N -->|"Proxy /api & /health -> 5000"| BE["Express API + Cron Workers"]
    BE -->|"DATABASE_URL / DIRECT_URL"| PG[("PostgreSQL 15+ (RLS + Partitions)")]
    BE -->|"BATCH_CRON_DATABASE_URL"| PG
    BE -->|"HTTPS"| EXT["External APIs (OpenAI / NVIDIA / Tax Gateway)"]
    PG -->|"WAL + Daily pg_dump"| BK[("Encrypted Offsite Backups")]
```

### Critical Component Inventory

| Component | Location / Entry Point | Port / Protocol | Stateful? | Key Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend Web App** | `frontend/` (`next dev --webpack` / `next start`) | `3000` (HTTP) | No (Stateless; JWT in browser `localStorage`) | `frontend/.env.local` (`NEXT_PUBLIC_API_URL`), Backend API |
| **Backend API & Cron** | `backend/src/index.ts` (`dist/src/index.js`) | `5000` (HTTP) | No (In-process `node-cron` + `setInterval` timers) | `backend/.env`, Prisma Client, PostgreSQL |
| **PostgreSQL Database** | `localhost:5432` (or managed Postgres) | `5432` (TCP) | **Yes (Primary System of Record)** | `uuid-ossp` extension, RLS (`rls_policies.sql`), Partitions (`partition_management.sql`) |
| **Reverse Proxy / TLS** | `nginx.sample.conf` | `80` / `443` | Config + Certs | Let's Encrypt certs (`/etc/letsencrypt/live/...`) |
| **Scheduled Workers** | `backend/src/services/cron.ts`, `v3Clinical.ts` | In-process | Uses DB | `BATCH_CRON_DATABASE_URL`, `PanicAlert`, `StaffCredential`, `Ledger`, GST tables |

---

## 2. Recovery Objectives (Recommended Targets)

> [!NOTE]
> Confirm these target SLAs with hospital leadership and infrastructure owners based on whether Medisys HMS is running on a single on-premise server or managed cloud infrastructure.

| Tier | Modules Covered | Target RTO (Max Downtime) | Target RPO (Max Data Loss) | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Clinical & Safety** | Auth, Patient/OPD, IPD Beds, Nursing Vitals, EHR, Lab Panic Alerts (`PanicAlert`), Pharmacy Dispensing | **15–30 minutes** | **≤ 5 minutes** (WAL/PITR) | Directly affects live patient care and critical lab escalation SLAs (`180s` panic alert window). |
| **Tier 2: Revenue & Statutory** | Billing, `PatientFolio`, `TpaClaim`, `InventoryBatch` (FEFO), General Ledger, TDS, GST / GSTR-2B Recon, `FinancialAuditLog` | **1 hour** | **≤ 15 minutes** | Financial integrity, Maker-Checker auditability, and e-Invoice IRN compliance. |
| **Tier 3: Analytics & HR** | Reports, Burnout Engine, Workforce Forecasting, Training Center, Surveys | **4 hours** | **≤ 24 hours** | Non-blocking operational intelligence; reproducible from primary transactional tables. |

---

## 3. Backup Strategy & Retention

### 3.1 Database Backups (PostgreSQL)

1. **Continuous WAL Archiving (Point-in-Time Recovery — PITR):**
   - Enable `archive_mode = on` in `postgresql.conf` (or managed cloud automated PITR on RDS/Supabase) so transactions can be recovered to the exact second prior to corruption or accidental deletion.
2. **Automated Daily Logical Backups (`pg_dump`):**
   - Schedule a daily off-peak dump (e.g., `03:00 AM` local time, **outside** the `00:00–02:30` `node-cron` window):
     ```bash
     pg_dump -h localhost -U postgres -Fc -Z 6 -f "medisys_hms_$(date +%F_%H%M).dump" postgres
     ```
   - Retain: **7 daily**, **4 weekly**, **12 monthly** (and **7–8 years** archival for statutory tax/clinical audit compliance if required by local healthcare & GST regulations).
3. **Partition & RLS Script Versioning:**
   - Keep `backend/prisma/schema.prisma`, `gst_recon.sql`, `partition_management.sql`, `rls_policies.sql`, and `production_safety.sql` under version control.
   - Ensure `pg_dump` includes schema + functions (`provision_monthly_partitions()`).

### 3.2 Configuration, Secrets & Code Backups

Store encrypted backups of non-Git secrets in a secure vault (never commit to Git):
- `backend/.env` (`DATABASE_URL`, `DIRECT_URL`, `BATCH_CRON_DATABASE_URL`, `JWT_SECRET`, `OPENAI_API_KEY`, `NVIDIA_API_KEY`, `USE_SANDBOX_MOCKS`)
- `frontend/.env.local` (`NEXT_PUBLIC_API_URL`)
- Nginx site config and TLS certificates (`/etc/letsencrypt/` or DNS provider keys)

---

## 4. Incident Classification & Escalation

| Severity | Definition | Examples | Immediate Action |
| :--- | :--- | :--- | :--- |
| **SEV-1 (Critical)** | Complete outage of Clinical, Auth, Pharmacy, or Database; or suspected cross-tenant data exposure | PostgreSQL unreachable (`P1001`), API 500 across `/api/*`, RLS failure | Declare incident, isolate affected service, begin recovery runbook immediately |
| **SEV-2 (High)** | Single subsystem degraded with active workaround | Monthly GST partition missing, AI scribe API down, frontend build/startup error | Apply targeted mitigation (e.g., `provision_monthly_partitions()`, `USE_SANDBOX_MOCKS=true`) |
| **SEV-3 (Medium)** | Non-critical cron failure or reporting delay | Weekly burnout cron or analytics endpoint error | Log ticket, inspect cron logs, re-run job manually after fix |

---

## 5. Failure Scenarios & Recovery Runbooks

### Runbook A: PostgreSQL Outage, Corruption, or Accidental Data Loss

**Symptoms:** Backend logs `PrismaClientInitializationError: Can't reach database server at localhost:5432` or `P1001`; `/api/auth/login` fails.

1. **Check Database Service & Connectivity:**
   - Windows: Verify PostgreSQL service is running (`Get-Service *postgres*`), or start it (`Start-Service postgresql-x64-<ver>`).
   - Linux: `sudo systemctl status postgresql` / `sudo systemctl restart postgresql`.
   - Confirm port `5432` accepts connections and `backend/.env` credentials (`DATABASE_URL`, `DIRECT_URL`, `BATCH_CRON_DATABASE_URL`) match.
2. **If Restoring onto a Clean / Replacement PostgreSQL Instance:**
   ```sql
   -- 1. Ensure UUID extension exists before schema/restore
   CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
   ```
   ```powershell
   # 2. Restore latest verified dump
   pg_restore -h localhost -U postgres -d postgres --clean --if-exists medisys_hms_YYYY-MM-DD.dump
   ```
3. **If Restoring Schema From Scratch (Empty DR Database):**
   ```powershell
   cd backend
   npx prisma db push
   # Apply production safety timeouts, partitions, and RLS policies:
   psql "$env:DIRECT_URL" -f prisma/production_safety.sql
   psql "$env:DIRECT_URL" -f prisma/gst_recon.sql
   psql "$env:DIRECT_URL" -f prisma/partition_management.sql
   psql "$env:DIRECT_URL" -f prisma/rls_policies.sql
   ```
4. **Verify Data & RLS Integrity:**
   - Confirm `SHOW statement_timeout;` (`10s`) and `SHOW lock_timeout;` (`4s`).
   - Confirm `SELECT provision_monthly_partitions();` succeeds.
   - Verify row counts in `User`, `Branch`, `Patient`, `Ledger`, `FinancialAuditLog`.

---

### Runbook B: Missing Monthly GST Partition (Write Failure at Month Rollover)

**Symptoms:** Errors inserting into `purchase_register_invoices`, `gstr2b_invoices`, or `recon_invoice_matches` on the 1st of a new month (e.g., if Service 5 cron in `backend/src/services/cron.ts` failed).

1. **Immediate Mitigation:** Connect via `DIRECT_URL` and execute the partition provisioner manually:
   ```sql
   SELECT provision_monthly_partitions();
   ```
2. **Verify Child Partitions & Default Catch-All:**
   - Confirm partitions exist for the current month and next 2 months (`pr_invoices_yYYYYmMM`, `gstr2b_invoices_yYYYYmMM`, `recon_matches_yYYYYmMM`).
   - Check the `DEFAULT` partition (`pr_invoices_default`) for any rows that landed there due to the missing partition and move them if required.

---

### Runbook C: Backend Server Crash, Stale `.env`, or Prisma `EPERM` Lock (Windows)

**Symptoms:**
- `EPERM: operation not permitted, rename ... query_engine-windows.dll.node.tmp*`
- `Authentication failed against database server` after `.env` changes
- Port `5000` unresponsive or `/health` failing

1. **Stop All Stale Node/Backend Processes:**
   ```powershell
   # Find and stop process listening on port 5000
   Get-NetTCPConnection -LocalPort 5000 -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
   ```
2. **Clean Up Stale Prisma Temp Files & Regenerate Client (if schema changed):**
   ```powershell
   cd backend
   Remove-Item "node_modules\.prisma\client\*.tmp*" -ErrorAction SilentlyContinue
   npx prisma generate
   npm run build
   ```
3. **Restart Backend & Verify:**
   - Development: `npm run dev` (runs `nodemon src/index.ts`)
   - Production: `npm run start` (runs `node dist/src/index.js`)
   - Verify health endpoint returns HTTP `200`:
     ```powershell
     Invoke-RestMethod http://localhost:5000/health
     ```
4. **Re-run Missed Cron Jobs (if outage spanned `00:00–02:30`):**
   - Check logs for `[CRON]` completion for Credential Stripper (`00:01`), Daily Pharmacy/GSTR-2B Sync (`01:00`), Monthly ITC Apportionment (`02:00` on 1st), and Partition Provisioning (`00:00` on 1st).

---

### Runbook D: Frontend Server Crash or Windows Turbopack Error

**Symptoms:** `TurbopackInternalError: Access is denied. (os error 5)`, port `3000` unreachable, or API calls pointing to wrong host.

1. **Stop Stale Frontend Listener on Port 3000:**
   ```powershell
   Get-NetTCPConnection -LocalPort 3000 -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
   ```
2. **Verify Configuration & Start With Webpack:**
   - Check `frontend/.env.local` has the correct `NEXT_PUBLIC_API_URL` (e.g. `http://localhost:5000` locally or production API URL).
   - Ensure `frontend/package.json` uses `--webpack` (`next dev --webpack` / `next build --webpack`) on Windows to avoid Turbopack `os error 5`.
   - Start frontend:
     ```powershell
     cd frontend
     npm run dev   # or: npm run build && npm run start
     ```
3. **Verify:** Open `http://localhost:3000` (redirects to `/login`) and confirm `HTTP 200`.

---

### Runbook E: Nginx / SSL Reverse Proxy Failure (Production)

**Symptoms:** External domain returns `502 Bad Gateway`, `504 Gateway Timeout`, or expired SSL warning.

1. **Confirm Upstream Processes:** Verify ports `3000` and `5000` are listening on `127.0.0.1` (`nginx.sample.conf` upstreams).
2. **Renew/Verify TLS & Reload Nginx:**
   ```bash
   sudo certbot renew --dry-run
   sudo nginx -t && sudo systemctl reload nginx
   ```

---

### Runbook F: Security Breach, Secret Exposure, or Suspected Cross-Tenant Leak

**Symptoms:** Unauthorized login activity, leaked `.env` keys, or `X-Tenant-Violation` alerts (`frontend/src/lib/api.ts`).

1. **Contain & Rotate All Secrets Immediately:**
   - Rotate `JWT_SECRET` in `backend/.env` (immediately invalidates all active user JWTs).
   - Rotate `OPENAI_API_KEY`, `NVIDIA_API_KEY`, and PostgreSQL password (`postgres` / `app_user`), updating `DATABASE_URL`, `DIRECT_URL`, and `BATCH_CRON_DATABASE_URL`.
   - Restart backend so new environment variables take effect.
2. **Verify Database Isolation:**
   - Confirm application DB role is **not** a PostgreSQL superuser in production (superusers bypass `rls_policies.sql`).
   - Re-verify RLS is enabled on `purchase_register_invoices`, `gstr2b_invoices`, `recon_invoice_matches`, `Ledger`, `Disbursement`, and `FinancialAuditLog`.
3. **Forensic Audit:**
   - Inspect `AuditLog` (logins, failed logins, OTP events) and `FinancialAuditLog` (`oldSnapshot`, `newSnapshot`, `changedByUserId`, `ipAddress`, `tenantId`) for unauthorized mutations.

---

### Runbook G: External AI or Statutory Gateway Outage

**Symptoms:** Digital scribe, ICD-11 suggestions, or external gateway calls fail or time out.

1. **Enable Graceful Fallback:** Set `USE_SANDBOX_MOCKS=true` in `backend/.env` and restart the backend if AI/external gateways are blocking workflows.
2. **Verify Core Operations:** Confirm clinical ordering, pharmacy dispensing, and billing continue uninterrupted without external AI dependencies.

---

## 6. Post-Recovery Verification Checklist

Before declaring the system **OPEN FOR CLINICAL & FINANCIAL USE**, complete every check:

| Check | Command / Action | Expected Result |
| :--- | :--- | :--- |
| **1. DB Health & Extensions** | `SELECT extname FROM pg_extension WHERE extname='uuid-ossp';` | `uuid-ossp` present |
| **2. DB Safety Timeouts** | `SHOW statement_timeout; SHOW lock_timeout;` | `10s` and `4s` |
| **3. Partition Readiness** | `SELECT provision_monthly_partitions();` | Succeeds; current + next 2 months present |
| **4. Backend Health** | `GET http://localhost:5000/health` | `200 {"status":"UP"}` |
| **5. Auth & Branch Context** | `POST /api/auth/login` (`EMP-0000-ADMIN`) | `200` with JWT & `role: "Super Admin"` |
| **6. Frontend Routes** | Open `/`, `/login`, `/dashboard` | `200 OK`, no console or CORS errors |
| **7. Audit Trail** | Perform a test login / ledger read | New entry recorded in `AuditLog` |
| **8. Cron Jobs** | Check backend stdout on startup | No unhandled `[CRON]` or `SLA escalation` errors |

---

## 7. DR Testing & Maintenance Cadence

- **Monthly (Automated / Ops):** Verify `provision_monthly_partitions()` created future partitions; test restoring the latest `pg_dump` onto an isolated staging instance.
- **Quarterly (Full Tabletop + Failover Drill):** Simulate full DB + app server loss, execute Runbooks A + C + D end-to-end, measure actual RTO/RPO against Section 2 targets, and update credentials/contacts.
- **On Every Schema Change:** Update `backend/prisma/schema.prisma`, test `npx prisma db push` / migrations on staging first, and take a pre-change `pg_dump` snapshot.
