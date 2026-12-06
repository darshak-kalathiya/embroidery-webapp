# Embroidery Pro — Flutter ERP Admin & Factory Management Frontend

Production-grade **Flutter** ERP Admin Dashboard & Multi-Role Client for **Embroidery Pro (`Salary_management`)**, powered by **[Embroidery_backend](file:///Users/darshak/Documents/Project/Embroidery/Embroidery_backend)** REST APIs.

> **Project Status:** Blueprint & Documentation Ready — **3-Tier Role System (`super_admin` → `admin` → `staff`)** & **Responsive ERP Dashboard UI**

---

## Documentation Map

- **[plan.md](file:///Users/darshak/Documents/Project/Embroidery/Embroidery_frontend/docs/plan.md)** — Master Frontend ERP Plan: 3-tier role UI adaptation, API integration architecture, complete 23-page blueprint mapped to `Embroidery_backend` endpoints, and phased implementation roadmap.
- **[frontend-code-structure.md](file:///Users/darshak/Documents/Project/Embroidery/Embroidery_frontend/docs/frontend-code-structure.md)** — Flutter ERP Code Structure & Conventions: directory layout, `ApiClient` (JWT + refresh token lock), RBAC `PermissionGuard`, responsive `ErpMainLayout`, and theming guidelines.

---

## Role-Based ERP Views

1. **`super_admin`** (Platform Owner)
   - Dedicated Platform ERP: Admin directory, Tenant schema provisioning (`POST /api/v1/superadmin/admins`), subscription validity management (`valid_from` / `valid_until`), active/inactive toggle, and platform audit logs.
2. **`admin`** (Factory Owner)
   - Full Factory ERP Dashboard + **Staff & Granular Permissions Management** (`/api/v1/admin/staff/*`) + all 12 operational & financial modules.
3. **`staff`** (Permission-Gated Sub-User)
   - Dynamic ERP sidebar and action buttons (`Create`, `Edit`, `Delete`, `Pay Salary`) gated by assigned `module:action` permissions from `/api/v1/auth/me`.

---

## Tech Stack & Backend Alignment

- **Framework:** Flutter (Dart SDK `^3.11.4`) — Desktop, Web, Tablet, and Mobile responsive ERP layout
- **Networking:** `http` (`ApiClient` with JWT Bearer + automatic `/api/v1/auth/refresh`)
- **Local Storage:** `shared_preferences` (session tokens, theme, language, app lock state)
- **Localization:** `intl` + `flutter_localizations` (English, Gujarati `gu`, Hindi `hi`)
- **Exports & Auth:** `pdf`, `printing`, `share_plus`, `pinput`, `local_auth`
- **Backend API Base:** `http://localhost:5050/api/v1` (see `Embroidery_backend/docs/postman/Embroidery_Pro_Backend.postman_collection.json`)
