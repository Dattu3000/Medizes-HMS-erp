# Medisys HMS — Comprehensive Project Report

> [!NOTE]
> **Project:** Medisys HMS — Full-Stack Hospital Enterprise Resource Planning (ERP) System  
> **Scope:** End-to-end clinical care, pharmacy & FEFO inventory, AI-assisted billing & TPA claims, multi-tenant GST/TDS statutory accounting, HR/workforce management, and enterprise security.

---

## 1. Executive Summary

**Medisys HMS** is an enterprise hospital management and financial ERP platform built with a **Next.js 16 (React 19)** web frontend, an **Express 5 + TypeScript** REST API backend, and a **PostgreSQL** database managed through **Prisma ORM v5.22**.

The platform integrates **clinical operations** (OPD queues, Doctor EHR, ambient digital scribe, telemedicine, IPD/wards, nursing vitals, lab & radiology DICOM viewing, IoMT device telemetry, and 180-second critical lab panic alerts) with **hospital revenue & statutory compliance** (FEFO pharmacy inventory, TPA claims lifecycle, AI ICD-11 billing autopilot, Rule 42 ITC apportionment, TDS disbursements, GSTR-2B invoice reconciliation, Maker-Checker governance, and cryptographic e-Invoice registry).

### Codebase Footprint (Verified)

| Layer | Metric | Details |
| :--- | :--- | :--- |
| **Database Schema** | **74 Models, 7 Enums** | `backend/prisma/schema.prisma` + RLS, partitioning, and safety SQL scripts |
| **Backend API** | **26 Route Modules** | Express 5 + TypeScript (`backend/src/routes/`), controllers, services, middlewares |
| **Frontend UI** | **20 App Pages** | Next.js App Router (`frontend/src/app/`), 20+ reusable feature/UI components |
| **Automation** | **5 Cron Jobs + 1 SLA Timer** | `node-cron` schedulers (`cron.ts`) + real-time `PanicAlert` SLA escalation |
| **Testing** | **Playwright E2E + Unit Scripts** | `frontend/tests/hms-e2e.spec.ts` + backend verification scripts |

---

## 2. Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js `16.1.6` (Webpack), React `19.2.3`, TypeScript `5`, Tailwind CSS `4`, `lucide-react`, `recharts`, `jspdf`, `html2canvas`, `zod` |
| **Backend** | Node.js, Express `5.2.1`, TypeScript `5.9.3`, Prisma ORM `5.22.0`, `jsonwebtoken`, `bcrypt`, `speakeasy` (TOTP 2FA), `qrcode`, `helmet`, `cors`, `morgan`, `node-cron`, `ioredis`, `openai` SDK |
| **Database** | PostgreSQL (`pg` `8.20.0`, `uuid-ossp`, Row-Level Security, Monthly Range Partitioning) |
| **Infrastructure & QA** | Nginx reverse proxy (`nginx.sample.conf`), Windows launcher (`run.bat`), Playwright (`@playwright/test` `1.59.1`) |

---

## 3. System & Security Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend (Next.js 16 — Port 3000)"]
        UI["20 App Pages + CommandPalette + SecurityBoundary"]
        API_CLIENT["apiFetch() (JWT + X-Tenant-Violation Interceptor)"]
    end

    subgraph Proxy["Edge / Reverse Proxy"]
        NGINX["Nginx (TLS 443 -> :3000 / :5000)"]
    end

    subgraph Backend["Backend API (Express 5 — Port 5000)"]
        AUTH["Auth + TOTP 2FA (/api/auth)"]
        CTX["authenticate + bindBranchContext (AsyncLocalStorage)"]
        ROUTES["26 Protected Route Modules (/api/* & /api/v1/*)"]
        CRON["5 Scheduled Cron Jobs + PanicAlert SLA Monitor"]
        PRISMA["Extended Prisma Client (RLS Session + Branch Filter + FinancialAudit)"]
    end

    subgraph DB["PostgreSQL (Port 5432)"]
        CORE["74 Prisma Tables (Clinical, Pharmacy, Billing, HR, Finance)"]
        PART["Monthly Partitioned GST Tables (pr_invoices, gstr2b_invoices, recon_matches)"]
        RLS["Row-Level Security Policies (app.current_tenant_id)"]
    end

    Client --> NGINX --> Backend
    UI --> API_CLIENT --> AUTH
    AUTH --> CTX --> ROUTES --> PRISMA
    CRON --> PRISMA
    PRISMA --> DB
```

### Defense-in-Depth Multi-Tenancy & Security

1. **JWT + 2FA Authentication (`authController.ts`, `authMiddleware.ts`):**
   - Passwords hashed with `bcrypt`; optional TOTP 2FA via `speakeasy` and QR provisioning via `qrcode`.
   - Separate doctor portal authentication middleware (`doctorAuthMiddleware.ts`).
2. **Request-Scoped Branch Isolation (`contextBinder.ts`, `security/context.ts`, `utils/db.ts`):**
   - `AsyncLocalStorage` binds the authenticated user's `branchId`, `role`, `userId`, and `ipAddress` per request.
   - A Prisma Client Extension automatically injects `branchId` filters on reads/writes for all branch-scoped models (bypassed only for `Super Admin` or system cron/seed contexts).
   - Frontend `apiFetch()` (`frontend/src/lib/api.ts`) intercepts `403` responses with `X-Tenant-Violation: true` and notifies `SecurityBoundary`.
3. **Database-Level Row-Level Security (`prisma/rls_policies.sql`):**
   - Injects `SET LOCAL app.current_tenant_id = '<branchId>'` per transaction and enforces PostgreSQL RLS policies on `purchase_register_invoices`, `gstr2b_invoices`, `recon_invoice_matches`, `Ledger`, `Disbursement`, and `FinancialAuditLog`.
4. **Immutable Audit Trail (`utils/audit.ts`, `utils/auditExtension.ts`):**
   - `AuditLog` tracks logins, failed logins, OTP verification, and user actions.
   - `FinancialAuditLog` captures before/after JSON snapshots (`oldSnapshot`, `newSnapshot`), `changedByUserId`, `ipAddress`, and `tenantId` for financial mutations.

---

## 4. Functional Modules

### 4.1 Clinical & Patient Care Modules

| Module | Frontend Route | Backend Route(s) | Key Capabilities |
| :--- | :--- | :--- | :--- |
| **Overview & Navigation** | `/dashboard` | `/api/reports`, `/api/notifications`, `/api/v1/analytics` | Dark/Light theme toggle, `CommandPalette`, live notification bell, treasury alert banner |
| **Patient & OPD** | `/dashboard/patients` | `/api/patient` | UHID registration, OPD visit creation, stock-checked prescriptions |
| **Doctor's EHR & Digital Scribe** | `/dashboard/ehr` | `/api/ehr`, `/api/ai`, `/api/v1/doctor-portal` | Visit management, ambient clinical intelligence / digital scribe, clinical ordering |
| **Telemedicine** | `/dashboard/ehr/telemed/[sessionId]` | `/api/telemed` | Remote consultation sessions linked to patient visits |
| **Clinical Velocity & Panic SLA** | `/dashboard/clinical-velocity` | `/api/v1` (`v3Clinical.ts`) | OP queue velocity tracking (`ON_TIME`, `LAGGING`, `CRITICAL_DELAY`), lab `PanicAlert` firing & `180s` escalation SLA, signoff billing, drug autocomplete |
| **IPD / Wards & OT** | `/dashboard/ipd` | `/api/ipd`, `/api/nursing` | Ward/bed allocation, admissions, OT & surgery scheduling, nursing vitals, IPD charges |
| **Lab & Smart Reports** | `/dashboard/lab`, `/dashboard/lab/report/[id]` | `/api/lab` | Lab catalog, order tracking, `SmartLabReport` quantitative biomarker views |
| **Radiology DICOM Viewer** | `/dashboard/radiology/dicom/[scanId]` | `/api/lab` / `/api/ehr` | Dedicated DICOM scan viewer route |
| **IoMT Gateway** | `/dashboard/iot` | `/api/iot` | Connected medical `Device` monitoring & telemetry |

### 4.2 Pharmacy & FEFO Inventory

- **Frontend:** `/dashboard/pharmacy` | **Backend:** `/api/pharmacy`, `/api/v1` (`v2Billing.ts`, `v3Clinical.ts`)
- **Capabilities:**
  - Branch-scoped `MedicineInventory` with bulk upload, low-stock threshold alerts (automatically creating `Notification` records for Admins), prescription dispense queue, and **undo-dispense** stock restoration.
  - FEFO (`InventoryBatch`) batch expiry lifecycle (`ACTIVE`, `NEAR_EXPIRY`, `EXPIRED`, `WRITTEN_OFF`) with GST ITC reversal tracking (`itcReversed`).

### 4.3 Billing, AI Autopilot & TPA Claims

- **Frontend:** `/dashboard/billing`, `/dashboard/ai-billing`, `/dashboard/claims`
- **Backend:** `/api/billing`, `/api/claims`, `/api/v1` (`v2Billing.ts`)
- **Capabilities:**
  - Visit invoicing, pending billing queue, itemized `PatientFolio` & `BillingItem` with idempotency keys (`eventRefUuid`) and AI-suggested `icd11Code`.
  - Insurance scrubbing (`InsuranceScrubLog`), claim document management, and `TpaClaim` settlement tracking (`PRE_AUTH`, `CLAIM_SUBMITTED`, `RECON_HAIRCUT`, `SETTLED`).

### 4.4 Enterprise Finance, GST & Statutory Governance

- **Frontend:** `/dashboard/accounts`, `/dashboard/reports`
- **Backend:** `/api/accounts`, `/api/reports`, `/api/v1/finance`, `/api/v1/governance`, `/api/v1/analytics`
- **Components:** `Rule42Dashboard`, `TdsTrackBoard`, `VarianceResolutionPanel`, `AnomalyAuditPanel`, `TreasuryForecastingWorkspace`
- **Capabilities:**
  - Chart of accounts (`Ledger`), `JournalEntry`/`JournalLine`, `AccountsReceivable`, `AccountsPayable`, `FinancialPeriod`, and department `Budget` tracking.
  - **Rule 42 ITC Apportionment** (`taxEngineService.ts`), **TDS Engine & NSDL Export** (`exportService.ts` / `Disbursement`), **GSTR-2B Reconciliation** (`gstReconciliationService.ts`), **Tax Forecasting** (`taxForecastingService.ts`), **e-Invoice IRN signing** (`eInvoiceSigner.ts`, `EInvoiceRegistry`), and **Maker-Checker** approval governance.
  - Monthly range partitioning on `purchase_register_invoices`, `gstr2b_invoices`, and `recon_invoice_matches` (`gst_recon.sql`, `partition_management.sql`).

### 4.5 Workforce, HR & System Administration

- **Frontend:** `/dashboard/hr`, `/dashboard/admin`
- **Backend:** `/api/hr`, `/api/admin`, `/api/training`, `/api/referrals`, `/api/infrastructure`
- **Components:** `EssPortal`, `ManagerCenter`, `OnboardingEngine`, `TalentAcquisition`, `TrainingCenter`, `BiddingLedger`, `ComplianceSidebar`, `DemandPipeline`
- **Capabilities:**
  - Attendance & break tracking, payroll, shift slots & `OpenShiftBid`, `StaffCredential` tracking, `WorkforceDemandForecast`, `BurnoutMetrics`, ATS (`JobDefinition`, `Candidate`, `InterviewSlot`, `InterviewScorecard`), goals/feedback/surveys, and LMS courses (`Course`, `CourseEnrollment`).
  - Admin controls for `Branch`, `Role`, `User`, and `CompanyGstin` management.

---

## 5. Background Automation & Scheduled Jobs

| Job / Timer | Source | Schedule | Purpose |
| :--- | :--- | :--- | :--- |
| **Credential Stripper** | `cron.ts` | Daily `00:01` | Marks expired `StaffCredential`s as `EXPIRED` and reverts future `ShiftSlot`s to `OPEN_BIDDING` |
| **Pharmacy vs Tax & GSTR-2B Sync** | `cron.ts` | Daily `01:00` | Cross-references daily pharmacy sales (`taxEngineService`) and syncs `GSTR-2B` invoices |
| **Predictive Burnout Engine** | `cron.ts` | Weekly Sun `00:00` | Computes normalized `BurnoutMetrics` per employee and logs high-risk alerts (`>= 0.75`) |
| **Monthly Partition Provisioner** | `cron.ts` | Monthly 1st `00:00` | Calls `SELECT provision_monthly_partitions()` to pre-create current + 2 future monthly GST shards |
| **Rule 42 ITC Apportionment** | `cron.ts` | Monthly 1st `02:00` | Runs `calculateMonthlyITCApportionment()` for the prior month |
| **Panic Alert SLA Monitor** | `v3Clinical.ts` | Periodic `setInterval` | Escalates unacknowledged critical `PanicAlert` rows after the `180s` threshold |

---

## 6. Deployment, Operations & Recent Fixes

### Startup & Production Infrastructure
- **Local Startup:** [run.bat](../run.bat) starts the Express backend (`5000`), Next.js frontend (`3000`), and launches `http://localhost:3000` in the browser.
- **Production Proxy:** [nginx.sample.conf](../nginx.sample.conf) terminates HTTPS (`443`) and proxies `/` to `:3000` and `/api/` + `/health` to `:5000`.
- **Production Safety & DR:** [PRODUCTION_DEPLOYMENT_CHECKLIST.md](./PRODUCTION_DEPLOYMENT_CHECKLIST.md) and [DISASTER_RECOVERY_PLAN.md](./DISASTER_RECOVERY_PLAN.md) govern lock timeouts (`4s` lock / `10s` statement), RLS, partitioning, and recovery runbooks.

### Fixes Completed During Stabilization
1. **Frontend Bundler Stability:** Switched `frontend/package.json` `dev` and `build` scripts to `--webpack` to resolve the Windows Next.js 16 Turbopack `Access is denied (os error 5)` crash (`tsc --noEmit` passes cleanly; `/`, `/login`, `/dashboard` return `HTTP 200`).
2. **Prisma Schema & Controller Alignment:** Restored 7 models and 4 enums (`PatientFolio`, `BillingItem`, `TpaClaim`, `InventoryBatch`, `OpQueue`, `LabPanelResult`, `PanicAlert`) in `backend/prisma/schema.prisma` and updated `MedicineInventory` queries in `patientController.ts` and `pharmacyController.ts` for branch-scoped `@@unique([drugName, branchId])` (`backend` `tsc` build passes with 0 errors).
3. **Backend Entry Point & Launcher:** Fixed `"start": "node dist/src/index.js"` in `backend/package.json` and hardened `run.bat` against Windows Prisma DLL `EPERM` locks while adding automatic browser launch.
4. **Database Provisioning:** Configured `backend/.env` for local PostgreSQL, enabled `uuid-ossp`, synced all 74 models via `prisma db push`, and seeded initial Admin (`EMP-0000-ADMIN`), Doctor, Wards, Lab, Pharmacy, and Statutory test data.

---

## 7. Recommended Next Steps

1. **Automated Testing Execution:** Run the Playwright suite (`npm run test:e2e` inside `frontend`) against the live backend + seeded database to validate end-to-end UI workflows.
2. **Production Database Hardening:** Before deploying to production, create a non-superuser `app_user` role for the application connection string so PostgreSQL RLS policies (`rls_policies.sql`) are strictly enforced, and apply `production_safety.sql`, `gst_recon.sql`, and `partition_management.sql`.
3. **Automated Backups:** Implement the daily `pg_dump` + WAL archiving schedule defined in [DISASTER_RECOVERY_PLAN.md](./DISASTER_RECOVERY_PLAN.md).
4. **Repository Hygiene:** Review and clean up legacy one-off helper scripts in the workspace root/subfolders (e.g., `update_*.js`, `fix_encoding*.js`) before tagging a production release.
