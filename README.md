<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/hero-light.svg">
  <img src="./profile/assets/hero-dark.svg" alt="Cartell — Multi-Tenant Auto-Service Operating System &amp; Digital Vehicle Passport" width="100%">
</picture>

<br />

<h3><strong>Multi-Tenant Auto-Service Operating System &amp; Portable Digital Vehicle Passport</strong></h3>
<p><em>Unifying 30-second workshop invoicing, atomic inventory control, smart interval estimation, omnichannel SMS/Push CRM, 16 BI reports, and read-only AI diagnostics across Web, PWA, and Android.</em></p>

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/Django-5.1.15-092E20?style=flat-square&amp;logo=django&amp;logoColor=white" alt="Django 5.1.15" />
  <img src="https://img.shields.io/badge/DRF-3.17.2-A30000?style=flat-square&amp;logo=django&amp;logoColor=white" alt="Django REST Framework 3.17.2" />
  <img src="https://img.shields.io/badge/Next.js-15.1-090807?style=flat-square&amp;logo=nextdotjs&amp;logoColor=C9A02A" alt="Next.js 15.1" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5.7" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL 16" />
  <img src="https://img.shields.io/badge/Redis-7_(noeviction)-DC382D?style=flat-square&amp;logo=redis&amp;logoColor=white" alt="Redis 7" />
  <img src="https://img.shields.io/badge/Celery-5.7-37814A?style=flat-square&amp;logo=celery&amp;logoColor=white" alt="Celery 5.7" />
  <img src="https://img.shields.io/badge/Capacitor-8.5_(ir.cartell.app)-119EFF?style=flat-square&amp;logo=capacitor&amp;logoColor=white" alt="Capacitor 8.5" />
  <img src="https://img.shields.io/badge/Docker-6--Service_Compose-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker Compose" />
</p>

<p>
  <a href="#overview">Overview</a> &bull;
  <a href="#core-capabilities">Capabilities</a> &bull;
  <a href="#product-showcase">Showcase</a> &bull;
  <a href="#architecture--security">Architecture</a> &bull;
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#android-apk--cafe-bazaar">Android APK</a> &bull;
  <a href="#configuration--api">Configuration &amp; API</a> &bull;
  <a href="#development--quality-gates">Testing &amp; QA</a>
</p>

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Overview

**Cartell** *(historically named `chafri` in early repository paths, cookie keys, and Compose defaults)* is a production-oriented **B2B2C multi-tenant SaaS platform** engineered for Iranian oil-change centers, auto-service bays, and vehicle owners.

Instead of isolating service records inside offline desktop accounting tools or losing customer retention to paper notebooks, Cartell links **workshop operations** and **driver vehicle histories** through one unified full-stack system:

| Persona | Workspace | Core Mission |
| :--- | :--- | :--- |
| **Mechanic / Shop Owner** | `/mechanic` | Issue invoices in ~30 seconds, lock &amp; deduct stock atomically, run SMS/Push CRM campaigns, manage workshop wallet credits, and inspect 16 BI reports. |
| **Vehicle Owner / Driver** | `/customer` | Track cross-workshop vehicle service passports, inspect passwordless public digital invoices, receive mileage/date alerts, redeem discounts, and consult AI diagnostics. |
| **Platform Superadmin** | `/admin` | Govern multi-tenant workshops &amp; memberships, configure global SMS providers/patterns, manage checklist templates, audit platform settings, and review support top-ups. |
| **Public Guest** | `/invoices/[token]` | View itemized digital receipts, service checklists, and next-service odometer milestones via a 14-character unguessable token link without logging in. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Core Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>&#9889; 30-Second Atomic Invoicing</h3>
      <ul>
        <li><strong>Fast Lookup &amp; Prior Notes:</strong> Search by Iranian national license plate or customer phone; automatically surfaces <code>pending-notes</code> left from previous visits.</li>
        <li><strong>Interactive Service Checklists:</strong> Admin-defined <code>ChecklistTemplateItem</code> rows supporting <code>replaced</code>, <code>inspected</code>, and <code>topped_up</code> states.</li>
        <li><strong>Concurrency-Safe Stock Lock:</strong> Wraps invoice creation in <code>@transaction.atomic</code> with row-level <code>select_for_update()</code> stock validation and deduction across <code>pcs</code> and <code>liter</code> units.</li>
        <li><strong>Instant Digital Receipt:</strong> Mints a 14-character URL-safe <code>public_token</code> and dispatches omnichannel notifications post-commit.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>&#129517; Smart Interval Estimation &amp; Reminders</h3>
      <ul>
        <li><strong>2-Tier Pace Engine:</strong> <code>ServiceEstimationEngine</code> calculates daily driving pace from the previous invoice (clamped <code>10&ndash;400 km/day</code>) or falls back to <code>40 km/day</code> urban baseline, bounded between <code>20&ndash;180 days</code>.</li>
        <li><strong>Vehicle Tag Rules:</strong> Applies cumulative <code>CustomerTagReminderRule</code> day offsets (up to <code>-15 days</code>) on 2nd+ reminders while automatically syncing overdue vehicle tags.</li>
        <li><strong>Celery Beat Automation:</strong> Runs daily at <code>10:00 Asia/Tehran</code> with Redis <code>SET NX</code> day-locks and workshop-configurable reminder caps (<code>max_service_reminders</code>).</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>&#128230; 2-Tier Inventory &amp; 16 BI Reports</h3>
      <ul>
        <li><strong>Global + Workshop Taxonomy:</strong> Platform-wide root categories (<code>workshop=null</code>) paired with workshop-owned subcategories (<code>max depth 2</code>).</li>
        <li><strong>4-Level Low-Stock Inheritance:</strong> Resolves thresholds along <code>item &rarr; category &rarr; parent category &rarr; workshop settings &rarr; 5</code>, audited daily at <code>08:00 Asia/Tehran</code>.</li>
        <li><strong>16 Analytics Slugs:</strong> Covers gross profit, labor-vs-parts split, inventory valuation, dead stock (30d), fast-moving parts, oil-change intervals, retention, peak hours, and SMS ROI.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>&#128179; Immutable Wallet &amp; 5 SMS Providers</h3>
      <ul>
        <li><strong>Multi-Driver SMS Router:</strong> Pluggable adapters for <code>pishgam</code>, <code>mediana</code>, <code>farazsms</code>, <code>smsir</code>, and <code>mock</code> with delivery polling every 5 minutes and webhook support.</li>
        <li><strong>Dual-Channel CRM Campaigns:</strong> Launch pattern-bound SMS or app-notification campaigns with per-workshop cooldown enforcement and variable allowlists.</li>
        <li><strong>Ledger &amp; Bank Top-Ups:</strong> Atomic <code>WalletTransaction</code> ledger with <code>idempotency_key</code>, vouchers, negative workshop balance limits, and <code>az-iranian-bank-gateways</code> (<code>BMI</code>, <code>SEP</code>, <code>ZARINPAL</code>) plus manual support top-ups.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>&#129302; Role-Scoped AI Assistant (SSE)</h3>
      <ul>
        <li><strong>Streaming Tool-Calling:</strong> OpenAI SDK client (configured for OpenAI / 9Router compatible endpoints) streaming SSE events (<code>start</code>, <code>status</code>, <code>delta</code>, <code>vehicle_selection</code>, <code>done</code>).</li>
        <li><strong>Strict Read-Only Guardrails:</strong> Customer mode exposes <code>get_my_vehicles</code> and <code>get_vehicle_service_history</code>; Mechanic mode exposes 6 workshop-scoped tools (customers, invoices, inventory, financial summary, items breakdown, and shop-scoped vehicle history).</li>
        <li><strong>Context Budget &amp; Summarization:</strong> Automatically summarizes long threads once character budgets pass threshold and handles lazy multi-vehicle disambiguation.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>&#128241; Unified BFF, PWA &amp; Android APK</h3>
      <ul>
        <li><strong>Zero-Token-Leak BFF:</strong> Next.js 15 proxies browser calls through <code>/api/auth/*</code> and <code>/api/v1/[...path]</code>, keeping JWTs strictly inside <code>HttpOnly</code> cookies.</li>
        <li><strong>Dual-Audience PWA:</strong> Dedicated <code>mechanic.webmanifest</code> and <code>customer.webmanifest</code> plus <code>sw.js</code> offline shell precaching.</li>
        <li><strong>Capacitor 8 Native Shell:</strong> Single Android app (<code>ir.cartell.app</code>) with theme-locked WebView, FCM push routing, SMS Retriever OTP autofill, and Cafe Bazaar Pishkhan release automation.</li>
      </ul>
    </td>
  </tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Product Showcase

### Workshop Console Walkthrough (Real Captured Screens)

<div align="center">
  <img src="./profile/assets/workshop-tour.gif" alt="Cartell Workshop Console Walkthrough — Dashboard, New Invoice, Inventory, and BI Reports" width="100%" />
</div>

### Mobile Driver Passport, Public Receipt &amp; AI Assistant

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="./profile/assets/screenshots/customer-home-mobile.png" alt="Cartell Driver Home Mobile" width="230" />
      <br />
      <sub><strong>Driver Garage (<code>/customer</code>)</strong><br />Next service km &amp; consumable timeline</sub>
    </td>
    <td align="center" width="33%">
      <img src="./profile/assets/screenshots/public-invoice-mobile.png" alt="Cartell Public Digital Invoice" width="230" />
      <br />
      <sub><strong>Public Receipt (<code>/invoices/[token]</code>)</strong><br />10-point checklist &amp; thermal bill</sub>
    </td>
    <td align="center" width="33%">
      <img src="./profile/assets/screenshots/chat-assistant-mobile.png" alt="Cartell AI Assistant Mobile" width="230" />
      <br />
      <sub><strong>AI Assistant (<code>/chat</code>)</strong><br />Role-scoped diagnostic &amp; history queries</sub>
    </td>
  </tr>
</table>
</div>

<details>
<summary><strong>Inspect Full-Resolution Desktop Workshop Views (4 Screenshots)</strong></summary>
<br />
<table>
  <tr>
    <td width="50%" align="center">
      <img src="./profile/assets/screenshots/mechanic-dashboard.png" alt="Workshop Dashboard" width="100%" />
      <sub><strong>Workshop Dashboard (<code>/mechanic</code>)</strong> — Period KPIs, revenue chart, top parts &amp; recent invoices</sub>
    </td>
    <td width="50%" align="center">
      <img src="./profile/assets/screenshots/mechanic-invoice-new.png" alt="New Invoice Builder" width="100%" />
      <sub><strong>Invoice Issuance (<code>/mechanic/invoices/new</code>)</strong> — Quick frequent items, odometer &amp; service checklist</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./profile/assets/screenshots/mechanic-inventory.png" alt="Workshop Inventory" width="100%" />
      <sub><strong>2-Tier Inventory (<code>/mechanic/inventory</code>)</strong> — Category tree filters, stock levels &amp; low-stock alerts</sub>
    </td>
    <td width="50%" align="center">
      <img src="./profile/assets/screenshots/mechanic-reports.png" alt="Workshop BI Reports" width="100%" />
      <sub><strong>BI Reports Hub (<code>/mechanic/reports</code>)</strong> — 16 categorized profitability, inventory &amp; retention reports</sub>
    </td>
  </tr>
</table>
</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Architecture &amp; Security

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/architecture-light.svg">
  <img src="./profile/assets/architecture-dark.svg" alt="Cartell System Architecture and Security Boundaries" width="100%">
</picture>
</div>

### Atomic Service &amp; Estimation Pipeline

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/invoice-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/invoice-flow-light.svg">
  <img src="./profile/assets/invoice-flow-dark.svg" alt="Cartell Atomic Invoice and Estimation Pipeline" width="100%">
</picture>
</div>

### Security &amp; Multi-Tenancy Highlights

1. **BFF Cookie Vault &amp; Concurrent Refresh Lock (`frontend/src/lib/server/proxy.ts`, `frontend/src/lib/server/env.ts`):**
   - Raw JWTs (`access`: 60m, `refresh`: 7d with rotation + blacklist) never enter `localStorage`; they live in `HttpOnly` cookies (`chafri_access`, `chafri_refresh`, `chafri_workshop`).
   - Mutating requests undergo `assertCsrf()` (`Sec-Fetch-Site`, `Origin`, `Referer`) and forward real client IPs via `X-Forwarded-For` so Django's `5/minute` OTP throttle isolates per user rather than collapsing onto the Next.js container IP.
   - An in-flight `pendingRefreshes` cache (retained for `3000 ms` post-resolution) deduplicates parallel SWR token refreshes so SimpleJWT `BLACKLIST_AFTER_ROTATION=True` never triggers session eviction bursts.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser / Capacitor WebView
    participant MW as Next.js Edge Middleware
    participant BFF as Next.js BFF (/api/v1 & /api/auth)
    participant API as Django DRF + SimpleJWT

    Client->>MW: Navigate /mechanic/* (chafri_access cookie)
    MW->>MW: decodeJwt() unverified role-hint redirect only
    Client->>BFF: Parallel SWR fetches + mutative POST
    BFF->>BFF: assertCsrf(Origin / Referer / Sec-Fetch-Site)
    BFF->>API: Bearer access_token + X-Workshop-Id + X-Forwarded-For
    alt Access expired (401)
        BFF->>BFF: Deduplicate via pendingRefreshes Map (3s window)
        BFF->>API: POST /auth/refresh/ {refresh}
        API-->>BFF: Rotated {access, refresh} + blacklist old token
        BFF->>API: Retry upstream request with new Bearer
        BFF-->>Client: Set-Cookie HttpOnly rotated tokens + response
    else Valid access
        API-->>BFF: 200 OK (Tenant-scoped payload)
        BFF-->>Client: JSON / SSE stream
    end
```

2. **Multi-Tenancy with Portable Vehicle Passports (`backend/apps/workshops/tenancy.py`, `backend/apps/customers/models.py`):**
   - `WorkshopContextMiddleware` resolves the active shop from `X-Workshop-Id` (injected by the BFF from `chafri_workshop`) and verifies `WorkshopMembership` (`owner` or `staff`).
   - Workshop commercial data (invoices, inventory items, `WorkshopCustomer.notes`, discounts, SMS campaigns) is strictly partitioned per workshop.
   - `Vehicle` records are plate-unique across the platform with a database `UniqueConstraint` (`unique_active_vehicle_owner`) guaranteeing one active owner at a time, while `CustomerVehicle` preserves the driver's cross-workshop service history under `/customer/services`.
3. **Frontend Panel Isolation (`frontend/.eslintrc.json`):**
   - ESLint `no-restricted-imports` rules forbid cross-panel page/component leakage between `(customer)`, `(mechanic)`, `(admin)`, and `auth`.
4. **Hardened Production Settings (`backend/config/settings/production.py`, `frontend/next.config.js`):**
   - Production refuses `LocMemCache` (requires Redis) and unconditionally disables `ENABLE_TEST_OTP`, while Next.js injects `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Permissions-Policy`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Tech Stack

| Layer | Technologies &amp; Verified Versions |
| :--- | :--- |
| **Backend Core** | Python `3.12`, Django `5.1.15`, Django REST Framework `3.17.2`, SimpleJWT `5.5.1`, `django-filter` `24.3`, `drf-spectacular` `0.30.0`, Gunicorn (`gthread`) + WhiteNoise |
| **Frontend &amp; BFF** | Next.js `^15.1.0` (`output: "standalone"`), React `^19.0.0`, TypeScript `^5.7.2`, Tailwind CSS `^3.4.16`, SWR `^2.5.0`, Framer Motion `^11.15.0`, GSAP `^3.15.0`, Recharts `^2.15.0`, `jose` `^5.9.6`, Lucide React |
| **Data &amp; Async** | PostgreSQL `16-alpine` (Prod) / SQLite (Local Dev), Redis `7-alpine` (`--maxmemory-policy noeviction`), Celery `5.7.0` + Celery Beat (`Asia/Tehran`) |
| **Mobile &amp; PWA** | Capacitor `^8.5.0` (`ir.cartell.app`, `minSdk 24`, `targetSdk 36`), `@capacitor/push-notifications`, `@capawesome/capacitor-android-sms-retriever`, WebPush VAPID (`pywebpush`), Service Worker (`sw.js`) |
| **Integrations** | `openai` SDK (SSE tool-calling), `az-iranian-bank-gateways` `2.3.4`, `firebase-admin` `6.9.0`, `farazsms`, `smsir-python`, `mediana`, `pishgam`, `jdatetime` |
| **Tooling &amp; QA** | Docker Compose, `pip-tools`, `pytest` + `pytest-django`, Vitest `^3.2.7`, Playwright `^1.62.1`, Black, Ruff, `detect-secrets`, Commitizen |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Quick Start

> [!IMPORTANT]
> Before starting any mode, copy `.env.example` to `.env` and replace `DJANGO_SECRET_KEY`, `POSTGRES_PASSWORD`, and `REDIS_PASSWORD`. Never commit `.env` or secret files under `secrets/`.

### Option A: Docker Compose — Production Stack (Default)

Exposes only `127.0.0.1:3000` (Next.js BFF) and `127.0.0.1:8000` (Django/Gunicorn). PostgreSQL 16 and Redis 7 remain private inside the Docker network.

```bash
cp .env.example .env
# Edit .env (set DJANGO_SECRET_KEY, POSTGRES_PASSWORD, REDIS_PASSWORD, DJANGO_SETTINGS_MODULE=config.settings.production)

# Optional: configure Iran package/registry mirrors in docker/mirrors.env and pull base images
./docker/pull-base-images.sh

# Build and launch all 6 services (db, redis, web, celery_worker, celery_beat, frontend)
docker compose up -d --build

# Optional (first run only): seed demo workshops, vehicles, inventory & invoices
docker compose exec web python manage.py seed_demo
```

For zero-downtime production updates (background image builds, isolated migrations, healthcheck-gated container swaps without touching volumes):

```bash
./deploy.sh                  # Full stack deploy
./deploy.sh --frontend-only  # Rebuild & swap frontend only
./deploy.sh --backend-only   # Rebuild web/celery & apply migrations
./deploy.sh --no-logs        # Skip tailing container logs after deploy
```

### Option B: Docker Compose — Development Stack (Hot Reload)

Mounts `./backend` and `./frontend` with polling-enabled Next.js Fast Refresh:

```bash
cp .env.example .env
docker compose -f docker-compose.dev.yml up --build

# Seed demo or QA datasets
docker compose -f docker-compose.dev.yml exec web python manage.py seed_demo
docker compose -f docker-compose.dev.yml exec web python manage.py seed_qa_dataset
```

### Option C: Local Native Development (No Docker / SQLite)

Use the built-in cross-platform runners from the repository root (`npm run dev` invokes `dev.ps1` on Windows):

<details>
<summary><strong>Windows (<code>dev.ps1</code>), Linux/macOS (<code>dev.sh</code>), and Manual Setup Commands</strong></summary>

```powershell
# Windows PowerShell — run both Django (SQLite) & Next.js concurrently
.\dev.ps1 -Sqlite

# Run individual sides or launch in separate console windows
.\dev.ps1 -Back -Sqlite
.\dev.ps1 -Front -SkipNpm
.\dev.ps1 -Sqlite -SeparateWindows
```

```bash
# Linux / macOS
./dev.sh --sqlite
./dev.sh --back --sqlite
./dev.sh --front --skip-npm
```

**Manual setup:**

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt -r backend/requirements-dev.txt

export USE_SQLITE=1
export DJANGO_SECRET_KEY="dev-secret-key-cartell-change-in-prod-32chars"
cd backend
python manage.py migrate
python manage.py seed_demo
python manage.py runserver 0.0.0.0:8000
```

In a second terminal:

```bash
cd frontend
npm install
API_URL=http://localhost:8000/api/v1 npm run dev
```

</details>

### Seeded Demo Accounts (`seed_demo`)

After running `python manage.py seed_demo`, sign in at `http://localhost:3000`:

| Role | Phone | Password | Redirect Route | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Platform Admin** | `09129999999` | `123456` | `/admin` | `is_staff=True`, `is_superuser=True` |
| **Workshop Mechanic** | `09120000000` | `123456` | `/mechanic` | Owner of primary seeded workshop (`alpha-shop`) |
| **Vehicle Customer** | `09121111111` | `123456` | `/customer` | Seeded customer with vehicles &amp; service history |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Android APK &amp; Cafe Bazaar

Cartell ships a single Capacitor 8 Android shell (`ir.cartell.app`, `minSdk 24`, `targetSdk 36`) in **Remote URL mode** (`frontend/capacitor.config.ts`). The WebView loads the hosted HTTPS Next.js BFF (`https://app.cartellapp.ir` by default) so UI updates ship immediately without store re-review, while native plugins bridge **FCM Push Notifications**, **SMS User Consent / Retriever OTP autofill**, **StatusBar**, and **in-app WebView theme locking** (`MainActivity.java` + `LaunchGate.java`).

> [!NOTE]
> `webDir` points to the lightweight `frontend/android-www` offline/VPN shell (not `frontend/public/`) so web media is not duplicated inside the APK.

### Prerequisites

- **JDK 21** and Android Studio SDK (`frontend/android/local.properties`)
- **HTTPS hosting** on production frontend (`COOKIE_SECURE=true` required for WebView `HttpOnly` cookies)
- **Firebase credentials** (gitignored): `frontend/android/app/google-services.json` and host-mounted Firebase Admin service account JSON (`/etc/chafri/secrets/firebase-service-account.json` &rarr; `/app/secrets/firebase-service-account.json`)
- **Release signing** (gitignored): generated once via `bash frontend/scripts/create-release-keystore.sh` (or `.ps1`)

### Build &amp; Store Release Commands

```bash
# 1. Verify JDK, Android SDK, keystore, and Firebase config
cd frontend
npm run android:doctor

# 2. Build Debug APK (or target local dev / Android emulator)
./build-apk.sh                    # Debug APK -> https://app.cartellapp.ir
./build-apk.sh -Local -Install    # LAN IP + adb install
./build-apk.sh -Emulator -Install # 10.0.2.2:3000 + adb install
# Windows equivalent: npm run build:apk (or .\build-apk.ps1 -Doctor / -Release / -Bundle)

# 3. Signed & minified Release APK (Cafe Bazaar / Myket) or AAB (Google Play)
./build-apk.sh -Release -BumpVersion -y
./build-apk.sh -Bundle -y

# 4. Upload Release APK to Cafe Bazaar Pishkhan API (requires CAFEBAZAAR_PISHKHAN_API_SECRET in .env)
./upload-bazaar-apk.sh --commit
```

<details>
<summary><strong>FCM Push Notification Verification Steps</strong></summary>

1. Build and install an APK compiled with `frontend/android/app/google-services.json`.
2. Ensure `.env` sets `FCM_PROJECT_ID`, `FCM_SERVICE_ACCOUNT_FILE`, and `FCM_SECRETS_HOST_PATH`, then recreate `web`, `celery_worker`, and `celery_beat`.
3. Log in inside the app and grant notification permission.
4. Dispatch a test push from the server:

```bash
docker compose exec web python manage.py send_test_push --phone 09XXXXXXXXX
```

*(Note: Android Force Stop prevents FCM delivery until the user re-opens the app — standard Android OS behavior.)*

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Configuration &amp; API

<details>
<summary><strong>Environment Variables Reference (<code>.env.example</code>)</strong></summary>

| Group | Key Variables | Purpose / Notes |
| :--- | :--- | :--- |
| **Core &amp; Security** | `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_SETTINGS_MODULE`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_USE_HTTPS`, `DJANGO_CORS_ALLOWED_ORIGINS`, `DJANGO_CSRF_TRUSTED_ORIGINS` | Include public frontend hostnames in `DJANGO_ALLOWED_HOSTS` (Next rewrites `/media/*` upstream). |
| **JWT &amp; BFF** | `JWT_ACCESS_MINUTES` (`60`), `JWT_REFRESH_DAYS` (`30` in `.env.example` / default `7` in `base.py`), `API_URL`, `PUBLIC_FRONTEND_URL`, `COOKIE_SECURE`, `TRUSTED_ORIGINS` | `API_URL` is server-only (`http://web:8000/api/v1` inside Compose). |
| **Database &amp; Redis** | `USE_SQLITE`, `POSTGRES_*`, `REDIS_PASSWORD`, `REDIS_URL` (`/2`), `CELERY_BROKER_URL` (`/0`), `CELERY_RESULT_BACKEND` (`/1`), `CACHE_ENV_PREFIX` | Production enforces Redis (`LocMemCache` is rejected when `DEBUG=False`). |
| **OTP Auth** | `OTP_CODE_LENGTH` (`6`), `OTP_TTL_SECONDS` (`120`), `OTP_RESEND_COOLDOWN_SECONDS` (`60`), `OTP_MAX_ATTEMPTS` (`5`), `OTP_DAILY_LIMIT` (`10`), `ENABLE_TEST_OTP` | `IS_PRODUCTION=True` hard-disables `ENABLE_TEST_OTP` regardless of `.env`. |
| **SMS Providers** | `SMS_PROVIDER` (`mock` \| `pishgam` \| `mediana` \| `farazsms` \| `smsir`), `SMS_WEBHOOK_SECRET`, `SMS_REFUND_ENABLED` (`0`), provider keys &amp; template IDs | Pattern IDs can also be managed dynamically in `PlatformSettings` from `/admin`. |
| **AI Chatbot** | `CHATBOT_ENABLED`, `CHATBOT_LLM_BASE_URL`, `CHATBOT_LLM_API_KEY`, `CHATBOT_LLM_MODEL`, `CHATBOT_THROTTLE_RATE` (`20/min`), `CHATBOT_SUMMARY_*` | OpenAI-compatible chat completions endpoint with SSE streaming. |
| **Wallet &amp; Gateways** | `WORKSHOP_WALLET_NEGATIVE_LIMIT_TOMAN`, `AZ_DEFAULT_BANK` (`BMI`), `AZ_BMI_*`, `AZ_SEP_*`, `AZ_ZARINPAL_*` | Powers workshop wallet top-up packages via `az-iranian-bank-gateways`. |
| **Push &amp; Distribution** | `FCM_PROJECT_ID`, `FCM_SERVICE_ACCOUNT_FILE_PATH`, `FCM_SECRETS_HOST_PATH`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `CAFEBAZAAR_PISHKHAN_API_SECRET` | Generate VAPID keys via `python backend/manage.py generate_vapid_keys`. |

</details>

<details>
<summary><strong>API Namespaces, Celery Beat Schedules &amp; AI Read-Only Tool Registry</strong></summary>

### REST API Namespaces (`backend/config/api_urls.py`, base `/api/v1/`)

- **OpenAPI / Swagger / Redoc:** `/api/v1/schema/`, `/api/v1/docs/`, `/api/v1/redoc/` *(restricted to `IsAdminUser`)*
- **Auth &amp; Admin Core (`apps.accounts`):** `/auth/{token,refresh,logout,register,me}`, `/auth/otp/{send,verify}`, `/auth/password/{forgot,reset}`, `/auth/phone/change/{send,verify}`, `/admin/*`
- **Workshops (`apps.workshops`):** `/workshops/`, `/workshops/{id}/settings/`, `/workshops/{id}/toggle-mechanic-reminder/`
- **Customers &amp; Vehicles (`apps.customers`):** `/mechanic/{customers,vehicles,customer-vehicles,customer-tags}/*`, `/customer/{home,invoices,workshops,vehicles}/*`
- **Catalog &amp; Inventory (`apps.catalog`):** `/catalog/vehicles/*`, `/catalog/inventory-units/`, `/mechanic/{inventory-categories,inventory-items,media-assets}/*`
- **Invoicing &amp; Checklists (`apps.invoicing`):** `/mechanic/invoices/*`, `/public/invoices/{token}/`, `/admin/checklist-templates/*`
- **Wallet &amp; Payments (`apps.wallet`, `apps.payment`):** `/wallets/{me,transactions,redeem-voucher}/`, `/payments/{initiate,callback,support-request}/`, `/payments/admin/*`
- **Alerts, Notifications &amp; SMS (`apps.alerts`, `apps.notifications`):** `/notifications/*`, `/mechanic/{sms-patterns,sms-campaigns,sms-logs}/*`, `/sms/webhook/delivery/*`
- **Reports (`apps.reports`):** `/mechanic/dashboard/`, `/mechanic/reports/`, `/mechanic/reports/overview/`, `/mechanic/reports/{slug}/`
- **AI Chatbot (`apps.chatbot`):** `/chat/sessions/`, `/chat/sessions/{session_id}/messages/` (SSE), `/chat/sessions/{session_id}/select-vehicle/`

### Celery Beat Cron Schedule (`backend/config/celery.py`, `Asia/Tehran`)

| Schedule | Task | Behavior |
| :--- | :--- | :--- |
| Daily `08:00` | `apps.catalog.tasks.check_low_stock` | Scans active inventory items against 4-level low-stock thresholds. |
| Daily `10:00` | `apps.alerts.tasks.send_daily_service_reminders_task` | Guarded by Redis `SET NX` lock; syncs overdue tags and dispatches reminders across workshop channels. |
| Every `5 min` | `apps.notifications.tasks.poll_sms_delivery_statuses_task` | Polls gateway delivery states for recently sent SMS logs. |

### AI Chatbot Read-Only Tool Registry (`backend/apps/chatbot/tools.py`)

- **Customer Role:** `get_my_vehicles`, `get_vehicle_service_history`
- **Mechanic Role:** `get_workshop_customers`, `get_workshop_invoices`, `get_workshop_inventory`, `get_workshop_financial_summary`, `get_workshop_items_breakdown`, `get_vehicle_service_history`

</details>

<details>
<summary><strong>16 Built-In Business Intelligence Reports (<code>apps/reports/services.py</code>)</strong></summary>

| Category | Slugs |
| :--- | :--- |
| **Financial &amp; Profitability** | `gross-profit`, `labor-vs-parts`, `discounts-summary`, `average-ticket` |
| **Inventory &amp; Parts** | `inventory-valuation`, `stock-turnover`, `dead-stock`, `fast-moving-parts` |
| **Services &amp; Technical** | `services-breakdown`, `checklist-insights`, `oil-change-intervals` |
| **Customers &amp; Fleet** | `customer-retention`, `top-customers`, `fleet-models` |
| **Reminders &amp; SMS** | `reminders-conversion`, `sms-delivery` |
| **Productivity &amp; Timing** | `peak-hours` |

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Project Structure

```text
Chafri/
├── backend/                     # Django 5.1 + DRF + Celery core API
│   ├── apps/
│   │   ├── accounts/            # Custom phone User, OTP service, JWT auth, Admin APIs, seed commands
│   │   ├── alerts/              # Service alerts, tag-rule offsets & daily Celery reminder engine
│   │   ├── catalog/             # 2-tier InventoryItemCategory, InventoryItem, MediaAsset, VehicleCatalog
│   │   ├── chatbot/             # OpenAI SDK SSE streaming, session summarization & read-only tools
│   │   ├── common/              # Soft-delete BaseModel, Redis cache_support, throttles, Jalali helpers
│   │   ├── customers/           # Customer, Vehicle, CustomerVehicle, WorkshopCustomer, tags & rules
│   │   ├── discount/            # Workshop-scoped promo codes & redemption tracking
│   │   ├── invoicing/           # Atomic Invoice, InvoiceItem, ChecklistTemplateItem & 2-tier estimator
│   │   ├── notifications/       # In-App, FCM/WebPush & 5 SMS providers + campaigns + webhooks
│   │   ├── payment/             # az-iranian-bank-gateways & manual support top-up approvals
│   │   ├── platform/            # Singleton PlatformSettings, audit logs & promotional banners
│   │   ├── reports/             # Mechanic dashboard + 16 categorized BI report selectors
│   │   ├── wallet/              # Immutable WalletTransaction ledger, vouchers & packages
│   │   └── workshops/           # Workshop, WorkshopMembership, WorkshopSettings & tenancy middleware
│   ├── config/                  # URLs, ASGI/WSGI, Celery Beat config, base/local/production settings
│   ├── Dockerfile
│   ├── entrypoint.sh            # Runs migrate, collectstatic, optional seed_demo & Gunicorn
│   ├── requirements.in          # Direct production dependency intent (pip-tools)
│   └── requirements.txt         # Pinned production lockfile used by Docker
├── frontend/                    # Canonical Next.js 15.1 Unified BFF + PWA + Capacitor 8 shell
│   ├── android/                 # Native Gradle project (ir.cartell.app, MainActivity & LaunchGate)
│   ├── android-www/             # Minimal offline/VPN native shell assets
│   ├── docs/                    # Frontend architecture, auth, hub & admin design specs
│   ├── public/                  # Icons, 3D assets, WebP graphics, dual PWA manifests & sw.js
│   ├── scripts/                 # Android APK builders, PWA & WebView smoke tests
│   ├── src/
│   │   ├── app/                 # (auth), (customer), (mechanic), (admin), (hub), /chat, /invoices/[token], /api/*
│   │   ├── components/          # Role-isolated UI modules + shared PanelShell, plate & phone inputs
│   │   ├── lib/                 # Server BFF proxy/CSRF/cookies, SWR keys, native platform bridge
│   │   └── modules/             # Modular notifications & Iranian phone operator engines
│   ├── capacitor.config.ts
│   ├── Dockerfile.prod          # Multi-stage standalone Node 22 Alpine build
│   └── next.config.js           # Security headers (CSP), /media rewrites & image caching
├── docker/                      # Mirror-aware install scripts (DOCKER-MIRROR.md)
├── docs/                        # Engineering plans, QA reports & security audits
├── deploy.sh                    # Zero-downtime production deployment script
├── dev.ps1 / dev.sh / dev.bat   # Cross-platform local dev runners
├── build-apk.sh / build-apk.ps1 # Android Debug / Release APK & AAB build pipelines
├── upload-bazaar-apk.sh         # Cafe Bazaar Pishkhan release uploader
├── docker-compose.yml           # 6-service production topology (default)
└── docker-compose.dev.yml       # Development compose with source bind mounts & HMR
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Development &amp; Quality Gates

### Backend &amp; Frontend Test Suites

```bash
# Backend Django test suite (in-memory SQLite + eager Celery configured automatically)
pytest

# Frontend unit tests, TypeScript check, and ESLint panel-isolation checks
cd frontend
npm test
npm run typecheck
npm run lint
```

Additional frontend verification scripts in `frontend/package.json` include `npm run test:pwa`, `npm run test:pwa:browser`, `npm run test:pwa:offline`, `npm run test:auth:webview`, and `npm run test:push:paths`.

### Python Dependency Locking (`pip-tools`)

Docker builds install strictly from `backend/requirements.txt`. Do not edit `.txt` lockfiles manually:

```bash
pip-compile --allow-unsafe --no-emit-options --strip-extras \
  --output-file=backend/requirements.txt backend/requirements.in
pip-compile --allow-unsafe --no-emit-options --strip-extras \
  --output-file=backend/requirements-dev.txt backend/requirements-dev.in
```

### Pre-Commit Hooks (`.pre-commit-config.yaml`)

```bash
pre-commit install && pre-commit install --hook-type commit-msg
pre-commit run --all-files
```

Enforces trailing-whitespace/LF checks, `1024 KB` max file size, `detect-secrets` baseline verification, `black`, `ruff` (with Google-style docstrings), `manage.py check`, `makemigrations --check --dry-run`, frontend ESLint &amp; TypeScript checks, and Conventional Commits via Commitizen.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Known Limitations &amp; Engineering Notes

- **Remote URL Offline Constraint:** Because the Capacitor 8 Android shell loads the hosted Next.js BFF over HTTPS, creating invoices or mutating state requires network connectivity; offline launches fall back to `frontend/android-www/native-shell/offline.html` / `/offline`.
- **Direct Invoice Online Payment Disabled:** `Invoice.PaymentMethod.ONLINE` is currently commented out in `backend/apps/invoicing/models.py`; workshop invoices record `cash` settlement while `az-iranian-bank-gateways` powers workshop/customer wallet top-ups.
- **Power Outage Endpoint Stub:** `GET /api/v1/mechanic/power-outages/` in `backend/apps/reports/views.py` currently returns placeholder data pending external utility API integration.
- **SMS Failure Refund Flag:** Failed campaign SMS wallet refund logic exists in `backend/apps/notifications/services/sms_refund.py` and defaults to off (`SMS_REFUND_ENABLED=0`).
- **Single-Node Refresh Deduplication:** The `pendingRefreshes` map in `frontend/src/lib/server/proxy.ts` coordinates concurrent JWT refreshes within one Node.js container; scaling horizontally across multiple frontend replicas requires sticky sessions or a shared Redis lock.
- **Legacy Folder &amp; Open Routing Notes:** `client-frontend/` contains only a legacy `package-lock.json` and is retired in favor of `frontend/` on `:3000`. Note also that on current `main`, `frontend/src/app/layout.tsx` sets `dir="ltr"` at the root `<html>` tag (with `dir="rtl"` applied inside panel layouts) and `frontend/next.config.js` retains permanent redirects to `https://cartellapp.ir` for marketing/info subpaths.
- **Licensing:** No `LICENSE` file is currently present in `CartellApp/.github` or the `Chafri` repository; check with CartellApp before redistributing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile/assets/divider-light.svg">
  <img src="./profile/assets/divider-dark.svg" alt="" width="100%">
</picture>

## Documentation Index (`Chafri/` Core Repository)

| Repository Document | Topic |
| :--- | :--- |
| `frontend/docs/ARCHITECTURE.md` | Next.js BFF routes, cookie flow, panel import boundaries &amp; caching |
| `docs/cartell_android.md` | Capacitor 8 Remote URL design, FCM integration &amp; Android release phases |
| `docker/DOCKER-MIRROR.md` | Centralized Apt, PyPI, NPM &amp; Docker Hub mirror configuration (`mirrors.env`) |
| `docs/qa/FINAL-REPORT.md` | Full-system 52-case Playwright &amp; API QA audit report |
| `docs/qa/fix-phase/FINAL-FIX-REPORT.md` | Post-audit defect triage and regression verification summary |
| `docs/reports/security-report.md` | BFF cookie, CSRF, OTP, and token lifecycle security audit |
| `secrets/README.md` | Server-side Firebase service account mount guide |

---

<div align="center">
  <img src="./profile/assets/logo.svg" alt="Cartell Emblem" width="44" height="44" />
  <br />
  <sub>Built for workshops &amp; drivers &bull; <strong>Cartell</strong> (<code>ir.cartell.app</code>) &bull; Django 5.1 + Next.js 15 + Capacitor 8</sub>
</div>
