# Pigeox

A Webhook Delivery System built with **.NET 10** and **React**.

> **Pigeo**n + Outbo**x**

## Project Structure

```text
Pigeox/
├── src/
│   ├── backend/
│   │   ├── Pigeox.slnx
│   │   ├── Pigeox.Api/            # Minimal APIs & middleware
│   │   ├── Pigeox.Worker/         # Background outbox processor & webhook sender
│   │   ├── Pigeox.Application/    # Use cases, DTOs, interfaces
│   │   ├── Pigeox.Domain/         # Core entities & enums
│   │   └── Pigeox.Infrastructure/ # Persistence (EF Core) & HTTP delivery
│   └── frontend/                  # React + TypeScript (Vite + pnpm)
├── tests/
│   ├── Pigeox.UnitTests/
│   └── Pigeox.IntegrationTests/
├── .github/workflows/ci.yml
├── .githooks/pre-commit
├── Directory.Build.props
├── .editorconfig
└── docker-compose.yml
```

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/) (pinned in `global.json`)
- [Node.js](https://nodejs.org/) & [pnpm](https://pnpm.io/)
- [Docker](https://www.docker.com/) (for PostgreSQL)

## Getting Started

1. **Enable git pre-commit hook (optional, one-time):**

   ```bash
   git config core.hooksPath .githooks
   ```

2. **Start PostgreSQL:**

   ```bash
   docker compose up -d
   ```

3. **Run backend:**

   ```bash
   dotnet run --project src/backend/Pigeox.Api
   dotnet run --project src/backend/Pigeox.Worker
   ```

4. **Run frontend:**

   ```bash
   cd src/frontend
   pnpm install
   pnpm dev
   ```

## Checks & Formatting

```bash
# Backend
dotnet format src/backend/Pigeox.slnx
dotnet build src/backend/Pigeox.slnx
dotnet test src/backend/Pigeox.slnx

# Frontend
cd src/frontend
pnpm lint
pnpm build
```

## Documentation

- [API Specification](docs/api-specification.md) — REST API specification for `Pigeox.Api` (MVP)
- [Database Design](docs/database-design.md) — PostgreSQL 19 schema, indexes, and Outbox queries
- [Architecture References](docs/architecture-references.md) — Architecture references and technical decisions
- [MVP vs Advanced](docs/mvp-vs-advanced.md) — Scope separation between MVP (M1–M4) and extended roadmap
- [Issue Plan](docs/issue-plan.md) — MVP issue plan (#1–#12)
- [Production Readiness](docs/production-readiness.md) — Security, operations standards, and Go-Live checklist
- [Implementation Plan (XLSX)](docs/pigeox-implementation-plan.xlsx) — M1–M9 roadmap (31 Issues, 81 Tasks) and OSS Gap Analysis
