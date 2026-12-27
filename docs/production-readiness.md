# Pigeox — Production Readiness Standards

This document defines the mandatory standards for **Pigeox** (.NET 10 API + Worker + PostgreSQL 19 + React 19, internally self-hosted) to run reliably and securely in a Production environment.

Aligned with [issue-plan.md](./issue-plan.md), [database-design.md](./database-design.md), [mvp-vs-advanced.md](./mvp-vs-advanced.md) and [architecture-references.md](./architecture-references.md).

---

## 1. Security & Secrets

- **Fail-fast API Key in Production**: In the `Production` environment, the application **must** have an API Key (`X-Api-Key`) configured — fail fast at startup if it is empty, unless the operator sets an explicit opt-out flag (for example `Pigeox:Auth:AllowAnonymous = true`).
- **HTTPS & SSRF Protection**:
  - Endpoint URLs must use `https://` in `Production` (`http://` is allowed only in `Development`).
  - `SsrfGuard` is always enabled in `SocketsHttpHandler.ConnectCallback` (disable `AllowAutoRedirect`, limit `PooledConnectionLifetime = 2m`). Internal corporate networks are opened only through an explicit whitelist (`AllowedInternalCidrs` / `AllowedInternalHosts`).
- **HTTP Security Headers & Reverse Proxy**:
  - Configure `UseForwardedHeaders()` when running behind a reverse proxy (Nginx / Traefik / Caddy / Ingress).
  - Return the basic security headers on `Pigeox.Api` and the Frontend: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `HSTS` when served over HTTPS.
- **Zero Secret Leakage in Logs**:
  - Never log `signing_secret`, `previous_secret`, `X-Api-Key`, `Authorization`, or the full sensitive `payload_json`.
  - The `/reveal-secret` endpoint must have auth enabled (return `403 Forbidden` if the Static API Key is disabled).
- **Non-root Container**: All containers (`Pigeox.Api`, `Pigeox.Worker`, `frontend`) run as a non-root user, and secrets are not mounted into image layers.

---

## 2. Reliability, Lifecycle & Graceful Shutdown

- **Graceful Shutdown (`SIGTERM`)**:
  - `Pigeox.Api`: finish in-flight HTTP requests before exiting.
  - `Pigeox.Worker`: on `SIGTERM`, **stop claiming new batches** immediately and wait for in-flight HTTP deliveries to complete within `ShutdownTimeout` (recommended `20–30s`). Deliveries that were not processed in time are automatically reclaimed through the `locked_until` lease once it expires.
- **Separate Health Probes**:
  - `/health/live` (liveness): only checks that the process is alive, no DB query (avoids cascading restarts when Postgres is temporarily slow).
  - `/health/ready` (readiness): checks that the PostgreSQL connection is ready before accepting traffic.
- **Resource Limits & Timeout Budget**:
  All timeout values must be configurable via `appsettings` / env var and validated with `ValidateOnStart()`:

  | Layer | Parameter | Recommended default | Notes |
  | :--- | :--- | :--- | :--- |
  | **Inbound API (Kestrel)** | `RequestHeadersTimeout` | `10s` | Prevents clients from hanging connections (Slowloris) |
  | **Inbound API (Kestrel)** | `KeepAliveTimeout` | `120s` | Pass `CancellationToken` all the way down to EF Core/Npgsql |
  | **Inbound API (Kestrel)** | `MaxRequestBodySize` | `1 MB` | Matches the maximum payload limit on ingest |
  | **PostgreSQL (Npgsql)** | `Connection Timeout` | `5s` | Fail fast when the DB does not respond |
  | **PostgreSQL (Npgsql)** | `CommandTimeout` | `15s` | Migration job only: `60s` |
  | **Outbound (`SocketsHttpHandler`)** | `ConnectTimeout` | `5s` | Applied in the `ConnectCallback` of `SsrfGuard` |
  | **Outbound (`HttpClient`)** | Total timeout per attempt | `15s` | Read with `HttpCompletionOption.ResponseHeadersRead` (max `4–8 KB`) |
  | **Outbound (`SocketsHttpHandler`)** | `PooledConnectionLifetime` | `2m` | Guards against DNS rebinding; `PooledConnectionIdleTimeout = 1m` |
  | **Worker Lease & Poll** | `LeaseSeconds` | `60s` | Must be `>= 3x` the outbound HTTP timeout so the lease does not expire while sending |
  | **Worker Lease & Poll** | `FallbackPollInterval` | `5s` | Fallback poll when `LISTEN/NOTIFY` gives no signal |
  | **Graceful Shutdown** | `HostOptions.ShutdownTimeout` | `30s` | Greater than the `15s` outbound timeout so in-flight deliveries can record their results |
- **Separate DB Migration from multi-replica Startup**:
  - Do not run `Database.Migrate()` automatically on every API/Worker replica when they start concurrently.
  - Run migrations with an **EF Core migration bundle (`efbundle`)**, a dedicated init container/job, or an explicit CLI flag before rolling out a new version.

---

## 3. Request Standards (Inbound & Outbound)

### 3.1. Inbound API Request (client calls into `Pigeox.Api`, e.g. `POST /api/events`)
- **`Content-Type`**: Must be `application/json; charset=utf-8` (return `415 Unsupported Media Type` otherwise).
- **Body size**: Default maximum **256 KB** (configurable up to **1 MB**; return `413 Payload Too Large` if exceeded).
- **JSON safety**: The payload must be valid JSON, with depth limited to `MaxDepth = 32` (protects against JSON bombs).
- **Headers**:
  - `X-Api-Key`: required in `Production` (unless the explicit opt-out flag is enabled).
  - `X-Correlation-Id`: optional — if the client does not send it, the API generates one and echoes it back in the response header.
  - `Idempotency-Key` (or the `idempotencyKey` field in the body): optional, at most `128` characters (UUID/ULID recommended to prevent duplicate ingest).
- **Schema Validation**:
  - `eventType`: required, length `<= 128` characters, matching the pattern `[a-z0-9._-]+`.
  - `payload`: must be a valid JSON object.

### 3.2. Outbound Webhook Request (`Pigeox.Worker` sends to the Receiver)
- **Method & Protocol**: `POST`, `https://` required in `Production`, auto-redirect disabled (`AllowAutoRedirect = false`).
- **Required headers**:
  - `Content-Type: application/json; charset=utf-8`
  - `User-Agent: Pigeox-Webhook/1.0`
  - The 3 **Standard Webhooks** headers: `webhook-id`, `webhook-timestamp`, `webhook-signature`.
- **Body**: Send the `payload_json` string verbatim (type `text`) as read from the DB (do not re-serialize) so the HMAC signature matches 100%.
- **Rules for handling the receiver's response**:
  - Only `2xx` is considered `Succeeded`.
  - Read at most `4–8 KB` from the stream using `HttpCompletionOption.ResponseHeadersRead` (truncate safely on UTF-8 byte boundaries).
  - `410 Gone`: increment the consecutive `410` counter; automatically disable the endpoint when the threshold is reached (default `3`, configurable). Reset the counter on a `2xx`.
  - All other non-`2xx` results (`3xx`, `4xx`, `5xx`, network errors/timeouts): retry on an exponential backoff + jitter schedule (8 attempts, ~43 hours). Reason: errors such as `401/403/404` are usually caused by the receiver being mid-deploy or temporarily misconfigured; moving straight to `Failed` would lose the event.
  - **Re-sign on every attempt** with a fresh `webhook-timestamp` (keeping the same `webhook-id`).
  - **Delivery guarantee**: at-least-once, no ordering guarantee; the receiver dedupes by `webhook-id`.
  - **Per-endpoint concurrency limit**: at most `N` (default 5) deliveries to the same endpoint within a batch/concurrently, so one slow receiver cannot occupy all worker slots.

---

## 4. Observability (Logging, Metrics, Error Handling)

- **Structured JSON Logging**:
  - Emit logs as JSON to `stdout` (easy to collect with Docker/Loki/ELK/Seq).
  - Attach correlation fields throughout: `TraceId` / `CorrelationId`, `WebhookId`, `DeliveryId`, `EndpointId`, `AttemptNumber`.
- **Core Metrics (`System.Diagnostics.Metrics`)**:
  - `pigeox.events.ingested` (counter) — number of events ingested successfully / with errors.
  - `pigeox.deliveries.attempted` (counter, tags: `status`, `status_code_class`) — result of each send.
  - `pigeox.deliveries.latency_ms` (histogram) — HTTP latency to the receiver.
  - `pigeox.deliveries.dlq` (counter) — number of deliveries that ended up `Failed` (Dead Letter).
  - `pigeox.worker.queue_lag_seconds` (gauge) — age of the oldest `Pending`/`Retrying` delivery waiting to be processed.
- **Error Handling per RFC 9457**:
  - Use `ProblemDetails` for all API errors.
  - In `Production`, **do not leak stack traces**, SQL queries or internal information in the response body.

---

## 5. Data Lifecycle & PostgreSQL Operations

- **Backup & Restore Runbook**:
  - Set up an automated backup schedule (periodic `pg_dump` or WAL archiving).
  - Periodically verify restores onto a staging environment to ensure backups are actually usable.
- **Data Retention TTL**:
  - Schedule cleanup of `webhook_deliveries` (`Succeeded`/`Failed`) and `webhook_events` that have exceeded the TTL, using the 2-step process in [database-design.md](./database-design.md#45-retention-job-2-step-t-65-m7).
- **Autovacuum for the hot table `webhook_deliveries`**:
  - Because `webhook_deliveries` has a very high frequency of status `UPDATE`s (`Pending` → `Processing` → `Retrying`/`Succeeded`/`Failed`), monitor dead tuples and consider lowering the `autovacuum_vacuum_scale_factor` / `autovacuum_analyze_scale_factor` thresholds for this table in Production.

---

## 6. Deployment, Packaging & CI/CD

- **Container Packaging**:
  - Multi-stage `Dockerfile` (size-optimized, non-root user) for `Pigeox.Api`, `Pigeox.Worker` and `src/frontend`.
  - Provide a `docker-compose.prod.yml` separate from the dev file (do not expose the Postgres port on a public interface, configure `restart: unless-stopped`, healthchecks).
- **Configuration Validation (`ValidateOnStart`)**:
  - All Options (connection string, lease duration, retry policy, max payload, SSRF whitelist, API key) must use `ValidateDataAnnotations()` + `ValidateOnStart()` to fail fast on misconfiguration.
- **CI Quality Gates**:
  - Backend: `dotnet build` (block serious warnings via `Directory.Build.props`), `dotnet test` (Unit + Integration with Testcontainers).
  - Frontend: lint + `tsc` / `pnpm build`.
  - Security scan: `dotnet list package --vulnerable` and `pnpm audit`.

---

## 7. Capacity, Concurrency Targets & Resilience Verification

### 7.1. Load & Concurrency Targets (Baseline: 1 node 2 vCPU / 2–4 GB RAM)
- **Inbound Ingest (`Pigeox.Api`)**:
  - Sustained target: **200–500 req/s** (`p95 < 50ms`, `p99 < 150ms`).
  - Burst tolerance: **1,000 req/s** for 10 seconds; set a reasonable `MaxConcurrentConnections` on Kestrel/reverse proxy.
- **Outbound Delivery (`Pigeox.Worker`)**:
  - `BatchSize = 50` deliveries per claim; send `MaxDegreeOfParallelism = 20` HTTP requests in parallel (configurable `10–50`).
  - Sustained throughput: **100–300 deliveries/s/worker** (depends on receiver latency).
  - Horizontal scaling: run **2–4 Worker replicas** in parallel with no duplicate sends thanks to `FOR UPDATE SKIP LOCKED`.
- **Per-Endpoint Concurrency (receiver protection)**:
  - Recommended to cap the maximum concurrent requests on a single endpoint so one slow receiver cannot occupy all of the worker's slots (can be configured in detail in v2 Rate Limit).
- **PostgreSQL Connection Pool**:
  - Set `Maximum Pool Size` explicitly (for example `Pigeox.Api`: `50`, each `Pigeox.Worker`: `30`).
  - Ensure the total `Maximum Pool Size` across all replicas is `< 80%` of PostgreSQL's `max_connections` (leave ~20% for admin, migration and backup).

### 7.2. Mandatory Test Scenarios Before Go-Live

1. **Multi-worker Concurrency**: Run at least 2 `Pigeox.Worker` instances simultaneously against the same DB — ensure **0** deliveries are sent twice.
2. **Large Response Safety**: A mock receiver returns an HTTP response body of `10 MB` — the Worker reads at most `4–8 KB` via stream, with no OOM.
3. **Slow / Timeout Receiver**: A receiver hangs past the `15s` timeout — it does not block the whole batch thanks to `Parallel.ForEachAsync`, and does not leave the `locked_until` lease stuck.
4. **Worker Crash Recovery**: Abruptly kill 1 worker while a delivery is `Processing` — the delivery is automatically reclaimed after the lease expires (or moves to `Failed` if it has reached `max_attempts`).

### 7.3. Extended Production Edge-Case Test Matrix

**Networking, HTTP & TLS**
- Slowloris / tarpit receiver trickling bytes after sending headers.
- Sudden connection reset / EOF mid-request or while reading the response body.
- TLS failures (expired certificate, self-signed, hostname mismatch, handshake timeout).
- DNS returning mixed IPs (public + private) or timing out.
- `Retry-After` header handling (both delta-seconds and HTTP-date formats) on `429`/`503`.
- Responses with excessive header count or abnormally large header sizes.
- HTTP connection pool / socket exhaustion (`TIME_WAIT`) under sustained high load.

**Database, Time & Data**
- Clock skew between Worker instances (app clock vs. PostgreSQL `NOW()`).
- Transient PostgreSQL disconnects or connection pool exhaustion while the Worker writes an attempt result.
- Event matching zero endpoints (0 deliveries created, no unnecessary `pg_notify`).
- Large fan-out (1 event fanned out to hundreds/thousands of endpoints simultaneously).
- Retention/pruning job running concurrently with active Workers.
- Cursor pagination stability (no duplicates or skipped rows) while deliveries change continuously.

**Security & Validation**
- Same `Idempotency-Key` sent with a different payload or after key TTL expiration.
- Custom header injection (CRLF injection; attempting to override `Host`, `Content-Length`, `webhook-signature`).
- Malicious edge-case URLs (userinfo `user:pass@host`, schemes `file://`/`gopher://`, blocked ports, Unicode/IDN homographs).
- Timing-attack resistance when comparing API Keys or HMAC signatures (constant-time comparison).
- Zero leakage of secrets, API keys, or sensitive payloads in structured logs, metrics, or exception messages.
- Cross-tenant isolation (when multi-tenancy is enabled: block cross-tenant access to endpoints/deliveries).
- AES-GCM encryption key rotation for secrets stored at rest.

**Operations & Load Resilience**
- Thundering herd when many deliveries retry at the same timestamp (jitter verification).
- Backpressure under deep queue backlogs (Worker RAM stays bounded regardless of queue depth).
- Health checks (`/health/live`, `/health/ready`) accurately report failure when the DB is down or the background worker loop crashes silently.
- Rate limiting on ingestion (`POST /api/events`) and management APIs.
- Endpoint configuration updates (URL, event filter, custom headers) occurring while deliveries are queued.

---

## 8. Pre-Production Go-Live Checklist

- [ ] `Production` config has API Key enabled (or an explicit opt-out) and passes `ValidateOnStart()`.
- [ ] All secrets (`ConnectionString`, `ApiKey`, ...) are passed via env var / secret store, not committed to Git.
- [ ] Endpoint URL validation requires `https://` in `Production`; `SsrfGuard` is enabled.
- [ ] `ForwardedHeaders` and security headers are configured behind the reverse proxy.
- [ ] `/health/live` and `/health/ready` work correctly, containers run as non-root.
- [ ] Graceful shutdown (`SIGTERM`) has been verified on `Pigeox.Worker` and `Pigeox.Api`.
- [ ] DB migration runs separately (no concurrent auto-migrate from multiple replicas).
- [ ] Structured JSON logging redacts secrets; core metrics are emitted via `System.Diagnostics.Metrics`.
- [ ] PostgreSQL backup/restore has been tested successfully; a Retention TTL & `autovacuum` plan is in place.
- [ ] All 4 Performance & Resilience tests and all CI gates pass.
