# Pigeox — Implementation Tasks (M1–M9)

Detailed breakdown of all **86 tasks** (`T-01`–`T-86`) across **31 Issues** (`M1`–`M9`), converted from the implementation spreadsheet into version-controllable Markdown.

- **MVP (M1–M4):** 12 Issues (GitHub `#6`–`#17`), **52 Tasks**
- **Post-MVP (M5–M9):** 19 Planned Issues (`#13`–`#31`, not yet created on GitHub), **34 Tasks**
- **Owners:** `Shared` (pair/foundation), `Dev A` (endpoints, security, auth, filters, alerts), `Dev B` (events, worker, resilience, broker, analytics)
- **Detailed MVP task descriptions (M1–M4):** See [task-details-mvp.md](./task-details-mvp.md)

---

## M1 — Foundation & Persistence (10 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-01 | #6 | Shared | 0.5h | Create `DeliveryStatus` enum (`Pending`, `Processing`, `Succeeded`, `Retrying`, `Failed`) |
| [ ] | T-02 | #6 | Shared | 1h | Create `WebhookEndpoint` entity (`Id`, `TenantId`, `Url`, `Description`, `EventTypes`, `Secret`, `PreviousSecret`, `SecretRotatedAt`, `IsActive`, `DeletedAt`, `CreatedAt`, `UpdatedAt`) |
| [ ] | T-03 | #6 | Shared | 0.5h | Create `WebhookEvent` entity (`Id`, `TenantId`, `WebhookId`, `EventType`, `PayloadJson`, `IdempotencyKey`, `CreatedAt`) |
| [ ] | T-04 | #6 | Shared | 1.5h | Create `WebhookDelivery` (with `LockedUntil` lease) & `DeliveryAttempt` entities + state methods |
| [ ] | T-05 | #6 | Shared | 1.5h | Helpers to generate `webhook_id` (`msg_...`) & `signing_secret` (`whsec_...`) + unit tests |
| [ ] | T-06 | #7 | Shared | 1.5h | Add Npgsql & EF Core Design packages; create `PigeoxDbContext` & `EntityTypeConfiguration` (explicit `snake_case`, `text` for `payload_json`, `jsonb` for `event_types`, ciphertext secrets, auto-disable columns, `.HasConversion<string>()` for `DeliveryStatus`) |
| [ ] | T-07 | #7 | Shared | 0.5h | Add 2 separate Worker partial indexes (`ready`, `expired_lease`), partial unique `(tenant_id, idempotency_key)` & `UNIQUE (event_id, endpoint_id)` |
| [ ] | T-08 | #7 | Shared | 1h | Configure `ConnectionString` in Api/Worker `appsettings` & DI extension |
| [ ] | T-09 | #7 | Shared | 1h | Create EF Core initial migration and test applying it on PostgreSQL (`docker compose up -d`) |
| [ ] | T-10 | #7 | Shared | 3h | `Pigeox.Api` baseline: `ValidateOnStart()`, CORS, `X-Correlation-Id`, `ForwardedHeaders`, security headers, RFC 9457 `ProblemDetails`, `/health/live` & `/health/ready`, Static API Key middleware (fail-fast in Production unless opted out), decoupled DB migration (`efbundle`/CLI flag) |

---

## M2 — Core API & Outbox Ingestion (15 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-11 | #8 | Dev A | 1.5h | DTOs & validation for Create/Update Endpoint (`https` required in Production) |
| [ ] | T-12 | #8 | Dev A | 2h | CRUD Endpoint use cases (mask secret on GET, raw secret only on create/rotate/reveal, soft-delete via `DeletedAt`) |
| [ ] | T-13 | #8 | Dev A | 1h | `RotateSecret` use case (keep `PreviousSecret` + `SecretRotatedAt`; 24h dual-signing window via `appsettings`) |
| [ ] | T-14 | #8 | Dev A | 1.5h | Map Minimal API routes `/api/endpoints`, `/rotate-secret` & `/reveal-secret` (`403 Forbidden` if Static API Key auth disabled) |
| [ ] | T-15 | #8 | Dev A | 1h | `POST /api/endpoints/{id}/test` (`webhook.test`, bypasses `EventTypes` filter, allows `IsActive=false`, `404` if soft-deleted, `pg_notify` in transaction) |
| [ ] | T-16 | #8 | Dev A | 2h | Integration tests for CRUD Endpoints with `Testcontainers.PostgreSql` |
| [ ] | T-82 | #8 | Shared | 2h | Encrypt secrets at rest (AES-256-GCM `v1:nonce:ciphertext:tag` in `text`, `Pigeox:Encryption:Key`, `ValidateOnStart`); Worker decrypts when signing |
| [ ] | T-17 | #9 | Dev B | 1h | DTOs & validation for `POST /api/events` (256KB–1MB limit, `Idempotency-Key` header overrides body, `X-Correlation-Id`) |
| [ ] | T-18 | #9 | Dev B | 2.5h | Transactional Outbox ingest: save `WebhookEvent` + fan-out `WebhookDelivery` rows in 1 transaction + `pg_notify('pigeox_delivery_ready')` before `COMMIT` |
| [ ] | T-19 | #9 | Dev B | 1h | Idempotency handling (`INSERT ... ON CONFLICT DO NOTHING` on duplicate, return existing event `200 OK`, only `pg_notify` when `deliveriesQueued > 0`) |
| [ ] | T-20 | #9 | Dev B | 1h | Map Minimal API routes `GET/POST /api/events` & `GET /api/events/{id}` |
| [ ] | T-83 | #9 | Dev B | 2h | Shared cursor/keyset pagination (`limit`/`cursor`/`nextCursor`, UUIDv7) for `GET` endpoints/events/deliveries |
| [ ] | T-21 | #10 | Dev B | 1.5h | `GET /api/deliveries` query (filter by `status`, `endpointId`, `eventId` + pagination) |
| [ ] | T-22 | #10 | Dev B | 1h | `GET /api/deliveries/{id}` query with `DeliveryAttempt` list ordered by `attempt_number` |
| [ ] | T-23 | #10 | Dev B | 1h | `POST /api/deliveries/{id}/replay` (`Pending`, `next_attempt_at = now()`, `max_attempts = GREATEST(max_attempts, attempt_count + 8)`, `409` if `Processing` or soft-deleted endpoint, `pg_notify` in transaction) |

---

## M3 — Background Worker & Resilient Delivery (14 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-24 | #11 | Dev A | 1.5h | `IWebhookSigner` & `StandardWebhookSigner` (`Base64Decode` secret after `whsec_` + HMAC-SHA256) |
| [ ] | T-25 | #11 | Dev A | 1h | Dual-signing support during the 24h rotation window |
| [ ] | T-26 | #11 | Dev A | 1.5h | Unit tests verified against official Standard Webhooks test vectors |
| [ ] | T-27 | #11 | Dev A | 2.5h | `SsrfGuard` inside `SocketsHttpHandler.ConnectCallback` (blocks private/loopback/metadata/IPv4-mapped IPv6, DNS rebinding protection, `AllowedInternalCidrs`/`Hosts`, `PooledConnectionLifetime=2m`, `AllowAutoRedirect=false`) |
| [ ] | T-28 | #11 | Dev A | 1h | Unit tests for `SsrfGuard` (blocked ranges, redirect disabled, internal whitelist) |
| [ ] | T-29 | #12 | Dev B | 2h | Two-step batch claim: (1) dead-letter expired poison-pills, (2) `UNION ALL` across 2 partial indexes + `FOR UPDATE SKIP LOCKED` + lease via PostgreSQL `NOW()` |
| [ ] | T-30 | #12 | Dev B | 2h | `WebhookHttpSender` using `IHttpClientFactory` (timeout `15s`, signs & sends exact `PayloadJson` from DB without re-serializing) |
| [ ] | T-31 | #12 | Dev B | 2h | `BackgroundService` polling loop (`Parallel.ForEachAsync`, fenced update on `attempt_count`, graceful shutdown on `SIGTERM`, structured JSON logs & `System.Diagnostics.Metrics`) |
| [ ] | T-32 | #12 | Dev B | 1.5h | PostgreSQL `LISTEN/NOTIFY` wake-up (dedicated connection, auto-reconnect, fallback polling) |
| [ ] | T-84 | #12 | Dev B | 2h | Per-endpoint concurrency cap: per-endpoint `SemaphoreSlim` in Worker (do not mix `ROW_NUMBER()` with `FOR UPDATE SKIP LOCKED` in same SQL block) |
| [ ] | T-33 | #13 | Dev B | 1.5h | `RetryPolicy`: 8-element schedule `[0s, 10s, 1m, 10m, 1h, 6h, 12h, 24h]` + jitter ±10–20% (replay-safe `cycleIndex`), retry every non-`2xx`, `410 Gone` auto-disable after 3 consecutive |
| [ ] | T-34 | #13 | Dev B | 1.5h | Record `DeliveryAttempt` (`HttpCompletionOption.ResponseHeadersRead`, max 4–8KB UTF-8 safe stream read to prevent OOM) |
| [ ] | T-35 | #13 | Dev B | 1h | Unit tests for `RetryPolicy` (backoff, jitter, all non-2xx retry, consecutive `410`) & bounded response reader |
| [ ] | T-85 | #13 | Dev B | 2h | Auto-disable endpoint (`consecutive_failures`/`consecutive_gone`, `MaxFailureDays`) + re-sign with fresh `webhook-timestamp` on every attempt |

---

## M4 — React Dashboard & E2E (13 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-36 | #14 | Shared | 1h | Configure FE stack (React Router, Tailwind CSS, TanStack Query), `VITE_API_URL` & API client wrapper |
| [ ] | T-37 | #14 | Shared | 2h | Sidebar layout (`Endpoints`, `Events`, `Deliveries`) & routing |
| [ ] | T-38 | #14 | Shared | 1h | Basic API key settings/input page (when auth is enabled) |
| [ ] | T-39 | #15 | Dev A | 2h | Endpoints list page (URL, `event_types`, status, enable/disable toggle) |
| [ ] | T-40 | #15 | Dev A | 2h | Create & Edit Endpoint form/modal + URL validation |
| [ ] | T-41 | #15 | Dev A | 1.5h | Copy/rotate signing secret & Send Test Event button |
| [ ] | T-42 | #16 | Dev B | 2h | Events page (table, `event_type` filter, JSON payload viewer) |
| [ ] | T-43 | #16 | Dev B | 2h | Deliveries page (status badges, status/endpoint filters) |
| [ ] | T-44 | #16 | Dev B | 2.5h | Delivery detail drawer (request/response preview, per-attempt latency, Copy as cURL, Replay button) |
| [ ] | T-45 | #17 | Shared | 6h | E2E & resilience tests with `Testcontainers.PostgreSql` (HMAC verify, 2 concurrent workers, 10 MB body, timeout, crash recovery) |
| [ ] | T-46 | #17 | Shared | 2h | Multi-stage non-root `Dockerfile` (API, Worker, Frontend), `docker-compose.prod.yml` & CI gates (build, test, lint, vulnerability scan) |
| [ ] | T-47 | #17 | Shared | 1h | Update `README.md` with local run instructions, env vars & curl examples |
| [ ] | T-86 | #17 | Shared | 1.5h | E2E tests for at-least-once/dedup by `webhook-id` and retrying non-2xx (`401`/`404`) |

---

## M5 — Multi-Tenancy, Auth & Security (v2 | 5 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-48 | #13 | Dev A | 1.5h | Create `Tenant`/Application entity linked to existing `TenantId` |
| [ ] | T-49 | #13 | Dev A | 2h | EF Core global query filter on `TenantId` + migration (Worker uses `.IgnoreQueryFilters()` or dedicated `DbContext`) |
| [ ] | T-50 | #14 | Dev A | 2h | `ApiKey` entity (SHA-256 hash, `pgx_...` prefix, scopes, `revoked_at`) & CRUD endpoints |
| [ ] | T-51 | #14 | Dev A | 2h | Auth middleware reading `Bearer`/`X-Api-Key`, verifying hash & attaching `TenantId` |
| [ ] | T-52 | #15 | Dev A | 2h | Custom headers per `WebhookEndpoint` (encrypt secret headers; never log auth headers) |

## M6 — Scale, Resilience & Routing (v2 | 8 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-53 | #16 | Dev B | 2.5h | Token Bucket rate limiter per endpoint (in-memory or PostgreSQL state) |
| [ ] | T-54 | #16 | Dev B | 1h | Defer `next_attempt_at` when rate-limited (never drop events) |
| [ ] | T-55 | #17 | Dev B | 2h | Full circuit breaker state tracking & auto-disable threshold |
| [ ] | T-56 | #17 | Dev B | 1.5h | Warning badge & Re-enable button on Endpoints UI |
| [ ] | T-57 | #18 | Dev B | 2h | `POST /api/deliveries/replay-bulk` (filter by `endpointId`, `status=Failed`, date range) |
| [ ] | T-58 | #18 | Dev B | 1.5h | UI Replay All button for filtered `Failed` deliveries |
| [ ] | T-59 | #19 | Dev A | 2.5h | Simple payload filter rules (JSON key/value match) before fan-out |
| [ ] | T-60 | #19 | Dev A | 2.5h | Lightweight payload transformation template before signing & HTTP send |

## M7 — Observability, Analytics & Ops (v2 | 6 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-61 | #20 | Shared | 2h | OpenTelemetry OTLP exporter for `System.Diagnostics.Metrics` (`Api` & `Worker`) |
| [ ] | T-62 | #20 | Shared | 1.5h | OpenTelemetry distributed tracing context & OTLP log exporter |
| [ ] | T-63 | #21 | Dev B | 2h | `GET /api/analytics` (success rate, volume, P95 latency by hour/day) |
| [ ] | T-64 | #21 | Dev B | 2.5h | React Analytics Dashboard page with charts |
| [ ] | T-65 | #22 | Shared | 1.5h | Background retention job (two-step delete of finished deliveries/attempts & orphan events past TTL) |
| [ ] | T-66 | #22 | Shared | 2h | `Pigeox.Client` .NET helper library for receivers to verify `webhook-signature` |

## M8 — Pigeox CLI & Local Listener (v2 | 3 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-67 | #23 | Shared | 1.5h | Initialize `Pigeox.Cli` (`System.CommandLine`) + config storage for API key & server URL |
| [ ] | T-68 | #23 | Shared | 2h | `pigeox endpoints list/create` & `pigeox events trigger` commands |
| [ ] | T-69 | #23 | Shared | 6h | `pigeox listen --forward-to http://localhost:xxxx` (SSE/WS relay from Api) + status/latency log |

## M9 — Enterprise & Integrations (v3 | 12 tasks)

| Done | ID | Issue | Owner | Est | Task |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [ ] | T-70 | #24 | Dev B | 2.5h | `IncomingSource` entity & `POST /api/ingest/{sourceId}` (verify provider HMAC) |
| [ ] | T-71 | #24 | Dev B | 2.5h | Fan-out incoming events to internal endpoints + Incoming Sources UI |
| [ ] | T-72 | #25 | Dev B | 8h | `IEventDispatcher` abstraction & optional RabbitMQ adapter (via `appsettings`) |
| [ ] | T-73 | #26 | Dev A | 2.5h | `AlertChannel` (Slack/Discord webhook, SMTP) triggered on circuit breaker open (uses `SsrfGuard` client) |
| [ ] | T-74 | #27 | Dev A | 2.5h | IP Allowlist checks for API keys/endpoints & optional mTLS client cert |
| [ ] | T-75 | #27 | Dev A | 8h | OIDC authentication & RBAC (`Admin` / `Viewer`) for Dashboard API |
| [ ] | T-76 | #28 | Dev A | 2h | `EventTypeCatalog` entity & `/api/event-types` CRUD API (description, group, JSON Schema) |
| [ ] | T-77 | #28 | Dev A | 1.5h | Validate ingested payload against catalog JSON Schema (optional strict mode) |
| [ ] | T-78 | #29 | Dev B | 2.5h | Channels + optional Strict FIFO ordering (`(endpoint_id, created_at)` index) |
| [ ] | T-79 | #30 | Dev B | 2.5h | Optional Redis/Valkey cache layer for endpoint config & rate limit state (in-memory fallback) |
| [ ] | T-80 | #30 | Dev B | 2h | DoH / multi-resolver fallback & event-driven DNS cache eviction in `WebhookHttpSender` |
| [ ] | T-81 | #31 | Dev A | 1.5h | `POST /api/events/{id}/expunge-content` (clear payload, set `is_expunged`, block Replay with `409`) |
