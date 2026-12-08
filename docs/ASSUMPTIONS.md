# ForexFlow Backend Assumptions & Ambiguities

> **Scope**: Assumptions, edge cases, and behavioral nuances observed in `forexflow-backend/src/` that Android and client implementations must account for.
>
> **Phase 0 Confirmation**: User confirmed 1:1 parity scope for `forexflow-android/` — including all web routes (`AnalysisScreen`, `PortfolioPnLScreen`, `AutomationScreen`, `Tools` [`Converter` + `LiveDesk`], and `SettingsScreen` behind `AuthScreen`), global SSE snackbar, and Frankfurter external FX feed. `forexflow-backend/` and `forexflow-frontend/` remain untouched.

---

## 1. Money, Price Precision & Currency Conversion

1. **USD Account Denomination**:
   - All user accounts are initialized with `balance = 100000.0` (implicitly USD, formatted with `$` in backend error messages such as `Insufficient margin. Required: $..., Available: $...`).
2. **Backend Quote-Currency PnL & Margin Assumption (Critical for `USD/JPY`)**:
   - In `tradeController.js` (`openTradeForUser` / `closeTradeForUser`) and `automationEngine.js` (`evaluateOpenTrades` / `evaluateAutomationRules`), **no FX conversion is performed for non-USD quote currencies**:
     - Margin is always computed as:  
       `margin = Number(((entry * lots * instrument.contractSize) / leverage).toFixed(2))`
     - Realized and floating PnL are always computed as:  
       `pnl = Number((priceDiff * lots * instrument.contractSize).toFixed(2))`
   - For `BTC/USD`, `ETH/USD`, `EUR/USD`, `GBP/USD`, and `XAU/USD` (all USD-quoted), this formula produces USD directly.
   - For **`USD/JPY`** (JPY-quoted, `contractSize = 100000`, `entry ~ 149.5`), the backend treats the resulting numeric `margin` (`~29,900` for 1 lot at 500x) and `pnl` directly as USD-denominated account balance deltas without dividing by the `USD/JPY` rate. **Android client calculators (position sizer, margin preview, live floating PnL) must match this exact backend formula** unless/until the backend implements quote-to-USD conversion (tracked in `docs/BACKEND_REQUESTS.md`).
3. **Rounding Rules**:
   - **Prices** (`bid`, `ask`, `mid`, `spread`, EMA/ATR/S&R): rounded to `instrument.decimals` (`2` for `BTC/USD`, `ETH/USD`, `XAU/USD`; `3` for `USD/JPY`; `5` for `EUR/USD`, `GBP/USD`) via `Math.round((v + Number.EPSILON) * 10^d) / 10^d`.
   - **Money** (`margin`, `pnl`, `newBalance`, `realizedPnl`, `grossProfit`, `grossLoss`, `accountHealth`, `lockedMargin`): rounded to `2` decimal places (`Number((...).toFixed(2))`).
   - **Percentages & Ratios** (`winRate`, `profitFactor`, `maxDrawdownPercent`, `rsi14`): rounded to `2` decimal places.
   - **Automation Lot Sizing**: floored to `0.01` lot increments (`Math.floor(rawLots * 100) / 100`), minimum `0.01`, capped by `maxAffordableLots` at 90% of `user.balance`.

---

## 2. Timestamp & Timezone Formats

Clients must parse **four distinct timestamp formats** across the API, all in **UTC**:

| Format | Where Used | Example |
| :--- | :--- | :--- |
| **SQLite `DATETIME` (`YYYY-MM-DD HH:MM:SS`, UTC, no `T`/`Z`)** | `user.created_at`, `automation_rules.created_at`, `automation_logs.created_at`, initial `equityCurve[0].timestamp` | `"2026-12-05 10:00:00"` |
| **ISO-8601 UTC (`YYYY-MM-DDTHH:mm:ss.sssZ`)** | `/api/health.timestamp`, `trade.date`, `trade.closed_at`, `equityCurve[1..n].timestamp` | `"2026-12-05T10:15:00.000Z"` |
| **UNIX Epoch Milliseconds (`number`)** | `QuoteObject.timestamp`, `Analysis.timestamp`, SSE `connected` / `PRICE_TICK` / `TRADE_CLOSED` / `AUTOMATION_TRIGGERED` `timestamp` | `1733393700000` |
| **UNIX Epoch Seconds (`integer`)** | `Candle.time`, `emaSeries.ema20/50/200[*].time` | `1733389200` |

- `Candle.datetime` is `"YYYY-MM-DD HH:MM:SS"` (intraday) or `"YYYY-MM-DD"` (`1day`/`1week`/`1month`) in UTC for simulated candles, or the raw Twelve Data `datetime` string when `source === "twelvedata"`. Clients should prefer `Candle.time` (UNIX seconds) for chart rendering and sorting.

---

## 3. Market Data, Caching & Offline Fallback Behavior

1. **Server-Side Fallback to Simulated Feed**:
   - `marketService.js` uses `TWELVE_DATA_API_KEY` (or `TWELVEDATA_API_KEY`) when configured, with a `6_000` ms upstream timeout and a `30_000` ms cooldown after HTTP `429`.
   - If the API key is missing, rate-limited, times out, or returns invalid/empty data, `/api/market/quote`, `/api/market/candles`, and `/api/market/analysis` **do not fail**; they seamlessly fall back to deterministic PRNG + micro-walk simulated data with `"source": "simulated"`.
   - **Important**: Simulated prices are held in an in-process `Map` (`simulatedPrices`). Restarting the Node process resets simulated prices back to `SEED_PRICES` (`BTC/USD: 95000`, `ETH/USD: 3200`, `EUR/USD: 1.085`, `GBP/USD: 1.275`, `USD/JPY: 149.5`, `XAU/USD: 2650`).
2. **Server-Side Caching**:
   - Quotes are cached for `10s` (`QUOTE_CACHE_TTL_MS = 10_000`).
   - Candles are cached for `60s` (`CANDLE_CACHE_TTL_MS = 60_000`).
   - Concurrent requests for the same cache key are deduplicated via `inFlightRequests`.
3. **Client Offline / Disconnected Behavior**:
   - When the Android device has no network connectivity to the ForexFlow backend, trade execution (`POST /api/trades`), closes (`PUT /api/trades/:id/close`), resets (`POST /api/users/reset`), and automation CRUD must be treated as unavailable (or queued/blocked with clear offline UI), while previously cached portfolio, trades, and candle snapshots may be displayed as stale/read-only.
   - Because `GET /api/market/stream` does **not** support `Last-Event-ID` or event replay, after any SSE reconnect or offline recovery the client **must** perform a REST resync (`GET /api/users/me` or `GET /api/trades`, plus `GET /api/automation/rules` and `GET /api/automation/logs`) so missed `TRADE_CLOSED` or `AUTOMATION_TRIGGERED` events are not lost.

---

## 4. SSE (`GET /api/market/stream`) Delivery Semantics

1. **Passive Tick Emission**:
   - `PRICE_TICK` is only emitted when `getLiveQuote(pair)` executes a cache-miss fetch or when `AutomationEngine.evaluateOpenTrades` runs (every `10s` *only if* there is at least one `OPEN` trade in the database across any user).
   - If no user has an `OPEN` trade and no client polls `/api/market/quote` or `/api/market/analysis`, the SSE stream will emit `connected` and `: ping` heartbeats every `20s`, with **zero** `PRICE_TICK` events. Clients expecting live quotes on a flat account must still periodically poll `GET /api/market/quote` (or trigger a quote fetch) rather than relying solely on SSE pushes.
2. **Auth Precedence**:
   - `extractSseToken` checks `Authorization: Bearer ...` first, and only falls back to `?token=...` if no `Authorization: Bearer ` header is present.
   - Standard Android `OkHttp` SSE clients should pass `Authorization: Bearer <jwt>` in headers rather than `?token=` in the URL query string to avoid leaking JWTs in proxy/server access logs.

---

## 5. Authentication, 401 Behavior & Session Lifecycle

1. **Token Expiration (`24h`)**:
   - JWTs expire 24 hours after `register`/`signup`/`login`. There is **no** `/api/auth/refresh` endpoint.
   - Any `401` response from a protected endpoint (`protect` middleware) or `/api/market/stream` means the session is missing, invalid, or expired; the client must clear stored credentials, close any active SSE stream, and redirect to the login screen.
   - Note: `POST /api/auth/login` also returns `401` (`"Invalid credentials."`) for bad username/password—401 handling must distinguish login failures from authenticated session expiration.
2. **Password & Username Constraints**:
   - `username` is trimmed on `register`/`login` (`min length 3` on register) and compared case-insensitively (`COLLATE NOCASE` in SQLite).
   - `password` is **not** trimmed (`min length 4` on register).

---

## 6. Portfolio, Symbol Selection, Reset & Stats Edge Cases

1. **Active Symbol vs. Tradable Instruments**:
   - `PUT /api/users/me/symbol` allows any 3-letter currency pair (`^[A-Z]{3}$` with `base !== target`), not just the 6 registered instruments. However, `GET /api/market/quote`, `/candles`, `/analysis`, `POST /api/trades`, and `POST /api/automation/rules` reject anything outside the 6 supported instruments (`BTC/USD`, `ETH/USD`, `EUR/USD`, `GBP/USD`, `USD/JPY`, `XAU/USD`) with `400`. Android should restrict symbol selection UI to `GET /api/market/instruments`.
2. **Account Reset (`POST /api/users/reset`) Side Effects**:
   - Resets `users.balance = 100000.0`, `users.realized_pnl = 0.0`, and sets `OPEN` trades to `CLOSED` with `pnl = 0.0` and `exit_price = null`.
   - **Pre-existing `CLOSED` trades are NOT deleted** and keep their original `pnl`. Consequently, after a reset:
     - `GET /api/trades/stats` computes `netPnl` from `users.realized_pnl` (`0`), whereas `winRate`, `winningTrades`, `losingTrades`, `grossProfit`, `grossLoss`, `profitFactor`, `maxDrawdownPercent`, and `equityCurve` are computed from **all** historical `CLOSED` rows in `trades` (including pre-reset trades and `pnl = 0` reset-closed trades, which count toward `losingTrades` because `winningTrades` checks `pnl > 0`).
   - Reset does **not** disable or delete `automation_rules` or `automation_logs`, and does **not** emit `TRADE_CLOSED` SSE events.
3. **`GET /api/trades/stats` `accountHealth` vs. Live Equity**:
   - `stats.accountHealth` is `user.balance + lockedMargin` (does **not** include floating unrealized PnL of open positions). Clients displaying live equity / margin level must add client-computed floating PnL from current quotes.
4. **Boolean Type Differences**:
   - `automation_rules.enabled` is returned as integer `0` or `1` (SQLite), whereas `POST /api/automation/rules` and `PATCH /api/automation/rules/:id/toggle` accept booleans (`true`/`false`).
5. **Dual Endpoint Shapes**:
   - `GET /api/trades/stats` returns all stat fields both at the top level and nested under `"stats"`.
   - `GET /api/users/me` returns both `"trades"` and `"tradeHistory"`.
   - `POST /api/trades`, `PUT /api/trades/:id/close`, and `POST /api/users/reset` return both `"balance"` and `"newBalance"`.
