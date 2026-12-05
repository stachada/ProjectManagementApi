# Project Management API — Claude Context

> Jira-like REST API built with ASP.NET Core and Clean Architecture.
> This is a portfolio project targeting senior .NET developers, demonstrating
> advanced REST API design patterns — not just CRUD.

For the full phase-by-phase build plan, task checklists, and design decision log,
see **[BUILD_PLAN.md](./BUILD_PLAN.md)**.

---

## Commands

- Build: `dotnet build Ordinis.slnx` (`TreatWarningsAsErrors` is on in `Directory.Build.props`)
- Start DB only: `docker-compose --profile sqlserver up db-sqlserver` / `docker-compose --profile postgres up db-postgres`
- Fresh DB + migrations + run: `scripts/dev-up.sh [sqlserver|postgres]` (`scripts/dev-up.ps1` twin)
- Run API: `dotnet run --project src/Ordinis.Api --launch-profile http`
- Test all: `dotnet test Ordinis.slnx` (Integration + Acceptance need Docker: Testcontainers SQL Server)
- Unit tests only (no DB/Docker): `dotnet test tests/Ordinis.UnitTests`
- Single test/class: `dotnet test tests/Ordinis.UnitTests --filter "FullyQualifiedName~MoveTaskHandlerTests"`
- Acceptance incl. `@gap` scenarios: `ORDINIS_RUN_GAPS=1 dotnet test tests/Ordinis.AcceptanceTests`
- Format: `dotnet format Ordinis.slnx`; lint (CI gate): `dotnet format Ordinis.slnx --verify-no-changes`
- Migrations (both providers): `scripts/ef-migrate.sh <sqlserver|postgres> migrations add <Name>`, then strip CRLF/BOM (docs/MIGRATIONS.md)
- Load test (k6): see header of `tests/load/task-update-contention.js`
- CI (`.github/workflows/ci.yml`): restore → build Release → test → `dotnet format --verify-no-changes`

---

## Domain

A Jira/Trello-like project management API.

**Core entities:** `Organization`, `Project`, `Board`, `Task`, `Comment`, `Attachment`, `User`

**Key workflows:**
- Task state transitions: move, assign, close, reopen
- Board management across projects
- Comments and attachments on tasks
- Audit logs and webhooks on task events

---

## Tech stack

| Concern | Choice |
|---|---|
| Runtime | .NET 10, C# 13 |
| Framework | ASP.NET Core (Controllers + Minimal APIs — see API style below) |
| Architecture | Clean Architecture (Domain / Application / Infrastructure / Api) |
| CQRS | Manual dispatch — `ICommandHandler<T>` / `IQueryHandler<T, TResult>`, no MediatR |
| ORM | EF Core injected directly into handlers as `IAppDbContext` (a thin interface over `AppDbContext` exposing its `DbSet`s) — no repository pattern, no unit of work |
| Database | SQL Server + PostgreSQL; provider selected via `appsettings.json` (`DatabaseProvider`) |
| Read queries | Dapper for complex reporting / read queries |
| Validation | FluentValidation, resolved per-type via `IValidator<T>` and run centrally in the `Dispatcher` before any command/query reaches its handler |
| Mapping | Manual (static mapper classes or extension methods); Mapster only if boilerplate becomes excessive |
| Logging | Serilog with structured logging, correlation IDs, request/response middleware |
| Auth | JWT + refresh tokens; role-based (Admin, Member, Viewer) + policy-based authorization |
| Docs | .NET 10 built-in OpenAPI + Scalar UI |
| Testing | xUnit; `WebApplicationFactory` for integration tests |
| CI/CD | Docker + docker-compose; GitHub Actions |

---

## Hard constraints — never suggest these

- ❌ No MediatR
- ❌ No AutoMapper
- ❌ No Swashbuckle / NSwag
- ❌ No repository pattern or unit of work abstraction over EF Core
- ❌ No `DateTimeOffset.UtcNow` (or `DateTime.Now`/`DateTime.UtcNow`) calls anywhere in Domain or Infrastructure — Application-layer command handlers inject `TimeProvider`, resolve `now` once per command, and pass it into domain methods as an explicit `DateTimeOffset` parameter

---

## Project structure

Feature-folder (vertical slice) layout within each layer. Organized by domain concept first,
then by type within that concept.

```
src/
├── Ordinis.Domain
│   ├── Tasks/              # ProjectTask.cs, TaskStatus.cs, TaskCreated.cs, Comment.cs, Attachment.cs
│   ├── Projects/           # Project.cs, Board.cs, ProjectMember.cs
│   ├── Organizations/      # Organization.cs
│   └── Users/              # User.cs, Role.cs
│
├── Ordinis.Application
│   ├── Tasks/
│   │   ├── Commands/       # CreateTask.cs, MoveTask.cs ... (each file: command + handler + validator)
│   │   ├── Queries/        # GetTaskById.cs, GetTasksFiltered.cs ... (each file: query + handler + validator)
│   │   ├── Dtos/           # TaskDto.cs, TaskMapper.cs
│   │   └── TaskServiceExtensions.cs   # registers the feature's handlers
│   ├── Projects/
│   ├── Organizations/
│   ├── Users/
│   └── Common/             # ICommandHandler.cs, IQueryHandler.cs, Dispatcher.cs
│
├── Ordinis.Infrastructure
│   ├── Tasks/              # ProjectTaskConfiguration.cs (IEntityTypeConfiguration<ProjectTask>)
│   ├── Projects/
│   ├── Organizations/
│   ├── Users/
│   ├── Security/           # JWT, password hashing, token revalidation, authorization handlers
│   ├── Webhooks/           # delivery dispatcher, WebhookUrlGuard
│   ├── FileStorage/        # LocalFileStorageService
│   └── Persistence/        # AppDbContext.cs, DI registration
│                           # + outbox (OutboxMessage, OutboxDispatcherJob)
│
├── Ordinis.Infrastructure.Migrations.SqlServer    # IDesignTimeDbContextFactory + migrations, SQL Server only
├── Ordinis.Infrastructure.Migrations.PostgreSql   # IDesignTimeDbContextFactory + migrations, PostgreSQL only
│                                                   # (separate projects — EF Core forbids two ModelSnapshots
│                                                   #  for one DbContext in a single assembly; see docs/MIGRATIONS.md)
│
├── Ordinis.Api
│   ├── Tasks/              # TasksController.cs
│   ├── Projects/           # ProjectsController.cs
│   ├── Organizations/
│   ├── Users/
│   ├── MinimalApis/        # Auth.cs, Webhooks.cs (Minimal API endpoint groups)
│   └── Common/             # Middleware, filters, startup extensions
│
tests/
├── Ordinis.UnitTests          # Domain: <Feature>/ ; Application: Application/<Feature>/{Commands,Queries,Validators,Dtos}
├── Ordinis.IntegrationTests   # WebApplicationFactory + Testcontainers, per-feature folders
├── Ordinis.AcceptanceTests    # Reqnroll: Features/<Area>/*.feature, Steps/, Support/
├── Ordinis.Testing            # shared test host plumbing
├── Ordinis.Benchmarks         # BenchmarkDotNet
└── load/                      # k6 scripts
```

Shared infrastructure (`AppDbContext`, middleware, DI registration) lives in
`Common/` or `Persistence/` — not tied to a feature folder.

### Where new things go

- Endpoint: `Api/<Feature>/<Feature>Controller.cs` (+ `Requests/`) → command/query in `Application/<Feature>/Commands|Queries` → register in `<Feature>ServiceExtensions.cs` → add request to `src/Ordinis.Api/Ordinis.Api.http`
- Entity: `Domain/<Feature>/` → `Infrastructure/<Feature>/<Entity>Configuration.cs` → `DbSet` in `AppDbContext` + `IAppDbContext` → migration in **both** provider projects
- Tests: domain → `UnitTests/<Feature>/`; handler/validator → `UnitTests/Application/<Feature>/...`; HTTP → `IntegrationTests/<Feature>/`; scenario → `AcceptanceTests/Features/<Area>/`

---

## API style

- **Controllers** for all resource endpoints (`Tasks`, `Projects`, `Boards`, `Comments`, `Users`, `Organizations`)
- **Minimal APIs** for focused, non-resource routes: auth (`/auth/login`, `/auth/refresh`), webhooks, search

Do not suggest Minimal APIs for resource endpoints. Do not suggest Controllers for auth or webhooks.

---

## Key design decisions

| Topic | Choice | Reason |
|---|---|---|
| CQRS dispatch | Manual (`ICommandHandler` / `IQueryHandler` + DI dispatcher) | Explicit, low-indirection; no hidden pipeline magic |
| Mapping | Manual static mappers / extension methods | Zero overhead, compiler-safe; no reflection-based magic |
| Validation | FluentValidation, invoked centrally in `Dispatcher.ValidateAsync` via `IValidator<T>` | Rich rules; one consistent enforcement point for every command/query instead of repeating validation calls in each handler |
| Primary key type | `Guid.CreateVersion7()` (UUIDv7) | Sequential, time-ordered Guid — avoids clustered index fragmentation from random v4 Guids while keeping client-side ID generation before `SaveChanges` |
| Aggregate references | Independent aggregate roots reference each other by ID (FK) only — never via an object-graph navigation collection. Owned/child entities (e.g. `ProjectMember` owned by `Project`, `Comment`/`Attachment` owned by `ProjectTask`) are the only things that should appear as a navigation collection on their owning aggregate. | Preserves each aggregate's transaction/consistency boundary and keeps every mutation routed through the owning aggregate's own command handlers. Found violated twice in practice as dead/unused navigation collections — `Project.Boards` (removed; `Board` is an independent aggregate root) and `User.ProjectMemberships` (removed; `ProjectMember` is owned by `Project`, not `User`) — both replaced by querying the owning `DbSet` directly via FK, e.g. `db.Boards.Where(b => b.ProjectId == id)` (see `GetBoardById`, `GetBoardTasks`, `CreateBoardValidator`). |
| Time abstraction | `TimeProvider` injected into `AppDbContext` and into Application-layer command handlers — Domain never references `TimeProvider` or `DateTimeOffset.UtcNow` | `AppDbContext` (constructor DI) sets `CreatedAt`/`UpdatedAt` automatically. For everything domain-meaningful (`IDomainEvent.OccurredAt`, `DeletedAt`, `JoinedAt`, `UploadedAt`), command handlers resolve `now` once via their own injected `TimeProvider` and pass it into aggregate methods as a plain `DateTimeOffset` parameter (e.g. `task.Move(status, userId, now)`, `comment.SoftDelete(now)`). Library clocks are routed through it too: access-token lifetimes via `JwtLifetime.Validator` (the bearer options' `LifetimeValidator`), in-memory cache expiry via `MemoryCacheOptions.Clock` = `TimeProviderSystemClock`. Tests use `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing` (the acceptance suite: its own offset `TestClock`). Production registers `TimeProvider.System` as a singleton. |
| EF Core | `AppDbContext` injected into handlers via `IAppDbContext` (raw `DbSet`s, no wrapper layer) | No leaky abstraction; lets Application avoid referencing Infrastructure, and unit tests substitute an EF InMemory context; integration tests cover the real providers |
| Soft deletes | `IsDeleted` / `DeletedAt` + global EF Core query filter | No data loss; filter applied transparently |
| Concurrency | `RowVersion` token + ETag / `If-Match` header | End-to-end optimistic concurrency; `409 Conflict` on collision |
| Domain events | Outbox pattern (DB + background job) | Reliable delivery without distributed transactions |
| Observability | Serilog + `X-Correlation-ID` + request logging middleware | Full per-request traceability across logs and responses |
| Secrets | User Secrets (dev) → GitHub Actions Secrets (CI) → env vars (prod) | Standard .NET approach; nothing in Git |
| Docs | .NET 10 built-in OpenAPI + Scalar UI | No Swashbuckle dependency; modern interactive UI |

---

## Code style expectations

- **Always produce complete, compilable C# code** — no partial snippets, no pseudocode, no `// TODO: implement`
  - Exception: `TODO(human)` placeholders the owner explicitly asks for in learning mode — learning mode wins
- Separate `IEntityTypeConfiguration<T>` classes for all EF Core entity configuration — never inline in `OnModelCreating`
- Explicit and readable over clever: prefer clarity at the call site over concise one-liners
- XML doc comments on all public API surface: controllers, DTOs, public interfaces
- No Data Annotations on domain entities — use EF Core Fluent API exclusively
- `DbUpdateConcurrencyException` must be caught in command handlers and translated to `409 Conflict` with a Problem Details body
- Any `OrderBy`/`OrderByDescending` on a paginated, capped, or otherwise client-visible list query must end with `.ThenByStableId()` (`Ordinis.Application.Common.EntityQueryableExtensions`) — SQL gives no guaranteed order for ties on the primary sort key, so without this, which rows land on which page (or inside vs. just outside an embed cap) can vary between otherwise-identical requests

---

## Solution quality expectations

> Optional — apply only when not in learning mode.

- Apply SOLID principles and Clean Architecture guidelines; call them out explicitly in suggestions
- Always recommend the optimal solution for the given context, not just the first viable one
- When multiple valid approaches exist, present them with concise pros/cons before recommending one
- Call out trade-offs explicitly (simplicity vs. flexibility, performance vs. maintainability, etc.)
- If the approach in BUILD_PLAN.md is suboptimal for a specific task, flag it and explain why — then proceed with the agreed approach unless asked to deviate

---

## REST features in scope

- Full CRUD on all resources
- Resource relationship endpoints (`GET /projects/{id}/tasks`, `GET /tasks/{id}/comments`)
- Filtering, sorting, pagination, sparse fields, search
- State transition endpoints (`POST /tasks/{id}/move`, `/assign`, `/close`, `/reopen`)
- HATEOAS (`_links` on task and project responses)
- Optimistic concurrency via ETags and `If-Match`
- Idempotency keys on POST endpoints (`Idempotency-Key` header)
- API versioning (`/api/v1`, `/api/v2`)
- Problem Details error responses (RFC 9457) across all endpoints
- Rate limiting (ASP.NET Core built-in middleware)
- Response caching headers
- Webhooks (fire on task events)
- Audit log endpoints

---

## How to work on tasks

> Prompt pattern below is optional — apply only when not in learning mode.

Prompt pattern:

> **"Let's work on Phase X — [task description]"**

Examples:
- *"Let's work on Phase 2 — define the Task aggregate root"*
- *"Let's work on Phase 4 — Task commands and validators"*
- *"Let's work on Phase 5 — configure dual-provider DbContext"*
- *"Let's work on Phase 7 — implement ETags and If-Match"*
- *"Let's work on Phase 8 — JWT + refresh token flow"*

You can also paste existing code and ask to review, extend, or debug it
in the context of a specific phase or task.

Before starting any task, check `BUILD_PLAN.md` for phase dependencies
to confirm prerequisites are satisfied.

---

## Conventions (copy the example)

- One file per use case: `sealed record` command/query + `internal sealed` handler + validator, marked `// Command` `// Handler` `// Validator`. See `Application/Tasks/Commands/MoveTask.cs`
- Handlers: primary constructor, inject `IAppDbContext` (+ `TimeProvider`), `HandleAsync(..., CancellationToken)`, token passed to every EF call. Same file
- DI: handlers registered by hand per feature (`AddTaskHandlers`); validators by assembly scan. See `Application/Tasks/TaskServiceExtensions.cs`
- Errors: throw `NotFoundException` / `ConcurrencyException` / `ValidationException` / `DomainException`; `Api/Common/GlobalExceptionMiddleware.cs` maps them to Problem Details (404/409/422/401/500). `If-Match` is checked via `ConcurrencyGuard.EnsureMatch`
- Controllers: `sealed`, `[ApiController][Authorize][Route("api/v1/...")]`, inject `IDispatcher` + `ICurrentUserService`; acting user always comes from `ICurrentUserService`, never from client input. See `Api/Tasks/TasksController.cs`
- Logging: `ILogger` structured templates (`{Name}` placeholders, no string interpolation). See `Api/Common/RequestLoggingMiddleware.cs`
- Style: `.editorconfig` — file-scoped namespaces, Allman braces, `_camelCase` private fields, LF line endings
- Unit tests: `Method_Scenario_Expected`, xUnit `[Fact]`, `TestDbContextFactory` (EF InMemory), builders in `Common/Builders`, `FakeTimeProvider`. See `UnitTests/Application/Tasks/Commands/MoveTaskHandlerTests.cs`
- Integration tests: `<X>ControllerTests(OrdinisApiFactory f) : IntegrationTestBase(f)`, `Action_Condition_ReturnsNnn`. See `IntegrationTests/Tasks/TasksControllerTests.cs`; guide: `docs/INTEGRATION_TESTS.md`
- Acceptance: unmet behaviour tagged `@gap` + `# GAP-nn` (register in `tests/Ordinis.AcceptanceTests/README.md`)

---

## Do not

- Hand-edit generated migrations, `*.Designer.cs`, or `AppDbContextModelSnapshot.cs`; never edit an already-applied migration (docs/MIGRATIONS.md)
- Edit `*.feature.cs` (Reqnroll-generated at build, gitignored)
- Put secrets in `appsettings*.json` or commit `.env`; secrets go in User Secrets / env vars
- Touch build/runtime output: `bin/`, `obj/`, `BenchmarkDotNet.Artifacts/`, `test-results/`, `**/App_Data/` (uploaded files)

---

## High-risk areas (review line by line)

- Auth: `Infrastructure/Security/*` (JWT, refresh tokens, `TokenPrincipalRevalidator`, `PasswordHasher`, `Authorization/`), `Api/MinimalApis/AuthEndpoints.cs`, `Api/Common/JwtLifetime.cs`, `ResourceHidingAuthorizationResultHandler.cs`
- Tenant isolation / access: `Application/Common/ProjectAccessQueries.cs`, `OrganizationAdminGuard.cs`, `TaskContainerGuard.cs`
- Concurrency: `ConcurrencyGuard`, `Api/Common/ConcurrencyTokenMiddleware.cs`, every `DbUpdateConcurrencyException` catch
- Idempotency: `Api/Common/IdempotencyMiddleware.cs`, `IIdempotencyStore`
- Outbox + webhooks (SSRF): `Persistence/OutboxDispatcherJob.cs`, `Infrastructure/Webhooks/*` (esp. `WebhookUrlGuard.cs`)
- File storage (path handling): `Infrastructure/FileStorage/LocalFileStorageService.cs`
- Raw SQL: Dapper in `Application/Projects/Queries/GetProjectAudit.cs`
- Schema: migrations + model snapshots (both providers must stay in step)
- Rate limiting: `Api/Common/RateLimitPartitioner.cs`
