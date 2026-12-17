# Prices Recommender

[![CI](https://github.com/mathif92/prices-recommender/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mathif92/prices-recommender/actions/workflows/ci.yml)

Collects hotel prices, ratings and reviews from SerpAPI (Google Hotels), stores
them in PostgreSQL, detects price drops, sends optional HTML email alerts, and
exposes a small REST API plus a React UI for browsing data and managing
per-user collection settings and cron schedules.

**Status: working integration/data project — not production-hardened.** It is
a single-workspace application with a synchronous collector, an in-process
scheduler and a straightforward schema; see [Known limitations](#known-limitations).

## What this proves

- **Third-party API integration**: typed HTTP client, query-parameter
  encoding, pagination with `next_page_token`, response mapping and error
  propagation, with a configurable base URL so tests use a local stub.
- **Data pipeline and storage**: normalized PostgreSQL schema (hotels,
  ratings, reviews, prices, settings, schedules), idempotent upserts, and
  scheduled collection per user.
- **API/CRUD and auth work**: REST handlers with per-user ownership checks,
  bcrypt password auth, HS256 JWTs and optional Google OAuth.
- **Integration testing**: testcontainers-backed suites run the collectors,
  job runner, repositories and recommendation logic against disposable
  PostgreSQL instances.
- **Full-stack glue**: React SPA built with Vite and embedded into the Go
  binary via `//go:embed`.

**What a client could use it for:** a reference for scheduled data collection
from a third-party API, PostgreSQL upsert patterns, JWT-protected Go APIs,
testcontainers adoption in CI, or a small Go + React internal tool. It is not
a multi-tenant SaaS and its scheduler/collector need hardening before
production use.

## Prerequisites

- Go 1.25+ (module targets `go 1.25.0`)
- Docker (for the local PostgreSQL container and for testcontainers tests)
- Optional: `psql` or [goose](https://github.com/pressly/goose) for migrations
- Optional: npm (frontend development/build)
- SerpAPI API key (for live collection; tests do not call SerpAPI)

## Getting Started

### 1. Start PostgreSQL

```shell
docker compose up -d
```

### 2. Apply database migrations

The application **does not migrate on startup**. Apply the numbered SQL files
in `internal/dal/migration/` with `psql`:

```shell
for f in internal/dal/migration/*.sql; do
  sed '/^-- +goose Down$/,$d' "$f" | PGPASSWORD=prices psql -U prices -d prices_recommender -h localhost
done
```

Or use goose:

```shell
go install github.com/pressly/goose/v3/cmd/goose@latest
DATABASE_URL="postgres://prices:prices@localhost:5432/prices_recommender?sslmode=disable"
goose -dir internal/dal/migration postgres "$DATABASE_URL" up
```

### 3. Configure the environment

Copy `.env.example` to `.env` and fill in the values you need. It is loaded by
`godotenv` at startup (existing process environment variables take
precedence). `.env` is gitignored — never commit real keys.

```shell
cp .env.example .env
```

At minimum set `SERP_API_KEY` for live collection and a strong `JWT_SECRET`.
Leave `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` empty to disable Google login;
leave `SMTP_SERVER` empty to log price drops without sending email.

### 4. Load sample data (optional)

```shell
PGPASSWORD=prices psql -U prices -d prices_recommender -h localhost -f internal/dal/data/sample_data.sql
```

### 5. Run the application

```shell
go run ./cmd/app
```

The server starts on `http://localhost:8080`. The UI is served at `/` and the
API at `/api/`. Sign up, save the `collect_hotels_params` and `collect_dates`
settings, then trigger collection:

```shell
# after logging in via the UI or POST /api/auth/login, send the JWT
curl -X POST http://localhost:8080/api/collect -H "Authorization: Bearer <token>"
```

## Configuration

All configuration is via environment variables (see `.env.example`):

| Variable | Default | Description |
|----------|---------|-------------|
| `SERP_API_KEY` | — | SerpAPI API key (required for live collection) |
| `SERP_API_BASE_URL` | `https://serpapi.com/search` | SerpAPI search endpoint |
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_USER` | `prices` | PostgreSQL user (docker-compose default) |
| `DB_PASSWORD` | `prices` | PostgreSQL password (docker-compose default) |
| `DB_NAME` | `prices_recommender` | PostgreSQL database name |
| `HTTP_PORT` | `8080` | HTTP server port |
| `JWT_SECRET` | `change-me-in-production` | HS256 signing secret for access tokens — override in any shared/production environment |
| `GOOGLE_CLIENT_ID` | — | Optional Google OAuth client ID; Google login is disabled when empty |
| `GOOGLE_CLIENT_SECRET` | — | Optional Google OAuth client secret |
| `SMTP_SERVER` | — | SMTP host; email alerts are disabled/logged only when empty |
| `SMTP_PORT` | `587` | SMTP port |
| `SMTP_USER` | — | SMTP username |
| `SMTP_PASS` | — | SMTP password |
| `SMTP_FROM` | `prices-recommender@localhost` | Sender address for alerts |

The Google OAuth callback is constructed as
`http://localhost:${HTTP_PORT}/api/auth/google/callback`; change the
`main.go` wiring if you serve on another host or scheme.

## Collection pipeline

1. **Trigger.** `POST /api/collect` (JWT-protected, 10-minute handler timeout)
   or a cron schedule calls the per-user job runner.
2. **Settings.** `pkg/job` reads the user's `user_settings` rows:
   - `collect_hotels_params` — JSON with `locations`, `adults`, `children`,
     `children_ages`, `property_types`, `amenities`.
   - `collect_dates` — JSON array of date ranges (`name`, `check_in`,
     `check_out`, format `YYYY-MM-DD`).
   - `notification_email` — optional recipient for price-drop alerts.
3. **Fetch.** For each date range × location, the SerpAPI collector calls
   `GET <SERP_API_BASE_URL>?engine=google_hotels&...` and follows
   `serpapi_pagination.next_page_token` across pages. The client has a 10s
   timeout; the job sleeps 2s between calls and continues past a failed
   location/date pair.
4. **Map and persist.** Responses are mapped to domain types
   (`pkg/collector/serpapi/mapper.go`) and written through the repository:
   hotels upsert on `(name, location)`, ratings on `(hotel_id, rating)`,
   reviews on `(hotel_id, name)`, and prices on
   `(hotel_id, start_date, end_date)`. Each new price row overwrites the prior
   value for that hotel/date pair.
5. **Detect drops.** Before saving, each price is compared with the stored
   price for the same hotel and dates. A drop of **10% or more** (hardcoded
   `dropThreshold` in `pkg/collector/serpapi/collector.go`) is recorded as a
   price drop for this run.
6. **Notify.** After all loops, if drops were found, a `notification_email`
   is configured and SMTP is set, the notifier sends an HTML email listing the
   hotels and old/new prices. Without SMTP, drops are only logged.

The `pkg/recommendations` package contains types, the drop detector used by
tests, and the SMTP notifier. The runtime collector currently performs its own
drop check with the 10% threshold.

## Scheduler

`pkg/scheduler` wraps `robfig/cron` in **UTC** with standard 5-field cron
expressions. At startup it loads active rows from `collection_schedules` and
registers one job per schedule; each job runs the collector for that
schedule's `user_id`. Schedule CRUD (`GET/POST /api/schedules`,
`GET/PATCH/DELETE /api/schedules/{id}`; `PATCH` toggles active) updates the
in-memory cron entry. Invalid cron expressions are logged and skipped. The
scheduler is in-process: it keeps no distributed lock, so do not run multiple
app instances with the same database if you rely on schedules.

## API

Public routes do not require a token; everything else expects
`Authorization: Bearer <JWT>`.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/api/auth/signup` | public | Create a user `{email, password, display_name}`, returns `{token, user}` |
| `POST` | `/api/auth/login` | public | Log in `{email, password}`, returns `{token, user}` |
| `POST` | `/api/auth/logout` | public | Returns `{"status":"logged out"}`; tokens are stateless, so the client discards it |
| `GET` | `/api/auth/me` | JWT | Current user |
| `GET` | `/api/auth/google/login` | public | Start Google OAuth (only mounted when Google credentials are configured) |
| `GET` | `/api/auth/google/callback` | public | Google OAuth callback |
| `GET` | `/api/hotels` | public | List hotels (`?page=`, `?limit=` ≤ 100, `?location=`, `?with_prices=true`) |
| `GET` | `/api/hotels/{id}` | public | Hotel detail with ratings, reviews and stored prices |
| `GET` | `/api/hotels/{id}/reviews` | public | Reviews for a hotel |
| `GET` | `/api/hotels/{id}/prices` | public | Stored price rows for a hotel (latest value per date pair; not an append-only ledger) |
| `GET` | `/api/hotels/{id}/ratings` | public | Rating rows for a hotel |
| `GET` | `/api/vacations` | JWT | List vacations (`?year=` optional) |
| `GET` | `/api/settings` | JWT | List the current user's settings |
| `POST` | `/api/settings` | JWT | Upsert `{key, value}` for the current user |
| `GET` | `/api/settings/{key}` | JWT | Get one setting |
| `PUT` | `/api/settings/{key}` | JWT | Update a setting's value `{value}` |
| `DELETE` | `/api/settings/{key}` | JWT | Delete a setting |
| `POST` | `/api/collect` | JWT | Run collection synchronously for the current user |
| `GET` | `/api/schedules` | JWT | List the current user's schedules |
| `POST` | `/api/schedules` | JWT | Create a schedule `{cron_expression}` |
| `GET` | `/api/schedules/{id}` | JWT | Get a schedule |
| `PATCH` | `/api/schedules/{id}` | JWT | Toggle a schedule active/inactive |
| `DELETE` | `/api/schedules/{id}` | JWT | Delete a schedule |

## Authentication model

- Email/password accounts use bcrypt hashes. Login/signup issue an HS256 JWT
  (`pkg/auth`) valid for 24 hours with `user_id` and `email` claims.
- Protected routes use `auth.AuthMiddleware`, which validates the token and
  puts the user ID/email in the request context. Settings and schedules are
  scoped by `user_id`; hotels and prices are shared across all users.
- Google OAuth is optional (`GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`);
  OAuth state is held in memory with a 10-minute expiry and Google users are
  matched by email/Google ID.
- Tokens are stateless. There is no refresh token, server-side revocation or
  logout invalidation; logging out only clears the token in the browser.

## Testing

Docker must be running and reachable by your user (`docker info` should
succeed). Tests use testcontainers to start a disposable `postgres:17-alpine`
container per package; the first run pulls the image. No SerpAPI key or
external network access is needed for tests.

```shell
go test -count=1 -timeout=600s ./...
```

With a warm Docker image the five test packages (`pkg/collector`,
`pkg/collector/serpapi`, `pkg/job`, `pkg/recommendations`,
`pkg/repositories`) took roughly 10–20 seconds each locally (about a minute
total). The test helpers in `internal/dal/testhelpers` embed a copy of the
schema migrations and run goose automatically; the app itself does not migrate
on startup.

Other checks:

```shell
gofmt -l .
go vet ./...
go build ./...
```

## Frontend development

```shell
cd frontend
npm install
npm run dev      # Vite dev server on :5173, proxies /api to :8080
npm run build    # production bundle into frontend/dist
```

`frontend/dist` is committed and embedded into the Go binary via
`frontend/embed.go`; rebuilding rewrites the hashed asset filenames.

## Project Structure

```
cmd/app/                       # Application entry point and dependency wiring
frontend/                      # React SPA (Vite), embed.go embeds dist/
internal/dal/
  migration/                   # Numbered goose SQL migrations
  data/sample_data.sql         # Sample data for local development
  testhelpers/                 # Testcontainers Postgres bootstrap + embedded migrations
pkg/
  api/                         # HTTP handlers (auth, hotels, settings, collect, schedules)
  auth/                        # JWT signing/validation, middleware, optional Google OAuth
  client/serpapi/              # SerpAPI HTTP client and response types
  collector/                   # Collector interface + composite collector
  collector/serpapi/           # SerpAPI collector (pagination, mapping, drop check)
  job/                         # Per-user job runner (settings → collect → alert)
  recommendations/             # Drop detector, types, SMTP HTML notifier
  repositories/                # sqlx CRUD, queries, upserts
  scheduler/                   # In-process cron scheduler (UTC)
  types/                       # Domain types
hotels_riviera_maya_example.json  # Sample SerpAPI response for reference
```

## Known limitations

- **Single workspace, not multi-tenant**: users share one hotel/price dataset;
  only settings, schedules and collection runs are per user.
- **No append-only price history**: prices are upserted per
  `(hotel_id, start_date, end_date)`, so only the latest observed price for a
  stay is kept. Drop detection compares against that previous stored value;
  the 10% threshold is hardcoded in the collector.
- **In-process scheduler**: active schedules load at startup; schedule changes
  update the current process only. Running multiple replicas can duplicate
  runs. Cron uses UTC and standard 5-field expressions.
- **Synchronous collection**: `POST /api/collect` runs inline (10-minute
  timeout) with fixed 2-second pauses; there is no job queue, retry policy or
  per-run progress API.
- **Hotel-only collector**: the SerpAPI client has flight/package methods but
  the collector only supports `hotel`; currency is hardcoded to `USD` in the
  mapper.
- **Auth/security gaps**: JWT secret defaults to an insecure value, tokens last
  24h with no revocation, logout is client-side, Google OAuth state is
  in-memory, and there is no rate limiting, CSRF protection or HTTPS setup.
- **Email**: SMTP uses plain `smtp.SendMail` without an explicit TLS
  configuration; with SMTP unset, alerts are logged only.
- **No auto-migrations** in `cmd/app`; apply migrations as shown above.
- **No API spec** (OpenAPI/Swagger) yet. CI (`.github/workflows/ci.yml`) runs
  gofmt/vet/build and the testcontainers test suite (Docker is available on
  GitHub runners), plus the frontend build.
