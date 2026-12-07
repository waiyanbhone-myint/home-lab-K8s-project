# shortlink app

The app for the homelab Kubernetes platform: a small URL shortener.

This folder holds the **API** (Python, FastAPI) and the **frontend** (plain HTML, CSS and
JavaScript). Everything around them is yours to build: the click worker, Dockerfiles,
compose file, Helm charts, CI and the platform. The two sections at the end, "Your worker"
and "Running it on Kubernetes", say exactly what those pieces need to do.

```
app/
├── api/
│   ├── shortlink/
│   │   ├── __main__.py       starts the server:  python -m shortlink
│   │   ├── main.py           routes, middleware, startup and shutdown
│   │   ├── config.py         settings from environment variables
│   │   ├── store.py          all PostgreSQL queries
│   │   ├── events.py         Redis: redirect cache and click-event stream
│   │   ├── migrate.py        database schema:  python -m shortlink.migrate
│   │   ├── metrics.py        Prometheus metrics
│   │   ├── tracing.py        OpenTelemetry (off unless configured)
│   │   ├── logging_setup.py  JSON logs with trace IDs
│   │   ├── schemas.py        request and response shapes
│   │   └── codes.py          short-code generation
│   ├── tests/                unit tests (fakes) and integration tests (real DBs)
│   ├── requirements.txt
│   └── requirements-dev.txt  adds pytest and ruff
└── frontend/
    ├── index.html
    ├── style.css
    ├── app.js
    └── favicon.svg
```

## How it works

```
browser ──► gateway ──┬── /api/*, /r/* ──► API ──► PostgreSQL (links, link_stats)
                      │                     │
                      └── everything else ──┼──► frontend (static files)
                                            │
                                            └──► Redis: cache + "clicks" stream ──► your worker ──► link_stats
```

1. `POST /api/links` saves the long URL in Postgres and returns a 7-character code.
2. `GET /r/{code}` looks the URL up (Redis cache first, then Postgres), redirects with a 302,
   and adds a click event to the Redis stream `clicks`.
3. Your worker reads the stream and adds the counts to the `link_stats` table.
4. `GET /api/links` returns links with their click counts, which the frontend refreshes every
   5 seconds.

Until your worker exists, every link shows 0 clicks. That's expected.

## Run it locally

You need Python 3.13, PostgreSQL and Redis. If you don't have the databases installed, two
containers will do:

```bash
docker run -d --name pg -p 5432:5432 -e POSTGRES_USER=shortlink \
  -e POSTGRES_PASSWORD=shortlink -e POSTGRES_DB=shortlink postgres:17
docker run -d --name redis -p 6379:6379 redis:7
```

Then, from `app/api`:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt

export DATABASE_URL=postgresql://shortlink:shortlink@localhost:5432/shortlink
export REDIS_URL=redis://localhost:6379/0

python -m shortlink.migrate               # create the tables
FRONTEND_DIR=../frontend python -m shortlink
```

Open http://localhost:8000 for the app and http://localhost:8000/api/docs for interactive API
docs. `FRONTEND_DIR` makes the API serve the frontend too, so you need only one process
locally. In Kubernetes, leave it unset: nginx serves the frontend there.

Try it from the terminal:

```bash
curl -s -X POST localhost:8000/api/links -H 'content-type: application/json' \
  -d '{"url": "https://kubernetes.io/docs/home/"}'
curl -i localhost:8000/r/<code>               # 302 to the long URL
redis-cli XRANGE clicks - +                   # the click event, waiting for your worker
```

## Tests and lint

From `app/api`:

```bash
pytest                                        # unit tests, no databases needed
ruff check . && ruff format --check .
```

`tests/test_integration.py` runs against a real Postgres and Redis. It's skipped unless you set
two variables, which is easy to do in CI with service containers:

```bash
TEST_DATABASE_URL=postgresql://shortlink:shortlink@localhost:5432/shortlink \
TEST_REDIS_URL=redis://localhost:6379/0 pytest
```

## API

| Method and path | What it does |
|---|---|
| `POST /api/links` | Create a short link. Body: `{"url": "https://..."}`. Returns 201, or 422 if the URL isn't a full http(s) URL |
| `GET /api/links?limit=20` | Newest links first, with click counts (limit 1 to 100) |
| `GET /api/links/{code}` | One link with its click count, or 404 |
| `GET /api/info` | The version and pod that answered: `{"service", "version", "pod"}` |
| `GET /r/{code}` | 302 redirect to the long URL, and queue a click event. 404 if unknown |
| `GET /healthz` | Liveness. Always 200 while the process runs |
| `GET /readyz` | Readiness. 503 if Postgres is unreachable or the tables don't exist yet. Redis is reported but optional |
| `GET /metrics` | Prometheus metrics |
| `GET /api/docs` | Interactive docs |

Responses carry an `X-App-Version` header. When the database is down, endpoints that need it
answer 503 within about 2 seconds instead of hanging. When Redis is down, redirects still work; only clicks are lost.

## Configuration

All settings are environment variables.

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `postgresql://shortlink:shortlink@localhost:5432/shortlink` | PostgreSQL connection |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection |
| `APP_VERSION` | `v1` | Shown in `/api/info`, the header and metrics. Set `v2` for a canary |
| `FAULT_RATE` | `0` | Share of `/api` and `/r` requests that fail with 500 (0 to 1). Probes are never affected |
| `FAULT_DELAY_MS` | `0` | Extra latency on every `/api` and `/r` request |
| `PUBLIC_BASE_URL` | `http://localhost:8080` | Used to build `short_url` in API responses |
| `PORT` / `HOST` | `8000` / `0.0.0.0` | Where the server listens |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warning` or `error` |
| `DB_POOL_MAX` | `10` | Max Postgres connections per pod |
| `DB_TIMEOUT_SECONDS` | `2` | How long to wait for a free connection before answering 503 |
| `CACHE_TTL_SECONDS` | `3600` | How long redirects stay cached in Redis |
| `STREAM_KEY` | `clicks` | Redis stream for click events |
| `STREAM_MAXLEN` | `100000` | Approximate cap on the stream's length |
| `RUN_MIGRATIONS` | `false` | Migrate on startup. Handy locally; use a Job in Kubernetes |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | empty | Turns tracing on, e.g. `http://otel-collector:4318` |
| `OTEL_SERVICE_NAME` | `shortlink-api` | Service name in traces |
| `FRONTEND_DIR` | empty | Local development only: serve the frontend from this folder |

## Observability built in

- **Metrics** at `/metrics`: `shortlink_http_requests_total` and
  `shortlink_http_request_duration_seconds` (labelled by method, route template and status),
  `shortlink_links_created_total`, `shortlink_redirects_total`, `shortlink_cache_lookups_total`,
  `shortlink_click_publish_errors_total`, `shortlink_faults_injected_total` and
  `shortlink_api_build_info{version}`. Enough to build an availability SLO
  (non-5xx / all requests) and a latency SLO.
- **Logs**: one JSON object per line on stdout. Each request is logged with method, route,
  status and duration. Probe and metrics requests aren't logged.
- **Traces**: with `OTEL_EXPORTER_OTLP_ENDPOINT` set, requests, SQL queries and Redis calls are
  traced. Log lines then carry `trace_id`, so Grafana can jump from a log line in Loki to its
  trace in Tempo.

## Your worker

The API's half of the contract is finished. Your worker's half:

**Read** the Redis stream `clicks`. Each entry has these fields:

| Field | Example | Notes |
|---|---|---|
| `code` | `85cPBg7` | The short code that was visited |
| `ts` | `1794873847577` | When, in Unix milliseconds |
| `traceparent` | `00-3971…-7433…-01` | Only when tracing is on. Use it to link your span to the API request |

**Write** the counts into this table, which the migrations already created:

```sql
link_stats (
  code          TEXT PRIMARY KEY REFERENCES links (code) ON DELETE CASCADE,
  clicks        BIGINT NOT NULL DEFAULT 0,
  last_click_at TIMESTAMPTZ
)
```

The first click for a code needs an insert, later clicks need an update: look up
`INSERT ... ON CONFLICT (code) DO UPDATE` in the PostgreSQL docs. The API reads
`clicks` and `last_click_at` from this table and shows them on the page within 5 seconds.

Things to work out as you build it, roughly in order of difficulty:

1. Read with a **consumer group** (`XGROUP CREATE`, `XREADGROUP`) so you can run several worker
   pods without counting a click twice, and `XACK` only after the database write succeeded.
2. Process events in **batches**: one database transaction per batch, not per click.
3. Handle **SIGTERM**: finish the current batch, then exit, so rolling updates don't lose work.
4. Expose **metrics** (events processed, batch duration, errors) and a **health endpoint**
   for a liveness probe.
5. Recover events a crashed pod left unacknowledged: read about `XAUTOCLAIM`.
6. Export the stream's **lag** (`XINFO GROUPS`) as a metric, then autoscale the worker on it
   with KEDA.

## Running it on Kubernetes

What your manifests need:

- **API container**: run `python -m shortlink`, port 8000. It runs as one process, so scale with
  replicas (and an HPA). Use `python:3.13-slim` as the base image, install `requirements.txt`,
  and run as a non-root user.
- **Probes**: liveness `GET /healthz`, readiness `GET /readyz`. Add a `preStop` sleep of about
  5 seconds so the pod leaves the Service endpoints before it stops taking requests. The server
  already lets in-flight requests finish on SIGTERM (20 second limit).
- **Migrations**: run `python -m shortlink.migrate` as a Job or an ArgoCD PreSync hook, using the
  API image. Running it twice is safe, and new pods stay unready until the tables exist.
- **Database URL**: CloudNativePG creates a Secret named `<cluster>-app` whose `uri` key is a
  full connection string. Map it to `DATABASE_URL` with `secretKeyRef`.
- **Frontend**: static files. Serve them with an unprivileged nginx image on port 8080. There's no
  build step and no inline script or style, so a strict `Content-Security-Policy` of
  `default-src 'self'` works.
- **Routing** (an `HTTPRoute` on the Istio gateway): `/api` and `/r` go to the API Service,
  everything else goes to the frontend Service. The frontend calls the API on the same origin,
  so no CORS setup is needed.
- **Metrics**: scrape port 8000 at `/metrics` with a ServiceMonitor or PodMonitor.
- **Canary**: run a second Deployment with `APP_VERSION=v2` and split traffic between them with
  HTTPRoute weights. Add `FAULT_RATE=0.3` to v2 to fake a bad release and watch your canary
  logic roll it back. The sign at the top of the page shows the split live: white bars are the
  main version, yellow bars the canary, dashed bars failed requests.
- **Tracing**: set `OTEL_EXPORTER_OTLP_ENDPOINT` to your OpenTelemetry Collector or Tempo.
# home-lab-K8s-project
