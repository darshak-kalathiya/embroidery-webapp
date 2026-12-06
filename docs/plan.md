# Flutter ERP Frontend Master Plan — Embroidery Pro (`Salary_management`)

> **Status:** Blueprint Finalized — 3-Tier Role System (`super_admin` → `admin` → `staff`) & Responsive ERP Admin Dashboard  
> **Frontend Docs Workspace:** `/Users/darshak/Documents/Project/Embroidery/Embroidery_frontend`  
> **Existing Flutter Client:** `/Users/darshak/Documents/FlutterDev/Project/Salary_management`  
> **Backend API Reference:** `/Users/darshak/Documents/Project/Embroidery/Embroidery_backend`  
> **Code Structure Blueprint:** [frontend-code-structure.md](file:///Users/darshak/Documents/Project/Embroidery/Embroidery_frontend/docs/frontend-code-structure.md)

---

## 1. Executive Summary

This plan defines the architecture, ERP Admin Dashboard UI/UX, role-based navigation, API integration layer, and complete page-by-page specification to upgrade **Embroidery Pro (`Salary_management`)** from a local/Firestore client into a **multi-role, server-authoritative ERP Flutter application** powered by `Embroidery_backend`.

Key upgrades:
- **Zero Direct Firestore Dependency for Business Data**: All CRUD, financial math (`b1`/`b2`/`b3`, monthly payroll, carry-forward, account balances), and audit logs are driven by `Embroidery_backend` REST APIs (`/api/v1/*`).
- **3-Tier Role-Aware ERP Shell**:
  - `super_admin` → Platform & Tenant Admin Management ERP
  - `admin` → Full Factory ERP + Staff & Permission Management
  - `staff` → Permission-gated Factory ERP (`PermissionGuard` hides/disables unauthorized routes & buttons)
- **Responsive ERP Layout**: Collapsible Left Sidebar + Top Header Bar on Desktop/Tablet (`>= 900px`), Bottom Navigation + Drawer on Mobile (`< 900px`).

---

## 2. Role & Permission UI Matrix

| Role | Entry Shell | Visible Modules | Action Gating |
| :--- | :--- | :--- | :--- |
| **`super_admin`** | `SuperAdminShell` | Platform Overview, Admin Management, Admin Detail & Activity, Profile/Security | Full `/api/v1/superadmin/*` access; factory tenant routes hidden |
| **`admin`** | `ErpMainLayout` | Dashboard, Workers, Machines, Production, Attendance, Salary & Payroll, Advances, Bank Accounts, Cash/Bank Book, Activity Logs, **Staff & Permissions**, Settings, Backup & Sync | Full access to all tenant modules + `/api/v1/admin/staff/*` |
| **`staff`** | `ErpMainLayout` | Only modules where `<module>:view` is present in `user.permissions` | Buttons (`+ Add`, `Edit`, `Delete`, `Pay Salary`) gated by `<module>:create`, `:edit`, `:delete`, `salary:pay` |

---

## 3. Complete Page-by-Page Blueprint (23 Pages)

### Group A: Authentication & Security (4 Pages)
| # | Page / Screen | Purpose & UI | Backend API Endpoints |
| :--- | :--- | :--- | :--- |
| 1 | **`LoginScreen`** | ERP Split/Card Login with Email/Username + Password, Server URL config dialog, clear `SUBSCRIPTION_EXPIRED` / inactive account banners | `POST /api/v1/auth/login` |
| 2 | **`PinLoginScreen`** | 4/6-digit App Lock PIN pad + Biometric unlock (`local_auth`) + "Forgot PIN? Reset with Password" | `POST /api/v1/auth/pin/verify`, `POST /api/v1/auth/pin/reset-with-password`, `GET /api/v1/auth/me` |
| 3 | **`PinSetupScreen`** | First-time PIN setup or skip option after login | `POST /api/v1/auth/pin/set` |
| 4 | **`SecurityAccountScreen`** | Change Password, Change PIN, Logout current device, Logout all sessions | `POST /api/v1/auth/change-password`, `POST /api/v1/auth/pin/change`, `POST /api/v1/auth/logout`, `POST /api/v1/auth/logout-all` |

### Group B: SuperAdmin Platform ERP (`super_admin` only — 3 Pages)
| # | Page / Screen | Purpose & UI | Backend API Endpoints |
| :--- | :--- | :--- | :--- |
| 5 | **`SuperAdminDashboardScreen`** | Platform KPIs (Total Admins, Active vs Expired Tenants, Recent Platform Audit Feed) | `GET /api/v1/superadmin/admins`, `GET /api/v1/superadmin/activity` |
| 6 | **`AdminManagementScreen`** | ERP Data Table of Factory Admins: Create Admin (auto-provisions `tenant_<id>` schema), Search/Filter, Toggle Active/Inactive, Edit Subscription Validity (`valid_from` / `valid_until`), Reset Password, Delete Admin | `GET /api/v1/superadmin/admins`, `POST /api/v1/superadmin/admins`, `PATCH /api/v1/superadmin/admins/:id/status`, `PATCH /api/v1/superadmin/admins/:id/validity`, `POST /api/v1/superadmin/admins/:id/reset-password`, `DELETE /api/v1/superadmin/admins/:id` |
| 7 | **`AdminDetailScreen`** | Detailed Admin profile/settings editor + per-Admin Platform Activity Log timeline | `GET /api/v1/superadmin/admins/:id`, `PUT /api/v1/superadmin/admins/:id`, `GET /api/v1/superadmin/admins/:id/activity` |

### Group C: Admin — Staff & Permissions (`admin` only — 2 Pages)
| # | Page / Screen | Purpose & UI | Backend API Endpoints |
| :--- | :--- | :--- | :--- |
| 8 | **`StaffManagementScreen`** | Staff directory table: Create Staff user, Edit Staff details, Reset Password, Delete Staff | `GET /api/v1/admin/staff`, `POST /api/v1/admin/staff`, `GET /api/v1/admin/staff/:id`, `PUT /api/v1/admin/staff/:id`, `POST /api/v1/admin/staff/:id/reset-password`, `DELETE /api/v1/admin/staff/:id` |
| 9 | **`StaffPermissionsMatrixScreen`** | Interactive ERP Permission Matrix (rows = `workers`, `machines`, `production`, `attendance`, `advances`, `accounts`, `transactions`, `salary`, `dashboard`, `settings`, `activity`, `sync`; columns = `view`, `create`, `edit`, `delete`, `pay`) | `GET /api/v1/admin/staff/permissions`, `PUT /api/v1/admin/staff/:id/permissions` |

### Group D: Core Factory ERP (`admin` & permission-gated `staff` — 14 Pages)
| # | Page / Screen | Purpose & UI | Backend API Endpoints |
| :--- | :--- | :--- | :--- |
| 10 | **`ErpMainLayout`** | Responsive ERP Navigation Shell (role/permission-filtered sidebar, top bar with global month picker, tenant/role badge, quick refresh) | `GET /api/v1/auth/me`, `GET /api/v1/settings` |
| 11 | **`DashboardScreen`** | Executive ERP Overview: KPI cards (Total Workers, Active Machines, Monthly Stitches/Production, Total Advances, Net Payroll, Total Cash/Bank Balance) + Quick Action shortcuts + Combined Activity Feed | `GET /api/v1/dashboard?month=YYYY-MM`, `GET /api/v1/activity/combined` |
| 12 | **`WorkersScreen`** | Searchable/Filterable Worker ERP Table & Cards, Add/Edit Worker modal, Deactivate/Delete actions | `GET /api/v1/workers`, `POST /api/v1/workers`, `PUT /api/v1/workers/:id`, `PATCH /api/v1/workers/:id/deactivate`, `DELETE /api/v1/workers/:id` |
| 13 | **`WorkerDetailsScreen`** | Worker 360° profile, Monthly Salary Overrides editor, Worker Production & Salary breakdown | `GET /api/v1/workers/:id`, `PUT /api/v1/workers/:id/monthly-salaries`, `GET /api/v1/salary/worker/:id?month=YYYY-MM` |
| 14 | **`MachinesScreen`** | Machine cards & formula specs, Add/Edit Machine modal with **Live Bonus Formula Preview** calculator, Deactivate/Delete | `GET /api/v1/machines`, `POST /api/v1/machines/preview`, `POST /api/v1/machines`, `GET /api/v1/machines/:id`, `PUT /api/v1/machines/:id`, `PATCH /api/v1/machines/:id/deactivate`, `DELETE /api/v1/machines/:id` |
| 15 | **`ProductionScreen`** | Monthly Production Data Grid + Quick Entry Modal (1 entry/worker/date upsert), Filter by worker/machine/date, Edit/Delete, Drilldown to Worker Date-wise Production | `GET /api/v1/production?month=YYYY-MM`, `POST /api/v1/production`, `GET /api/v1/production/:id`, `PUT /api/v1/production/:id`, `DELETE /api/v1/production/:id` |
| 16 | **`AttendanceScreen`** | Dual-Mode Attendance ERP:<br>• **Daily Mode**: Date picker, Present / Absent / Half-Day (`0.5`) toggle & Bulk Mark All<br>• **Manual Monthly Mode**: Editable monthly attendance days table | `GET /api/v1/attendance/daily?date=YYYY-MM-DD`, `PUT /api/v1/attendance/daily/toggle`, `PUT /api/v1/attendance/daily/bulk`, `GET /api/v1/attendance/manual?month=YYYY-MM`, `PUT /api/v1/attendance/manual` |
| 17 | **`SalarySummaryScreen`** | Monthly Payroll ERP Table (`all` / `paid` / `unpaid` filter), Gross/Bonus/Advance/Net breakdown, **Pay Salary Modal** (select Cash/Bank account), Worker Detailed Breakdown sheet, PDF Payslip export | `GET /api/v1/salary/summary?month=YYYY-MM&status=...`, `GET /api/v1/salary/worker/:id?month=YYYY-MM`, `POST /api/v1/salary/pay` |
| 18 | **`AdvancesScreen`** | Worker Advances ledger table, Add/Edit/Delete Advance modal (syncs 1:1 debit transaction in Cash/Bank Book) | `GET /api/v1/advances?month=YYYY-MM`, `POST /api/v1/advances`, `GET /api/v1/advances/:id`, `PUT /api/v1/advances/:id`, `DELETE /api/v1/advances/:id` |
| 19 | **`BankAccountsScreen`** | Cash & Bank Accounts overview cards with authoritative server-calculated balances, Add/Edit/Delete account | `GET /api/v1/accounts`, `POST /api/v1/accounts`, `GET /api/v1/accounts/:id`, `PUT /api/v1/accounts/:id`, `DELETE /api/v1/accounts/:id` |
| 20 | **`CashBankBookScreen`** | Full Cash & Bank Ledger table (Credit/Debit filter, Account filter, Month filter), Add/Edit/Delete transaction modal, PDF export | `GET /api/v1/transactions?month=YYYY-MM`, `POST /api/v1/transactions`, `GET /api/v1/transactions/:id`, `PUT /api/v1/transactions/:id`, `DELETE /api/v1/transactions/:id` |
| 21 | **`ActivityLogsScreen`** | Tabbed Audit Trail: (1) Tenant Audit Logs, (2) Combined Production & Advance Activity Feed | `GET /api/v1/activity`, `GET /api/v1/activity/combined?month=YYYY-MM` |
| 22 | **`SettingsHubScreen`** | Own Profile editor, Personal Preferences (Theme, Language EN/GU/HI), Factory Attendance Settings (Daily vs Manual mode, Half-day rules), App Lock & Security | `GET/PUT /api/v1/profile`, `GET /api/v1/settings`, `PUT /api/v1/settings/personal`, `GET/PUT /api/v1/settings/factory` |
| 23 | **`BackupSyncScreen`** | Incremental Bootstrap Sync status, Export Full Tenant Backup JSON file, Restore Tenant Data from JSON | `GET /api/v1/sync/bootstrap`, `GET /api/v1/sync/export`, `POST /api/v1/sync/restore` |

---

## 4. Phased Implementation Roadmap

1. **Phase 1 — Core API & Auth Foundation**: `ApiConfig`, `ApiClient` (JWT + single-flight refresh), `SessionService`, `AuthApiService`, and updated `models.dart`.
2. **Phase 2 — Auth, PIN & ERP Shell (`ErpMainLayout`)**: Wire all 4 Auth/PIN screens + responsive ERP sidebar/topbar shell with RBAC permission filtering.
3. **Phase 3 — SuperAdmin & Admin Management Pages**: Build `SuperAdminDashboardScreen`, `AdminManagementScreen`, `AdminDetailScreen`, `StaffManagementScreen`, and `StaffPermissionsMatrixScreen`.
4. **Phase 4 — Core Factory Operations**: Upgrade `DashboardScreen`, `WorkersScreen`, `WorkerDetailsScreen`, `MachinesScreen`, `ProductionScreen`, and `AttendanceScreen` to REST APIs.
5. **Phase 5 — Payroll, Finance & System Pages**: Upgrade `SalarySummaryScreen`, `AdvancesScreen`, `BankAccountsScreen`, `CashBankBookScreen`, `ActivityLogsScreen`, `SettingsHubScreen`, and `BackupSyncScreen`.
6. **Phase 6 — Verification**: Run `flutter analyze` and `flutter test` with zero errors.
