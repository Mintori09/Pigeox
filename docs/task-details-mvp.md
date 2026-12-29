# Pigeox — MVP Task Descriptions (M1–M4)

Detailed descriptions for all **52 MVP tasks** across GitHub Issues `#6`–`#17`. Keep the checklist table in [tasks.md](./tasks.md) for quick tracking; use this document for implementation scope, constraints, and done criteria.

---

## M1 — Foundation & Persistence

### Issue #6 — Domain entities & enums for Webhook Delivery

- **T-01 — `DeliveryStatus` enum (`Shared`, `0.5h`)**
  - Add `DeliveryStatus` in `Pigeox.Domain` with values: `Pending`, `Processing`, `Succeeded`, `Retrying`, `Failed`.
  - Stored as strings in PostgreSQL (`.HasConversion<string>()`) to match partial index predicates.
- **T-02 — `WebhookEndpoint` entity (`Shared`, `1h`)**
  - Fields: `Id` (UUIDv7), `TenantId`, `Url`, `Description`, `EventTypes`, `Secret` (`text`, encrypted ciphertext), `PreviousSecret` (`text?`, encrypted ciphertext), `SecretRotatedAt`, `ConsecutiveFailures`, `ConsecutiveGone`, `FirstFailureAt` (nullable `timestamptz`, reset to `NULL` on `Succeeded`, used with `MaxFailureDays`), `IsActive`, `DeletedAt`, `CreatedAt`, `UpdatedAt`.
  - Soft-delete via `DeletedAt` so historical deliveries keep valid foreign keys and in-flight workers do not race with deletes.
- **T-03 — `WebhookEvent` entity (`Shared`, `0.5h`)**
  - Fields: `Id`, `TenantId`, `WebhookId`, `EventType`, `PayloadJson`, `IdempotencyKey`, `CreatedAt`.
  - Keep `PayloadJson` as raw JSON text so HMAC signatures are computed over exact client bytes without re-serialization.
- **T-04 — `WebhookDelivery` & `DeliveryAttempt` entities (`Shared`, `1.5h`)**
  - `WebhookDelivery` tracks `Status`, `AttemptCount`, `MaxAttempts`, `NextAttemptAt`, `LockedUntil` lease, and state transition methods (`MarkProcessing`, `MarkSucceeded`, `ScheduleRetry`, `MarkFailed`, `ResetForReplay`).
  - `DeliveryAttempt` records `AttemptNumber`, `RequestHeaders` (`jsonb`, bounded size, signed headers only: `webhook-id`, `webhook-timestamp`, `webhook-signature` — never raw secrets), `HttpStatusCode`, `ResponseBodyPreview`, `LatencyMs`, `ErrorMessage`, `AttemptedAt`, and omits `TenantId`.
- **T-05 — ID & secret generators + unit tests (`Shared`, `1.5h`)**
  - Generate all entity IDs with `Guid.CreateVersion7()` (required for chronological keyset pagination in `T-83`).
  - Generate `webhook_id` with `msg_` prefix and cryptographically random `signing_secret` with `whsec_` prefix (base64-encoded bytes).
  - Unit tests cover uniqueness, prefix format, decodeability, UUIDv7 ordering, and valid/invalid state transitions.

### Issue #7 — EF Core DbContext, PostgreSQL mappings & initial migration

- **T-06 — `PigeoxDbContext` & entity configurations (`Shared`, `1.5h`)**
  - Add Npgsql and EF Core Design packages; create `PigeoxDbContext` and explicit `EntityTypeConfiguration` classes in `Pigeox.Infrastructure/Persistence`.
  - Map `snake_case` columns, `payload_json` as `text`, `event_types` as `jsonb`, encrypted secret columns, auto-disable counters, and `.HasConversion<string>()` for `DeliveryStatus`.
- **T-07 — Worker & uniqueness indexes (`Shared`, `0.5h`)**
  - Add `idx_webhook_deliveries_ready` (`next_attempt_at WHERE status IN ('Pending', 'Retrying')`) and `idx_webhook_deliveries_expired_lease` (`locked_until WHERE status = 'Processing'`).
  - Add partial unique index `(tenant_id, idempotency_key) WHERE idempotency_key IS NOT NULL`, `UNIQUE (event_id, endpoint_id)`, GIN index on `event_types` (`jsonb`) if fan-out uses `@>`, and composite indexes `(tenant_id, endpoint_id, id DESC)` and `(tenant_id, status, id DESC)` for delivery log queries.
- **T-08 — ConnectionString & DI registration (`Shared`, `1h`)**
  - Configure `ConnectionString` in `Pigeox.Api` and `Pigeox.Worker` `appsettings`, bound via options and registered through a shared DI extension.
- **T-09 — Initial EF Core migration (`Shared`, `1h`)**
  - Generate initial migration and verify applying it cleanly against PostgreSQL started via `docker compose up -d`.
- **T-10 — `Pigeox.Api` baseline setup (`Shared`, `3h`)**
  - Add `ValidateOnStart()` for all options, CORS for the React dashboard, `X-Correlation-Id` echo/generation, `ForwardedHeaders`, security headers, RFC 9457 `ProblemDetails` (`application/problem+json`, no stack traces in Production).
  - Expose unauthenticated health endpoints:
    - `GET /health/live` → `200 OK` (`{ "status": "Healthy" }`, no DB query).
    - `GET /health/ready` → `200 OK` / `503 Service Unavailable` (checks PostgreSQL connectivity).
  - Add optional static API key middleware (`X-Api-Key`, fail-fast in Production unless `Pigeox:Auth:AllowAnonymous = true`), resolve a fixed `DefaultTenantId` for MVP (including anonymous mode), and decouple DB migration from replica startup (`efbundle` or CLI flag).

---

## M2 — Core API & Outbox Ingestion

### Issue #8 — Webhook Endpoints Management API (CRUD + Rotate Secret)

**APIs:** `POST /api/endpoints` (`201`) · `GET /api/endpoints` (`200`) · `GET /api/endpoints/{id}` (`200`) · `PUT /api/endpoints/{id}` (`200`) · `DELETE /api/endpoints/{id}` (`204`) · `POST /api/endpoints/{id}/rotate-secret` (`200`) · `POST /api/endpoints/{id}/reveal-secret` (`200`, auth required) · `POST /api/endpoints/{id}/test` (`202`)

- **T-11 — Create/Update Endpoint DTOs & validation (`Dev A`, `1.5h`)**
  - Request body for `POST`/`PUT`: `{ url, description?, eventTypes, isActive }`.
  - Validate `url` (`<= 2048` chars, `https://` required in Production; `http://` or `https://` in Development), `description` (`<= 500` chars), and `eventTypes` matching `^[a-z0-9._-]+$` (`[]` means **no events subscribed**, not wildcard).
- **T-12 — CRUD Endpoint use cases (`Dev A`, `2h`)**
  - `POST /api/endpoints` → `201 Created` (with `Location: /api/endpoints/{id}`, returns `signingSecret` `whsec_...` **once**).
  - `GET /api/endpoints` (filters: `isActive`, `eventType`, plus `limit`/`cursor`) & `GET /api/endpoints/{id}` → `200 OK` / `404` (omit `signingSecret`).
  - `PUT /api/endpoints/{id}` → `200 OK` / `400` / `404` (omit `signingSecret`).
  - `DELETE /api/endpoints/{id}` → `204 No Content` / `404` (soft-delete via `deleted_at = NOW()` to preserve `webhook_deliveries` history).
- **T-13 — `RotateSecret` use case (`Dev A`, `1h`)**
  - Move current `Secret` to `PreviousSecret`, set `SecretRotatedAt`, generate a new `Secret` with a configurable `24h` dual-signing window (`appsettings`).
  - Note: rotating twice within 24h overwrites `PreviousSecret` immediately (accepted for MVP; warn in UI at `T-41`).
  - Response `200 OK`: `{ id, signingSecret, secretRotatedAt, previousSecretExpiresAt }` (`404` if not found).
- **T-14 — Minimal API routes for `/api/endpoints` (`Dev A`, `1.5h`)**
  - Map: `POST /api/endpoints`, `GET /api/endpoints`, `GET /api/endpoints/{id}`, `PUT /api/endpoints/{id}`, `DELETE /api/endpoints/{id}`, `POST /api/endpoints/{id}/rotate-secret`, and `POST /api/endpoints/{id}/reveal-secret`.
  - `POST /api/endpoints/{id}/reveal-secret` returns `{ id, signingSecret }` (`200 OK`), or **`403 Forbidden`** when Static API Key auth is disabled (`401`/`404` otherwise).
- **T-15 — `POST /api/endpoints/{id}/test` (`Dev A`, `1h`)**
  - Queues a sample `webhook.test` event bypassing `eventTypes` filter and allowing `isActive = false`.
  - Response `202 Accepted`: `{ eventId, webhookId, deliveryId, eventType: "webhook.test", status: "Pending" }`; `404` if missing or soft-deleted; calls `pg_notify('pigeox_delivery_ready', '')` in the same transaction.
- **T-16 — Endpoints integration tests (`Dev A`, `2h`)**
  - Cover all `/api/endpoints` routes, validation (`400`), soft-delete (`204`/`404`), secret rotation/reveal (`403` when auth disabled), and test event queueing (`202`) using `Testcontainers.PostgreSql`.
- **T-82 — Encrypt secrets at rest (`Shared`, `2h`)**
  - Use **AES-256-GCM** (32-byte base64 key from `Pigeox:Encryption:Key`, `ValidateOnStart`), storing ciphertext in `text` columns formatted as `v1:{nonce}:{ciphertext}:{tag}` so API and Worker share a fixed env key without `IDataProtector` XML key rings.
  - Worker decrypts secrets in memory only when signing outbound deliveries.

### Issue #9 — Event Ingestion API with Transactional Outbox Pattern

**APIs:** `POST /api/events` (`202` new / `200` duplicate) · `GET /api/events` (`200`) · `GET /api/events/{id}` (`200`)

- **T-17 — `POST /api/events` DTOs & validation (`Dev B`, `1h`)**
  - Request body: `{ eventType, payload, idempotencyKey? }`; require `Content-Type: application/json` (`415` otherwise).
  - Validate `eventType` (`<= 128` chars, `^[a-z0-9._-]+$`), `payload` as raw JSON text via `JsonElement.GetRawText()` (never round-trip through `Dictionary`/`object`), enforce `RequestSizeLimit` (`256 KB`–`1 MB`, `413 Payload Too Large`) and `JsonDocumentOptions { MaxDepth = 32 }`.
  - `Idempotency-Key` header (`<= 128` chars) takes precedence over body `idempotencyKey`; echo/generate `X-Correlation-Id`.
- **T-18 — Transactional Outbox ingest (`Dev B`, `2.5h`)**
  - Persist `WebhookEvent` and fan out `WebhookDelivery` (`Pending`) rows for all active endpoints matching `eventType` in a single DB transaction.
  - Call `pg_notify('pigeox_delivery_ready', '')` before `COMMIT` only when `deliveriesQueued > 0`.
  - Response `202 Accepted`: `{ id, webhookId, eventType, idempotencyKey, deliveriesQueued, isDuplicate: false, createdAt }`.
- **T-19 — Idempotency handling (`Dev B`, `1h`)**
  - Use `INSERT ... ON CONFLICT (tenant_id, idempotency_key) WHERE idempotency_key IS NOT NULL DO NOTHING` (or roll back cleanly before querying the existing event — never `SELECT` inside an aborted PG transaction after `23505`).
  - Return the existing event with **`200 OK`** and `"isDuplicate": true`; do not emit `pg_notify` for duplicate events.
- **T-20 — Minimal API routes for `/api/events` (`Dev B`, `1h`)**
  - `POST /api/events` → `202 Accepted` / `200 OK` / `400` / `401` / `413` / `415`.
  - `GET /api/events` (filters: `eventType`, `from`, `to`, `limit`, `cursor`) → `200 OK` (omits full `payload`).
  - `GET /api/events/{id}` → `200 OK` (includes original `payload` + `deliveries[]` summary) / `404`.
- **T-83 — Shared cursor/keyset pagination (`Dev B`, `2h`)**
  - Implement reusable pagination envelope `{ items, nextCursor, hasMore }` with query params `limit` (default `20`, `1–100`) and `cursor` (opaque UUIDv7 ID, newest first).
  - Return `400` on invalid cursor format; used by `GET /api/endpoints`, `GET /api/events`, and `GET /api/deliveries`.

### Issue #10 — Delivery Logs & Manual Replay API

**APIs:** `GET /api/deliveries` (`200`) · `GET /api/deliveries/{id}` (`200`) · `POST /api/deliveries/{id}/replay` (`202` / `409`)

- **T-21 — `GET /api/deliveries` query (`Dev B`, `1.5h`)**
  - Filter by `status` (`Pending|Processing|Succeeded|Retrying|Failed`), `endpointId` (`uuid?`), and `eventId` (`uuid?`) with shared cursor pagination.
  - Use `.IgnoreQueryFilters()` when joining endpoints so URLs of soft-deleted endpoints remain visible.
- **T-22 — `GET /api/deliveries/{id}` query (`Dev B`, `1h`)**
  - Response `200 OK` (`404` if missing): delivery metadata, original `payload`, `endpointUrl`, `lastError`, and `attempts[]` ordered by `attemptNumber` (`requestHeaders`, `httpStatusCode`, `responseBodyPreview`, `latencyMs`, `errorMessage`, `attemptedAt`).
- **T-23 — `POST /api/deliveries/{id}/replay` (`Dev B`, `1h`)**
  - Reset delivery to `Pending` with `next_attempt_at = NOW()`, keep `attempt_count` monotonically increasing, set `max_attempts = GREATEST(max_attempts, attempt_count + 8)`, and emit `pg_notify('pigeox_delivery_ready', '')` inside the transaction.
  - Response `202 Accepted`: `{ id, status: "Pending", attemptCount, maxAttempts, nextAttemptAt }`; **`409 Conflict`** if currently `Processing` (or if the target endpoint is soft-deleted), `404` if missing.

---

## M3 — Background Worker & Resilient Delivery

### Issue #11 — Standard Webhooks HMAC-SHA256 Signer & SSRF Guard

- **T-24 — `IWebhookSigner` & `StandardWebhookSigner` (`Dev A`, `1.5h`)**
  - Base64-decode secret after `whsec_` prefix and compute HMAC-SHA256 over `"{webhook-id}.{webhook-timestamp}.{rawBody}"`.
  - Format header as `v1,{base64}` and attach `webhook-id`, `webhook-timestamp`, and `webhook-signature`.
- **T-25 — Dual-signing during rotation window (`Dev A`, `1h`)**
  - Emit signatures for both current and previous secrets while `SecretRotatedAt` is within the configured rotation window.
- **T-26 — Signer unit tests (`Dev A`, `1.5h`)**
  - Verify output against official Standard Webhooks test vectors and dual-signing expiration behavior.
- **T-27 — `SsrfGuard` in `SocketsHttpHandler.ConnectCallback` (`Dev A`, `2.5h`)**
  - Resolve DNS with `Dns.GetHostAddressesAsync`, validate **all** returned IPv4/IPv6 addresses (call `ip.MapToIPv4()` for IPv4-mapped IPv6 before CIDR checks), and connect directly to the validated `IPAddress` (prevents DNS rebinding).
  - Block private, loopback, link-local, metadata, `0.0.0.0/8`, `100.64.0.0/10`, `169.254.0.0/16`, `::`, and IPv4-mapped IPv6; support `AllowedInternalCidrs`/`AllowedInternalHosts`, `PooledConnectionLifetime = 2m`, and `AllowAutoRedirect = false`.
- **T-28 — `SsrfGuard` unit tests (`Dev A`, `1h`)**
  - Verify blocked ranges, redirect disabling, and internal whitelist overrides.

### Issue #12 — Outbox Polling Worker with `FOR UPDATE SKIP LOCKED`

- **T-29 — Two-step batch claim (`Dev B`, `2h`)**
  - Step 1: dead-letter expired leases where `attempt_count >= max_attempts`.
  - Step 2: claim batch using `UNION ALL` across the two partial indexes + `FOR UPDATE SKIP LOCKED` with predicate re-check and `locked_until` computed from PostgreSQL `NOW()`.
- **T-30 — `WebhookHttpSender` (`Dev B`, `2h`)**
  - Send HTTP POST via `IHttpClientFactory` with `15s` timeout.
  - Sign and transmit exact `PayloadJson` from PostgreSQL without re-serializing.
- **T-31 — `BackgroundService` polling loop (`Dev B`, `2h`)**
  - Dispatch claimed batch via `Parallel.ForEachAsync`, set `locked_until` lease to `45s–60s` (well above the `15s` HTTP timeout), fence updates on `attempt_count = @claimed_attempt_count`, and drain in-flight deliveries on `SIGTERM`.
  - Emit structured JSON logs (secrets redacted) and `System.Diagnostics.Metrics` counters/histograms.
- **T-32 — PostgreSQL `LISTEN/NOTIFY` wake-up (`Dev B`, `1.5h`)**
  - Maintain a dedicated connection listening on `pigeox_delivery_ready` with `Keepalive`, backoff reconnect loop, fallback polling, and notification coalescing (`Channel`/`SemaphoreSlim(0, 1)`).
- **T-84 — Per-endpoint concurrency cap (`Dev B`, `2h`)**
  - Do **not** combine `FOR UPDATE SKIP LOCKED` and `ROW_NUMBER()` in the same SQL query block (PostgreSQL syntax error).
  - For MVP, enforce per-endpoint concurrency per worker instance with `SemaphoreSlim` (or use a separate safe CTE/in-flight `status = 'Processing'` count if cross-worker capping is required later).

### Issue #13 — Retry Policy, Exponential Backoff + Jitter & Bounded Response Log

- **T-33 — `RetryPolicy` (`Dev B`, `1.5h`)**
  - 8-step backoff schedule `[0s, 10s, 1m, 10m, 1h, 6h, 12h, 24h]` with ±10–20% jitter and replay-safe `cycleIndex`.
  - Retry every non-`2xx` outcome; track consecutive `410 Gone` responses to auto-disable after 3 by default.
- **T-34 — Bounded `DeliveryAttempt` recorder (`Dev B`, `1.5h`)**
  - Use `HttpCompletionOption.ResponseHeadersRead` and read at most 4–8 KB safely on UTF-8 boundaries to prevent OOM on large responses.
- **T-35 — `RetryPolicy` & response reader unit tests (`Dev B`, `1h`)**
  - Cover backoff progression, jitter bounds, non-`2xx` retry classification, consecutive `410` handling, and UTF-8 boundary truncation.
- **T-85 — Endpoint auto-disable & fresh re-signing (`Dev B`, `2h`)**
  - Update `consecutive_failures` / `consecutive_gone` / `first_failure_at` / `is_active` via **atomic SQL update** (never EF Core read-modify-write) to avoid lost updates across concurrent deliveries; reset counters on `Succeeded`.
  - Auto-disable endpoints after configurable thresholds or `MaxFailureDays`, and re-sign every retry attempt with a fresh `webhook-timestamp`.

---

## M4 — React Dashboard & E2E

### Issue #14 — React Dashboard Shell, API Client & Basic Auth

- **T-36 — Frontend stack & API client (`Shared`, `1h`)**
  - Configure React Router, Tailwind CSS, TanStack Query, `VITE_API_URL`, and a typed API client wrapper.
- **T-37 — Sidebar layout & routing (`Shared`, `2h`)**
  - Build navigation sidebar with routes for `Endpoints`, `Events`, and `Deliveries`.
- **T-38 — API key settings page (`Shared`, `1h`)**
  - Add connection status indicator and API key entry when backend auth is enabled; prefer `sessionStorage` or in-memory state over `localStorage`, and never use `dangerouslySetInnerHTML` for JSON/response previews.

### Issue #15 — Endpoints Management UI

- **T-39 — Endpoints list page (`Dev A`, `2h`)**
  - Display URL, `event_types`, active status, and enable/disable toggle.
- **T-40 — Create & Edit Endpoint modal (`Dev A`, `2h`)**
  - Form with client-side URL validation, description, and `event_types` selector.
- **T-41 — Secret actions & Send Test Event (`Dev A`, `1.5h`)**
  - Provide copy/rotate signing secret actions (hide/disable Reveal with tooltip when auth is disabled; warn that rotating twice within 24h overwrites `PreviousSecret`) and a **Send Test Event** button calling `/api/endpoints/{id}/test`.

### Issue #16 — Events, Delivery Logs & Replay UI

- **T-42 — Events page (`Dev B`, `2h`)**
  - Table with `event_type` filter and expandable JSON payload viewer.
- **T-43 — Deliveries page (`Dev B`, `2h`)**
  - Status badges (`Pending`, `Processing`, `Succeeded`, `Retrying`, `Failed`) with status and endpoint filters.
- **T-44 — Delivery detail drawer (`Dev B`, `2.5h`)**
  - Show request/response preview, per-attempt latency, shell-escaped **Copy as cURL** button (note that old `webhook-timestamp` values may be rejected by receiver replay windows), and **Replay** action.

### Issue #17 — E2E Tests, Production Packaging & Documentation

- **T-45 — E2E & resilience tests (`Shared`, `6h`)**
  - With `Testcontainers.PostgreSql` and injected `TimeProvider` (avoid flaky `Task.Delay`), verify end-to-end HMAC delivery, 2 concurrent workers with zero duplicate sends, 10 MB receiver response without OOM, receiver timeout without stuck leases, and worker crash recovery.
- **T-46 — Production Dockerfiles & CI gates (`Shared`, `2h`)**
  - Multi-stage non-root `Dockerfile` for API, Worker, and Frontend, `docker-compose.prod.yml`, and CI checks (build, test, lint, vulnerability scan).
- **T-47 — Update `README.md` (`Shared`, `1h`)**
  - Document local setup, environment variables, and example `curl` commands.
- **T-86 — At-least-once & non-2xx retry E2E tests (`Shared`, `1.5h`)**
  - Verify consumer deduplication using `webhook-id` and retry behavior for non-`2xx` responses (`401`, `404`).
