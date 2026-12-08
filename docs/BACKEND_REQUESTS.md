# ForexFlow Backend Enhancement & Parity Requests

> **Context**: Gaps and enhancements identified in `forexflow-backend/src/` during Phase 0 discovery that would improve Android client reliability, financial accuracy, and feature parity. Per Phase 0 rules, `forexflow-backend/` has **not** been modified.

---

## Priority 1 — High Impact for Mobile Reliability & Correctness

### 1. `Last-Event-ID` & `id:` Field Support on `GET /api/market/stream`
- **Current State (`marketRoutes.js`, `marketService.js`)**:
  - `sendEvent` writes only `event: <name>` and `data: <json>\n\n` with **no `id:` line**.
  - `router.get('/stream', ...)` ignores the `Last-Event-ID` request header and keeps no replay buffer.
- **Requested Change**:
  - Assign monotonically increasing event IDs (`id: <seq>\n`) to emitted SSE frames (especially `TRADE_CLOSED` and `AUTOMATION_TRIGGERED`).
  - Maintain a bounded per-user in-memory ring buffer (e.g., last 100 user-scoped events / 5 minutes) and replay missed events when a reconnecting client sends `Last-Event-ID`.
- **Android Benefit**: Mobile networks frequently drop long-lived SSE connections; `Last-Event-ID` prevents missing `TRADE_CLOSED` (SL/TP/margin call) and `AUTOMATION_TRIGGERED` notifications without forcing a full REST reload on every brief blip.

### 2. `X-Idempotency-Key` Support on `POST /api/users/reset`
- **Current State (`userController.js`, `tradeController.js`)**:
  - Only `POST /api/trades` and `PUT /api/trades/:id/close` read `X-Idempotency-Key` and persist to `idempotency_keys`.
  - `POST /api/users/reset` (and legacy `PUT /api/users/portfolio/:username/reset`) ignores `X-Idempotency-Key`.
- **Requested Change**:
  - Reuse the `idempotency_keys` lookup/save pattern inside `userController.resetAccount` (`runInTransaction`), keyed by `(key, req.user.id, 'POST /api/users/reset')`, returning `409` on cross-user/cross-endpoint key reuse.
- **Android Benefit**: Safely supports client retry policies on account reset without risking a delayed retry wiping trades opened immediately after the first reset succeeded.

### 3. Explicit 3% Daily Drawdown Circuit-Breaker Status in API Responses
- **Current State (`automationEngine.js`)**:
  - The 3% daily drawdown circuit breaker (`dailyNetPnl <= -drawdownThreshold || dailyLosses >= drawdownThreshold` using `user.balance * 0.03`) is computed only inside `evaluateAutomationRules` when an `EMA_CROSS_RSI` signal occurs.
  - Clients can only infer it retroactively if a `CIRCUIT_BREAKER` row appears in `GET /api/automation/logs`.
- **Requested Change**:
  - Extract daily drawdown evaluation into a shared helper and expose a `circuitBreaker` object on `GET /api/automation/rules` and/or `GET /api/trades/stats`:
    ```json
    "circuitBreaker": {
      "active": false,
      "thresholdPercent": 3.0,
      "thresholdAmount": 3000.0,
      "dailyNetPnl": -420.5,
      "dailyLosses": 420.5
    }
    ```
- **Android Benefit**: Allows the Automation and Analytics screens to proactively display a clear circuit-breaker status banner and remaining daily loss headroom.

### 4. Quote-Currency to USD Conversion for Non-USD Pairs (`USD/JPY`)
- **Current State (`tradeController.js`, `automationEngine.js`)**:
  - `margin = (entry * lots * contractSize) / leverage` and `pnl = priceDiff * lots * contractSize` assume the quote currency is USD.
  - For `USD/JPY` (`contractSize = 100000`), margin and PnL are effectively calculated in JPY and added/subtracted directly from the USD balance (`~150x` overstated).
- **Requested Change**:
  - Convert `margin` and `pnl` to account currency (USD) when quote currency != `USD` (for `USD/JPY`, divide quote-denominated margin by `entry` and quote-denominated PnL by `exitPrice` / mark price).
- **Android Benefit**: Accurate margin requirements, position sizing, and PnL on `USD/JPY`. *(Note: Until changed, Android must replicate the backend's current un-converted formula so client previews match server execution.)*

---

## Priority 2 — Parity, Consistency & UX Polish

### 5. Post-Reset Consistency in `GET /api/trades/stats`
- **Current State (`userController.js`, `tradeController.js`)**:
  - `POST /api/users/reset` resets `users.realized_pnl = 0.0` and closes `OPEN` trades with `pnl = 0.0`, but leaves pre-reset `CLOSED` trades intact with their historical `pnl`.
  - As a result, `stats.netPnl` (`0`) diverges from `stats.grossProfit - stats.grossLoss`, `stats.equityCurve`, and `stats.winRate` (which still include pre-reset trades and count `pnl = 0` reset-closed trades as `losingTrades`).
- **Requested Change**:
  - Track a `last_reset_at` timestamp (or `account_epoch` integer) on `users` and `trades`, and scope `GET /api/trades/stats` (and the `AutomationEngine` daily drawdown query) to the current epoch—or exclude `RESET`-closed `pnl = 0` trades from win/loss stats.

### 6. Live `PRICE_TICK` Broadcasts When Account Has Zero Open Trades
- **Current State (`automationEngine.js`, `marketService.js`)**:
  - `AutomationEngine.runTick()` skips quote polling when `openTrades.length === 0 && enabledRules.length === 0`, and `evaluateAutomationRules` does not emit ticks unless `getLiveQuote()` misses cache.
  - Thus, an SSE client with no open positions receives no `PRICE_TICK` events unless someone polls `/api/market/quote`.
- **Requested Change**:
  - Track active SSE symbol subscriptions and periodically refresh quotes (every 10s, matching `QUOTE_CACHE_TTL_MS`) for subscribed symbols so `PRICE_TICK` streams continuously even when flat.

### 7. Standardize Timestamps to ISO-8601 UTC (`...Z`)
- **Current State (`db.js`, `tradeController.js`)**:
  - `users.created_at`, `automation_rules.created_at`, `automation_logs.created_at`, and `equityCurve[0].timestamp` use SQLite `CURRENT_TIMESTAMP` (`"YYYY-MM-DD HH:MM:SS"`), whereas `trades.date`, `trades.closed_at`, and `/api/health` use ISO-8601 (`"YYYY-MM-DDTHH:mm:ss.sssZ"`).
- **Requested Change**:
  - Emit ISO-8601 UTC strings consistently across all models and responses.

### 8. Auth Token Expiry Metadata & Idempotency Payload Verification
- **Current State (`authController.js`, `tradeController.js`)**:
  - Login/register responses return `token` without `expiresAt` / `expiresIn` (client must decode the JWT `exp` claim or hardcode 24h), and there is no `/api/auth/refresh` endpoint.
  - `X-Idempotency-Key` replay does not verify that the request body matches the original request, and `executeTrade` records `endpoint` with Express's trailing slash (`'POST /api/trades/'`).
- **Requested Change**:
  - Include `expiresIn: 86400` / `expiresAt` in `/api/auth/login` and `/api/auth/register` responses.
  - Store a SHA-256 request body hash in `idempotency_keys` and return `422`/`409` if the same key is reused with different parameters.
