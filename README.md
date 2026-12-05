# Fleet Analytics Dashboard

A full-stack connected-vehicle analytics app. It streams simulated vehicle telemetry into ClickHouse and keeps relational data in PostgreSQL. An Express API serves both stores to a React dashboard with live positions, fleet KPIs and per-vehicle history.

> Built to explore how a data-heavy, customer-facing web app is designed, optimized and tested end to end.

---

## Features

- **Live fleet view**: vehicle positions on a map, updated over WebSockets
- **Fleet KPIs**: active vehicles, average speed, fuel usage, harsh-braking events, alerts
- **Vehicle drill-down**: speed, fuel and engine-temperature history with time-range filters
- **Searchable vehicle table**: server-side pagination, filtering and sorting; virtualized rendering for large lists
- **Auth**: JWT-based login with role-based access (admin / viewer)
- **Telemetry simulator**: generates realistic data for ~100 vehicles plus a multi-million-row historical backfill
- **Dual data layer**: PostgreSQL for relational data, ClickHouse for high-volume time-series telemetry
- **Request instrumentation**: middleware that emits per-request metrics to [Ops Copilot](../ops-copilot)

---

## Architecture

```
 ┌──────────────────┐     inserts      ┌──────────────────────┐
 │ Telemetry        │ ───────────────▶ │ ClickHouse           │
 │ Simulator (Node) │                  │ telemetry (MergeTree)│
 └──────────────────┘                  └──────────┬───────────┘
                                                  │
 ┌──────────────────┐   REST + WS   ┌─────────────┴────────────┐
 │ React Dashboard  │ ◀───────────▶ │ Express API (Node.js)    │
 │ (Vite, Recharts, │               │ auth · validation · cache│
 │  Leaflet)        │               └─────────────┬────────────┘
 └──────────────────┘                             │
                                       ┌──────────┴───────────┐
                                       │ PostgreSQL           │
                                       │ users, vehicles,     │
                                       │ drivers, geofences   │
                                       └──────────────────────┘
```

**Why two databases?**
PostgreSQL handles transactional, relational data with constraints and joins (users, vehicles, drivers). ClickHouse is a columnar store built for fast aggregations over large append-only data, which fits telemetry. See [Benchmarks](#benchmarks) for the measured difference.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, Recharts, Leaflet, TanStack Table / react-window |
| Backend | Node.js, Express, ws, zod, jsonwebtoken, bcrypt |
| Databases | PostgreSQL, ClickHouse |
| Testing | Jest, Supertest, React Testing Library |
| Tooling | Docker, docker-compose, ESLint, Prettier, GitHub Actions |
| AI dev workflow | Claude Code / Cursor for scaffolding, debugging and test generation |

---

## Project Structure

```
fleet-analytics-dashboard/
├── client/                 # React app
│   ├── src/
│   │   ├── components/     # KPI cards, VehicleTable, MapView, Charts
│   │   ├── pages/          # Dashboard, VehicleDetail, Login
│   │   ├── hooks/          # useLiveTelemetry, useDebounce
│   │   └── api/            # API client
│   └── tests/
├── server/                 # Express API
│   ├── src/
│   │   ├── routes/         # auth, vehicles, telemetry, kpis, alerts
│   │   ├── middleware/     # auth, validation, error handler, metrics
│   │   ├── db/             # postgres.js, clickhouse.js
│   │   ├── services/       # query logic, cache
│   │   └── ws/             # WebSocket live feed
│   └── tests/
├── simulator/              # telemetry generator + backfill script
├── db/
│   ├── postgres/init.sql
│   └── clickhouse/init.sql
├── benchmarks/             # Postgres vs ClickHouse query scripts
├── docker-compose.yml
└── .github/workflows/ci.yml
```

---

## Data Model

**PostgreSQL**
- `users(id, email, password_hash, role, created_at)`
- `vehicles(id, vin, make, model, year, driver_id, status)`
- `drivers(id, name, license_no, phone)`
- `geofences(id, name, polygon)`

**ClickHouse**
```sql
CREATE TABLE telemetry (
    vehicle_id     UInt32,
    ts             DateTime,
    lat            Float64,
    lon            Float64,
    speed_kmph     Float32,
    fuel_pct       Float32,
    engine_temp_c  Float32,
    harsh_brake    UInt8
) ENGINE = MergeTree
PARTITION BY toYYYYMMDD(ts)
ORDER BY (vehicle_id, ts);
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Log in, returns JWT |
| GET | `/api/vehicles` | Paginated, filterable vehicle list |
| GET | `/api/vehicles/:id` | Vehicle details |
| GET | `/api/vehicles/:id/telemetry?from=&to=&interval=` | Aggregated history from ClickHouse |
| GET | `/api/kpis` | Fleet-level KPIs (cached) |
| GET | `/api/alerts` | Recent alerts (speeding, harsh braking, high engine temp) |
| WS | `/ws/live` | Live vehicle position stream |

---

## Getting Started

### Prerequisites
- Node.js 20+
- Docker and docker-compose

### Run with Docker
```bash
git clone https://github.com/Dhruvjn007/fleet-analytics-dashboard.git
cd fleet-analytics-dashboard
cp .env.example .env
docker-compose up --build
```
- Dashboard: http://localhost:5173
- API: http://localhost:4000

### Seed and simulate
```bash
npm run backfill --prefix simulator     # load historical telemetry
npm run simulate --prefix simulator     # start the live stream
```

### Environment variables
```
PORT=4000
JWT_SECRET=change-me
POSTGRES_URL=postgres://user:pass@localhost:5432/fleet
CLICKHOUSE_URL=http://localhost:8123
CLICKHOUSE_DB=fleet
SIM_VEHICLE_COUNT=100
SIM_INTERVAL_MS=3000
OPS_COPILOT_URL=http://localhost:5000   # optional: send metrics to Ops Copilot
```

---

## Testing

```bash
npm test --prefix server    # Jest + Supertest API tests
npm test --prefix client    # React Testing Library
```
CI runs lint and both test suites on every push (GitHub Actions).

---

## Benchmarks

The same aggregation (average speed per vehicle per hour over 30 days) was run on PostgreSQL and ClickHouse with identical data.

| Rows | PostgreSQL | ClickHouse | Speedup |
|---|---|---|---|
| TODO | TODO ms | TODO ms | TODO x |

Reproduce: `npm run bench --prefix benchmarks`

---

## Performance Optimizations

| Optimization | Before | After |
|---|---|---|
| Virtualized vehicle table | TODO | TODO |
| Debounced search/filter | TODO | TODO |
| Route-level code splitting | TODO | TODO |
| KPI endpoint caching | TODO | TODO |

---

## Roadmap
- [ ] Geofence entry/exit alerts
- [ ] Materialized views in ClickHouse for hourly rollups
- [ ] Export reports as CSV
