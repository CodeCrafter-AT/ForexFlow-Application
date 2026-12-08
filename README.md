# ForexFlow

> **Full-Stack Forex, Gold & Crypto Paper-Trading Platform — Native Android (Jetpack Compose) + React Web + Express/SQLite Trading Engine**

[![Android CI](https://github.com/CodeCrafter-AT/Forexflow/actions/workflows/android-ci.yml/badge.svg)](https://github.com/CodeCrafter-AT/Forexflow/actions/workflows/android-ci.yml)
[![Android Release](https://github.com/CodeCrafter-AT/Forexflow/actions/workflows/android-release.yml/badge.svg)](https://github.com/CodeCrafter-AT/Forexflow/actions/workflows/android-release.yml)
[![GitHub Release](https://img.shields.io/github/v/release/CodeCrafter-AT/Forexflow?include_prereleases)](https://github.com/CodeCrafter-AT/Forexflow/releases)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)

ForexFlow is a multi-asset **simulated paper-trading** platform across Forex (`EUR/USD`, `GBP/USD`, `USD/JPY`), Gold (`XAU/USD`), and Crypto (`BTC/USD`, `ETH/USD`). Traders start with a simulated `$100,000.00` account (`500x` account leverage) to inspect interactive OHLCV candlestick charts with server-computed EMA 20/50 overlays, size positions by account risk percentage, execute idempotent paper orders, run `EMA_CROSS_RSI` automation rules guarded by a 3% daily drawdown circuit breaker, and track live equity curves and P&L—without risking real capital.

- **GitHub Repository:** [CodeCrafter-AT/Forexflow](https://github.com/CodeCrafter-AT/Forexflow-Application)
- **Live Web App:** [https://forexflow-ochre.vercel.app](https://forexflow-ochre.vercel.app/dashboard)
- **Android Availability:** Native Kotlin/Compose source in [`forexflow-android/`](./forexflow-android), automated [Android CI](./.github/workflows/android-ci.yml), and APK builds via [GitHub Releases](./.github/workflows/android-release.yml)
- **Simulation Notice:** Educational paper-trading only—no real-money execution, brokerage connectivity, or financial advice.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Application Preview](#2-application-preview)
3. [Key Features](#3-key-features)
4. [Technology Stack](#4-technology-stack)
5. [System Architecture](#5-system-architecture)
6. [Application Screens](#6-application-screens)
7. [Project Structure](#7-project-structure)
8. [Installation and Setup](#8-installation-and-setup)
9. [Environment Variables and Configuration](#9-environment-variables-and-configuration)
10. [Running the Application](#10-running-the-application)
11. [API and Backend Integration](#11-api-and-backend-integration)
12. [Trading Workflow](#12-trading-workflow)
13. [Testing and Quality Assurance](#13-testing-and-quality-assurance)
14. [Screenshots Gallery](#14-screenshots-gallery)
15. [Security Considerations](#15-security-considerations)
16. [Known Limitations](#16-known-limitations)
17. [Roadmap](#17-roadmap)
18. [Contributing](#18-contributing)
19. [License](#19-license)
20. [Author and Project Links](#20-author-and-project-links)

---

## 1. Project Overview

### What It Is
ForexFlow is an end-to-end trading terminal and risk-management workbench consisting of:
- **`forexflow-backend/`**: An Express 5 + SQLite3 server acting as the single source of truth for market quotes, OHLCV candles, technical indicators, atomic margin/P&L accounting, and background `AutomationEngine` execution.
- **`forexflow-android/`**: A native Android client built with Kotlin 2.1.20, Jetpack Compose (Material 3), Hilt DI, Room offline caching, Android Keystore AES-256-GCM token encryption, custom `Canvas` charting, and foreground-aware OkHttp-SSE streaming.
- **`forexflow-frontend/`**: A live React 19 + Vite 7 + Tailwind CSS web terminal deployed on Vercel.

### Problem Addressed
Retail traders and learners often struggle with two gaps in basic demo apps: (1) calculating exact lot sizes from account risk percentage, stop-loss distance, and contract size without risking over-leveraging, and (2) understanding how server-side Stop Loss, Take Profit, margin stop-outs, and rule-based automation behave asynchronously when a client is closed. ForexFlow models a realistic client-server trading lifecycle where pricing, margin checks, and risk automation are enforced authoritatively on the backend.

### Intended Users
- **Aspiring Forex / CFD / Crypto Traders** practicing position sizing, R:R planning, and drawdown discipline.
- **Mobile & Full-Stack Engineers** reviewing a production-structured Kotlin/Compose + Node/Express architecture with offline-first caching, idempotent mutations, and SSE streaming.

### Paper-Trading Simulation Model
> [!IMPORTANT]
> **Simulated Environment Only:** Every account begins with `$100,000.00` in virtual USD balance (`500x` default leverage; instrument caps `500x` for Forex/Gold and `100x` for Crypto). All fills, spreads, floating P&L, Stop Loss / Take Profit triggers, and 50% margin calls are **simulated** on the ForexFlow backend. **No real funds or live broker APIs are connected.**

---

## 2. Application Preview

| Historical Analysis & Terminal | Risk % Position Sizer | Portfolio & Live P&L | Automation & 3% Guard |
| :---: | :---: | :---: | :---: |
| ![Analysis Screen](docs/screenshots/analysis.png) | ![Risk Position Sizer](docs/screenshots/trade-details.png) | ![Portfolio PnL](docs/screenshots/portfolio-pnl.png) | ![Automation Screen](docs/screenshots/automation.png) |

---

## 3. Key Features

- **Authentication & Hardware-Backed Keystore Security (`AuthScreen`, `CryptoManager`, `TokenStore`)**:
  - Dual-mode Log In / Sign Up with client-side validation (`username >= 3`, `password >= 4`) matching backend rules, inline error feedback, optional `BuildConfig`-injected Demo Login, and first-launch Paper-Trading Disclaimer modal.
  - Session JWTs are encrypted with a 256-bit `AES/GCM/NoPadding` key stored in `AndroidKeyStore` before persisting to Jetpack DataStore Preferences, while an in-memory `StateFlow` supplies `Authorization: Bearer <jwt>` to `AuthInterceptor` without blocking on disk.
- **Live Market & Candlestick Terminal (`AnalysisScreen`, `CandlestickChart`)**:
  - Custom Compose `Canvas` OHLCV candlestick chart with `EMA 20` (`#38BDF8`), `EMA 50` (`#F59E0B`), Support/Resistance (`S1`/`R1`), and active trade `Entry`/`SL`/`TP` price lines.
  - Supports pinch-to-zoom, horizontal pan preserved across 30-second polls, tap/drag OHLCV crosshair inspection, and Market Confluence metrics (`trendBias`, `RSI 14`, `ATR 14`, `S1`/`R1`).
- **Risk % Position Sizer & Idempotent Paper Execution (`PositionSizeCalculator`, `IdempotencyKeyHolder`)**:
  - Pure `BigDecimal` calculator sizing lots from account risk presets (`0.5%`, `1%`, `2%`, or custom %), SL/TP levels, and optional Auto-ATR stop/target calculation.
  - `IdempotencyKeyHolder` generates a single UUID per trade open/close attempt and reuses the `X-Idempotency-Key` header across retries to prevent duplicate positions on unstable mobile networks.
- **Server-Side `AutomationEngine` & 3% Daily Drawdown Guard (`AutomationScreen`)**:
  - Evaluates open positions every 10 seconds for `STOP_LOSS`, `TAKE_PROFIT`, and 50% `MARGIN_CALL` stop-outs even when clients are closed.
  - Runs user-configured `EMA_CROSS_RSI` rules (`GET/POST /api/automation/rules`, `PATCH .../toggle`, `DELETE ...`) with a 3% daily drawdown circuit breaker (`CIRCUIT_BREAKER` audit log) and pushes live notifications over SSE (`GET /api/market/stream`).
- **Portfolio & P&L Analytics (`PortfolioPnLScreen`)**:
  - Real-time Balance, Live Equity, Floating P&L (computed from `MarketStreamCoordinator.liveQuotes`), Locked Margin, 4 KPI cards (`Net Realized P&L`, `Win Rate`, `Profit Factor`, `Max Drawdown %`), interactive `Canvas` Equity Curve, Live Positions with one-tap Close, and expandable Execution Ledger.
- **Currency Converter & Live Desk Tools (`ToolsScreen`)**:
  - **Converter Mode**: Multi-currency conversion combining backend quotes with external Frankfurter FX rates (`USD/CHF`, `USD/AUD`, `USD/CAD` with previous-mid trend tracking), auto/manual lot calculation, and confirmed `BUY` execution.
  - **Live Desk Mode**: `0.01–100.00` micro-lot slider, `1–1000` leverage slider, `10–500` pip SL slider, Pip Valuator, Collateral calculator, and Risk Sensor (`> 2.0%` HIGH warning).
- **Offline Read-Only Room Cache (`ForexFlowDatabase`, `NetworkStatusTracker`)**:
  - Caches portfolio snapshots, trades, instruments, candles, market analysis, automation rules, and audit logs in Room. When offline, `OfflineStatusBanner` displays `"Stale / Offline • Last updated ..."` and disables all state-mutating actions while keeping cached views browsable.

---

## 4. Technology Stack

| Layer | Android (`forexflow-android/`) | Web (`forexflow-frontend/`) | Backend (`forexflow-backend/`) |
| :--- | :--- | :--- | :--- |
| **Language / Runtime** | Kotlin `2.1.20` (`compileSdk 36`, `targetSdk 36`, `minSdk 26`) | JavaScript (ES Modules) | Node.js `20.x` |
| **UI & Styling** | Jetpack Compose (BOM `2025.04.01`), Material 3, Inter & Manrope TTFs | React `19.2`, Tailwind CSS `3.4`, Framer Motion `12`, Lucide React | — |
| **Navigation & Lifecycle** | Navigation Compose `2.8.9`, `ProcessLifecycleOwner`, `LocalReducedMotion` | React Router `7.13` | — |
| **Charting & Visualization** | Custom Compose `Canvas` (`CandlestickChart`, `EquityCurveCard`) | TradingView Lightweight Charts `5.1` | Server-computed EMA 20/50/200, RSI 14, ATR 14, S/R |
| **Networking & Streaming** | Retrofit `2.11.0`, OkHttp `4.12.0`, OkHttp-SSE, Kotlinx Serialization `1.8.0` | `fetch` + browser `EventSource` | Express `5.2.1`, CORS, `/api/auth/*` rate limiter, SSE |
| **DI & State** | Hilt `2.56.1` (`hiltNavigationCompose 1.2.0`), Kotlin Coroutines `1.10.1`, `StateFlow` | React Context + `localStorage` | In-memory quote/candle cache + `AutomationEngine` |
| **Database & Persistence** | Room `2.7.1`, Jetpack DataStore Preferences `1.1.4` | `localStorage` | SQLite3 `5.1.7` (`forexflow.db`) with `BEGIN IMMEDIATE` |
| **Auth & Security** | Android Keystore (`AES/GCM/NoPadding`), `AuthInterceptor`, `network_security_config.xml` | JWT Bearer | `jsonwebtoken` `9.0.3` (24h HS256), `bcryptjs` `3.0.3` |
| **Market Data APIs** | Backend REST/SSE + Frankfurter API (`api.frankfurter.app`) | Backend REST/SSE + Frankfurter API | Twelve Data REST API (with deterministic PRNG fallback) |
| **Build & CI/CD** | Gradle (AGP `8.9.1`, KSP `2.1.20-1.0.32`), GitHub Actions (`android-ci.yml`, `android-release.yml`) | Vite `7.2.4`, ESLint `9.39`, Vercel | `npm run verify`, Render |
| **Testing** | JUnit 4, Turbine `1.2.0`, MockWebServer, Coroutines Test, Compose UI Test | ESLint + Vite production build | `scripts/verify-api.js` (6-stage API verification) |

---

## 5. System Architecture

ForexFlow enforces a **server-authoritative** architecture: the Express + SQLite backend owns all live quotes, margin math, Stop Loss / Take Profit evaluations, and `EMA_CROSS_RSI` strategy execution inside atomic transactions. Both the Android and Web clients connect over HTTPS REST + SSE, while Android layers a Room read-only cache, encrypted DataStore token storage, and foreground-scoped SSE synchronization on top.

```mermaid
flowchart LR
    subgraph Android["Android Client (forexflow-android)"]
        UI["Compose UI (Screens and Canvas Charts)"]
        VM["ViewModels (StateFlow)"]
        REPO["Repositories (Sync and Idempotency)"]
        NET["Retrofit / Room / OkHttp-SSE"]
        UI --> VM --> REPO --> NET
    end

    WEB["Web Client (React 19 + Vite 7)"]
    API["Express 5 + SQLite3 (forexflow-backend)"]
    TD["Twelve Data (REST Market Feed)"]
    FX["Frankfurter API (Fiat Cross Rates)"]

    NET -->|"REST + SSE (JWT Bearer)"| API
    WEB -->|"REST + SSE (JWT Bearer)"| API
    API -->|"OHLCV + Quotes (6s timeout + fallback)"| TD
    NET -.->|"USD/CHF, USD/AUD, USD/CAD"| FX
    WEB -.->|"Conversion Cross Pairs"| FX
```

### Key Architectural Guarantees
1. **Atomic Server-Side Accounting**: `POST /api/trades` and `PUT /api/trades/:id/close` execute inside SQLite `BEGIN IMMEDIATE` transactions, computing entry/exit prices from live bid/ask quotes and persisting `idempotency_keys` atomically.
2. **Foreground-Only SSE Lifecycle**: `MarketStreamCoordinator` binds OkHttp-SSE (`/api/market/stream`) to `ProcessLifecycleOwner` and authenticated state. Because the backend does not support `Last-Event-ID` replay, every SSE reconnect triggers a REST resync (`PortfolioRepository`, `MarketRepository`) and throttles rapid `PRICE_TICK` bursts (`150ms` per-symbol batching) alongside 30-second REST polling fallback.
3. **Cold-Start UX Handling**: `ColdStartInterceptor` monitors in-flight REST requests and flips `ServerWakeTracker.isWakingServer` after `2,500ms` so the UI surfaces a non-blocking `"Waking up server..."` banner during Render free-tier spin-ups.

---

## 6. Application Screens

All screenshots below were captured at `1080x2400` on an Android emulator (`Medium_Phone_API_37.0`) running `app-debug.apk`.

### 6.1 Authentication (`AuthScreen`)
![Authentication Screen](docs/screenshots/login.png)
- **Purpose**: Secure account registration and sign-in gate before accessing trading or portfolio routes.
- **UI Elements & Interactions**: Segmented `Log In` / `Sign Up` tabs, username/password fields with visibility toggle, inline validation (`username >= 3`, `password >= 4`), optional Demo Login button (populated only when `DEMO_USERNAME`/`DEMO_PASSWORD` are configured), and first-launch Paper-Trading Notice modal.

### 6.2 Historical Analysis & Chart Terminal (`AnalysisScreen`)
![Analysis Screen](docs/screenshots/analysis.png)
- **Purpose**: Multi-timeframe technical analysis and direct access to risk-sized trade execution.
- **UI Elements & Interactions**: Instrument selector (`BTC/USD`, `ETH/USD`, `EUR/USD`, `GBP/USD`, `USD/JPY`, `XAU/USD`), live `Bid` / `Ask` / `Spread` strip, timeframe chips (`1H`, `1D`, `3M`, `6M`, `1Y`), interactive `Canvas` `CandlestickChart` with `EMA 20`/`EMA 50` and `S1`/`R1` overlays, Market Confluence card (`trendBias`, `RSI 14`, `ATR 14`), Auto Strategy quick toggle, and pair-filtered open/closed activity.

### 6.3 Risk % Position Sizer (`PositionSizerOrderSheet`)
![Trade Details and Position Sizer](docs/screenshots/trade-details.png)
- **Purpose**: Prevent over-leveraging by calculating exact lot sizes from account risk percentage and stop-loss distance.
- **UI Elements & Interactions**: `BUY`/`SELL` direction toggle, risk presets (`0.5%`, `1%`, `2%`, custom %), Stop Loss & Take Profit inputs with Auto-ATR fill, live `BigDecimal` preview of calculated lots, required margin, dollar risk, and Risk:Reward ratio (`1:1.67` shown), followed by `ConfirmationDialog` and idempotent `POST /api/trades`.

### 6.4 Portfolio & P&L Analytics (`PortfolioPnLScreen`)
![Portfolio and PnL Screen](docs/screenshots/portfolio-pnl.png)
- **Purpose**: Real-time account health monitoring, performance analytics, and position management across all instruments.
- **UI Elements & Interactions**: Live Equity, Floating P&L, Available Balance, and Locked Margin header; 4 KPI cards (`Net Realized P&L`, `Win Rate`, `Profit Factor`, `Max Drawdown %`); interactive `Canvas` Equity Curve; Live Positions list with one-tap `Close` confirmation; and expandable Execution Ledger.

### 6.5 Automation & 3% Drawdown Guard (`AutomationScreen`)
![Automation Screen](docs/screenshots/automation.png)
- **Purpose**: Configure server-side `EMA_CROSS_RSI` strategies and monitor automated risk events.
- **UI Elements & Interactions**: **3% Daily Drawdown Guard** card (`ARMED` / triggered state derived from UTC daily losses vs. 3% threshold + `CIRCUIT_BREAKER` logs), rule builder modal (pair, timeframe, risk %), active/paused rule toggles (`PATCH /api/automation/rules/:id/toggle`), rule deletion with confirmation, and chronological Automation Audit Log (`BUY`, `SELL`, `STOP_LOSS`, `TAKE_PROFIT`, `MARGIN_CALL`, `CIRCUIT_BREAKER`).

### 6.6 Currency Converter & Global SSE Alerts (`ToolsScreen` — Converter)
![Tools Converter Screen](docs/screenshots/dashboard.png)
- **Purpose**: Quick FX conversion across backend instruments and Frankfurter fiat pairs, plus one-tap `BUY` execution.
- **UI Elements & Interactions**: Source/target currency selectors, amount input, swap button, auto/manual lot sizing, live market rates list, and global `SnackbarHost` surfacing real-time SSE events (such as the `Take Profit hit on BTC/USD (+$3,162.84)` alert shown above).

### 6.7 Live Desk Calculators (`ToolsScreen` — Live Desk)
![Tools Live Desk Screen](docs/screenshots/market-prices.png)
- **Purpose**: Interactive pre-trade pip value, collateral, and risk stress-testing sandbox.
- **UI Elements & Interactions**: Instrument picker synced from Room/backend, `0.01–100.00` micro-lot slider, `1–1000` leverage slider, `10–500` pip Stop Loss slider, `Sync Quote` & `Reset Desk` actions, and live `PIP VALUATOR`, `COLLATERAL`, and Risk Sensor cards.

### 6.8 Settings & Paper-Trading Disclaimer (`SettingsScreen`)
![Settings Screen](docs/screenshots/settings.png)
- **Purpose**: Session inspection, account reset to `$100,000.00`, and regulatory/educational disclosures.
- **UI Elements & Interactions**: Connectivity & session badge, account metadata (`USERNAME`, `user_{id}_live`, `1:500` leverage, join date), `Reset Account to $100,000.00` behind `ConfirmationDialog`, `Log Out of Node`, and the About & Paper-Trading Disclaimer card.

### 6.9 Offline Read-Only Mode (`OfflineStatusBanner`)
![Offline Mode Screen](docs/screenshots/offline-mode.png)
- **Purpose**: Preserve visibility of cached portfolio, chart, and trade history when network connectivity drops while preventing invalid mutations.
- **UI Elements & Interactions**: Persistent `Stale / Offline • Last updated ...` banner triggered by `NetworkStatusTracker`, Room-backed read-only views, and disabled order/close/automation/reset controls until connectivity returns.

---

## 7. Project Structure

```text
Forexflow/
├── .github/workflows/
│   ├── android-ci.yml              # Lint, unit tests, debug APK & report artifacts
│   └── android-release.yml         # Tagged/manual APK + SHA-256 + optional signed release
├── docs/
│   ├── API_CONTRACT.md             # Canonical REST & SSE contract from backend source
│   ├── ASSUMPTIONS.md              # Precision, timestamp, SSE & USD/JPY parity notes
│   ├── BACKEND_REQUESTS.md         # Prioritized backend enhancements
│   ├── DESIGN_TOKENS.md            # Exact colors, typography, spacing & font licenses
│   ├── PARITY.md                   # Web-to-Android parity matrix & 15 web bugs avoided
│   └── screenshots/                # 9 verified 1080x2400 emulator PNGs + README.md
├── forexflow-android/              # Native Kotlin + Jetpack Compose Android app
│   ├── gradle/libs.versions.toml   # Version catalog (AGP 8.9.1, Kotlin 2.1.20, Compose)
│   └── app/src/
│       ├── main/java/com/codecrafter/forexflow/
│       │   ├── data/               # Room DB, Retrofit/OkHttp-SSE, Keystore, Repositories
│       │   ├── di/                 # Hilt NetworkModule & DatabaseModule
│       │   ├── domain/             # BigDecimal PositionSizeCalculator, MoneyFormatter, AppError
│       │   └── ui/                 # Auth, Analysis, PnL, Automation, Tools, Settings, Theme
│       ├── test/                   # 12 JVM unit test suites (57 tests)
│       └── androidTest/            # Compose UI instrumentation test (ForexFlowUiTest)
├── forexflow-backend/              # Express 5 + SQLite3 server
│   └── src/
│       ├── config/                 # db.js (SQLite schema/transactions), instruments.js
│       ├── controllers/            # authController, tradeController, userController
│       ├── middleware/             # authMiddleware, errorHandler, validateTrade
│       ├── models/                 # userModel, tradeModel
│       ├── routes/                 # auth, userRoutes, marketRoutes, tradeRoutes, automationRoutes
│       └── services/               # marketService (Twelve Data + fallback), automationEngine
├── forexflow-frontend/             # React 19 + Vite 7 + Tailwind CSS web client
│   └── src/
│       ├── api/                    # client.js
│       ├── components/             # GlobalRiskWatcher, Sidebar
│       ├── context/                # PortfolioContext
│       ├── hooks/                  # useForexData, useMarketData
│       ├── pages/                  # Login, CurrencyConverter, HistoricalAnalysis, PnL, LiveDesk, Settings
│       └── utils/                  # RiskEngine, mathHelpers
├── forexflow-promo/                # Remotion promotional video compositions
├── DEPLOYMENT.md                   # Render + Vercel deployment guide
├── package.json                    # Root concurrently dev/install-all scripts
└── README.md
```

---

## 8. Installation and Setup

### Prerequisites
- **Android**: JDK 17+ (CI uses Temurin 17; verified locally on Temurin 21), Android SDK (`compileSdk 36`, `minSdk 26`), Android Studio or `adb`.
- **Backend & Web**: Node.js `20.x` and `npm`.

### 1. Clone the Repository
```bash
git clone https://github.com/CodeCrafter-AT/Forexflow.git
cd Forexflow
```

### 2. Configure Backend (`forexflow-backend/`)
```bash
cp forexflow-backend/.env.example forexflow-backend/.env
```
Edit `forexflow-backend/.env` and set a strong `JWT_SECRET`. Leave `TWELVE_DATA_API_KEY` empty to use the deterministic simulated market feed, or provide a Twelve Data key for live upstream quotes.

### 3. Configure Web Frontend (`forexflow-frontend/`)
```bash
cp forexflow-frontend/.env.example forexflow-frontend/.env
```
Set `VITE_API_URL=http://localhost:3001` for local development (or your deployed backend URL).

### 4. Configure Android (`forexflow-android/`)
Create `forexflow-android/local.properties` (git-ignored) with your SDK path and backend URL:
```properties
sdk.dir=/path/to/Android/sdk
API_BASE_URL=https://REPLACE_WITH_YOUR_BACKEND_URL

# Optional: populates the one-tap Demo Login button on AuthScreen
DEMO_USERNAME=
DEMO_PASSWORD=
```
> [!IMPORTANT]
> Replace `https://REPLACE_WITH_YOUR_BACKEND_URL` with your real backend URL (e.g., `http://10.0.2.2:3001` for a local backend on an Android emulator, or your HTTPS Render URL). `forexflow-android/app/build.gradle.kts` intentionally fails the build if `API_BASE_URL` is blank or left as a placeholder. Alternatively, pass `-PAPI_BASE_URL=https://your-backend-host` on the Gradle command line.

---

## 9. Environment Variables and Configuration

### Android Gradle / `BuildConfig` Properties (`local.properties` or `-P<KEY>=...`)
| Property | Required | Description |
| :--- | :---: | :--- |
| `API_BASE_URL` | **Yes** | Backend base URL injected into `BuildConfig.API_BASE_URL` (trailing `/` trimmed). |
| `DEMO_USERNAME` | No | Optional demo username for the one-tap Demo Login button on `AuthScreen`. |
| `DEMO_PASSWORD` | No | Optional demo password paired with `DEMO_USERNAME`. |
| `VERSION_NAME` | No | Overrides `versionName` (defaults to `"1.0.0"`; CI release derives from tag). |
| `ANDROID_KEYSTORE_PATH` | No | Path to `.jks` keystore for signed `assembleRelease` builds. |
| `KEYSTORE_PASSWORD` / `KEY_ALIAS` / `KEY_PASSWORD` | No | Keystore credentials required only when `ANDROID_KEYSTORE_PATH` is set. |

### Backend `.env` (`forexflow-backend/.env`)
| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `3001` | HTTP server port. |
| `JWT_SECRET` | *(required)* | Secret used to sign/verify 24-hour HS256 JWTs. |
| `TWELVE_DATA_API_KEY` | `""` | Optional Twelve Data key; empty falls back to deterministic simulated quotes/candles. |
| `ALLOWED_ORIGINS` | `http://localhost:5173,http://localhost:4173` | Comma-separated CORS origins (requests without `Origin`, such as Android OkHttp, are allowed). |
| `NODE_ENV` | `development` | Sanitizes 5xx/SQLite error messages when set to `production`. |
| `AUTH_RATE_LIMIT_MAX` | `60` | Max `/api/auth/*` requests per minute per IP (`DISABLE_AUTH_RATE_LIMIT=true` bypasses). |

### Frontend `.env` & GitHub Actions Variables/Secrets
- **Frontend (`forexflow-frontend/.env`)**: `VITE_API_URL` (e.g., `http://localhost:3001` or `https://forexflow-backend.onrender.com`).
- **GitHub Actions (`android-ci.yml`, `android-release.yml`)**: `vars.API_BASE_URL` or `secrets.API_BASE_URL` (required), plus optional `secrets.ANDROID_KEYSTORE_BASE64`, `secrets.KEYSTORE_PASSWORD`, `secrets.KEY_ALIAS`, and `secrets.KEY_PASSWORD` for signed release APKs.

---

## 10. Running the Application

### Android Build, Verification & Emulator Install
```bash
cd forexflow-android
./gradlew lint testDebugUnitTest assembleDebug --no-daemon
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
*(Pass `-PAPI_BASE_URL=https://your-backend-host` if `API_BASE_URL` is not in `local.properties`.)*

### Backend Verification & Server
```bash
cd forexflow-backend
npm install
npm run verify
npm run dev
```

### Web Frontend + Backend Concurrently (from repo root)
```bash
npm run install-all
npm run dev
```

For production Render + Vercel deployment instructions, see [`DEPLOYMENT.md`](./DEPLOYMENT.md).

---

## 11. API and Backend Integration

The full REST and SSE specification is documented in [`docs/API_CONTRACT.md`](./docs/API_CONTRACT.md).

| Group | Key Endpoints | Notes |
| :--- | :--- | :--- |
| **Health** | `GET /api/health` | Public liveness check (`status`, `service`, `timestamp`). |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` | Rate-limited (`60/min/IP`); returns 24h JWT (`Authorization: Bearer <token>`). |
| **Users** | `GET /api/users/me`, `PUT /api/users/me/symbol`, `POST /api/users/reset` | Hydrates user + trades; resets balance to `$100,000.00`. |
| **Market** | `GET /api/market/instruments`, `/quote`, `/candles`, `/analysis` | 6 instruments; server-computed EMA 20/50/200, RSI 14, ATR 14, S/R. |
| **Stream** | `GET /api/market/stream` | SSE pushing `connected`, `PRICE_TICK`, `TRADE_CLOSED`, `AUTOMATION_TRIGGERED`, and `: ping`. |
| **Trades** | `GET /api/trades`, `POST /api/trades`, `PUT /api/trades/:id/close`, `GET /api/trades/stats` | `POST` & `PUT .../close` support `X-Idempotency-Key` UUIDs. |
| **Automation** | `GET/POST /api/automation/rules`, `PATCH .../toggle`, `DELETE ...`, `GET /api/automation/logs` | `EMA_CROSS_RSI` rule management + audit logs. |

### Android Resilience Layer
- **`AppError` Mapping (`AppErrorMapper`)**: Maps Retrofit/OkHttp exceptions and backend `{ "error": "..." }` payloads into typed `Unauthorized`, `Offline`, `ServerError`, `Validation`, and `Timeout` states.
- **`ColdStartInterceptor`**: REST clients use a `30s` connect/read/write timeout; any request exceeding `2,500ms` sets `ServerWakeTracker.isWakingServer = true` so the UI displays `"Waking up server..."`.
- **Idempotency (`IdempotencyKeyHolder`)**: Reuses the same `X-Idempotency-Key` UUID across retries for a given open/close action until it succeeds or the user edits/cancels.

---

## 12. Trading Workflow

1. **Select Pair & Analyze**: Choose one of the 6 supported instruments (`BTC/USD`, `ETH/USD`, `EUR/USD`, `GBP/USD`, `USD/JPY`, `XAU/USD`) in `AnalysisScreen` to inspect live Bid/Ask/Spread, candlestick structure, EMA 20/50, RSI 14, ATR 14, and S1/R1 levels.
2. **Size Position by Risk %**: Open the Risk % Position Sizer (`PositionSizerOrderSheet`), select `BUY` or `SELL`, pick a risk preset (`0.5%`, `1%`, `2%`, or custom %), and set SL/TP (or Auto-ATR). `PositionSizeCalculator` previews exact lots, required margin, dollar risk, and Risk:Reward using `BigDecimal`.
3. **Server-Authoritative Execution**: Confirming in `ConfirmationDialog` sends `POST /api/trades` with `X-Idempotency-Key`. Inside a SQLite transaction, the backend fills at live `ask` (`BUY`) or `bid` (`SELL`), deducts margin from `user.balance`, and returns the `OPEN` trade.
4. **Automated Monitoring & Close**: `AutomationEngine` evaluates open positions every 10s for Stop Loss, Take Profit, and 50% margin stop-out, emitting `TRADE_CLOSED` over SSE (`GlobalRiskWatcher` snackbar). Traders can also manually close any position via `PUT /api/trades/:id/close`.
5. **P&L & Equity Curve Update**: Realized P&L updates `users.balance` and `users.realized_pnl`, recalculating `GET /api/trades/stats` KPIs (`Net Realized P&L`, `Win Rate`, `Profit Factor`, `Max Drawdown %`) and the `PortfolioPnLScreen` Equity Curve.

---

## 13. Testing and Quality Assurance

| Component | Check / Command | Observed Result |
| :--- | :--- | :--- |
| **Android Unit Tests** | `./gradlew testDebugUnitTest --no-daemon` | **57/57 passed** across **12 test suites** (`AppErrorMapperTest`, `AuthInterceptorTest`, `AutomationCircuitBreakerTest`, `BuildConfigContractTest`, `CandlestickChartTest`, `DtoSerializationTest`, `IdempotencyKeyHolderTest`, `MarketStreamClientTest`, `MarketStreamEventParserTest`, `MoneyFormatterTest`, `PositionSizeCalculatorTest`, `SseThrottleAndBackoffTest`). |
| **Android Lint** | `./gradlew lint --no-daemon` | **0 errors**. |
| **Android Release Build** | `./gradlew assembleRelease --no-daemon` | R8 minify + resource shrinking compiled cleanly (`app-release-unsigned.apk` when signing secrets are absent). |
| **Android Instrumentation** | `./gradlew assembleDebugAndroidTest --no-daemon` | Compiled `app-debug-androidTest.apk` (`ForexFlowUiTest.kt`). |
| **Android Emulator QA** | `Medium_Phone_API_37.0` (`app-debug.apk`) | Verified Login, Analysis, Risk % Position Sizer, Trade Execution, Portfolio & P&L, Automation Rule creation, Tools (Converter + Live Desk), Settings, and Airplane-mode Offline banner; **0 `com.codecrafter.forexflow` crashes** in `logcat`. |
| **Backend API Suite** | `npm run verify` (`forexflow-backend/`) | **6/6** verification stages passed. |
| **Web Frontend** | `npm run lint && npm run build` (`forexflow-frontend/`) | Passed ESLint and Vite production bundle build. |

---

## 14. Screenshots Gallery

| Screen | Screenshot | Highlights |
| :--- | :---: | :--- |
| **Authentication** | ![Login](docs/screenshots/login.png) | Log In / Sign Up tabs, validation, Demo Login |
| **Historical Analysis** | ![Analysis](docs/screenshots/analysis.png) | `CandlestickChart`, EMA 20/50, RSI 14, ATR 14 |
| **Position Sizer** | ![Position Sizer](docs/screenshots/trade-details.png) | Risk % sizing, Margin, SL/TP, R:R preview |
| **Portfolio & P&L** | ![Portfolio](docs/screenshots/portfolio-pnl.png) | Live Equity, Floating P&L, KPIs, Open Positions |
| **Automation & Guard** | ![Automation](docs/screenshots/automation.png) | 3% Daily Drawdown Guard, `EMA_CROSS_RSI` rules |
| **Currency Converter** | ![Converter](docs/screenshots/dashboard.png) | FX conversion + SSE TP/SL snackbar alert |
| **Live Desk** | ![Live Desk](docs/screenshots/market-prices.png) | Pip Valuator, Collateral, Leverage & SL sliders |
| **Settings** | ![Settings](docs/screenshots/settings.png) | Session info, Reset Account, Paper Disclaimer |
| **Offline Mode** | ![Offline](docs/screenshots/offline-mode.png) | `Stale / Offline` banner + Room read-only cache |

---

## 15. Security Considerations

- **Encrypted Credential Storage**: `CryptoManager` generates a 256-bit `AES/GCM/NoPadding` key in `AndroidKeyStore` (12-byte random IV, 128-bit GCM tag) to encrypt session JWTs stored via Jetpack DataStore (`TokenStore`).
- **Transport & Backup Hardening**: `AndroidManifest.xml` enforces `android:allowBackup="false"`, `android:usesCleartextTraffic="false"`, and `network_security_config.xml` (`cleartextTrafficPermitted="false"`). `AuthInterceptor` attaches `Authorization: Bearer` only to requests matching the configured `BuildConfig.API_BASE_URL` host.
- **Redacted Debug-Only HTTP Logging**: `NetworkModule` redacts the `Authorization` header and sets `HttpLoggingInterceptor.Level.BODY` only when `BuildConfig.DEBUG` is true (`Level.NONE` in release builds).
- **No Committed Secrets**: `local.properties`, `.env`, and release keystores are excluded from git; `app/build.gradle.kts` rejects placeholder `API_BASE_URL` values.
- **Backend Protections**: Passwords are hashed with `bcryptjs`, routes are protected by 24h HS256 JWTs (`authMiddleware.js`), `/api/auth/*` is rate-limited (`60/min/IP`), and trade/automation mutations scope queries by `req.user.id` to prevent IDOR access.

---

## 16. Known Limitations

Tracked in [`docs/BACKEND_REQUESTS.md`](./docs/BACKEND_REQUESTS.md), [`docs/ASSUMPTIONS.md`](./docs/ASSUMPTIONS.md), and [`docs/PARITY.md`](./docs/PARITY.md):

1. **No `Last-Event-ID` SSE Replay**: `GET /api/market/stream` does not emit `id:` frames or replay missed events on reconnect; Android compensates with a full REST resync after every SSE reconnect.
2. **`POST /api/users/reset` Not Idempotent on Backend**: Only `POST /api/trades` and `PUT /api/trades/:id/close` honor `X-Idempotency-Key`.
3. **`USD/JPY` Quote-Currency Margin & P&L Assumption**: The backend calculates `margin` and `pnl` without dividing by the `USD/JPY` rate; Android intentionally mirrors this formula so client previews match server fills until backend conversion is added.
4. **No Explicit Circuit-Breaker REST Field**: The 3% daily drawdown status on Android is derived client-side from today's UTC closed trades and `CIRCUIT_BREAKER` audit logs.
5. **Post-Reset `GET /api/trades/stats` Scope**: `POST /api/users/reset` sets `realized_pnl = 0` and closes `OPEN` trades with `pnl = 0`, while historical `CLOSED` rows remain in `trades` and continue to affect `winRate` and `equityCurve`.
6. **Headless CI Instrumentation & Unsigned Release**: `connectedDebugAndroidTest` (`ForexFlowUiTest`) compiles in CI but requires a booted emulator/device to execute; `android-release.yml` produces an unsigned release APK unless keystore signing secrets are configured.

---

## 17. Roadmap

- [ ] Implement backend enhancements from [`docs/BACKEND_REQUESTS.md`](./docs/BACKEND_REQUESTS.md) (`Last-Event-ID` SSE replay, `X-Idempotency-Key` on account reset, explicit `circuitBreaker` stats field, `USD/JPY` quote-to-USD conversion, and epoch-scoped post-reset stats).
- [ ] Run `connectedDebugAndroidTest` on a managed Android emulator in GitHub Actions CI.
- [ ] Configure release keystore signing secrets in GitHub Actions for signed Play/Release APKs.

---

## 18. Contributing

1. Fork the repository and create a feature branch from `main`.
2. Keep `forexflow-backend/`, `forexflow-frontend/`, and `forexflow-android/` changes scoped and well-tested.
3. Run verification checks before opening a Pull Request:
   - **Android**: `./gradlew lint testDebugUnitTest assembleDebug --no-daemon -PAPI_BASE_URL=http://10.0.2.2:3001`
   - **Backend**: `npm run verify`
   - **Frontend**: `npm run lint && npm run build`
4. Never commit `.env`, `local.properties`, keystores, or real API credentials.

---

## 19. License

No root `LICENSE` file is currently present in this repository (`package.json` and `forexflow-backend/package.json` declare `"license": "ISC"` in package metadata). No additional license terms have been added without explicit authorization.

---

## 20. Author and Project Links

- **Author:** [CodeCrafter-AT](https://github.com/CodeCrafter-AT)
- **Repository:** [https://github.com/CodeCrafter-AT/Forexflow](https://github.com/CodeCrafter-AT/Forexflow)
- **Live Web App:** [https://forexflow-ochre.vercel.app](https://forexflow-ochre.vercel.app)
- **Issues & Bug Reports:** [https://github.com/CodeCrafter-AT/Forexflow/issues](https://github.com/CodeCrafter-AT/Forexflow/issues)
