# Pigeox — API Specification (MVP M1–M4)

Detailed specification for the `Pigeox.Api` REST API (MVP scope), aligned with [issue-plan.md](./issue-plan.md), [database-design.md](./database-design.md), and [production-readiness.md](./production-readiness.md).

---

## 1. General Conventions

- **Base URL**: `/api` (excluding `/health/*`).
- **Format**: JSON (`application/json; charset=utf-8`), `camelCase` properties.
- **Authentication**:
  - `X-Api-Key: <api-key>` header (required in `Production` unless explicitly opted out via `Pigeox:Auth:AllowAnonymous = true`).
  - `/health/live` and `/health/ready` do not require authentication.
- **Standard headers**:
  - `Content-Type: application/json; charset=utf-8` (required for `POST`/`PUT`; otherwise `415 Unsupported Media Type`).
  - `X-Correlation-Id` (optional): if omitted, the API generates one and echoes it back in the response header.
  - `Idempotency-Key` (optional on `POST /api/events`, max `128` chars): accepted via header or the `idempotencyKey` body field.
- **Pagination (cursor/keyset)** (used for all list endpoints; stable on large tables, no `OFFSET`/`COUNT(*)`):
  - Query params: `limit` (default `20`, min `1`, max `100`), `cursor` (opaque string returned by server; omit for the first page).
  - Default sort order is `id` descending (UUIDv7 ⇒ newest first); the cursor encodes the `id` of the last item.
  ```json
  {
    "items": [],
    "nextCursor": "01941234-5678-7abc-8def-0123456789ab",
    "hasMore": true
  }
  ```
  - `nextCursor = null` and `hasMore = false` when there are no more results. Invalid cursor format → `400`.
- **Error format — RFC 9457 (`ProblemDetails`)**:
  - Content-Type: `application/problem+json`.
  - In `Production`, **never** return stack traces or internal SQL details.
  ```json
  {
    "type": "https://httpstatuses.com/400",
    "title": "Validation Failed",
    "status": 400,
    "detail": "One or more validation errors occurred.",
    "instance": "/api/events",
    "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    "errors": {
      "eventType": ["eventType must match ^[a-z0-9._-]+$"]
    }
  }
  ```
- **Standard HTTP status codes**: `400` (validation), `401` (missing/invalid API Key), `403` (forbidden, e.g. `/reveal-secret` when auth is disabled), `404` (not found), `409` (conflict, e.g. replaying a `Processing` delivery), `413` (payload too large), `415` (unsupported media type), `500` (internal error), `503` (readiness failure).

---

## 2. Health Checks

### `GET /health/live`
Checks whether the process is alive (does not query the DB).
- **200 OK**: `{ "status": "Healthy" }`

### `GET /health/ready`
Checks whether PostgreSQL is reachable and ready to accept traffic.
- **200 OK**: `{ "status": "Healthy", "checks": { "postgresql": "Healthy" } }`
- **503 Service Unavailable**: `{ "status": "Unhealthy", "checks": { "postgresql": "Unhealthy" } }`

---

## 3. Webhook Endpoints (`/api/endpoints`)

### `POST /api/endpoints`
Creates a new webhook endpoint. `signingSecret` (`whsec_...`) is returned **once** in this response.

- **Request**:
  ```json
  {
    "url": "https://api.example.com/webhooks/pigeox",
    "description": "Billing service receiver",
    "eventTypes": ["order.created", "order.paid"],
    "isActive": true
  }
  ```
- **Validation**:
  - `url`: required, `<= 2048` chars, `https://` required in `Production` (`http://` or `https://` allowed in `Development`).
  - `description`: optional, `<= 500` chars.
  - `eventTypes`: array of valid strings (`[a-z0-9._-]+`); empty `[]` means no events subscribed yet.
- **Response `201 Created`** (with header `Location: /api/endpoints/{id}`):
  ```json
  {
    "id": "01941234-5678-7abc-8def-0123456789ab",
    "url": "https://api.example.com/webhooks/pigeox",
    "description": "Billing service receiver",
    "eventTypes": ["order.created", "order.paid"],
    "isActive": true,
    "signingSecret": "whsec_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx=",
    "secretRotatedAt": null,
    "createdAt": "2026-12-27T04:00:00Z",
    "updatedAt": "2026-12-27T04:00:00Z"
  }
  ```

### `GET /api/endpoints`
Lists non-soft-deleted endpoints (does not return `signingSecret`).
- **Query params**: `isActive` (`bool?`), `eventType` (`string?`), `limit`, `cursor`.
- **Response `200 OK`**: Cursor pagination envelope containing endpoint items.

### `GET /api/endpoints/{id}`
Gets details of a single endpoint (does not return `signingSecret`).
- **Response `200 OK`** | **`404 Not Found`**.

### `PUT /api/endpoints/{id}`
Updates URL, `description`, `eventTypes`, and `isActive`.
- **Request**: same as `POST /api/endpoints`.
- **Response `200 OK`** (does not return `signingSecret`) | **`400`** | **`404`**.

### `DELETE /api/endpoints/{id}`
Soft-deletes the endpoint (`deleted_at = NOW()`), preserving `webhook_deliveries` history.
- **Response `204 No Content`** | **`404 Not Found`**.

### `POST /api/endpoints/{id}/rotate-secret`
Rotates `signingSecret` with a **dual-signing** window (default `24h`, configurable via `appsettings`).
- **Response `200 OK`**:
  ```json
  {
    "id": "01941234-5678-7abc-8def-0123456789ab",
    "signingSecret": "whsec_NEW_SECRET...",
    "secretRotatedAt": "2026-12-27T04:10:00Z",
    "previousSecretExpiresAt": "2026-12-28T04:10:00Z"
  }
  ```
- **Errors**: `404 Not Found`.

### `POST /api/endpoints/{id}/reveal-secret`
Reveals the current `signingSecret`. **Requires API Key authentication** — returns **`403 Forbidden`** if Static API Key auth is disabled.
- **Response `200 OK`**:
  ```json
  {
    "id": "01941234-5678-7abc-8def-0123456789ab",
    "signingSecret": "whsec_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx="
  }
  ```
- **Errors**: `401`, `403`, `404`.

### `POST /api/endpoints/{id}/test`
Creates and queues a sample `webhook.test` event to this endpoint (**bypasses** `eventTypes` filtering, and **works even when `isActive = false`**).
- **Response `202 Accepted`**:
  ```json
  {
    "eventId": "01941234-5678-7abc-8def-111111111111",
    "webhookId": "msg_2KWPbgLlAfXpYz",
    "deliveryId": "01941234-5678-7abc-8def-222222222222",
    "eventType": "webhook.test",
    "status": "Pending"
  }
  ```
- **Errors**: `404 Not Found` (if the endpoint does not exist or is soft-deleted).

---

## 4. Webhook Events (`/api/events`)

### `POST /api/events`
Ingests an event using the **Transactional Outbox** pattern: persists `WebhookEvent` and fans out `WebhookDelivery` (`Pending`) rows for every active endpoint matching `eventType` in a **single transaction**, calling `pg_notify('pigeox_delivery_ready', '')` only when `deliveriesQueued > 0`.

- **Request**:
  ```json
  {
    "eventType": "order.created",
    "payload": {
      "orderId": "ord_12345",
      "amount": 250000,
      "currency": "VND"
    },
    "idempotencyKey": "ord_12345_created"
  }
  ```
- **Validation**:
  - `eventType`: required, `<= 128` chars, matches `^[a-z0-9._-]+$`.
  - `payload`: required, valid JSON object, depth `<= 32`.
  - Max body size **256 KB** default (configurable up to **1 MB**; returns `413 Payload Too Large` if exceeded).
  - `idempotencyKey`: optional, `<= 128` chars (if `Idempotency-Key` header is also provided, the header takes precedence).
- **Response `202 Accepted`** (new event):
  ```json
  {
    "id": "01941234-5678-7abc-8def-333333333333",
    "webhookId": "msg_2KWPbgLlAfXpYz",
    "eventType": "order.created",
    "idempotencyKey": "ord_12345_created",
    "deliveriesQueued": 2,
    "isDuplicate": false,
    "createdAt": "2026-12-27T04:15:00Z"
  }
  ```
- **Response `200 OK`** (duplicate `idempotencyKey`, including concurrent duplicates via `INSERT ... ON CONFLICT DO NOTHING`): returns the existing event with `"isDuplicate": true`.
- **Errors**: `400`, `401`, `413`, `415`.

### `GET /api/events`
Lists ingested events.
- **Query params**: `eventType` (`string?`), `from` (`DateTimeOffset?`), `to` (`DateTimeOffset?`), `limit`, `cursor`.
- **Response `200 OK`**: Cursor pagination envelope with event summaries (large full `payload` omitted from list view).

### `GET /api/events/{id}`
Gets event details including the original `payload` from the DB and the statuses of fanned-out deliveries.
- **Response `200 OK`**:
  ```json
  {
    "id": "01941234-5678-7abc-8def-333333333333",
    "webhookId": "msg_2KWPbgLlAfXpYz",
    "eventType": "order.created",
    "payload": { "orderId": "ord_12345", "amount": 250000, "currency": "VND" },
    "idempotencyKey": "ord_12345_created",
    "createdAt": "2026-12-27T04:15:00Z",
    "deliveries": [
      {
        "id": "01941234-5678-7abc-8def-444444444444",
        "endpointId": "01941234-5678-7abc-8def-0123456789ab",
        "status": "Succeeded",
        "attemptCount": 1
      }
    ]
  }
  ```
- **Errors**: `404 Not Found`.

---

## 5. Webhook Deliveries (`/api/deliveries`)

### `GET /api/deliveries`
Lists delivery logs (uses `.IgnoreQueryFilters()` when joining endpoints so URLs of soft-deleted endpoints remain visible).
- **Query params**: `status` (`Pending|Processing|Succeeded|Retrying|Failed`), `endpointId` (`uuid?`), `eventId` (`uuid?`), `limit`, `cursor`.
- **Response `200 OK`**: Cursor pagination envelope.

### `GET /api/deliveries/{id}`
Gets details of a single delivery along with all `attempts[]` ordered by `attemptNumber`.
- **Response `200 OK`**:
  ```json
  {
    "id": "01941234-5678-7abc-8def-444444444444",
    "eventId": "01941234-5678-7abc-8def-333333333333",
    "webhookId": "msg_2KWPbgLlAfXpYz",
    "eventType": "order.created",
    "endpointId": "01941234-5678-7abc-8def-0123456789ab",
    "endpointUrl": "https://api.example.com/webhooks/pigeox",
    "status": "Retrying",
    "attemptCount": 2,
    "maxAttempts": 8,
    "nextAttemptAt": "2026-12-27T04:16:00Z",
    "lastError": "HTTP 503 Service Unavailable",
    "payload": { "orderId": "ord_12345", "amount": 250000, "currency": "VND" },
    "createdAt": "2026-12-27T04:15:00Z",
    "completedAt": null,
    "attempts": [
      {
        "id": "01941234-5678-7abc-8def-555555555555",
        "attemptNumber": 1,
        "requestHeaders": {
          "webhook-id": "msg_2KWPbgLlAfXpYz",
          "webhook-timestamp": "1798344900",
          "webhook-signature": "v1,..."
        },
        "httpStatusCode": 503,
        "responseBodyPreview": "Service temporarily unavailable",
        "latencyMs": 312,
        "errorMessage": null,
        "attemptedAt": "2026-12-27T04:15:01Z"
      }
    ]
  }
  ```
- **Errors**: `404 Not Found`.

### `POST /api/deliveries/{id}/replay`
Resets the delivery to `Pending` for immediate dispatch (`next_attempt_at = NOW()`), preserves `attempt_count`, extends `max_attempts = GREATEST(max_attempts, attempt_count + 8)`, and calls `pg_notify('pigeox_delivery_ready', '')`.
- **Response `202 Accepted`**:
  ```json
  {
    "id": "01941234-5678-7abc-8def-444444444444",
    "status": "Pending",
    "attemptCount": 2,
    "maxAttempts": 10,
    "nextAttemptAt": "2026-12-27T04:15:30Z"
  }
  ```
- **Errors**: `404 Not Found`, `409 Conflict` (if the delivery is currently `Processing`).

---

## 6. Quick Reference

| Method | Path | Auth | Description | Success |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health/live` | No | Liveness probe | `200` |
| `GET` | `/health/ready` | No | Readiness probe (PostgreSQL) | `200` / `503` |
| `POST` | `/api/endpoints` | Yes* | Create endpoint (returns secret once) | `201` |
| `GET` | `/api/endpoints` | Yes* | List endpoints | `200` |
| `GET` | `/api/endpoints/{id}` | Yes* | Endpoint details | `200` |
| `PUT` | `/api/endpoints/{id}` | Yes* | Update endpoint | `200` |
| `DELETE` | `/api/endpoints/{id}` | Yes* | Soft-delete endpoint | `204` |
| `POST` | `/api/endpoints/{id}/rotate-secret` | Yes* | Rotate secret (24h dual-signing) | `200` |
| `POST` | `/api/endpoints/{id}/reveal-secret` | **Required** | Reveal signing secret | `200` |
| `POST` | `/api/endpoints/{id}/test` | Yes* | Send `webhook.test` event | `202` |
| `POST` | `/api/events` | Yes* | Ingest event (Transactional Outbox) | `202` / `200` |
| `GET` | `/api/events` | Yes* | List events | `200` |
| `GET` | `/api/events/{id}` | Yes* | Event details + delivery statuses | `200` |
| `GET` | `/api/deliveries` | Yes* | List delivery logs | `200` |
| `GET` | `/api/deliveries/{id}` | Yes* | Delivery details + `attempts[]` | `200` |
| `POST` | `/api/deliveries/{id}/replay` | Yes* | Manual replay (`409` if `Processing` or soft-deleted endpoint) | `202` |

*\*Required in `Production` (unless `Pigeox:Auth:AllowAnonymous = true`).*
