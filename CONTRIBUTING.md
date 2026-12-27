# Contributing to Pigeox

Lightweight workflow rules for our 2-person team to avoid merge conflicts and keep `main` green.

## Branch & PR Workflow

1. Never push directly to `main`.
2. Branch from `main` using the GitHub Issue number:
   - `feat/<issue>-short-description` (e.g., `feat/8-endpoints-api`)
   - `fix/<issue>-short-description`
   - `docs/<short-description>` or `chore/<short-description>`
3. Keep commits small and use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).
4. Open a PR linking the issue with `Closes #<issue>` so it closes automatically on merge.
5. Keep only **1 issue `In Progress`** per person at a time.

## Avoiding Merge Conflicts

- **Folder ownership by feature:**
  - Endpoints (`#8`): `Pigeox.Api/Endpoints/EndpointRoutes.cs`, `Pigeox.Application/Endpoints/`
  - Events (`#9`): `Pigeox.Api/Endpoints/EventRoutes.cs`, `Pigeox.Application/Events/`
  - Deliveries (`#10`): `Pigeox.Api/Endpoints/DeliveryRoutes.cs`, `Pigeox.Application/Deliveries/`
  - Signer & SSRF (`#11`): `Pigeox.Infrastructure/Security/`
  - Worker & Retry (`#12`–`#13`): `Pigeox.Worker/`, `Pigeox.Infrastructure/Delivery/`
- **Minimal edits to shared files:**
  - In `Program.cs` and `App.tsx`, define routes in separate extension/module files and add only one registration line.
  - Coordinate before editing `Directory.Packages.props` or `PigeoxDbContext`.
- **EF Core migrations:** Only **one person** creates a migration at a time. Merge schema changes to `main` before branching dependent work.
- **Shared primitives first:** Put reusable helpers (`CursorPage<T>`, `ISecretProtector`) in place early so both developers reuse them instead of duplicating logic.

## Checks Before Opening a PR

```bash
# Backend
dotnet format src/backend/Pigeox.slnx --verify-no-changes --no-restore
dotnet build src/backend/Pigeox.slnx
dotnet test src/backend/Pigeox.slnx

# Frontend
cd src/frontend
pnpm lint
pnpm build
```

Enable the local pre-commit hook once:

```bash
git config core.hooksPath .githooks
```

## Documentation

Refer to the active specs in `docs/`:
- [API Specification](docs/api-specification.md)
- [Database Design](docs/database-design.md)
- [Architecture & Design Decisions](docs/architecture-references.md)
- [Production Readiness](docs/production-readiness.md)
- [Implementation Tasks](docs/tasks.md)
