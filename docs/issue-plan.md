# Pigeox — GitHub Issue Plan (MVP M1–M4)

> **Note**: This file covers the **MVP scope (M1–M4, 12 Issues)**. The full extended roadmap **M1–M9 (31 Issues, 86 Tasks)** with Option B (Vertical Slice) assignments lives in [pigeox-implementation-plan.xlsx](./pigeox-implementation-plan.xlsx). Detailed API specs are in [api-specification.md](./api-specification.md), and production standards are in [production-readiness.md](./production-readiness.md).

The plan is organized into **4 Milestones** from MVP to Production-ready & Dashboard. Each item maps to **1 GitHub Issue** that can be created directly in the repo.

---

## Milestone 1: Foundation & Persistence (Domain + EF Core + PostgreSQL)

### Issue 1: Design Domain entities & enums for Webhook Delivery
- **Labels**: `backend`, `domain`
- **Scope**:
  - Entities: `WebhookEndpoint` (with `DeletedAt`, `CreatedAt`, `UpdatedAt`), `WebhookEvent`, `WebhookDelivery` (with `LockedUntil` lease), `DeliveryAttempt` (the first 3 include `TenantId` by default for future multi-tenancy; `DeliveryAttempt` omits `tenant_id`).
  - Enums: `DeliveryStatus` (`Pending`, `Processing`, `Succeeded`, `Retrying`, `Failed`).
  - State transition rules and helpers to generate `webhook_id` (`msg_...`) and `signing_secret` (`whsec_...`).
- **Acceptance Criteria**:
  - Compiles cleanly in `Pigeox.Domain`.
  - Unit tests cover state transitions and secret generation.

### Issue 2: Configure EF Core DbContext, PostgreSQL mappings & initial migration
- **Labels**: `backend`, `database`
- **Scope**:
  - `PigeoxDbContext` in `Pigeox.Infrastructure/Persistence`.
  - Configure `payload_json` as **`text`** (preserving exact client bytes; JSON DTO field is `payload`; Worker signs HMAC on this exact string), `event_types` as `jsonb`, and `.HasConversion<string>()` for `DeliveryStatus` (matching partial indexes).
  - Two separate partial indexes for Worker polling (`idx_webhook_deliveries_ready` on `next_attempt_at WHERE status IN ('Pending', 'Retrying')` and `idx_webhook_deliveries_expired_lease` on `locked_until WHERE status = 'Processing'`), partial unique index `(tenant_id, idempotency_key) WHERE idempotency_key IS NOT NULL`, and `UNIQUE (event_id, endpoint_id)`.
  - Initial EF Core migration.
  - Baseline `Pigeox.Api` setup: `ValidateOnStart()` for all Options, CORS for React Dashboard, RFC 9457 `ProblemDetails` (no stack traces leaked in Production), separate Health Checks (`/health/live`, `/health/ready` checking Postgres), `ForwardedHeaders`, security headers, and Optional Static API Key middleware (`X-Api-Key`, fail-fast if `Production` lacks a key without explicit opt-out).
  - Decouple DB migrations from replica startup (run via `efbundle`, init job, or explicit CLI flag).
- **Acceptance Criteria**:
  - Migration applies cleanly against PostgreSQL from `docker-compose.yml`.

---

## Milestone 2: Core API & Outbox Ingestion (`Pigeox.Api`)

### Issue 3: Webhook Endpoints Management API (CRUD + Rotate Secret)
- **Labels**: `backend`, `api`
- **Scope**:
  - `POST /api/endpoints` — create endpoint, returns `signing_secret` (once; `/reveal-secret` requires auth and returns `403 Forbidden` when Static API Key auth is disabled).
  - `GET /api/endpoints` (cursor pagination), `GET /api/endpoints/{id}`
  - `PUT /api/endpoints/{id}` — update URL, `description`, `event_types`, active status.
  - `DELETE /api/endpoints/{id}` — soft-delete (`DeletedAt`) to keep history FKs intact and avoid races with in-flight deliveries.
  - `POST /api/endpoints/{id}/rotate-secret` — dual-signing window (default 24h, configurable via `appsettings`; secrets are **encrypted at rest starting in MVP** using **AES-256-GCM** `v1:nonce:ciphertext:tag` in `text`, key from env `Pigeox:Encryption:Key`).
  - `POST /api/endpoints/{id}/test` — queue a sample `webhook.test` event (bypasses `EventTypes` filter).
- **Acceptance Criteria**:
  - Validates URLs (`https` in prod, `http/https` in dev).
  - Integration tests with `Testcontainers.PostgreSql`.

### Issue 4: Event Ingestion API with Transactional Outbox Pattern
- **Labels**: `backend`, `api`, `outbox`
- **Scope**:
  - `POST /api/events` — accepts `{ eventType, payload, idempotencyKey? }` (max payload size 256 KB – 1 MB).
  - In a single transaction: persist `WebhookEvent` and fan out `WebhookDelivery` (`Pending`) rows for all active endpoints matching `eventType`.
  - `GET /api/events`, `GET /api/events/{id}`.
- **Acceptance Criteria**:
  - On transaction failure, no partial event or delivery rows are persisted.
  - Supports `idempotencyKey` to prevent duplicate ingestion (`INSERT ... ON CONFLICT DO NOTHING` and returns the existing event when concurrent duplicates arrive; never query inside an aborted PG transaction).

### Issue 5: Delivery Logs & Manual Replay API
- **Labels**: `backend`, `api`
- **Scope**:
  - `GET /api/deliveries` (filter by `status`, `endpointId`, `eventId`, cursor pagination).
  - `GET /api/deliveries/{id}` (includes `DeliveryAttempt` list).
  - `POST /api/deliveries/{id}/replay` — resets delivery to `Pending` with `next_attempt_at = now()`, `max_attempts = GREATEST(max_attempts, attempt_count + 8)` (keeps `attempt_number` monotonically increasing; returns `409 Conflict` if `Processing` or if the endpoint is soft-deleted).
- **Acceptance Criteria**:
  - Replay works for both `Failed` and `Succeeded` deliveries.

---

## Milestone 3: Background Worker & Resilient Delivery (`Pigeox.Worker`)

### Issue 6: Standard Webhooks HMAC-SHA256 Signer & SSRF Guard
- **Labels**: `backend`, `security`
- **Scope**:
  - Signs payload as `v1,{base64}` over `"{webhook-id}.{webhook-timestamp}.{rawBody}"`.
  - Attaches headers: `webhook-id`, `webhook-timestamp`, `webhook-signature`.
  - Supports dual signatures while an endpoint is inside its secret rotation window.
  - Blocks SSRF & DNS Rebinding inside `SocketsHttpHandler.ConnectCallback` (private/loopback/metadata/`0.0.0.0/8`/`100.64.0.0/10`/`169.254.0.0/16`/`::`/IPv4-mapped IPv6), supports `AllowedInternalCidrs`/`AllowedInternalHosts` whitelists, sets `PooledConnectionLifetime=2m`, and disables auto-redirect (`AllowAutoRedirect = false`).
- **Acceptance Criteria**:
  - Unit tests verified against official Standard Webhooks test vectors and full block/allow coverage for `SsrfGuard`.

### Issue 7: Outbox Polling Worker with `FOR UPDATE SKIP LOCKED`
- **Labels**: `backend`, `worker`, `outbox`
- **Scope**:
  - Two-step `BackgroundService` in `Pigeox.Worker`: (1) dead-letter expired leases that hit `attempt_count >= max_attempts`, (2) claim batch via `UNION ALL` across two separate partial indexes (`idx_webhook_deliveries_ready`, `idx_webhook_deliveries_expired_lease`) + `FOR UPDATE SKIP LOCKED` with re-check predicate on `d` (prevents EPQ double-claims under `READ COMMITTED`), paired with instant `LISTEN/NOTIFY` wake-up.
  - Computes `locked_until` directly with PostgreSQL `NOW()`, dispatches batch in parallel with bounded concurrency (`Parallel.ForEachAsync`), and fences result updates on `attempt_count = @claimed_attempt_count` to prevent lost updates.
  - Sends HTTP POST via `IHttpClientFactory` (timeout `15s`; see timeout budget in `production-readiness.md`).
  - Graceful Shutdown (`SIGTERM`): stops claiming new batches and drains in-flight deliveries within `ShutdownTimeout` (20–30s).
  - Structured JSON logging with `TraceId`/`WebhookId`/`DeliveryId`/`EndpointId` (secrets redacted) and core metrics via `System.Diagnostics.Metrics`.
- **Acceptance Criteria**:
  - Running 2 workers concurrently never delivers the same delivery twice.

### Issue 8: Retry Policy, Exponential Backoff + Jitter & Bounded Response Log
- **Labels**: `backend`, `worker`, `security`
- **Scope**:
  - Retries with jitter on **every non-`2xx` outcome** (network errors, timeouts, `3xx`, `4xx`, `5xx`) over ~43 hours (8 attempts); `410 Gone` is handled specially by auto-disabling the endpoint after **3 consecutive `410` responses** (configurable). Limits concurrent deliveries per endpoint within a batch.
  - Records every attempt in `DeliveryAttempt` (HTTP status, latency ms, stream read with `HttpCompletionOption.ResponseHeadersRead` capped at 4–8 KB, safely truncated on UTF-8 boundaries to prevent OOM).
  - Transitions to `Failed` (DLQ) once max attempts are exhausted.
- **Acceptance Criteria**:
  - Unit tests for retry classification, `410 Gone` threshold, backoff schedule, and bounded UTF-8 response truncation.

---

## Milestone 4: React Dashboard (`src/frontend`)

### Issue 9: App Shell, API Client & Basic Auth
- **Labels**: `frontend`
- **Scope**:
  - Sidebar layout (`Endpoints`, `Events`, `Deliveries`).
  - API client wrapper configured via env var pointing to `Pigeox.Api`.
  - Connection status / basic API key entry page (when auth is enabled).

### Issue 10: Endpoints Management UI
- **Labels**: `frontend`
- **Scope**:
  - Endpoint list, create/edit/delete, enable/disable toggle.
  - `event_types` selector, copy/rotate signing secret, **Send Test Event** button.

### Issue 11: Events, Delivery Logs & Replay UI
- **Labels**: `frontend`
- **Scope**:
  - Deliveries table with status badges (`Pending`, `Succeeded`, `Retrying`, `Failed`) and filters.
  - Detail drawer/page showing JSON payload, request/response preview, per-attempt latency, and **Copy as cURL** button.
  - Direct **Replay** action in the UI.

### Issue 12: End-to-End Integration Tests, Production Packaging & Documentation
- **Labels**: `testing`, `docs`, `devops`
- **Scope**:
  - End-to-end test: create endpoint -> ingest event -> worker dispatches to mock HTTP server -> verify HMAC signature & attempt log.
  - Resilience checks: 2 concurrent workers with zero duplicate sends, 10 MB receiver response without OOM, receiver timeout without stuck leases, worker crash recovery.
  - Multi-stage non-root production `Dockerfile` for API, Worker, and Frontend, plus `docker-compose.prod.yml`.
  - CI quality gates (`dotnet build`, `dotnet test`, frontend lint/build, vulnerability scan).
  - Verify against the Pre-Production Go-Live Checklist in [production-readiness.md](./production-readiness.md) and update `README.md` with complete run instructions.
