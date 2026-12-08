# ForexFlow Backend REST & SSE API Contract

> **Source of Truth**: Derived directly from `forexflow-backend/src/` (`server.js`, `config/*.js`, `middleware/*.js`, `models/*.js`, `controllers/*.js`, `routes/*.js`, `services/*.js`) and `DEPLOYMENT.md`.  
> **Note**: `docs/web-reference/` does not exist in this repository.

---

## 1. Transport, Base URL & Global Middleware

### 1.1 Base URL & Content Type
- **Local Development Base URL**: `http://localhost:3001` (configurable via `PORT`, defaults to `3001`).
- **Production Base URL**: Configured per deployment (e.g., Render URL `https://<service>.onrender.com`).
- **Request Body Parsing**: `application/json` with a `1mb` payload limit (`express.json({ limit: '1mb' })`).
- **Response Content-Type**: `application/json; charset=utf-8` for all REST endpoints; `text/event-stream` for `GET /api/market/stream`.

### 1.2 Authentication (`Authorization: Bearer <token>`)
- Protected endpoints require `Authorization: Bearer <jwt_token>`.
- JWTs are signed with `HS256` using `JWT_SECRET`, contain payload `{ id: number, username: string }`, and expire in `24h`.
- **Middleware (`authMiddleware.js` -> `protect`)**:
  - Header missing, does not start with `'Bearer '` (exact case-sensitive prefix), or empty after `'Bearer '` -> `401`:
    ```json
    { "error": "Not authorized to access this route. Token missing." }
    ```
  - Invalid signature, expired JWT, or missing `id`/`username` in payload -> `401`:
    ```json
    { "error": "Not authorized. Session invalid or expired." }
    ```
- **SSE Exception (`GET /api/market/stream`)**: Accepts `Authorization: Bearer <token>` header **OR** `?token=<jwt>` query parameter (`marketRoutes.js:extractSseToken`). Note: if an `Authorization: Bearer ...` header is present, it takes precedence over `?token=`. Missing or invalid token returns `401` JSON:
  ```json
  { "error": "Not authorized. Invalid or missing token." }
  ```

### 1.3 Idempotency (`X-Idempotency-Key`)
- **Supported Endpoints**:
  - `POST /api/trades` (and legacy `POST /api/trades/portfolio/:username/trade`)
  - `PUT /api/trades/:id/close` (and legacy `PUT /api/trades/portfolio/:username/trade/close`)
  - **Not supported** on `POST /api/users/reset` or any other endpoint.
- **Header**: `X-Idempotency-Key: <client-generated-uuid>` (trimmed; empty/whitespace strings are ignored).
- **Storage (`idempotency_keys` table)**:
  - `key TEXT PRIMARY KEY` (globally unique across all users and endpoints)
  - `user_id INTEGER NOT NULL`
  - `endpoint TEXT NOT NULL`
  - `status_code INTEGER NOT NULL`
  - `response_json TEXT NOT NULL`
  - `created_at DATETIME DEFAULT CURRENT_TIMESTAMP`
- **Replay Behavior**:
  - Checked both before and inside the SQLite `BEGIN IMMEDIATE` transaction.
  - If `key`, `user_id`, and `endpoint` all match a prior **successful** request (`201` on open, `200` on close), the server immediately replays the stored `status_code` and `response_json` body without re-executing the trade or emitting SSE `TRADE_CLOSED` events.
  - Note: Request body equality is not re-validated against the original request on replay; failed requests (`4xx`/`5xx`) are not persisted to `idempotency_keys`.
  - Note on `endpoint` key string in `executeTrade`: computed as `${req.method} ${req.baseUrl}${req.route?.path || req.path}`, which evaluates to `'POST /api/trades/'` on the primary route and `'POST /api/trades/portfolio/:username/trade'` on the legacy route. In `closeTrade`, `endpoint` is explicitly `'PUT /api/trades/${tradeId}/close'`.
- **Conflict Behavior (`409 Conflict`)**:
  - If the same `X-Idempotency-Key` was previously used by a different `user_id` or a different `endpoint`, the server throws `409`:
    ```json
    { "error": "Idempotency key has already been used for a different request." }
    ```

### 1.4 Rate Limiting (`/api/auth/*`)
- Applied exclusively to `/api/auth/*` routes (`server.js:authRateLimiter`).
- **Limit**: `Number(process.env.AUTH_RATE_LIMIT_MAX) || 60` requests per `60_000` ms (1 minute) per client IP (`req.ip || req.socket?.remoteAddress || 'unknown'`).
- Bypassed when `DISABLE_AUTH_RATE_LIMIT === 'true'`.
- **Exceeded Response (`429 Too Many Requests`)**:
  - Header: `Retry-After: <seconds>` (minimum `1`)
  - Body:
    ```json
    { "error": "Too many authentication requests. Please try again shortly." }
    ```

### 1.5 CORS
- Configured via `cors` middleware (`server.js`):
  - **Built-in allowed origins**: `http://localhost:5173`, `http://localhost:4173`, `capacitor://localhost`, `http://localhost`.
  - **Additional origins**: Comma-separated `ALLOWED_ORIGINS` env var.
  - **No `Origin` header** (e.g., native Android Retrofit/OkHttp, cURL): Allowed (`callback(null, true)`).
  - **Disallowed `Origin`**: Rejected silently (`callback(null, false)` — no `Access-Control-Allow-Origin` header returned).
  - **`credentials`**: `true`.

### 1.6 Error Envelope & 404 Handling
- All non-2xx JSON errors follow:
  ```json
  { "error": "<human-readable message>" }
  ```
- Unknown `/api/*` routes return `404`:
  ```json
  { "error": "Not found: <METHOD> <originalUrl>" }
  ```
- In `errorHandler.js`, if `statusCode >= 500` and either `NODE_ENV === 'production'` or the error is a `SQLITE_*` error, the message is sanitized to `"Internal Server Error"`.

---

## 2. Canonical Data Models

### 2.1 `UserObject` (`toSafeUser`)
| Field | Type | Notes |
| :--- | :--- | :--- |
| `id` | `number` (integer) | Auto-increment primary key |
| `username` | `string` | Unique (SQLite `COLLATE NOCASE`) |
| `balance` | `number` (float) | Available free balance (starts at `100000.0`) |
| `realized_pnl` | `number` (float) | Cumulative closed PnL (starts at `0.0`) |
| `leverage` | `number` (integer) | Account leverage (default `500`) |
| `active_base` | `string` | Default `"EUR"` |
| `active_target` | `string` | Default `"USD"` |
| `activeSymbol` | `{ base: string, target: string }` | Derived from `active_base` / `active_target` |
| `created_at` | `string` | SQLite `CURRENT_TIMESTAMP` (`"YYYY-MM-DD HH:MM:SS"` UTC) |

### 2.2 `TradeObject`
| Field | Type | Notes |
| :--- | :--- | :--- |
| `id` | `string` (UUID v4) | Primary key |
| `user_id` | `number` (integer) | Owner user ID |
| `pair` | `string` | Canonical symbol, e.g. `"BTC/USD"` |
| `type` | `"BUY" \| "SELL"` | Order direction |
| `entry` | `number` (float) | Server-authoritative `ask` (BUY) or `bid` (SELL) |
| `exit_price` | `number \| null` | `null` while `OPEN` or if closed via `/reset`; `bid` (BUY) or `ask` (SELL) on close |
| `lots` | `number` (float) | Position size in lots |
| `margin` | `number` (float) | `(entry * lots * contractSize) / user.leverage`, rounded to 2 decimals |
| `stop_loss` | `number \| null` | Optional SL price |
| `take_profit` | `number \| null` | Optional TP price |
| `status` | `"OPEN" \| "CLOSED"` | Position status |
| `pnl` | `number` (float) | `0.0` while `OPEN`; realized PnL rounded to 2 decimals on close |
| `date` | `string` | ISO-8601 UTC string (`new Date().toISOString()`) |
| `closed_at` | `string \| null` | ISO-8601 UTC string when closed, else `null` |

### 2.3 `InstrumentObject`
| Field | Type | Notes |
| :--- | :--- | :--- |
| `symbol` | `string` | `"BTC/USD"`, `"ETH/USD"`, `"EUR/USD"`, `"GBP/USD"`, `"USD/JPY"`, `"XAU/USD"` |
| `twelveDataSymbol` | `string` | Upstream Twelve Data symbol |
| `assetClass` | `"crypto" \| "forex" \| "commodity"` | Asset category |
| `decimals` | `number` (integer) | `2` (`BTC/USD`, `ETH/USD`, `XAU/USD`), `3` (`USD/JPY`), `5` (`EUR/USD`, `GBP/USD`) |
| `pipSize` | `number` (float) | Pip increment |
| `contractSize` | `number` (integer) | `1` (crypto), `100` (`XAU/USD`), `100000` (forex) |
| `defaultSpread` | `number` (float) | Fixed spread applied around mid price |
| `maxLeverage` | `number` (integer) | `100` (crypto), `500` (forex/commodity) |

### 2.4 `QuoteObject`
| Field | Type | Notes |
| :--- | :--- | :--- |
| `symbol` | `string` | Canonical pair |
| `bid` | `number` (float) | Rounded to `instrument.decimals` |
| `ask` | `number` (float) | Rounded to `instrument.decimals` |
| `mid` | `number` (float) | Rounded to `instrument.decimals` |
| `spread` | `number` (float) | `ask - bid`, rounded to `instrument.decimals` |
| `decimals` | `number` (integer) | Instrument decimal precision |
| `contractSize` | `number` (integer) | Instrument contract size |
| `timestamp` | `number` (integer) | UNIX epoch milliseconds (`Date.now()`) |
| `source` | `"twelvedata" \| "simulated"` | Market data origin |

### 2.5 `AutomationRuleObject`
| Field | Type | Notes |
| :--- | :--- | :--- |
| `id` | `string` (UUID v4) | Primary key |
| `user_id` | `number` (integer) | Owner user ID |
| `pair` | `string` | Supported canonical instrument symbol |
| `timeframe` | `string` | Normalized interval (e.g. `"1h"`, `"15min"`, `"1day"`) |
| `strategy_type` | `string` | Currently `"EMA_CROSS_RSI"` |
| `risk_percent` | `number` (float) | `> 0` and `<= 10` (default `1.0`) |
| `enabled` | `number` (`0 \| 1`) | SQLite integer boolean (`1` = enabled, `0` = disabled) |
| `last_triggered_candle` | `string \| null` | UNIX seconds string of last evaluated trigger/circuit-breaker candle |
| `created_at` | `string` | SQLite `CURRENT_TIMESTAMP` (`"YYYY-MM-DD HH:MM:SS"` UTC) |

### 2.6 `AutomationLogObject`
| Field | Type | Notes |
| :--- | :--- | :--- |
| `id` | `string` (UUID v4) | Primary key |
| `rule_id` | `string \| null` | Null for `STOP_LOSS`, `TAKE_PROFIT`, `MARGIN_CALL`; UUID for rule signals / `CIRCUIT_BREAKER` |
| `user_id` | `number` (integer) | Owner user ID |
| `pair` | `string` | Instrument symbol |
| `signal` | `string` | `"BUY"`, `"SELL"`, `"STOP_LOSS"`, `"TAKE_PROFIT"`, `"MARGIN_CALL"`, `"CIRCUIT_BREAKER"` |
| `reason` | `string` | Human-readable trigger explanation |
| `trade_id` | `string \| null` | Related trade UUID (`null` for `CIRCUIT_BREAKER`) |
| `created_at` | `string` | SQLite `CURRENT_TIMESTAMP` (`"YYYY-MM-DD HH:MM:SS"` UTC) |

---

## 3. REST Endpoints Reference

### 3.1 Health Check

#### `GET /api/health`
- **Auth**: Public
- **Response `200`**:
  ```json
  {
    "status": "ok",
    "service": "forexflow-backend",
    "timestamp": "2026-12-05T10:15:00.000Z"
  }
  ```

---

### 3.2 Authentication (`/api/auth/*`)

All `/api/auth/*` routes pass through `authRateLimiter` (`60` req/min/IP).

#### `POST /api/auth/register` (alias: `POST /api/auth/signup`)
- **Auth**: Public
- **Request Body**:
  ```json
  {
    "username": "alice_fx",
    "password": "StrongPassword123"
  }
  ```
  - `username`: required string, trimmed length `>= 3` (uniqueness is case-insensitive via `COLLATE NOCASE`).
  - `password`: required string, length `>= 4` (not trimmed).
- **Response `201`**:
  ```json
  {
    "success": true,
    "token": "<jwt>",
    "user": { "...UserObject" },
    "trades": []
  }
  ```
- **Errors**:
  - `400`: `{ "error": "Username must be a string with at least 3 characters." }` or `{ "error": "Password must be a string with at least 4 characters." }`
  - `409`: `{ "error": "Username already exists." }`
  - `429`: Rate limit exceeded

#### `POST /api/auth/login`
- **Auth**: Public
- **Request Body**:
  ```json
  {
    "username": "alice_fx",
    "password": "StrongPassword123"
  }
  ```
- **Response `200`**:
  ```json
  {
    "success": true,
    "token": "<jwt>",
    "user": { "...UserObject" },
    "trades": [ { "...TradeObject" } ]
  }
  ```
  - `trades` ordered by `date DESC, rowid DESC`.
- **Errors**:
  - `400`: `{ "error": "Username and password are required." }`
  - `401`: `{ "error": "Invalid credentials." }`
  - `429`: Rate limit exceeded

#### `GET /api/auth/me`
- **Auth**: `Authorization: Bearer <token>`
- **Response `200`**:
  ```json
  {
    "success": true,
    "user": { "...UserObject" },
    "trades": [ { "...TradeObject" } ]
  }
  ```
- **Errors**: `401`, `404` (`{ "error": "User not found." }`), `429`

---

### 3.3 Users & Portfolio (`/api/users/*`)

All `/api/users/*` routes require `Authorization: Bearer <token>`. Legacy `:username` routes enforce case-insensitive ownership (`req.params.username.trim().toLowerCase() === req.user.username.trim().toLowerCase()`) and return `403` on mismatch.

#### `GET /api/users/me`
*(Legacy alias: `GET /api/users/portfolio/:username`)*
- **Auth**: `Authorization: Bearer <token>`
- **Response `200`**:
  ```json
  {
    "success": true,
    "user": { "...UserObject" },
    "balance": 99981.0,
    "realized_pnl": 0.0,
    "activeSymbol": { "base": "EUR", "target": "USD" },
    "tradeHistory": [ { "...TradeObject" } ],
    "trades": [ { "...TradeObject" } ]
  }
  ```
  - Note: `tradeHistory` and `trades` are identical arrays ordered by `date DESC, rowid DESC`.
- **Errors**: `401`, `403` (legacy `:username` mismatch), `404` (`{ "error": "User not found." }`)

#### `PUT /api/users/me/symbol`
*(Legacy alias: `PUT /api/users/portfolio/:username/symbol`)*
- **Auth**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "base": "BTC",
    "target": "USD"
  }
  ```
  - Validation: Both `base` and `target` must be strings. Normalized uppercase `${base}/${target}` must either satisfy `isSupportedInstrument(pair)` OR match `^[A-Z]{3}$` for both `base` and `target` with `base !== target`.
- **Response `200`**:
  ```json
  {
    "success": true,
    "activeSymbol": { "base": "BTC", "target": "USD" }
  }
  ```
- **Errors**: `400` (`"Both base and target symbols are required."` / `"Invalid base or target symbol."`), `401`, `403`, `404`

#### `POST /api/users/reset`
*(Legacy alias: `PUT /api/users/portfolio/:username/reset`)*
- **Auth**: `Authorization: Bearer <token>`
- **Request Body**: None
- **Idempotency**: Does **not** check `X-Idempotency-Key`.
- **Behavior**: Atomically resets `users.balance = 100000.0`, `users.realized_pnl = 0.0`, and updates all `OPEN` trades to `status = 'CLOSED', pnl = 0.0, closed_at = COALESCE(closed_at, <nowIso>)` (leaving `exit_price` unchanged/`null`). Does not delete trades, automation rules, or automation logs, and does not emit SSE `TRADE_CLOSED` events.
- **Response `200`**:
  ```json
  {
    "success": true,
    "balance": 100000.0,
    "newBalance": 100000.0,
    "realized_pnl": 0.0,
    "trades": [ { "...TradeObject" } ]
  }
  ```
- **Errors**: `401`, `403`, `404`

---

### 3.4 Market Data & Technical Analysis (`/api/market/*`)

All REST endpoints under `/api/market/*` except `/api/market/stream` are **public** (no `Authorization` header required).

Pair resolution order for `quote`, `candles`, and `analysis`: `req.params.pair || req.query.symbol || req.query.pair || 'EUR/USD'`. Inputs are URI-decoded, trimmed, uppercased, `-`/`_` replaced with `/`, and 6-character strings without `/` are split `XXX/YYY` (e.g. `BTC-USD`, `BTC%2FUSD`, `eurusd` -> `BTC/USD`, `EUR/USD`).

#### `GET /api/market/instruments`
- **Auth**: Public
- **Response `200`**:
  ```json
  {
    "instruments": [
      {
        "symbol": "BTC/USD",
        "twelveDataSymbol": "BTC/USD",
        "assetClass": "crypto",
        "decimals": 2,
        "pipSize": 1.0,
        "contractSize": 1,
        "defaultSpread": 15.0,
        "maxLeverage": 100
      }
    ]
  }
  ```

#### `GET /api/market/quote` and `GET /api/market/quote/:pair`
- **Auth**: Public
- **Query Params**: `symbol` or `pair` (optional if `:pair` path param is used; defaults to `"EUR/USD"`).
- **Caching**: 10-second in-memory TTL + in-flight request deduplication. Cache miss emits `PRICE_TICK` SSE event.
- **Response `200`**: `QuoteObject`
  ```json
  {
    "symbol": "BTC/USD",
    "bid": 94992.5,
    "ask": 95007.5,
    "mid": 95000.0,
    "spread": 15.0,
    "decimals": 2,
    "contractSize": 1,
    "timestamp": 1733393700000,
    "source": "simulated"
  }
  ```
- **Errors**: `400` (`"Instrument symbol is required."` / `"Unsupported instrument: <input>"`)

#### `GET /api/market/candles` and `GET /api/market/candles/:pair`
- **Auth**: Public
- **Query Params**:
  - `symbol` / `pair` (default `"EUR/USD"`)
  - `interval` (default `"1h"`): Supported values `"1min"` (`"1m"`), `"5min"` (`"5m"`), `"15min"` (`"15m"`), `"30min"` (`"30m"`), `"45min"` (`"45m"`), `"1h"`, `"2h"`, `"4h"`, `"8h"`, `"1day"` (`"1d"`), `"1week"` (`"1w"`), `"1month"` (`"1mo"`). Case-insensitive; aliases normalize to canonical Twelve Data intervals.
  - `outputsize` (default `200`): Integer clamped to `[1, 5000]` (invalid/NaN defaults to `200`).
- **Caching**: 60-second in-memory TTL + in-flight deduplication.
- **Response `200`**:
  ```json
  {
    "symbol": "BTC/USD",
    "interval": "1h",
    "candles": [
      {
        "time": 1733389200,
        "open": 94850.0,
        "high": 95120.5,
        "low": 94790.0,
        "close": 95000.0,
        "volume": 2140,
        "datetime": "2026-12-05 10:00:00"
      }
    ],
    "source": "simulated"
  }
  ```
  - `time`: strictly increasing UNIX epoch integer in **seconds**.
  - `datetime`: `"YYYY-MM-DD HH:MM:SS"` (intraday) or `"YYYY-MM-DD"` (`1day`/`1week`/`1month`) in UTC when simulated; raw Twelve Data `datetime` string when upstream.
- **Errors**: `400` (`"Unsupported instrument: ..."` or `"Unsupported candle interval: ..."`)

#### `GET /api/market/analysis` and `GET /api/market/analysis/:pair`
- **Auth**: Public
- **Query Params**: `symbol` / `pair` (default `"EUR/USD"`), `interval` (default `"1h"`). Internally loads `outputsize = 250` candles + live quote.
- **Response `200`**:
  ```json
  {
    "symbol": "BTC/USD",
    "interval": "1h",
    "source": "simulated",
    "quote": { "...QuoteObject" },
    "ema20": 94920.15,
    "ema50": 94810.4,
    "ema200": 94550.0,
    "emaSeries": {
      "ema20": [ { "time": 1733389200, "value": 94920.15 } ],
      "ema50": [ { "time": 1733389200, "value": 94810.4 } ],
      "ema200": [ { "time": 1733389200, "value": 94550.0 } ]
    },
    "rsi14": 54.25,
    "atr14": 210.5,
    "trendBias": "BULLISH",
    "supports": [94600.0, 94150.0],
    "resistances": [95350.0, 95800.0],
    "candleCount": 250,
    "timestamp": 1733393700000
  }
  ```
  - `ema20`, `ema50`, `ema200`, `rsi14`, `atr14` may be `null` if insufficient candles.
  - `trendBias`: `"BULLISH" | "BEARISH" | "NEUTRAL"`.
  - `supports` / `resistances`: up to 3 clustered swing prices (`number[]`).
- **Errors**: `400`

---

### 3.5 Server-Sent Events (`GET /api/market/stream`)

- **Auth**: `Authorization: Bearer <token>` header **OR** `?token=<jwt>` query param. Returns `401` `{ "error": "Not authorized. Invalid or missing token." }` if missing/invalid.
- **Query Params**:
  - `symbols` or `symbol` (optional): comma-separated list of pairs (normalized via `normalizePair`). If omitted or empty, subscribes to all instruments (`subscribedSymbols: null` in `connected` payload). Invalid symbol returns `400` `{ "error": "Unsupported instrument: ..." }`.
  - User-scoped events (`TRADE_CLOSED`, `AUTOMATION_TRIGGERED`) are **always** delivered for the authenticated `userId` regardless of `symbols` filter.
- **Response Headers**:
  - `Content-Type: text/event-stream`
  - `Cache-Control: no-cache`
  - `Connection: keep-alive`
  - `X-Accel-Buffering: no`
- **Heartbeat**: Writes `: ping\n\n` every `20_000` ms (`20s`).
- **`Last-Event-ID` & `id:` Field Support**: **NOT SUPPORTED.**  
  Verified in `forexflow-backend/src/routes/marketRoutes.js` (`sendEvent` writes only `event: ${eventName}\ndata: ${JSON.stringify(payload)}\n\n`) and `forexflow-backend/src/services/marketService.js` (`emitMarketTick` and `emitUserEvent` do not generate or attach event IDs). The server does not inspect the `Last-Event-ID` request header and does not buffer or replay missed events on reconnect.

- **SSE Event Types & Exact Payloads**:
  1. `event: connected` *(sent immediately upon stream open)*
     ```json
     {
       "userId": 1,
       "username": "alice_fx",
       "subscribedSymbols": ["BTC/USD"],
       "timestamp": 1733393700000
     }
     ```
     *(Note: `subscribedSymbols` is `null` when no `?symbols=`/`?symbol=` filter was provided.)*
  2. `event: PRICE_TICK` *(emitted whenever `getLiveQuote()` fetches a non-cached quote or `AutomationEngine` polls open-trade pairs)*
     ```json
     {
       "type": "PRICE_TICK",
       "symbol": "BTC/USD",
       "quote": { "...QuoteObject" },
       "timestamp": 1733393700000
     }
     ```
  3. `event: TRADE_CLOSED` *(user-scoped; emitted on non-replayed manual closes, SL/TP triggers, and margin-call liquidations)*
     ```json
     {
       "type": "TRADE_CLOSED",
       "userId": 1,
       "payload": {
         "trade": { "...TradeObject" },
         "newBalance": 100025.5,
         "realizedPnl": 25.5,
         "reason": "MANUAL"
       },
       "timestamp": 1733393700000
     }
     ```
     *(Possible `reason` values: `"MANUAL"`, `"STOP_LOSS"`, `"TAKE_PROFIT"`, `"MARGIN_CALL"`.)*
  4. `event: AUTOMATION_TRIGGERED` *(user-scoped; emitted when `AutomationEngine` opens a trade for an `EMA_CROSS_RSI` rule)*
     ```json
     {
       "type": "AUTOMATION_TRIGGERED",
       "userId": 1,
       "payload": {
         "ruleId": "uuid-v4",
         "pair": "BTC/USD",
         "timeframe": "1h",
         "signal": "BUY",
         "candle": "1733389200",
         "trade": { "...TradeObject" },
         "newBalance": 99981.0,
         "reason": "EMA20/EMA50 BUY cross (RSI14=58.2, ATR14=210.5, lots=0.03)"
       },
       "timestamp": 1733393700000
     }
     ```

---

### 3.6 Trades & Portfolio Analytics (`/api/trades/*`)

All `/api/trades/*` routes require `Authorization: Bearer <token>`. Legacy `:username` routes return `403` `{ "error": "Forbidden: cannot access another user trades" }` on username mismatch.

#### `GET /api/trades`
- **Auth**: `Authorization: Bearer <token>`
- **Query Params**:
  - `status` (optional): `"OPEN"` or `"CLOSED"` (case-insensitive; other values are ignored and return all trades).
  - `limit` (optional): positive integer (`Number.parseInt(limit, 10) > 0`).
- **Response `200`**:
  ```json
  {
    "success": true,
    "trades": [ { "...TradeObject" } ]
  }
  ```
  - Ordered by `rowid DESC` (newest first).
- **Errors**: `401`

#### `POST /api/trades`
*(Legacy alias: `POST /api/trades/portfolio/:username/trade`)*
- **Auth**: `Authorization: Bearer <token>`
- **Headers**: Optional `X-Idempotency-Key: <uuid>`
- **Request Body**:
  ```json
  {
    "pair": "BTC/USD",
    "type": "BUY",
    "lots": 0.1,
    "stop_loss": 94500.0,
    "take_profit": 96500.0
  }
  ```
  - `pair`: must be one of the 6 supported instruments (case-insensitive, trimmed).
  - `type`: `"BUY"` or `"SELL"` (case-insensitive, trimmed).
  - `lots`: finite JSON number `> 0`.
  - `stop_loss` (or camelCase `stopLoss`): optional; `undefined`, `null`, or `0` disables SL. Otherwise must be finite JSON number `> 0`.
  - `take_profit` (or camelCase `takeProfit`): optional; `undefined`, `null`, or `0` disables TP. Otherwise must be finite JSON number `> 0`.
  - Server enforces SL/TP side against live `entry` (`ask` for BUY, `bid` for SELL):
    - `BUY`: `stop_loss < entry`, `take_profit > entry`
    - `SELL`: `stop_loss > entry`, `take_profit < entry`
  - Server checks margin level (`usedMargin > 0 && (balance + usedMargin) / usedMargin * 100 <= 50` -> stop-out) and `balance >= margin`.
- **Response `201`**:
  ```json
  {
    "success": true,
    "newBalance": 99981.0,
    "balance": 99981.0,
    "trade": { "...TradeObject" }
  }
  ```
- **Errors**:
  - `400`: Invalid pair, type, non-finite/non-positive `lots`/`stop_loss`/`take_profit`, invalid SL/TP side, calculated margin `<= 0`, stop-out (`marginLevel <= 50%`), or insufficient margin.
  - `401`, `403` (legacy `:username` mismatch), `404` (`User not found.`), `409` (`X-Idempotency-Key` conflict), `502` (invalid live quote).

#### `PUT /api/trades/:id/close`
*(Legacy alias: `PUT /api/trades/portfolio/:username/trade/close`, accepting `req.body.tradeId` or `req.body.id`)*
- **Auth**: `Authorization: Bearer <token>`
- **Headers**: Optional `X-Idempotency-Key: <uuid>`
- **Request Body**: Empty (on primary route) or `{ "tradeId": "<uuid>" }` (on legacy route).
- **Response `200`**:
  ```json
  {
    "success": true,
    "newBalance": 100025.5,
    "balance": 100025.5,
    "realizedPnl": 25.5,
    "pnl": 25.5,
    "exitPrice": 95262.5,
    "reason": "MANUAL",
    "result": "WIN",
    "status": "CLOSED",
    "trade": { "...TradeObject" }
  }
  ```
  - `result` is `"WIN"` when `pnl >= 0`, else `"LOSS"`.
  - `realizedPnl` is the user's updated cumulative `users.realized_pnl` (rounded to 2 decimals); `pnl` is this trade's closed PnL.
  - Emits SSE `TRADE_CLOSED` on non-replayed close.
- **Errors**: `400` (`Missing tradeId.` / unsupported instrument), `401`, `403`, `404` (`Trade not found.` or `User not found.`), `409` (`Trade is already closed.` or `X-Idempotency-Key` conflict), `502`.

#### `GET /api/trades/stats`
*(Legacy alias: `GET /api/trades/stats/:username`)*
- **Auth**: `Authorization: Bearer <token>`
- **Response `200`**:
  ```json
  {
    "success": true,
    "netPnl": 25.5,
    "totalTrades": 1,
    "winRate": 100,
    "profitFactor": null,
    "maxDrawdownPercent": 0,
    "openTradesCount": 0,
    "closedTradesCount": 1,
    "equityCurve": [
      {
        "tradeId": null,
        "pair": null,
        "timestamp": "2026-12-05 10:00:00",
        "pnl": 0,
        "equity": 100000.0
      },
      {
        "tradeId": "uuid-v4",
        "pair": "BTC/USD",
        "timestamp": "2026-12-05T10:20:00.000Z",
        "pnl": 25.5,
        "equity": 100025.5
      }
    ],
    "balance": 100025.5,
    "accountHealth": 100025.5,
    "lockedMargin": 0,
    "winningTrades": 1,
    "losingTrades": 0,
    "grossProfit": 25.5,
    "grossLoss": 0,
    "stats": { "...same fields" }
  }
  ```
  - `profitFactor`: `Number((grossProfit / grossLoss).toFixed(2))` if `grossLoss > 0`, `null` if `grossProfit > 0 && grossLoss === 0`, or `0` if both are `0`.
  - `winningTrades`: closed trades with `pnl > 0`; `losingTrades`: `closedTradesCount - winningTrades`.
  - `accountHealth`: `Number((user.balance + lockedMargin).toFixed(2))` (does not include live floating PnL).
- **Errors**: `401`, `403`, `404`

---

### 3.7 Automation Rules & Audit Logs (`/api/automation/*`)

All `/api/automation/*` routes require `Authorization: Bearer <token>`.

#### `GET /api/automation/rules`
- **Auth**: `Authorization: Bearer <token>`
- **Response `200`**:
  ```json
  {
    "success": true,
    "rules": [ { "...AutomationRuleObject" } ]
  }
  ```
  - Ordered by `created_at DESC, rowid DESC`.
- **Errors**: `401`

#### `POST /api/automation/rules`
- **Auth**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "pair": "BTC/USD",
    "timeframe": "1h",
    "strategy_type": "EMA_CROSS_RSI",
    "risk_percent": 1.0,
    "enabled": true
  }
  ```
  - `pair`: required supported instrument.
  - `timeframe`: optional string (default `"1h"`), validated/normalized via `normalizeInterval`.
  - `strategy_type` (or `strategyType`): optional string (default `"EMA_CROSS_RSI"`), currently only `"EMA_CROSS_RSI"` is supported.
  - `risk_percent` (or `riskPercent`): optional finite number (default `1.0`), must satisfy `0 < risk_percent <= 10`.
  - `enabled`: optional; `false` or `0` stores `0`, any other value (including omitted) stores `1`.
- **Response `201`**:
  ```json
  {
    "success": true,
    "rule": { "...AutomationRuleObject" }
  }
  ```
- **Errors**: `400` (invalid pair, non-empty string timeframe / unsupported interval, unsupported `strategy_type`, invalid `risk_percent`), `401`

#### `PATCH /api/automation/rules/:id/toggle`
- **Auth**: `Authorization: Bearer <token>`
- **Request Body** *(optional)*:
  ```json
  { "enabled": false }
  ```
  - If `req.body.enabled` is a `boolean`, sets `enabled` to `1` (`true`) or `0` (`false`); otherwise toggles current state (`rule.enabled ? 0 : 1`).
- **Response `200`**:
  ```json
  {
    "success": true,
    "rule": { "...AutomationRuleObject" }
  }
  ```
- **Errors**: `401`, `404` (`{ "error": "Automation rule not found." }`)

#### `DELETE /api/automation/rules/:id`
- **Auth**: `Authorization: Bearer <token>`
- **Response `200`**:
  ```json
  {
    "success": true,
    "deletedId": "uuid-v4"
  }
  ```
- **Errors**: `401`, `404` (`{ "error": "Automation rule not found." }`)

#### `GET /api/automation/logs`
- **Auth**: `Authorization: Bearer <token>`
- **Query Params**: `limit` (optional integer, clamped `1..200`, default `50`).
- **Response `200`**:
  ```json
  {
    "success": true,
    "logs": [ { "...AutomationLogObject" } ]
  }
  ```
  - Ordered by `created_at DESC, rowid DESC`.
- **Errors**: `401`
