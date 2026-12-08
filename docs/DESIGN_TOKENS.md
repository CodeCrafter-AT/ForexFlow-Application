# ForexFlow Design Tokens, Typography, Copy & Fonts

Extracted directly from `forexflow-frontend/index.html`, `tailwind.config.js`, `src/index.css`, `src/App.css`, `src/components/*.jsx`, `src/context/PortfolioContext.jsx`, `src/utils/*.js`, and `src/pages/*.jsx`.

---

## 1. Color Tokens (Exact Hex & RGBA)

### 1.1 Theme & CSS Custom Properties
| Token Name | Hex / RGBA | Source | Usage |
|---|---|---|---|
| `primary` / `--primary-color` | `#13EC5B` | `tailwind.config.js:10`, `index.css:43`, `PortfolioContext.jsx:329` | Configured Stitch primary & boot loader text |
| `body-bg` | `#0B0C0D` | `index.css:47` | Default HTML `<body>` background |
| `boot-bg` | `#0A120D` | `PortfolioContext.jsx:329` | `"Initializing Secure Handshake..."` screen background |

### 1.2 Surface & Background Hierarchy
| Token Name | Hex / RGBA | Source | Usage |
|---|---|---|---|
| `bg-void` | `#050505` | `HistoricalAnalysis.jsx:46,695`, `LiveDesk.jsx:41`, `PnL.jsx:255`, `Settings.jsx:45` | Primary screen canvas (`Analysis`, `LiveDesk`, `PnL`, `Settings`, `LiveDesk` inputs) |
| `bg-void-alt` | `#050507` | `Login.jsx:60` | Login screen background |
| `bg-field-dark` | `#060709` | `Login.jsx:88,146,172` | Login tab bar & input fields |
| `bg-chart-well` | `#07080B` | `PnL.jsx:151` | Equity curve SVG container |
| `bg-footer-bar` | `#090A0E` | `HistoricalAnalysis.jsx:889` | Chart confluence & automation footer |
| `bg-rail` | `#0A0A0C` | `Sidebar.jsx:40`, `CurrencyConverter.jsx:145`, `Settings.jsx:60`, `PnL.jsx:447` | Sidebar, Converter canvas, Settings cards, PnL row cards; navbar uses `#0A0A0C` at `80%`/`85%` alpha |
| `bg-ticket-well` | `#0A0A0D` | `HistoricalAnalysis.jsx:1020,1175,1277` | Order ticket segmented tabs, inputs, summary box, activity items |
| `bg-login-card` | `#0D0E12` | `Login.jsx:68` (`95%`), `HistoricalAnalysis.jsx:1000` (`100%`) | Login card & Analysis right-hand panel |
| `bg-desk-card` | `#121212` | `LiveDesk.jsx:45` (`80%`), `98` | LiveDesk topbar & 3 calculator cards |
| `bg-confluence-card` | `#121319` | `HistoricalAnalysis.jsx:891,952` | Trend/RSI/ATR/SR & automation cards |
| `bg-converter-card` | `#141416` | `CurrencyConverter.jsx:232,410` | Converter card & Live Market Rates table |
| `bg-ticket-card` | `#16171D` | `HistoricalAnalysis.jsx:1005,1232,1365` | Order ticket, Active Pair Activity, Momentum Pulse cards |
| `bg-converter-well` | `#1C1C21` | `CurrencyConverter.jsx:240,287,314,400` | Source/Target amount containers, copy button, analysis shortcut |
| `toast-success-bg` | `rgba(11, 23, 18, 0.95)` (`#0B1712`/95) | `GlobalRiskWatcher.jsx:73` | `TRADE_CLOSED` profit toast background |
| `toast-danger-bg` | `rgba(24, 12, 16, 0.95)` (`#180C10`/95) | `GlobalRiskWatcher.jsx:74` | `STOP_LOSS` / `MARGIN_CALL` / loss toast background |
| `toast-accent-bg` | `rgba(14, 16, 26, 0.95)` (`#0E101A`/95) | `GlobalRiskWatcher.jsx:75` | `AUTOMATION_TRIGGERED` toast background |
| `glass-bg` | `rgba(255, 255, 255, 0.05)` (`bg-white/5`) | `index.css:7`, `Settings.jsx:77`, `PnL.jsx:509` | Subtle elevated tile / glass surface |
| `glass-bg-hover` | `rgba(255, 255, 255, 0.03)` (`bg-white/[0.03]`) | `Sidebar.jsx:79`, `CurrencyConverter.jsx:436` | User badge container & rate row hover |

### 1.3 Borders & Dividers
| Token Name | Hex / RGBA | Source | Usage |
|---|---|---|---|
| `border-subtle` | `rgba(255, 255, 255, 0.05)` (`border-white/5`) | `Sidebar`, `Settings`, `PnL`, `HistoricalAnalysis` | Card outlines, dividers, chart grid lines (`lightweight-charts` `vertLines`/`horzLines`) |
| `border-default` | `rgba(255, 255, 255, 0.10)` (`border-white/10`) | `index.css:7`, `Login.jsx:68`, `HistoricalAnalysis.jsx:381` | Glass borders, chart axes, cards, segmented controls |
| `border-input` | `rgba(255, 255, 255, 0.15)` (`border-white/15`) | `Login.jsx:146,172` | Login text inputs |
| `border-converter` | `#2A2A30` | `CurrencyConverter.jsx:232,240,327` | Converter card & input borders (`#2A2A30` at 40%/50% for row dividers) |
| `border-desk-green` | `#1E3A27` | `LiveDesk.jsx:45,52,98` | LiveDesk header, card, and input borders |
| `chart-baseline` | `rgba(148, 163, 184, 0.25)` | `PnL.jsx:170` | Equity curve dashed baseline |

### 1.4 Brand, Accent & Semantic Colors
| Token Name | Hex | Tailwind Class | Usage |
|---|---|---|---|
| `accent-indigo-600` | `#4F46E5` | `indigo-600` | Primary CTA (`Login`, `PnL` active tab, `Auto` enable, `LivePosition` Close, active nav/timeframe), `Sidebar` brand icon |
| `accent-indigo-500` | `#6366F1` | `indigo-500` | Brand highlight, chart crosshair (`#6366F1`), `Settings` reset CTA, active trade left bar |
| `accent-indigo-400` | `#818CF8` | `indigo-400` | Active nav text, icons, `"Flow"` in Login, `"Net Realized P&L"` label |
| `accent-indigo-300` | `#A5B4FC` | `indigo-300` | Avatar initials, automation badge text |
| `accent-blue-600` | `#2563EB` | `blue-600` | Converter swap button |
| `accent-blue-500` | `#3B82F6` | `blue-500` | `LiveDesk` Collateral accent, slider thumb, focus border |
| `accent-blue-400` | `#60A5FA` | `blue-400` | Converted output amount text, leverage pill |
| `accent-neon-green` | `#00FF88` | `[#00FF88]` | `LiveDesk` primary accent (`Desk` title, `Sync Quote` CTA, `Pip Valuator` icon/value, slider, live quote badge) |
| `on-neon-green` | `#102216` | `[#102216]` | Text on `#00FF88` `Sync Quote` button |
| `semantic-success-500` | `#10B981` | `emerald-500` | Candle upColor/wickUpColor, LineSeries, TP price line, EquityCurve positive stroke, `BUY` button |
| `on-emerald-500` | `#05120A` | `[#05120A]` | Text on `Execute BUY` button |
| `semantic-success-400` | `#34D399` | `emerald-400` | Positive PnL, `ASK`, `BUY`, `LIVE` dot, `Tradable` status, `STRONG BUY`, Login top gradient |
| `semantic-success-300` | `#6EE7B7` | `emerald-300` | Success alert text, toast text |
| `semantic-green-500` | `#22C55E` | `green-500` | Open trade `ENTRY` chart price line (`#22C55E`) |
| `semantic-green-400` | `#4ADE80` | `green-400` | `getAlphaSignal` `BUY` |
| `semantic-danger-rose-500` | `#F43F5E` | `rose-500` | EquityCurve negative stroke, `SELL` button, negative PnL, `Max Drawdown > 10%` |
| `semantic-danger-rose-400` | `#FB7185` | `rose-400` | `BID`, `SELL`, `STOP_LOSS`, `Log Out`, error icons, `STRONG SELL` |
| `semantic-danger-rose-300` | `#FDA4AF` | `rose-300` | Error banner & toast text |
| `semantic-danger-red-500` | `#EF4444` | `red-500` | Candle downColor/wickDownColor, `SL` chart price line, `LiveDesk` high-risk (`>2.0%`) |
| `semantic-danger-red-400` | `#F87171` | `red-400` | `getAlphaSignal` `SELL`, `LiveDesk` high-risk label |
| `semantic-warning-500` | `#F59E0B` | `amber-500` | `EMA 50` chart line (`#F59E0B`), `LiveDesk` normal risk sensor (`<=2.0%`) |
| `semantic-warning-400` | `#FBBF24` | `amber-400` | `Conversion-Only`, `Max Drawdown <=10%`, `Est. Spread Cost`, `Market Feed Unavailable` |
| `semantic-neutral-yellow` | `#FACC15` | `yellow-400` | `getAlphaSignal` `NEUTRAL` |
| `chart-ema20-sky` | `#38BDF8` | `sky-400` | `EMA 20` chart line (`#38BDF8`) & toggle dot |
| `chart-ema20-text` | `#7DD3FC` | `sky-300` | Active `EMA 20 / 50` toggle button text |

### 1.5 Text Neutrals
| Token | Hex | Tailwind | Usage |
|---|---|---|---|
| `text-primary` | `#FFFFFF` | `white` | Headings, active values, prices |
| `text-slate-100` | `#F1F5F9` | `slate-100` | `Login`, `LiveDesk` base text |
| `text-slate-200` | `#E2E8F0` | `slate-200` | `Converter`, `Analysis`, `PnL`, `Settings` base text |
| `text-slate-300` | `#CBD5E1` | `slate-300` | Input labels, secondary values, toast body |
| `text-slate-400` | `#94A3B8` | `slate-400` | Subtitles, inactive nav, chart axis `textColor: '#94a3b8'` |
| `text-slate-500` | `#64748B` | `slate-500` | Micro uppercase labels, empty-state text, placeholders |
| `text-slate-700` | `#334155` | `slate-700` | Breadcrumb `/` separator (`LiveDesk.jsx:48`) |

### 1.6 Gradients & Shadows
- **Login Card Top Accent:** `linear-gradient(90deg, #6366F1 0%, #34D399 50%, #6366F1 100%)` (`h-1` = `4px`)
- **Login Ambient Glows:** Top center `rgba(79,70,229,0.15)` (`560x560`, `blur 130px`); bottom-right `rgba(16,185,129,0.10)` (`420x420`, `blur 130px`)
- **Converter Page Background Glow:** `radial-gradient(circle at top right, rgba(59, 130, 246, 0.08), transparent 60%)`
- **Converter Card Top Accent:** `linear-gradient(90deg, rgba(37,99,235,0) 0%, #2563EB 50%, rgba(37,99,235,0) 100%)` (`h-1`)
- **Order Ticket Top Accent:** `linear-gradient(90deg, rgba(99,102,241,0) 0%, #6366F1 50%, rgba(99,102,241,0) 100%)` (`h-1`)
- **Equity Curve Area Fill:** `linearGradient` top `stopOpacity: 0.32` -> bottom `stopOpacity: 0.0` (`#10B981` if `endEquity >= startEquity`, else `#F43F5E`)
- **Shadows / Glows:**
  - Sidebar Brand Icon: `0 0 15px rgba(79, 70, 229, 0.5)`
  - Login Brand Badge: `0 0 25px rgba(79, 70, 229, 0.3)`
  - Login Submit Button: `0 0 24px rgba(79, 70, 229, 0.35)`
  - Swap Button: `shadow-lg` + `rgba(37, 99, 235, 0.2)`
  - LiveDesk `Sync Quote`: `shadow-2xl` + `rgba(0, 255, 136, 0.2)`
  - Settings `Reset Account`: `shadow-xl` + `rgba(99, 102, 241, 0.1)`

---

## 2. Web Fonts, Stacks & Android Licensing

| Font | Loaded In | Weights / Axes | License | Bundleable in Android `res/font/`? |
|---|---|---|---|---|
| **Inter** | `index.html:8` (`fonts.googleapis.com`) | `300, 400, 500, 600, 700, 800, 900` | **SIL Open Font License 1.1 (OFL-1.1)** | **Yes** — free for commercial & closed/open apps; include OFL license notice. |
| **Manrope** | `index.html:8` (`fonts.googleapis.com`) | `200, 300, 400, 500, 600, 700, 800` | **SIL Open Font License 1.1 (OFL-1.1)** | **Yes** — free for commercial & closed/open apps; include OFL license notice. |
| **Material Symbols Outlined** | `index.html:9` (`fonts.googleapis.com`) | `wght 100..700, FILL 0..1` | **Apache License 2.0** | **Yes** (unused on web; web uses `lucide-react` vector icons — use Material Icons / Lucide-equivalent Compose vectors on Android). |
| **System Monospace (`font-mono`)** | Tailwind default (`ui-monospace`, `SFMono-Regular`, `Menlo`, `Consolas`) | Regular / Bold | System OS font | Use `FontFamily.Monospace` on Android (or bundle JetBrains Mono / Roboto Mono under OFL / Apache-2.0 if exact weight parity is desired). |

> **Web CSS Font Stack Note:** `index.css:42` declares `:root { font-family: 'Manrope', system-ui, -apple-system, sans-serif; }`, `HistoricalAnalysis.jsx:369` passes `'Inter, system-ui, sans-serif'` to `lightweight-charts`, and `Login`, `Converter`, `Analysis`, `PnL`, `Settings` use Tailwind `font-sans`. On Android, `Inter` and `Manrope` static TTFs (SIL OFL-1.1) are bundled directly under `forexflow-android/app/src/main/res/font/` and wired in `ui/theme/Type.kt`, with `TextStyle.tabularNums()` (`fontFeatureSettings = "tnum"`) applied across prices, balances, KPIs, and order previews.

### 2.1 Bundled Android Font Resources (`forexflow-android/app/src/main/res/font/`)
| Resource File | Compose `FontFamily` | Mapped `FontWeight` | License |
|---|---|---|---|
| `inter_regular.ttf` | `InterFontFamily` | `FontWeight.Normal` (400) | SIL OFL-1.1 |
| `inter_medium.ttf` | `InterFontFamily` | `FontWeight.Medium` (500) | SIL OFL-1.1 |
| `inter_semibold.ttf` | `InterFontFamily` | `FontWeight.SemiBold` (600) | SIL OFL-1.1 |
| `inter_bold.ttf` | `InterFontFamily` | `FontWeight.Bold` (700) | SIL OFL-1.1 |
| `manrope_regular.ttf` | `ManropeFontFamily` | `FontWeight.Normal` (400) | SIL OFL-1.1 |
| `manrope_semibold.ttf` | `ManropeFontFamily` | `FontWeight.SemiBold` (600) | SIL OFL-1.1 |
| `manrope_bold.ttf` | `ManropeFontFamily` | `FontWeight.Bold` (700) | SIL OFL-1.1 |

---

## 3. Typography Scale

| Role | Tailwind Class | Font Size | Line Height | Weight | Tracking / Style | Where Used |
|---|---|---|---|---|---|---|
| Hero Display (`LiveDesk`) | `text-5xl lg:text-6xl` | `48px` / `60px` | `1.0` | `900` (`font-black`) | `tracking-tighter uppercase italic` | `LiveDesk.jsx:67` |
| Metric Hero | `text-5xl` | `48px` | `1.0` | `900` (`font-black`) | `tracking-tighter italic tabular-nums` | `Settings.jsx:165`, `LiveDesk.jsx:156,220` |
| Page Title (Large) | `text-4xl` | `36px` | `40px` (`1.11`) | `900` (`font-black`) | `tracking-tighter uppercase italic` | `Settings.jsx:50`, `LiveDesk.jsx:328` |
| Page Title / Amount | `text-3xl` | `30px` | `36px` (`1.2`) | `700`–`900` | `tracking-tight` / `tracking-tighter italic` | `CurrencyConverter.jsx:219,243`, `PnL.jsx:261,297` |
| Auth Title / Section | `text-2xl` | `24px` | `32px` (`1.33`) | `900` (`font-black`) | `tracking-tight` | `Login.jsx:77` |
| Card Title | `text-xl` / `text-lg` | `20px` / `18px` | `28px` | `700`–`900` | `uppercase tracking-widest` / `italic` | `Settings.jsx:62`, `PnL.jsx:353`, `LiveDesk.jsx:104` |
| Body Lead / Quote | `text-base` | `16px` | `24px` (`1.5`) | `600`–`900` | `tabular-nums` | `LiveDesk.jsx:70`, `HistoricalAnalysis.jsx:724` |
| Body / Input / Button | `text-sm` | `14px` | `20px` (`1.43`) | `400`–`700` | `font-mono` for prices/passwords | `Login.jsx:146,188`, `Sidebar.jsx:71`, `CurrencyConverter.jsx:385` |
| Caption / Badge / Tab | `text-xs` | `12px` | `16px` (`1.33`) | `500`–`900` | `uppercase tracking-wider` / `widest` | `GlobalRiskWatcher.jsx:94`, `PnL.jsx:396`, `Settings.jsx:124` |
| Micro Label | `text-[11px]` | `11px` | ~`15px` | `600`–`900` | `uppercase tracking-wider` / `widest` | `Login.jsx:128`, `LiveDesk.jsx:46`, `Sidebar.jsx:88` |
| Overline / Field Label | `text-[10px]` | `10px` | ~`14px` | `700`–`900` | `uppercase tracking-widest` / `[0.2em]` | `CurrencyConverter.jsx:237`, `LiveDesk.jsx:78,111`, `PnL.jsx:293` |
| Micro Tag | `text-[9px]` | `9px` | ~`12px` | `700`–`900` | `uppercase tracking-widest` | `HistoricalAnalysis.jsx:723,1290`, `PnL.jsx:477`, `CurrencyConverter.jsx:446` |

---

## 4. Spacing, Shape & Elevation Tokens

- **Spacing Scale (4dp base unit):** `4px` (`1`), `6px` (`1.5`), `8px` (`2`), `10px` (`2.5`), `12px` (`3`), `16px` (`4`), `20px` (`5`), `24px` (`6`), `32px` (`8`), `40px` (`10`), `48px` (`12`).
- **Component Heights:** Top navbar `64px` (`h-16` on Converter); Header bar `80px` (`h-20` on Sidebar, Analysis, LiveDesk); Swap circular button `48x48px` (`w-12 h-12`).
- **Border Widths:** Default `1px` (`border`), LiveDesk risk card `1px`, Momentum Pulse SVG ring `3px`, Open trade left accent bar `4px` (`w-1`), Top card accent strip `4px` (`h-1`).
- **Corner Radii:**
  - Small pills / timeframe chips: `6px` (`rounded-md`), `8px` (`rounded-lg`)
  - Inputs / buttons / nav links / alert banners: `12px` (`rounded-xl`), `16px` (`rounded-2xl`)
  - Cards / containers: `24px` (`rounded-3xl`, `rounded-[24px]`), `28px` (`rounded-[28px]`), `30px` (`rounded-[30px]`), `32px` (`rounded-[2rem]`), `36px` (`rounded-[36px]`)
  - Status dots / circular controls / pills: `9999px` (`rounded-full`)

---

## 5. Animation & Timing Tokens

| Target | Trigger | Properties & Values | Duration / Easing | Source |
|---|---|---|---|---|
| Login Card | Mount | `opacity: 0 -> 1`, `y: 12 -> 0`, `scale: 0.98 -> 1` | `350ms` (Framer default ease) | `Login.jsx:65-67` |
| LiveDesk Hero | Mount | `x: -20 -> 0`, `opacity: 0 -> 1` | Framer default (~300ms spring/ease) | `LiveDesk.jsx:66` |
| LiveDesk Cards | Hover | `y: 0 -> -4` | Framer default | `LiveDesk.jsx:97,167,235` |
| PnL KPI Grid | Mount | `opacity: 0 -> 1`, `y: 16 -> 0` | Framer default | `PnL.jsx:288-289` |
| PnL Trade Rows | Mount | `opacity: 0 -> 1`, `x: -12 -> 0` | Stagger `min(i * 30ms, 300ms)` (closed) / `min(i * 40ms, 250ms)` (open) | `PnL.jsx:443-445, 641-643` |
| PnL Row Expand | Toggle | `height: 0 <-> auto`, `opacity: 0 <-> 1` | `AnimatePresence` default | `PnL.jsx:503-505, 712-714` |
| Open Activity Item | Mount | `opacity: 0 -> 1`, `y: 8 -> 0` | Framer default | `HistoricalAnalysis.jsx:1275-1276` |
| Button Press | Active | `scale(0.99)` (`Login`), `scale(0.98)` (`Analysis`), `scale(0.95)` (`Converter` Swap, `PnL` Close) | `150ms` `cubic-bezier(0.4, 0, 0.2, 1)` (`transition-all`) | Multiple pages |
| Live Status Dot / Boot | Continuous | Opacity pulse (`animate-pulse`) | Tailwind `2s cubic-bezier(0.4, 0, 0.6, 1) infinite` | `PortfolioContext.jsx:329`, `Converter`, `Analysis`, `PnL` |
| Refresh Spinner | Loading | `360deg` rotation (`animate-spin`) | Tailwind `1s linear infinite` | `Analysis`, `LiveDesk`, `PnL` |
| SSE Risk Toast | Event | Auto-dismiss timer | `6000ms` (`AUTO_DISMISS_MS`) | `GlobalRiskWatcher.jsx:5` |
| Market Polling | Background | REST quote/candle refresh | `30000ms` (`30s`) | `useMarketData.js:125`, `useForexData.js:142` |

---

## 6. Exact UI Copy Dictionary (Verbatim from Web)

### App Shell & Navigation (`index.html`, `PortfolioContext.jsx`, `Sidebar.jsx`)
- Document title: `Premium Forex Platform`
- Boot screen: `Initializing Secure Handshake...`
- Brand mark: `ForexFlow`
- Nav labels: `Converter`, `Analysis`, `Live Desk`, `PnL`, `Settings`, `Log Out`

### Login / Sign Up (`Login.jsx`)
- Subtitle (Login): `Sign in to access live execution, analysis & automation`
- Subtitle (Sign Up): `Create a simulated institutional trading desk ($100,000 balance)`
- Tabs: `Log In`, `Sign Up`
- Field labels & placeholders:
  - `Name` / `Enter your name`
  - `Password` / `Enter your password` (login) / `Minimum 6 characters` (signup)
- Accessibility labels: `Show password`, `Hide password`
- Submit buttons: `Log In`, `Signing In...`, `Create Account`, `Creating Account...`
- Validation & error copy:
  - `Please enter your Name / Username.`
  - `Name must be at least 3 characters.`
  - `Please enter your password.`
  - `Password must be at least 6 characters.`
  - `Authentication failed. Please check your credentials.`

### Currency Converter (`CurrencyConverter.jsx`)
- Top bar title: `Execution & FX Conversion Desk`
- Page title & subtitle: `Currency Converter` / `Real-time conversion & one-click order routing for supported instruments.`
- Live badge: `LIVE FEED ACTIVE`
- Field labels: `Source Amount`, `Converted Result`, `Exchange Rate`, `Order Lot Size`, `Lots`, `Execution Status`
- Execution status values: `Tradable (${activePair})`, `Conversion-Only Cross Pair`
- Buttons / tooltips: `Swap currencies`, `Copy converted amount`, `Open chart analysis`, `Buy ${effectiveLots} Lots`, `Executing...`, `Unsupported for Trade`
- Loading / empty states: `Loading...`, `...`, `Fetching live market quotes...`
- Table header: `Live Market Rates (Click to Select)` / `${leaderboard.length} Pairs` / badge `TRADE`
- Success banner: `Successfully executed ${type} order for ${lots} lots on ${pair} @ ${entry}.`
- Error copy:
  - `${activePair} is a conversion-only cross pair. Select a supported execution pair (${pairs}).`
  - `Please enter a valid positive lot size.`
  - `Trade execution failed.`

### Live Desk (`LiveDesk.jsx`)
- Breadcrumb: `Node / London_L1_Desk`
- Title & subtitle: `Trading Desk` / `Modular position sizing, collateral margin, and risk telemetry calculator.`
- Buttons: `Reset Desk`, `Sync Quote`
- Card 1 (`Pip Valuator`): `Instrument`, `Lot Sizing`, `${lotSize.toFixed(2)} Lots`, `Estimated Pip Value`, `/ PIP`
- Card 2 (`Collateral`): `Leverage Factor`, `1:${leverage}`, `Position Base Units`, `Units`, `Locked Margin @ ${price}`, `USD`
- Card 3 (`Risk Sensor`): `Equity Base (Live Balance)`, `Stop Loss Distance (Pips)`, `Risk: ${riskPercent}% - OK` / `Risk: ${riskPercent}% - HIGH`, `Capital Exposure at Stop (${stopLossPips} pips)`

### Settings (`Settings.jsx` + Disclaimer from `README.md`)
- Title & subtitle: `Account Profile` / `Manage your trading account session and simulated capital allocation.`
- Section 1 (`Authentication`): status `Online` / `Offline`; fields `USERNAME` (fallback `Guest`), `USER ID` (`user_${id}_live`), `LEVERAGE TIER` (`1:${leverage}`), `DATE JOINED`; buttons `Log Out of Node` / `Log In to Node`.
- Section 2 (`Capital Base`, badge `Simulated`):
  - Label: `ACTIVE EQUITY`
  - Description: `Resets your available balance to $100,000.00, zeroes realized P&L, and closes any open positions. Closed trade history is preserved.`
  - Button: `Reset Account to $100,000.00` / `Resetting Account...`
  - Success: `Account reset to $100,000.00 successfully!`
  - Error: `Failed to reset account. Please try again.`
- Paper-Trading Disclaimer (from `README.md`, missing on web `Settings.jsx` — use verbatim on Android):
  - `ForexFlow is a paper-trading and educational project. It does not execute real financial transactions and does not provide investment or financial advice. Simulated trading results do not represent guaranteed or expected results in live markets.`

### Historical Analysis (`HistoricalAnalysis.jsx` & `mathHelpers.js`)
- Error Boundary: `Chart Render Error` / `Retry`
- Status pills: `LIVE`, `SIM LIVE`, `SYNCING`, `Available Balance`
- Chart toolbar: `1H`, `24H`, `1W`, `1M`, `3M`, `6M`, `1Y`, `EMA 20 50`, `Line`, `Candle`
- Chart overlays: `Syncing Market Candles...`, `Market Feed Unavailable`, `Retry`
- Confluence labels: `Trend Bias` (`BULLISH` / `BEARISH` / `NEUTRAL`), `RSI (14)`, `ATR (14)`, `Nearest S / R` (`R:` / `S:`)
- Automation widget: `Auto Strategy: EMA Cross + RSI`, `Enable Auto`, `Creating...`, `Enabled`, `Paused`, `Saving...`
- Order ticket: `Risk-Sized Order Ticket`, `BUY ${ask}`, `SELL ${bid}`, `Risk % of Balance`, presets `0.5%`, `1%`, `2%`, `Stop Loss`, `Auto`, `Take Profit`, `Position Size (Lots)`, `Use Auto (${autoLots})`, `Required Margin`, `Dollar Risk`, `Risk : Reward`, `Est. Spread Cost`, `Execute ${orderSide} (${lots} Lots)`, `Executing...`
- Order validation copy:
  - `Waiting for live market quote before execution.`
  - `Position size must be greater than 0 lots.`
  - `BUY Stop Loss (${sl}) must be below Ask (${ask}).`
  - `BUY Take Profit (${tp}) must be above Ask (${ask}).`
  - `SELL Stop Loss (${sl}) must be above Bid (${bid}).`
  - `SELL Take Profit (${tp}) must be below Bid (${bid}).`
  - `Order execution failed.`
- Activity & Signal cards: `${activePair} Activity`, `Full Ledger →`, `+${count} open position(s) on other pairs (view in PnL).`, `No positions on ${activePair} yet.`, `OPEN`, `Close`, `Momentum Pulse`, `24H`, `Session Change`, signal labels `SCANNING...`, `STRONG BUY`, `BUY`, `STRONG SELL`, `SELL`, `NEUTRAL`

### PnL (`PnL.jsx`)
- Title & subtitle: `Profit & Loss` / `Equity curve analytics, risk-adjusted KPIs, execution ledger, and automation audit log.`
- Button: `Refresh`
- KPI cards: `Net Realized P&L`, `Win Rate`, `Profit Factor`, `Max Drawdown %`, `Peak-to-Trough Equity Drop`
- Equity Curve: `Equity Curve`, `${count} checkpoints`, `Current Equity`, `Point #${idx} (${pair})`, `Trade P&L`, `No equity history points available yet.`
- Live Positions: `Live Positions (${count})`, `Entry Price`, `Floating PnL`, `Close`, `Closing...`, `Live Market Price`, `SL / TP`, `Capital Margin`, `Opened At`
- Tabs & Empty States:
  - `Execution Ledger (${count})` — Empty: `Ledger is completely flat. No closed positions found.`
  - `Automation Audit Log (${count})` — Empty: `No automation events recorded yet (SL/TP triggers, Margin Calls, or Strategy Rules).`
  - Row details: `Executed`, `Entry Price`, `Exit Price`, `Capital Margin`, `Closed At`

### Global Risk Watcher (`GlobalRiskWatcher.jsx`)
- `AUTOMATION_TRIGGERED`: Title `Automation ${signal}: ${pair} (${timeframe})`, Fallback message `Rule executed server-side.`
- `TRADE_CLOSED`:
  - `STOP_LOSS`: `Stop Loss Hit (${pair})`
  - `TAKE_PROFIT`: `Take Profit Hit (${pair})`
  - `MARGIN_CALL`: `Margin Call Liquidation (${pair})`
  - Default: `Trade Closed (${pair})`
  - Body: `${type} ${lots} lots • Realized PnL: ${pnlStr}`
- Dismiss `aria-label`: `Dismiss notification`
