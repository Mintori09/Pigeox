# Pigeox — Database Design (PostgreSQL 19)

Database design for **Pigeox** (MVP M1–M4, extensible for M5–M9), aligned with [pigeox-implementation-plan.xlsx](./pigeox-implementation-plan.xlsx) and [architecture-references.md](./architecture-references.md).

---

## 1. Design Conventions

- **DBMS**: PostgreSQL 19 (`postgres:19-alpine`).
- **Naming**: `snake_case` for tables, columns, indexes, and constraints.
- **Primary Key**: `uuid` generated with `Guid.CreateVersion7()` (.NET 10) — monotonically time-ordered, reducing B-Tree index fragmentation compared to UUIDv4. Configured with `.ValueGeneratedNever()` in EF Core.
- **Timestamps**: Always `timestamptz` (UTC). Lease expirations are computed directly with PostgreSQL `NOW()` to avoid clock skew across Worker replicas.
- **Enum (`DeliveryStatus`)**: Stored as `varchar(32)` via EF Core `.HasConversion<string>()` + `CHECK` constraint to match partial index predicates directly and keep debugging easy.
- **Multi-tenancy ready**: Includes a `tenant_id` column (`uuid`, defaulting to `Guid.Empty` in MVP) on core tables so M5 can introduce `tenants` and Global Query Filters without breaking the schema.
- **Soft-delete**: `webhook_endpoints` uses `deleted_at` instead of hard deletes to preserve FK integrity for `webhook_deliveries` history and avoid races with in-flight deliveries.

---

## 2. ERD (MVP — 4 Core Tables)

```mermaid
erDiagram
    webhook_endpoints ||--o{ webhook_deliveries : "receives"
    webhook_events ||--o{ webhook_deliveries : "fans_out_to"
    webhook_deliveries ||--o{ delivery_attempts : "logs"

    webhook_endpoints {
        uuid id PK
        uuid tenant_id
        varchar url
        varchar description
        jsonb event_types
        varchar secret_encrypted
        varchar previous_secret_encrypted
        int consecutive_failures
        int consecutive_gone
        timestamptz disabled_at
        varchar disabled_reason
        timestamptz secret_rotated_at
        boolean is_active
        timestamptz deleted_at
        timestamptz created_at
        timestamptz updated_at
    }

    webhook_events {
        uuid id PK
        uuid tenant_id
        varchar webhook_id UK
        varchar event_type
        text payload_json
        varchar idempotency_key
        timestamptz created_at
    }

    webhook_deliveries {
        uuid id PK
        uuid tenant_id
        uuid event_id FK
        uuid endpoint_id FK
        varchar status
        int attempt_count
        int max_attempts
        timestamptz next_attempt_at
        timestamptz locked_until
        text last_error
        timestamptz created_at
        timestamptz updated_at
        timestamptz completed_at
    }

    delivery_attempts {
        uuid id PK
        uuid delivery_id FK
        int attempt_number
        jsonb request_headers
        int http_status_code
        text response_body_preview
        int latency_ms
        text error_message
        timestamptz attempted_at
    }
```

---

## 3. Detailed DDL (PostgreSQL 19)

### 3.1. `webhook_endpoints`
Stores webhook destination configs, subscribed `event_types`, and signing keys `whsec_...` (supporting 24h dual-signing during rotation).

```sql
CREATE TABLE webhook_endpoints (
    id                 uuid PRIMARY KEY,
    tenant_id          uuid NOT NULL,
    url                varchar(2048) NOT NULL,
    description        varchar(500),
    event_types        jsonb NOT NULL DEFAULT '[]'::jsonb,
    secret             text NOT NULL,          -- AES-256-GCM ciphertext (v1:nonce:ciphertext:tag), NOT plaintext
    previous_secret    varchar(512),
    consecutive_failures integer NOT NULL DEFAULT 0,  -- reset to 0 on 2xx
    consecutive_gone     integer NOT NULL DEFAULT 0,  -- consecutive 410 count (default threshold 3)
    disabled_at        timestamptz,
    disabled_reason    varchar(64),  -- 'gone_410' | 'consecutive_failures' | 'manual'
    secret_rotated_at  timestamptz,
    is_active          boolean NOT NULL DEFAULT true,
    deleted_at         timestamptz,
    created_at         timestamptz NOT NULL DEFAULT NOW(),
    updated_at         timestamptz NOT NULL DEFAULT NOW()
);

-- Fast lookup for active endpoints per tenant during fan-out
CREATE INDEX idx_webhook_endpoints_active
    ON webhook_endpoints (tenant_id)
    WHERE is_active = true AND deleted_at IS NULL;

-- jsonb_path_ops is smaller and 2-3x faster for containment (@>) queries
CREATE INDEX idx_webhook_endpoints_event_types_gin
    ON webhook_endpoints USING GIN (event_types jsonb_path_ops);
```

### 3.2. `webhook_events`
Stores source events ingested via `POST /api/events`.

> **Note on `payload_json` (`text`)**: Stores the exact raw JSON bytes sent by the client (the API only validates valid JSON with depth ≤ 32, without normalizing). Unlike `jsonb` (which reorders keys and strips whitespace/duplicates), receivers get the exact body produced upstream, simplifying debugging and auditing. The Worker signs HMAC and sends the HTTP body directly from this string (never re-serializing). If M6 needs content-based filtering (#19), add a separate `payload_jsonb` column. In M9 (`is_expunged`), expunge overwrites it with `'{}'` (or alters it nullable).

```sql
CREATE TABLE webhook_events (
    id               uuid PRIMARY KEY,
    tenant_id        uuid NOT NULL,
    webhook_id       varchar(64) NOT NULL,
    event_type       varchar(128) NOT NULL,
    payload_json     text NOT NULL,
    idempotency_key  varchar(128),
    created_at       timestamptz NOT NULL DEFAULT NOW(),

    CONSTRAINT ux_webhook_events_webhook_id UNIQUE (webhook_id)
);

-- Prevents duplicate ingest when two requests with the same idempotency_key arrive concurrently (use INSERT ... ON CONFLICT DO NOTHING)
CREATE UNIQUE INDEX ux_webhook_events_tenant_idempotency
    ON webhook_events (tenant_id, idempotency_key)
    WHERE idempotency_key IS NOT NULL;

-- Supports Events page (filter by event_type + newest first)
CREATE INDEX idx_webhook_events_tenant_type_created
    ON webhook_events (tenant_id, event_type, created_at DESC);
```

### 3.3. `webhook_deliveries` (Transactional Outbox)
Each `(event, endpoint)` pair gets an independent delivery row with status, retry schedule, and `locked_until` lease.

```sql
CREATE TABLE webhook_deliveries (
    id               uuid PRIMARY KEY,
    tenant_id        uuid NOT NULL,
    event_id         uuid NOT NULL REFERENCES webhook_events(id) ON DELETE RESTRICT,
    endpoint_id      uuid NOT NULL REFERENCES webhook_endpoints(id) ON DELETE RESTRICT,
    status           varchar(32) NOT NULL DEFAULT 'Pending',
    attempt_count    integer NOT NULL DEFAULT 0,
    max_attempts     integer NOT NULL DEFAULT 8,
    next_attempt_at  timestamptz NOT NULL DEFAULT NOW(),
    locked_until     timestamptz,
    last_error       text,
    created_at       timestamptz NOT NULL DEFAULT NOW(),
    updated_at       timestamptz NOT NULL DEFAULT NOW(),
    completed_at     timestamptz,

    CONSTRAINT ux_webhook_deliveries_event_endpoint UNIQUE (event_id, endpoint_id),
    CONSTRAINT ck_webhook_deliveries_status
        CHECK (status IN ('Pending', 'Processing', 'Succeeded', 'Retrying', 'Failed')),
    CONSTRAINT ck_webhook_deliveries_attempts
        CHECK (attempt_count >= 0 AND max_attempts > 0 AND attempt_count <= max_attempts)
);

-- Two separate partial indexes for the Worker (avoids OR queries that defeat B-Tree range scans)
CREATE INDEX idx_webhook_deliveries_ready
    ON webhook_deliveries (next_attempt_at ASC)
    WHERE status IN ('Pending', 'Retrying');

CREATE INDEX idx_webhook_deliveries_expired_lease
    ON webhook_deliveries (locked_until ASC)
    WHERE status = 'Processing';

-- Supports Retention job (M7) deleting completed deliveries past TTL
CREATE INDEX idx_webhook_deliveries_retention
    ON webhook_deliveries (completed_at)
    WHERE status IN ('Succeeded', 'Failed');

-- Supports Dashboard filtering by tenant (with or without status filter) / endpoint / event
CREATE INDEX idx_webhook_deliveries_tenant_created
    ON webhook_deliveries (tenant_id, created_at DESC);

CREATE INDEX idx_webhook_deliveries_tenant_status_created
    ON webhook_deliveries (tenant_id, status, created_at DESC);

CREATE INDEX idx_webhook_deliveries_endpoint_created
    ON webhook_deliveries (endpoint_id, created_at DESC);

CREATE INDEX idx_webhook_deliveries_event
    ON webhook_deliveries (event_id);
```

### 3.4. `delivery_attempts`
Stores detailed history for every HTTP attempt of a delivery.

```sql
CREATE TABLE delivery_attempts (
    id                     uuid PRIMARY KEY,
    delivery_id            uuid NOT NULL REFERENCES webhook_deliveries(id) ON DELETE CASCADE,
    attempt_number         integer NOT NULL,
    request_headers        jsonb,
    http_status_code       integer,
    response_body_preview  text,
    latency_ms             integer NOT NULL DEFAULT 0,
    error_message          text,
    attempted_at           timestamptz NOT NULL DEFAULT NOW(),

    CONSTRAINT ux_delivery_attempts_delivery_number UNIQUE (delivery_id, attempt_number),
    CONSTRAINT ck_delivery_attempts_number CHECK (attempt_number > 0)
);
```

---

## 4. Core Queries (Worker & API)

### 4.1. Dead-Letter Expired Poison-Pills & Claim Batch (`T-29`)
Before claiming, transition expired leases that have already hit `attempt_count >= max_attempts` straight to `Failed` (stops infinite poison-pill loops):

```sql
-- Step 1: Dead-letter deliveries with expired leases that reached max_attempts
UPDATE webhook_deliveries
SET status       = 'Failed',
    locked_until = NULL,
    completed_at = NOW(),
    last_error   = COALESCE(last_error, 'Max attempts exhausted after worker lease expiry'),
    updated_at   = NOW()
WHERE status = 'Processing'
  AND locked_until < NOW()
  AND attempt_count >= max_attempts;
```

Then claim a batch from the two separate partial indexes (using `UNION ALL` to leverage `idx_webhook_deliveries_ready` and `idx_webhook_deliveries_expired_lease`), computing the lease directly in PostgreSQL:

```sql
-- Step 2: Multi-worker safe batch claim
WITH candidates AS (
    (
        SELECT id, next_attempt_at
        FROM webhook_deliveries
        WHERE status IN ('Pending', 'Retrying')
          AND next_attempt_at <= NOW()
          AND attempt_count < max_attempts
        ORDER BY next_attempt_at ASC
        LIMIT @batch_size
    )
    UNION ALL
    (
        SELECT id, next_attempt_at
        FROM webhook_deliveries
        WHERE status = 'Processing'
          AND locked_until < NOW()
          AND attempt_count < max_attempts
        ORDER BY locked_until ASC
        LIMIT @batch_size
    )
),
claimed AS (
    SELECT d.id
    FROM webhook_deliveries d
    JOIN candidates c ON c.id = d.id
    WHERE (
        (d.status IN ('Pending', 'Retrying') AND d.next_attempt_at <= NOW())
        OR (d.status = 'Processing' AND d.locked_until < NOW())
    )
      AND d.attempt_count < d.max_attempts
    ORDER BY c.next_attempt_at ASC
    LIMIT @batch_size
    FOR UPDATE OF d SKIP LOCKED
)
UPDATE webhook_deliveries d
SET status        = 'Processing',
    locked_until  = NOW() + make_interval(secs => @lease_seconds),
    attempt_count = d.attempt_count + 1,
    updated_at    = NOW()
FROM claimed
WHERE d.id = claimed.id
RETURNING d.*;
```

> **Note on soft-deleted (`deleted_at IS NOT NULL`) or inactive (`is_active = false`) endpoints**: When the Worker loads the endpoint to send, **only** mark the delivery `Failed` immediately if `deleted_at IS NOT NULL` (`last_error = 'Endpoint deleted'`), without retrying. The `is_active = true` filter applies only during `POST /api/events` fan-out (it does not block `POST /api/endpoints/{id}/test` or Manual Replay).

> **Per-endpoint concurrency limit (MVP)**: do **not** combine `ROW_NUMBER()` with `FOR UPDATE SKIP LOCKED` in the same SQL query block (PostgreSQL syntax error). For MVP, enforce per-endpoint concurrency per worker instance using a `SemaphoreSlim` (or use a separate safe CTE/in-flight `status = 'Processing'` count if cross-worker capping is needed later).

> **Endpoint auto-disable**: after each attempt, update `consecutive_failures` (reset on `2xx`) and `consecutive_gone` (increment on `410`). Disable the endpoint (`is_active = false`, `disabled_at`, `disabled_reason`) when `consecutive_gone >= 3` or consecutive failures exceed `Pigeox:AutoDisable:MaxFailureDays` (default 5 days) — a minimal version of Circuit Breaker #17.

### 4.2. Fencing Update When Persisting Results (`T-29`, `T-31`)
Fence on **`attempt_count = @claimed_attempt_count`** (monotonically incremented on every claim/reclaim — completely immune to the `100ns` vs `1µs` precision mismatch between `.NET DateTimeOffset` and PostgreSQL `timestamptz`):

```sql
UPDATE webhook_deliveries
SET status          = @new_status,
    next_attempt_at = @next_attempt_at,
    locked_until    = NULL,
    last_error      = @last_error,
    completed_at    = CASE WHEN @new_status IN ('Succeeded', 'Failed') THEN NOW() ELSE NULL END,
    updated_at      = NOW()
WHERE id = @id
  AND status = 'Processing'
  AND attempt_count = @claimed_attempt_count;
```

### 4.3. Manual Replay (`T-23`)
Do **not** reset `attempt_count` to `0` (so `delivery_attempts.attempt_number` stays strictly increasing and never violates `ux_delivery_attempts_delivery_number`). Instead, extend `max_attempts`:

```sql
UPDATE webhook_deliveries
SET status          = 'Pending',
    max_attempts    = GREATEST(max_attempts, attempt_count + 8),
    next_attempt_at = NOW(),
    locked_until    = NULL,
    completed_at    = NULL,
    updated_at      = NOW()
WHERE id = @id
  AND status <> 'Processing';
-- If RowsAffected == 0 -> check existence: not found returns 404, currently Processing returns 409 Conflict.
```

> **Note on Backoff Calculation After Replay (`T-33`)**: Because `attempt_count` is not reset (and may exceed 8 after a Replay), `RetryPolicy` must compute delay relative to the current retry cycle using an **8-element array** `[0s, 10s, 1m, 10m, 1h, 6h, 12h, 24h]` — use `cycleIndex = Math.Clamp(8 - (maxAttempts - attemptCount), 0, 7)` (never index directly by raw `attempt_count`, and avoid off-by-one bugs with a 7-element array).

### 4.4. Worker Wake-up via `LISTEN/NOTIFY` (`T-15`, `T-18`, `T-23`, `T-32`)
Call **`pg_notify` inside the same transaction before `COMMIT`** (PostgreSQL `NOTIFY` is transactional: delivered on `COMMIT`, discarded on `ROLLBACK`, adds no extra round-trip, and cannot lose signals on disconnect). In `POST /api/events`, call it only when `deliveriesQueued > 0` to avoid waking Workers unnecessarily:

```sql
SELECT pg_notify('pigeox_delivery_ready', '');
```

### 4.5. Two-Step Retention Job (`T-65`, M7)
> **Scaling direction (partitioning)**: as data grows, move `webhook_events` and `delivery_attempts` to `PARTITION BY RANGE (created_at/attempted_at)` by week/month (UUIDv7 pairs well with range partitioning). Retention then becomes `DROP PARTITION` (zero dead tuples, no autovacuum load) instead of `DELETE`. Requires dropping hard FKs or including the partition key in the PK; decide before creating the first M7 migration.

Because `webhook_deliveries.event_id` uses `ON DELETE RESTRICT`, the retention job deletes in two steps:
1. `DELETE FROM webhook_deliveries WHERE status IN ('Succeeded', 'Failed') AND completed_at < @cutoff;` (uses `idx_webhook_deliveries_retention`; `delivery_attempts` cascade automatically via `ON DELETE CASCADE`).
2. `DELETE FROM webhook_events e WHERE e.created_at < @cutoff AND NOT EXISTS (SELECT 1 FROM webhook_deliveries d WHERE d.event_id = e.id);`

---

## 5. EF Core 10 + Npgsql Implementation Notes

- **`UPDATE ... RETURNING` is not LINQ-composable**: Do not call `.Include()` or `.AsNoTracking()` on `FromSqlRaw` containing `UPDATE ... RETURNING` (PostgreSQL forbids wrapping it in a subquery). Use `Database.SqlQueryRaw<ClaimedDeliveryDto>(...)` or `NpgsqlCommand`.
- **`Guid.CreateVersion7()`**: Call `.ValueGeneratedNever()` on all `Id` columns in `EntityTypeConfiguration`.
- **Explicit `snake_case` mapping**: Map all table, column, index, and constraint names explicitly via `.ToTable()` / `.HasColumnName()` in `EntityTypeConfiguration` (no external `EFCore.NamingConventions` dependency needed on EF Core 10).
- **`HasFilter(...)` with `snake_case`**: Raw SQL filter strings are not automatically converted to `snake_case`; verify generated migrations match exact column names and enum strings (`'Pending'`, `'Retrying'`, `'Processing'`).
- **Global Query Filters (Soft-delete / TenantId M5)**: `Pigeox.Worker` and `GET /api/deliveries` (when joining soft-deleted `webhook_endpoints`) must use `.IgnoreQueryFilters()` (or a dedicated Worker `DbContext`).

---

## 6. v2 / v3 Extension Roadmap (M5–M9)

The MVP schema leaves non-breaking upgrade paths open:
- **M5 (`#13`, `#14`, `#15`)**: Add `tenants`, `api_keys` (storing SHA-256 `key_hash`, `prefix`, `scopes`, `revoked_at`), `endpoint_headers` (encrypted secret values; **never** persist custom auth headers in `delivery_attempts.request_headers`), and attach FKs from `tenant_id`.
- **M6 (`#17`, `#19`)**: Add `filter_rules` (`jsonb`) on `webhook_endpoints`.
- **M9 (`#24`, `#28`, `#31`)**: Add `incoming_sources`, `event_type_catalog`, `alert_channels`, and `is_expunged` on `webhook_events`.
