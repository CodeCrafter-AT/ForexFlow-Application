# ForexFlow Web-to-Android Parity & Gap Audit

**Discovery Source:** `forexflow-frontend/` (`index.html`, `package.json`, `tailwind.config.js`, `src/**/*`)  
**`docs/web-reference/` Check:** Directory `docs/web-reference/` does not exist in the repository at Phase 0 discovery time.  
**Rule:** Web code was read-only audited; no files in `forexflow-frontend/` or `forexflow-backend/` were modified.

---

## 1. Full Route, Page, Component & State Parity Matrix

| Web page / feature | Android equivalent | Status | Notes |
|---|---|---|---|
| **App Shell & Routing** (`src/App.jsx`) | Single-Activity `MainActivity` + `ForexFlowNavHost` + `AppShellViewModel` | `done` | Edge-to-edge `Scaffold` with safe `WindowInsets`, `AuthScreen` gate, 5-tab `ForexFlowBottomBar`, `TokenStore.unauthorizedEvent` backstack clear -> `AuthScreen`, `LocalReducedMotion` from `Settings.Global.ANIMATOR_DURATION_SCALE`, `ServerWakeBanner`, `OfflineStatusBanner`, `PaperTradingFooterChip`, and first-launch `PaperTradingDisclaimerModal` (`AppPreferencesStore`). |
| **Boot / Session Hydration** (`PortfolioContext.jsx`) | `SessionBootScreen` + `AuthRepository.hydrateSession()` + `TokenStore` | `done` | Encrypted JWT persisted in DataStore via Google Tink (`CryptoManager`). Hydrates via `GET /api/auth/me` on launch and never wipes stored credentials on offline/transient errors (unlike web bug #5). |
| **Route `/login`** (`src/pages/Login.jsx`) | `ui/auth/AuthScreen.kt` + `AuthViewModel.kt` | `done` | Dual-mode `Log In` / `Sign Up` tabs, `username >= 3` / `password >= 4` validation (matching backend contract), password visibility toggle, inline error surface, offline guard, and `BuildConfig.DEMO_USERNAME` / `DEMO_PASSWORD` one-tap Demo Login (no hardcoded credentials). |
| **Route `/`** (`src/pages/CurrencyConverter.jsx`) | `ui/tools/ToolsScreen.kt` (`Converter` mode) + `ToolsViewModel.kt` | `done` | Currency source/target selectors, amount input, swap (resets `lotOverridden`), clipboard copy, auto/manual lot sizing, `BUY` execution behind `ConfirmationDialog` + `IdempotencyKeyHolder` UUID (disabled offline), shortcut to `AnalysisScreen` for selected pair, and `Live Market Rates` list (backend quotes + Frankfurter `USD/CHF`, `USD/AUD`, `USD/CAD` with `prevMid` trend comparison). |
| **Route `/dashboard`** (`src/pages/LiveDesk.jsx`) | `ui/tools/ToolsScreen.kt` (`Live Desk` mode) + `ToolsViewModel.kt` | `done` | Reads supported `InstrumentSpec` list from Room/backend, `0.01–100.00` micro-lot slider, `1–1000` leverage slider, `10–500` pip SL slider, `Reset Desk` & `Sync Quote`, and `PositionSizeCalculator.calculateLiveDeskMetrics` (`BigDecimal`) for Pip Valuator, Collateral, and Risk Sensor (`> 2.0%` HIGH badge). |
| **Route `/settings`** (`src/pages/Settings.jsx`) | `ui/settings/SettingsScreen.kt` + `SettingsViewModel.kt` | `done` | Authentication card (`Online`/`Offline` reflecting actual connectivity + session, `USERNAME`, `user_{id}_live`, `1:{leverage}`, `DATE JOINED`, `Log Out of Node`), Capital Base (`ACTIVE EQUITY`, `Reset Account to $100,000.00` behind `ConfirmationDialog`, disabled offline), plus dedicated **About & Paper-Trading Disclaimer** card. |
| **Route `/analysis`** (`src/pages/HistoricalAnalysis.jsx`) | `ui/analysis/AnalysisScreen.kt` + `CandlestickChart.kt` + `AnalysisViewModel.kt` | `done` | `SavedStateHandle` persists `selectedPair` & `selectedTimeframe` (`1H`, `1D`, `3M`, `6M`, `1Y`). Pure Compose `Canvas` `CandlestickChart` renders OHLC candles (`#10B981`/`#F43F5E`), server-computed `EMA 20`/`EMA 50` overlays from `MarketAnalysis.emaSeries`, open trade `Entry`/`SL`/`TP` + `S1`/`R1` lines, bucketed OHLC downsampling, pinch-zoom/horizontal pan (preserved across 30s polls), and tap/long-press-drag OHLCV crosshair pill. Includes Market Confluence card (`trendBias`, `RSI 14`, `ATR 14`, `S/R`), Auto Strategy quick toggle, Risk % Position Sizer `ModalBottomSheet` (`0.5%`, `1%`, `2%`, custom %, `BUY`/`SELL`, SL/TP + Auto ATR, `BigDecimal` preview, `ConfirmationDialog` + `IdempotencyKeyHolder`), and strictly `activePair`-filtered Activity with one-tap `Close`. |
| **Route `/pnl`** (`src/pages/PnL.jsx`) | `ui/pnl/PortfolioPnLScreen.kt` + `PortfolioPnLViewModel.kt` | `done` | Live Balance, Equity, Floating P&L (`BigDecimal` from `MarketStreamCoordinator.liveQuotes`), Locked Margin, 4 KPI cards (`Net Realized P&L`, `Win Rate`, `Profit Factor`, `Max Drawdown %`), `Canvas` **Equity Curve** chart with tap inspection, **Live Positions** across all pairs with one-tap `Close` (`ConfirmationDialog` + `IdempotencyKeyHolder`, disabled offline), expandable **Execution Ledger**, Room offline fallback, and confirmed **Reset Account**. |
| **Automation Rules & Audit Log** (`/analysis` widget + `/pnl` tab) | `ui/automation/AutomationScreen.kt` + `AutomationViewModel.kt` | `done` | Dedicated 5th tab consolidating `EMA_CROSS_RSI` rule CRUD (`GET/POST /api/automation/rules`, `PATCH .../toggle`, `DELETE ...` with `ConfirmationDialog`), **Automation Audit Log** (`GET /api/automation/logs`), and **3% Daily Drawdown Guard** circuit-breaker status card (derived from today's UTC realized losses vs 3% threshold + `CIRCUIT_BREAKER` logs). Mutations disabled offline. |
| **Component `Sidebar.jsx`** | `ui/components/ForexFlowBottomBar.kt` (5-tab `NavigationBar`) | `deviation` | Adapted from web's persistent `80px` left sidebar to Material 3 5-tab `NavigationBar` (`Analysis`, `Portfolio`, `Automation`, `Tools`, `Settings`) with `48dp+` touch targets and `contentDescription`s to preserve horizontal chart space on Android phones. Converter + Live Desk share the `Tools` tab; Automation Rules + Audit Log sit in the dedicated `Automation` tab. |
| **Component `GlobalRiskWatcher.jsx`** | `MarketStreamCoordinator.alerts` -> `SnackbarHost` in `ForexFlowNavHost.kt` | `done` | Queues SSE `TRADE_CLOSED` (`STOP_LOSS`, `TAKE_PROFIT`, `MARGIN_CALL`, `MANUAL`) and `AUTOMATION_TRIGGERED` events in a buffered `Channel` and displays them sequentially in Material 3 `SnackbarHost` without overwriting back-to-back alerts. |
| **Context `PortfolioContext.jsx`** | `PortfolioRepository` + `TradeRepository` + `MarketStreamCoordinator` | `done` | Manages Room-cached `PortfolioSnapshot` & `Trades`, `PUT /api/users/me/symbol`, idempotent `POST /api/trades` & `PUT /api/trades/:id/close`, `POST /api/users/reset`, and foreground-aware SSE `/api/market/stream` (`Authorization: Bearer` header, REST resync on reconnect). |
| **Hook `useMarketData.js`** | `MarketRepository` + Room `AnalysisCacheDao` | `done` | Maps UI timeframes to backend intervals (`1H`->`1h`, `1D`->`15min`, `3M`->`4h`, `6M`->`1day`, `1Y`->`1week`), caches candles & `MarketAnalysis` in Room, and polls every 30s alongside SSE `PRICE_TICK` throttling (`150ms` batching). |
| **Hook `useForexData.js`** | `MarketRepository.getFrankfurterRates()` + `ToolsViewModel` | `done` | Combines backend `/api/market/instruments` + `/api/market/quote` with external `https://api.frankfurter.app/latest?from=USD` for cross-currency conversion and `USD/CHF`, `USD/AUD`, `USD/CAD` rate rows. |
| **Utils `mathHelpers.js` & `RiskEngine.js`** | `PositionSizeCalculator.kt` + `MoneyFormatter.kt` + `InstrumentSpec` | `done` | Pure `BigDecimal` math matching backend formulas (`contractSize`, `decimals`, `pipSize`, `requiredMargin`, `dollarRisk`, `riskRewardRatio`, `calculateLiveDeskMetrics`, `MoneyFormatter`), verified by `PositionSizeCalculatorTest` & `MoneyFormatterTest`. |
| **API Client `src/api/client.js`** | `ForexFlowApi.kt` + `NetworkModule.kt` + `AuthInterceptor` + `ColdStartInterceptor` + `IdempotencyKeyHolder` | `done` | Injects `Authorization: Bearer <token>`, `X-Idempotency-Key` UUID per user action, `ColdStartInterceptor` (>2.5s `"Waking up server..."`), exponential-backoff GET retries, and typed `AppError` mapping. |

---

## 2. Extra Web Pages & Features — Phase 0 User Confirmation (Confirmed 1:1 Parity)

> [!NOTE]
> **Phase 0 User Confirmation Recorded:**
> - **Full 1:1 Web Parity Confirmed:** Include ALL web routes and features (`AnalysisScreen`, `PortfolioPnLScreen`, `AutomationScreen`, `Tools` [`Converter` + `LiveDesk`], and `SettingsScreen` behind `AuthScreen`), global SSE snackbar (`GlobalRiskWatcher`), and the external Frankfurter FX feed (`https://api.frankfurter.app/latest?from=USD`).
> - **Repository Boundary:** `forexflow-backend/` and `forexflow-frontend/` remain completely untouched.

1. **`HistoricalAnalysis` (`/analysis`) — Charting, Risk-Sized Execution & Automation Rules**
   - **Why it matters:** On the web app, `/analysis` is the **only screen** where a user can:
     - View candlestick/line OHLCV charts with EMA 20/50 and S1/R1 overlays (`lightweight-charts`).
     - Place **SELL** orders or attach **Stop Loss / Take Profit** levels (the Converter only executes `BUY` market orders without SL/TP).
     - Use the **Risk % Position Sizer** (`0.5%`, `1%`, `2%`, custom %).
     - Create or pause/resume **Automation Rules** (`EMA_CROSS_RSI` via `/api/automation/rules`).
   - **Decision needed:** Include full Analysis screen on Android (requires Android charting library such as Vico / MPAndroidChart / custom Compose Canvas), move `SELL` + SL/TP to Converter/LiveDesk, or defer `/analysis` to a later phase?

2. **`PnL` (`/pnl`) — Portfolio Analytics, Equity Curve, Open Positions & Audit Log**
   - **Why it matters:** On the web app, `/pnl` is the **only screen** where a user can:
     - View KPIs (`Net Realized P&L`, `Win Rate`, `Profit Factor`, `Max Drawdown %`) and the **Equity Curve**.
     - **Manually close open positions** across *all* pairs (with live floating PnL).
     - Inspect the **Execution Ledger** (closed trade details) and **Automation Audit Log** (`/api/automation/logs`).
   - **Decision needed:** Include full `PnL` screen on Android, or expose an "Open Positions" drawer/section inside `LiveDesk` if `PnL` is deferred?

3. **Global SSE Real-Time Event Watcher (`GlobalRiskWatcher` + `/api/market/stream`)**
   - **Why it matters:** Listens for server-side `TRADE_CLOSED` (`STOP_LOSS`, `TAKE_PROFIT`, `MARGIN_CALL`) and `AUTOMATION_TRIGGERED` events and refreshes portfolio state.
   - **Decision needed:** Keep as in-app Snackbar/banner across all screens (recommended for backend parity) and optionally add Android local notifications?

4. **External Frankfurter Fiat FX Feed (`https://api.frankfurter.app/latest?from=USD`)**
   - **Why it matters:** Powers conversion for non-backend fiat currencies (`CHF`, `AUD`, `CAD`, etc.) and adds `USD/CHF`, `USD/AUD`, `USD/CAD` as `"Conversion-Only Cross Pair"` rows in `CurrencyConverter`.
   - **Decision needed:** Keep Frankfurter integration in Android `ConverterScreen` for 1:1 parity, or restrict Converter currencies strictly to the 6 backend instruments (`EUR/USD`, `GBP/USD`, `USD/JPY`, `XAU/USD`, `BTC/USD`, `ETH/USD`)?

5. **Settings: About & Paper-Trading Disclaimer (Web Gap)**
   - **Observation:** `README.md` states: *"ForexFlow is a paper-trading and educational project. It does not execute real financial transactions and does not provide investment or financial advice."* However, `forexflow-frontend/src/pages/Settings.jsx` only shows a `"Simulated"` pill on the Capital Base card and omits a dedicated About / Paper-Trading Disclaimer block.
   - **Android plan:** Include the explicit About & Paper-Trading Disclaimer section on Android `SettingsScreen` as planned.

---

## 3. Web-Side Bugs & Inconsistencies Found in `forexflow-frontend/`

*(Documented strictly for Android parity awareness — no web files were modified.)*

1. **Undefined `font-display` & unused CSS/fonts (`LiveDesk.jsx`, `tailwind.config.js`, `index.html`, `App.css`):**
   - `LiveDesk.jsx:41` applies `font-display`, which is not configured in `tailwind.config.js` (`theme.extend` only defines `colors.primary`), so it falls back to `:root` `Manrope`.
   - `index.css:42` sets `:root { font-family: 'Manrope', ... }`, yet `Login`, `CurrencyConverter`, `HistoricalAnalysis`, `PnL`, and `Settings` apply `font-sans` (Tailwind default stack, ignoring `Manrope` and `Inter`).
   - `index.html:9` loads `Material Symbols Outlined`, which is never used (all icons use `lucide-react`).
   - `src/App.css` contains unused Vite starter template styles (`#root { max-width: 1280px; padding: 2rem; text-align: center; }`, `.logo-spin`), and `index.css:30` defines an unused `@keyframes marquee`.
   - `tailwind.config.js:10` and `index.css:43` define `--primary-color` / `primary` as `#13ec5b`, which is only used in `PortfolioContext.jsx:329` loading screen; pages instead use Indigo (`#4f46e5`/`#6366f1`), Blue (`#2563eb`), or Neon Green (`#00FF88`).

2. **SSE stream ignores `PRICE_TICK` & `connected` events (`PortfolioContext.jsx:268-309`):**
   - `PortfolioContext` connects to `/api/market/stream?token=...` but only registers listeners for `TRADE_CLOSED` and `AUTOMATION_TRIGGERED`. Live prices across all pages still rely on 30-second REST polling in `useMarketData.js` and `useForexData.js`.

3. **`resetAccount` missing `X-Idempotency-Key` (`PortfolioContext.jsx:250-261`):**
   - `executeTrade` and `closeOpenTrade` pass `idempotency: true`, whereas `resetAccount` sends `POST /api/users/reset` without `idempotency: true`.

4. **Side-effect inside React state updater (`PortfolioContext.jsx:153-171`):**
   - `setActiveSymbol` invokes `apiFetch('/api/users/me/symbol', { method: 'PUT', ... })` inside `setActiveSymbolState((prev) => ...)`. Because `src/main.jsx` wraps the app in `<StrictMode>`, state updaters run twice in development, triggering duplicate `PUT` requests.

5. **Aggressive token wipe on boot network failure (`PortfolioContext.jsx:104-114`):**
   - Initial `/api/auth/me` `.catch(() => resetAuthState())` clears `ff_token` on *any* error (including offline/timeout/5xx), unlike `refreshPortfolio` (`line 79`) which only clears auth on `401`, `403`, or `404`. Android must NOT clear credentials on offline/transient errors.

6. **Frankfurter cross-pair trend indicator bug (`useForexData.js:118`):**
   - For appended Frankfurter pairs (`USD/CHF`, `USD/AUD`, `USD/CAD`), `trend` is computed as `rateVal >= 1 ? 'UP' : 'DOWN'` instead of comparing to `prevMidRef`. Thus `USD/CHF` (< 1.0) always displays `DOWN` and `USD/CAD` (> 1.0) always displays `UP`.

7. **Stale conversion result & non-reset lot override (`CurrencyConverter.jsx:63-76, 86-90`):**
   - `handleSwap` does not reset `lotOverridden` to `false`.
   - `useEffect` does not update `convertedAmount` if `rates` lacks one of the selected currencies (e.g., if a quote fails to load), leaving the previous pair's converted value on screen.
   - `leaderboard` container (`line 419`) combines `divide-y` with `grid-cols-1 md:grid-cols-2`, producing uneven horizontal dividers across the two columns.

8. **`LiveDesk.jsx` hardcoded instrument list & coarse lot step (`LiveDesk.jsx:122-128, 143-144`):**
   - `<select>` hardcodes 6 pairs instead of reading `instruments` from `PortfolioContext`.
   - Lot sizing slider has `min="0.1" step="0.1"`, preventing micro-lot sizing (`0.01–0.09`) available in `CurrencyConverter` and `HistoricalAnalysis`.

9. **Non-USD quote currency (`USD/JPY`) pip value, risk, margin & floating PnL math mismatch (`RiskEngine.js:35-43`, `HistoricalAnalysis.jsx:241-251`, `PnL.jsx:625`):**
   - `calculateTradeStats` computes `pipValueNum = lots * contractSize * pipUnit` and `moneyAtRisk = lots * contractSize * slPips * pipUnit`, formatting both as `$` (USD). For `USD/JPY`, the quote currency is `JPY`, not `USD`, so pip value and dollar risk are overstated by ~150x (`USD/JPY` rate) when not converted to USD.
   - Margin `(lots * contractSize * livePrice) / leverage` also multiplies `USD/JPY` notional by `~150` JPY/USD instead of using USD notional (though note: `RiskEngine.js` comment explicitly states this matches `forexflow-backend` `tradeController`'s formula — Android should verify against backend `API_CONTRACT.md`).

10. **Per-row polling storm in `PnL.jsx` (`PnL.jsx:619`):**
    - `LivePositionItem` calls `useMarketData(base, target, 30)` for every open trade row, firing 3 REST calls (`candles`, `quote`, `analysis`) per open position every 30s even though it only reads `prices.bid` / `prices.ask`.

11. **Chart zoom reset & object mutation in `HistoricalAnalysis.jsx` (`lines 457, 501`):**
    - Mutates `seriesRef.current.chartType = chartType` directly on the `lightweight-charts` series instance.
    - Calls `chart.timeScale().fitContent()` on every 30s `ohlcData` poll, resetting user pan/zoom.

12. **Recent closed trades filter & empty-state mismatch (`HistoricalAnalysis.jsx:513-516, 1255, 1323-1325`):**
    - `recentClosedTrades` slices `.slice(0, 8)` *before* filtering by `activePair`, hiding closed trades on `activePair` if 8 newer trades occurred on other pairs.
    - Empty-state check tests `recentClosedTrades.length === 0` (all pairs) rather than `activePair`-filtered closed trades, rendering an empty box when another pair has closed trades.

13. **Cross-page `activeSymbol` dropdown desync (`HistoricalAnalysis.jsx:707`):**
    - Selecting a conversion-only pair (e.g., `USD/CHF` or `USD/EUR`) in `CurrencyConverter` persists it to `activeSymbol`, and navigating to `/analysis` makes `<select>` visually show `'EUR/USD'` fallback while `activePair` remains `USD/CHF`.

14. **Destructive Account Reset without confirmation + `window.alert` (`Settings.jsx:27-42`):**
    - Clicking `Reset Account to $100,000.00` immediately closes all open positions and resets balance without a confirmation dialog, then triggers a blocking browser `window.alert()` alongside the inline banner.
    - `Online`/`Offline` badge (`line 67`) only checks `Boolean(user)`, not actual network/SSE state.

15. **Single-slot SSE toast & redundant mobile navigation (`GlobalRiskWatcher.jsx`, `CurrencyConverter.jsx`, `Sidebar.jsx`):**
    - `lastAutomationEvent` holds a single object, so back-to-back SSE events overwrite prior notifications before the 6s timer elapses.
    - `CurrencyConverter.jsx` renders a second sticky top bar showing balance and avatar, duplicating `Sidebar.jsx` lines 78–92.
    - `Sidebar.jsx` occupies `w-20` (80px) permanently on narrow screens without a mobile drawer or bottom bar.
