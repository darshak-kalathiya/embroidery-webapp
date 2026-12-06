# Frontend Code Structure & ERP Architecture Blueprint

This document defines the Flutter client architecture for **Embroidery Pro (`Salary_management`)** when integrating with `Embroidery_backend`.

---

## 1. Directory Layout (`lib/`)

```text
lib/
├── main.dart                          # App bootstrap, theme, localization, initial route gate
├── core/
│   ├── api/
│   │   ├── api_config.dart            # Base URL (dev/prod/emulator), timeouts, API prefix
│   │   ├── api_client.dart            # http wrapper, Bearer JWT injection, 401 refresh lock
│   │   └── api_exception.dart         # Typed error mapping (statusCode, errorCode, fieldErrors)
│   ├── auth/
│   │   ├── session_service.dart       # Persist access/refresh tokens, AuthUser, permissions
│   │   └── permission_guard.dart      # Helper & Widget: hasPermission('workers:create')
│   └── theme/
│       └── erp_theme.dart             # Light/Dark ERP color tokens, card/table styles, GoogleFonts
├── models/
│   ├── auth_models.dart               # AuthUser, LoginResponse, PermissionItem
│   ├── superadmin_models.dart         # AdminAccount, PlatformActivityLog
│   ├── staff_models.dart              # StaffMember, StaffPermissionAssignment
│   └── factory_models.dart            # Worker, Machine, ProductionEntry, Advance, BankAccount,
│                                      # CashBankTransaction, SalarySummary, DashboardMetrics
├── services/
│   ├── auth_api_service.dart          # /api/v1/auth/*
│   ├── superadmin_api_service.dart    # /api/v1/superadmin/*
│   ├── staff_api_service.dart         # /api/v1/admin/staff/*
│   ├── factory_api_service.dart       # /workers, /machines, /production, /attendance, /dashboard
│   ├── finance_api_service.dart       # /accounts, /advances, /transactions, /salary
│   └── system_api_service.dart        # /profile, /settings, /activity, /sync
├── widgets/
│   ├── erp_shell/
│   │   ├── erp_sidebar.dart           # Collapsible grouped navigation rail
│   │   ├── erp_topbar.dart            # Global month selector, role badge, search, profile menu
│   │   └── erp_kpi_card.dart          # Reusable ERP metric card
│   ├── permission_gate.dart           # Conditional renderer based on RBAC permission
│   └── modals/                        # Add/Edit Worker, Machine Preview, Production, Advance, Pay Salary
└── screens/
    ├── auth/                          # LoginScreen, PinLoginScreen, PinSetupScreen, SecurityAccountScreen
    ├── superadmin/                    # SuperAdminDashboardScreen, AdminManagementScreen, AdminDetailScreen
    ├── admin/                         # StaffManagementScreen, StaffPermissionsMatrixScreen
    ├── dashboard_screen.dart
    ├── workers_screen.dart
    ├── worker_details_screen.dart
    ├── machines_screen.dart
    ├── production_screen.dart
    ├── attendance_screen.dart
    ├── summary_screen.dart            # SalarySummaryScreen
    ├── advance_screen.dart
    ├── bank_accounts_screen.dart
    ├── cash_bank_book_screen.dart
    ├── recent_activity_screen.dart    # ActivityLogsScreen
    ├── settings/
    │   └── settings_hub.dart
    └── backup_sync_screen.dart
```

---

## 2. Networking & Token Refresh Pattern (`api_client.dart`)

1. Every authenticated request attaches `Authorization: Bearer <accessToken>` and `Content-Type: application/json`.
2. On `401 Unauthorized`:
   - `ApiClient` acquires a single-flight `Completer<bool>` lock so parallel dashboard calls only trigger **one** `POST /api/v1/auth/refresh` request.
   - If refresh succeeds, new `accessToken` + `refreshToken` are saved to `SessionService` and the original request is retried once.
   - If refresh fails (revoked/expired session), `SessionService.clear()` runs and the app navigates to `LoginScreen`.
3. On `403` with `SUBSCRIPTION_EXPIRED`, show the non-dismissible Subscription Expired notice with SuperAdmin contact info.

---

## 3. RBAC Permission Gating (`permission_guard.dart`)

- **`super_admin`**: Only sees Platform ERP routes (`/superadmin/*`) + Profile/Security.
- **`admin`**: `hasPermission(...)` always returns `true` for all tenant modules + Staff Management.
- **`staff`**: `hasPermission('module:action')` checks the `permissions` list returned by `POST /api/v1/auth/login` and `GET /api/v1/auth/me`.
- UI components wrap action buttons in `PermissionGate(permission: 'workers:create', child: ElevatedButton(...))` so unauthorized actions are cleanly hidden.

---

## 4. Responsive ERP Layout Breakpoints

- **Desktop / Wide Tablet (`width >= 900`)**: Persistent collapsible `ErpSidebar` (`240px` expanded / `72px` collapsed) + `ErpTopBar` + multi-column KPI grid & `DataTable` views.
- **Mobile (`width < 900`)**: `AppBar` + `Drawer` (full module list) + `NavigationBar` (top 4–5 modules) + card-based list views for touch ergonomics.
