# Pigeox — Architecture & Design Decisions

Core architecture and technical decisions for **Pigeox** (.NET 10 + PostgreSQL + React).

---

## 1. Standard Webhooks

Instead of inventing custom headers and signing schemes, Pigeox follows the **[Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md)** specification.

### Required headers when sending webhooks
| Header | Description | Example |
| --- | --- | --- |
| `webhook-id` | Unique message ID (unchanged across retries so receivers can deduplicate) | `msg_2KWPbgLlAfXpYz...` |
| `webhook-timestamp` | Unix timestamp (seconds) at signing time | `1700000000` |
| `webhook-signature` | Space-delimited list of signatures, prefixed with `v1,` | `v1,g0hM9SsE+OTPJTGt/...` |

### HMAC-SHA256 signing formula
```text
secretBytes   = Base64Decode(secret.TrimPrefix("whsec_"))
signedContent = "{webhook-id}.{webhook-timestamp}.{rawJsonBody}"
signature     = Base64(HMAC_SHA256(secretBytes, signedContent))
headerValue   = "v1,{signature}"
```
- **Note**: You **must** `Base64Decode` the portion after `whsec_` (do not use raw UTF-8 bytes of the `whsec_...` string).
- **Replay protection**: Receivers verify `|now - webhook-timestamp| <= 5 minutes`.
- **Key rotation**: During rotation, send both the old and new signatures in the same `webhook-signature` header (space-separated) for a transition window (default **24 hours**, configurable in `appsettings`). Secrets are encrypted at rest (AES-GCM, key from env) starting in MVP; decrypted only in the Worker when signing.
- **Secret format**: `whsec_` prefix + Base64 of 32 random bytes.

---

## 2. Transactional Outbox Pattern

Ensures we never hit "event saved to DB but webhook lost" or "webhook sent but DB rolled back".

- **Atomic writes**: Within a single DB transaction in `Pigeox.Api`:
  1. Insert `WebhookEvent` (source event, JSON payload).
  2. Find active `WebhookEndpoint` rows subscribed to `event_type`.
  3. Insert `WebhookDelivery` rows in `Pending` state with `next_attempt_at = now()`.
- **Multi-instance safe Worker (`FOR UPDATE SKIP LOCKED`)**:
  - Step 1: Dead-letter expired leases (`status = 'Processing' AND locked_until < NOW() AND attempt_count >= max_attempts`) to prevent infinite poison-pill loops.
  - Step 2: Claim a batch using `UNION ALL` across two separate partial indexes (`idx_webhook_deliveries_ready` and `idx_webhook_deliveries_expired_lease`) + `FOR UPDATE SKIP LOCKED`, computing `locked_until = NOW() + make_interval(...)` directly in PostgreSQL, and incrementing `attempt_count`.
  - When persisting HTTP delivery results (`Parallel.ForEachAsync`, `MaxDegreeOfParallelism = 10–20`), fence updates with `WHERE id = @id AND status = 'Processing' AND attempt_count = @claimed_attempt_count` to prevent lost updates.
  - Full DDL and SQL queries are documented in [database-design.md](./database-design.md).

---

## 3. Retry, Exponential Backoff & Dead Letter

- **Recommended retry policy**:
  - Retry **every non-`2xx` outcome** (network errors, timeouts, `3xx`, `4xx`, `5xx`) — senders cannot reliably distinguish permanent failures from temporary config or deployment errors.
  - `410 Gone` is a special case: auto-disable the endpoint after N consecutive `410` responses (default 3), never on the first one, to avoid disabling endpoints due to misconfigured proxies.
  - Example backoff schedule (with ±10–20% jitter to avoid thundering herds):
    - Attempt 1: immediate
    - Attempt 2: +10s
    - Attempt 3: +1m
    - Attempt 4: +10m
    - Attempt 5: +1h
    - Attempt 6: +6h
    - Attempt 7: +12h
    - Attempt 8: +24h (~43 hours total)
    - After max attempts → `Failed` (Dead Letter state).
- **HTTP delivery safety (SSRF protection)**:
  - Block private/loopback/link-local/metadata IPs (`127.0.0.1`, `10.0.0.0/8`, `169.254.169.254`, `::1`, `fc00::/7`, `fe80::/10`, IPv4-mapped IPv6) **inside `SocketsHttpHandler.ConnectCallback`** (connecting directly to the validated `IPAddress`, preserving hostname for TLS SNI, with `PooledConnectionLifetime = 2m`) to eliminate **DNS Rebinding (TOCTOU)**. Supports `AllowedInternalCidrs` / `AllowedInternalHosts` whitelists for internal corporate networks.
  - Require `https://` in production (`http://` allowed in dev).
  - Disable auto-redirect (`AllowAutoRedirect = false`) to prevent `301/302` redirects to internal IPs.
  - Enforce a max ingest payload size (e.g., 256 KB – 1 MB).
  - Short per-attempt timeout (default 15s) and stream responses using `HttpCompletionOption.ResponseHeadersRead`, reading at most 4–8 KB (safely truncated on UTF-8 boundaries; never call `ReadAsStringAsync()` on unbounded bodies).
  - Auto-disable endpoints after consecutive HTTP `410 Gone` responses reach the configured threshold.
- **Dedicated `DeliveryAttempt` logging**:
  Each attempt writes a row containing: `attempt_number`, `request_headers`, `http_status_code`, `response_body_preview`, `latency_ms`, `error_message`, `attempted_at`.

---

## 4. Dashboard UX & Developer Experience

- **Endpoint management**: CRUD endpoints, select `event_types`, enable/disable, view/copy/rotate signing secrets, **Send Test Event** button.
- **Event log**: List ingested events, inspect JSON payloads, filter by `event_type` and time range.
- **Delivery log & Replay**: View status (`Pending`, `Processing`, `Succeeded`, `Retrying`, `Failed`), inspect per-attempt details (status code, latency, response preview), manual **Replay** per delivery or bulk replay of `Failed` deliveries (Bulk Replay: v2).

---

## 5. Queue / Broker Decision (Architectural Lock-in)

- **Default & MVP priority:** **PostgreSQL only** (`FOR UPDATE SKIP LOCKED` + `LISTEN/NOTIFY`) for **Zero External Dependencies**, simple self-hosting, and single-command `docker compose up`.
- **Optional extension (v2/v3, via `IEventDispatcher`):** **RabbitMQ** (enabled via `Pigeox:QueueProvider = "RabbitMq"` + Docker Compose profile). Kafka is intentionally excluded to keep the architecture focused.
- **Cache / Distributed Rate Limit (optional v2):** `InMemory` by default, with optional **Redis** for multi-replica scaling.

---

## 6. Delivery Guarantees

- **At-least-once**: an event may be delivered more than once (retries, worker crash after sending but before committing the result). Receivers must deduplicate using `webhook-id`.
- **No ordering guarantee** across events or deliveries.
- Every attempt is re-signed with a fresh `webhook-timestamp` while preserving `webhook-id`.
