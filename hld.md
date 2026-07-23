# Investment Tracker — Design Doc

Private, two-user (you + wife) application for tracking where your money
lives — primarily stocks and ETFs across brokers and currencies.

## Scope (v1)

- **Investments only.** No salary, cash, or retirement accounts in this version.
- **Manual entry** of buy/sell transactions (ticker, quantity, price, date).
- **Auto-fetched live prices**, via an external quote source, cached rather
  than fetched on every request.
- **Multi-currency**, stored natively per stock (e.g. GOOG in USD, IL35 in ILS)
  — no forced conversion to a single reporting currency.
- LAN-only / network restriction: **out of scope for this design pass**,
  to be addressed separately.

## Services / Architecture

```
                 ┌──────────┐
                 │ Traefik  │  (reverse proxy / entrypoint,
                 │          │   Docker-label-based routing)
                 └────┬─────┘
                      │
        ┌─────────────┼─────────────┐
        │                           │
 ┌──────▼──────┐            ┌───────▼───────┐
 │  Frontend    │            │    Backend     │
 │  (React)     │──calls────▶│    (Go)        │
 │  static build│   API      │  - auth (TOTP) │
 └──────────────┘            │  - holdings API│
                              │  - DB access   │
                              └───────┬────────┘
                                      │ gRPC (internal only,
                                      │ not routed via Traefik)
                              ┌───────▼────────┐
                              │ Stocks Client   │
                              │ (Python,        │
                              │  yfinance)      │
                              └────────────────┘

                              ┌────────────────┐
                              │    SQLite       │
                              │  (single file,  │
                              │  owned by Go)   │
                              └────────────────┘
```

**Traefik** — reverse proxy / single entrypoint. Routes requests to
frontend and backend via Docker labels rather than a hand-maintained
config file. Does not serve static files itself — frontend build is
served by its own small container.

**Frontend (React)** — presentation layer only, calls the Go backend API.
Own container, served behind Traefik.

**Backend (Go)** — API only, no server-rendered UI. Owns:
- Authentication (TOTP login + first-time enrollment)
- Holdings / transactions API
- SQLite access
- Talks to the Python stocks client via gRPC for price data

**Stocks client (Python)** — wraps `yfinance` (mature, handles Yahoo Finance
quirks). Exposed via gRPC to the Go backend only — not reachable from
outside the Docker network, not routed through Traefik. Container placement
(separate service vs. same pod) is TBD but doesn't affect the interface.

Go depends on a `PriceFetcher` interface, implemented by a gRPC client —
so the price-fetching backend can be swapped later without touching
backend logic elsewhere.

**gRPC contract (shape, not final):**
- `GetQuote(symbol) -> price, currency, fetched_at`
- `GetPriceChange(symbol, since_date) -> price_then, price_now, change_abs, change_pct`
- `GetQuotesBatch(symbols[]) -> map[symbol]Quote` — avoids N sequential
  calls when loading a full holdings table

**Database — SQLite.** Chosen over MySQL/Postgres deliberately: two users,
single-box deployment, no dedicated DB server to run/secure/back up. A
single file is trivial to back up (`cp`) and there's no concurrency
concern at this scale. Revisit only if usage grows well beyond two people.

**Price caching:** fetched prices are cached with a timestamp
(`price_cache` table) and refreshed only when stale, rather than hit on
every page load — keeps the app responsive and avoids hammering the
free quote source.

## Data Model

```sql
stocks (
  id,
  ticker,
  name,
  currency,           -- e.g. USD, ILS — native to the stock
  risk_level,          -- low | medium | high
  etf_category,
  sector,
  geography
)

transactions (
  id,
  stock_id,
  type,               -- buy | sell
  price_per_share,
  quantity,
  date,
  note
)

price_cache (
  ticker,
  price,
  currency,
  fetched_at
)
```

Buys and sells are separate rows in `transactions`, not combined
buy/sell columns on one row — this allows partial sells and multiple
buys of the same stock without special-casing.

**Cost basis method: average cost.**
- Total invested in a stock = `SUM(price_per_share × quantity)` across buy rows
- Current quantity held = `SUM(buy qty) − SUM(sell qty)`
- Average cost per share = `Total invested ÷ SUM(buy qty)`
- Realized profit on a sell = `(sell price − avg cost/share at time of sell) × sell qty`
- Unrealized profit on current holding = `(current market price − avg cost/share) × current qty`

All of the above (quantities, invested totals, profit) are **derived at
query time**, not stored redundantly.

## Auth

- Two hardcoded users (you + wife).
- Password + TOTP (Google Authenticator-compatible) required to log in.
- First-time enrollment flow: generate TOTP secret, display as QR code,
  user scans into their authenticator app before it's required at login.
- Whether auth lives as a module inside the Go backend or as a separate
  service is still open — leaning toward a module inside Go given the
  two-user scale, unless there's a reason to isolate it.

## Open / Deferred

- Network restriction (LAN-only, tunnel, or otherwise) — deliberately
  out of scope for this pass, to be designed separately.
- Reporting currency / cross-currency portfolio rollups — not needed
  yet since currencies are kept native per stock.
- History/trend charting over time (portfolio value over months) —
  not yet decided.
- Fallback price provider if the primary quote source breaks (e.g. Stooq)
  — worth keeping the `PriceFetcher` interface swap-friendly for this.
- Auth as separate service vs. Go module — undecided.

