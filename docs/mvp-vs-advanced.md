# Pigeox — MVP vs. Advanced Features (Internal Self-Hosted)

> **Positioning:** *A lightweight, self-hosted webhook delivery hub for internal engineering teams. Built on .NET 10, PostgreSQL (zero external dependencies by default), and React, with optional RabbitMQ and Redis adapters.*

Defines the boundary between **MVP** and **Advanced Features**, aligned with [issue-plan.md](./issue-plan.md), [architecture-references.md](./architecture-references.md), and [pigeox-implementation-plan.xlsx](./pigeox-implementation-plan.xlsx).

---

## 1. MVP — Minimum Viable Product (M1–M4 | Issues #1–#12)

Goal: **Single-command self-host** requiring **PostgreSQL only** (`docker compose up`), completing the full flow: **create endpoint → ingest event (Outbox) → worker sends HMAC-signed HTTP → retry/backoff/DLQ → inspect logs & replay on the React Dashboard**.

| Milestone | Issue | Feature | Status |
| :--- | :--- | :--- | :--- |
| **M1: Foundation** | #1 | Domain entities (`WebhookEndpoint`, `WebhookEvent`, `WebhookDelivery`, `DeliveryAttempt`), `DeliveryStatus`, `msg_...` / `whsec_...` helpers | Planned |
| **M1: Foundation** | #2 | EF Core `PigeoxDbContext`, PostgreSQL mappings, polling & `(tenant_id, idempotency_key)` indexes, initial migration | Planned |
| **M2: Core API** | #3 | Webhook Endpoints CRUD + Rotate Secret (dual-signing window), `/reveal-secret` (`403` when auth disabled) & Send Test Event | Planned |
| **M2: Core API** | #4 | Event ingestion via **Transactional Outbox** + `idempotencyKey` + payload size limit (256 KB–1 MB) | Planned |
| **M2: Core API** | #5 | Delivery logs API, filtering/cursor paging & single **Manual Replay** | Planned |
| **M3: Worker** | #6 | **Standard Webhooks** HMAC-SHA256 signer + dual-signing & **SSRF Guard** (`ConnectCallback`, private IP block + **`AllowedInternalCidrs` / `AllowedInternalHosts`**) | Planned |
| **M3: Worker** | #7 | Outbox Polling Worker with PostgreSQL `FOR UPDATE SKIP LOCKED` + `locked_until` lease | Planned |
| **M3: Worker** | #8 | Retry Policy, Exponential Backoff + Jitter, `410 Gone` auto-disable (after N consecutive), bounded response log & DLQ (`Failed`) | Planned |
| **M4: Dashboard** | #9 | React UI shell, API client & API key auth via env var | Planned |
| **M4: Dashboard** | #10 | Endpoints management UI (CRUD, enable/disable, copy/rotate secret, Send Test Event) | Planned |
| **M4: Dashboard** | #11 | Events & Delivery Logs UI (request/response preview, latency) & Replay | Planned |
| **M4: Dashboard** | #12 | E2E Integration Tests, 4 resilience scenarios, non-root `Dockerfile`, `docker-compose.prod.yml`, CI gates (`dotnet list package --vulnerable`, `pnpm audit`) & `README.md` update | Planned |

### 5 lightweight upgrades worth bundling at the end of MVP (from `OSS Gap Analysis`)
1. **`LISTEN/NOTIFY` Worker Wake-up** (OSS #21) — near-instant worker wake-up (~10ms) while staying **PostgreSQL-only**.
2. **`410 Gone` Auto-Disable** (OSS #35) — auto-disable an endpoint after N consecutive `410` responses (default 3) when the receiver unsubscribes.
3. **Copy as cURL** (OSS #11) — 1-click reproduction of failed requests from the UI.
4. **RFC 9457 `ProblemDetails`** (OSS #69) — standardized API errors using built-in .NET 10 middleware.
5. **Health Checks (`/health/live`, `/health/ready`)** + **Testcontainers / prod Dockerfile** (OSS #1, #2).

---

## 2. Advanced Features — Internal Enterprise Priorities (v2)

Only implement after MVP is stable:

- **Internal Security & Access Control:** OIDC / SSO + RBAC (Admin/Viewer) (`#27`), scoped API Keys (`#14`), **Audit Log**, **PII & Secret Auto-Redaction** (OSS #56).
- **Resilience & Operations:** Rate Limiting (`#16`), Circuit Breaker (`#17`), Bulk Replay (`#18`), Global Kill Switch (OSS #59), Gradual Drain (OSS #60), Data Retention Job (`#22`).
- **Observability & Alerting:** OpenTelemetry (`#20`) + Grafana templates (OSS #95), Analytics Dashboard (`#21`), Slack/Teams/Discord/Email alerting (`#26`).
- **Developer Experience:** `Pigeox.Cli` (`listen --forward-to`) (`#23`), `Pigeox.Client` (.NET HMAC verification SDK) (`#22`), **GitOps (`pigeox.yaml`)** (OSS #55), **`pigeox preflight` & `UPGRADING.md`** (OSS #126).
- **Optional Infrastructure (config plug-ins):**
  - **RabbitMQ** (`IEventDispatcher`) — `#25` (Kafka is not implemented alongside it).
  - **Redis** (`ICacheStore` / distributed rate limiting) — `#30`.

### Optional DevOps / Platform Track (post-MVP)

Added strictly after MVP runs smoothly on Docker Compose:

- **Observability stack:** `docker-compose.observability.yml` (Prometheus, Grafana, Loki/Tempo), OpenTelemetry export for existing `pigeox.*` metrics, prebuilt Grafana dashboard JSON, and alert rules (high queue lag, DLQ spike).
- **CI/CD hardening:** Container image build/push to GHCR, **Trivy** vulnerability scanning, SBOM generation, and automated staging deployment.
- **Kubernetes & Networking:** Helm chart / Kustomize (`deploy/helm/pigeox/`) with separate `Api` & `Worker` deployments, pre-rollout migration `Job` (`efbundle`), health probes + `terminationGracePeriodSeconds: 30`, **HPA/KEDA** scaling workers on queue lag, Ingress + TLS, and **NetworkPolicy** restricting DB access and blocking private/metadata egress.
- **Terraform / IaC:** Cloud infrastructure blueprint (`deploy/terraform/` — VPC, managed PostgreSQL, cluster, secrets manager) validated with `terraform validate`/`plan` in CI.

---

## 3. Out of Scope (Public Managed SaaS Only)

To keep the project lean, maintainable, and aligned with **Internal Self-Hosted**:

- Billing / Usage Metering & Quotas (OSS #47)
- Abuse / Phishing URL Detection (OSS #90)
- Admin Impersonation (OSS #85)
- Cross-Org Event Marketplace (OSS #148) & Instance Federation Mesh (OSS #147)
- Multi-DB Sharding (OSS #101) & Multi-Region Pinning (OSS #49)
- Embeddable Consumer Portal (OSS #6)
- Kafka adapter (**RabbitMQ** is the only optional broker)
