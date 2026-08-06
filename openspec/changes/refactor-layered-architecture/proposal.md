## Why

The project is a single, flat ASP.NET Core Web API (`HackerRank1`) where controllers, services, entities, the EF Core context, and DTOs are mixed together: entities (`Book`, `Library`) live inside `Data/LibraryContext.cs`, services are bound directly to `LibraryContext`, namespaces are inconsistent (`LibraryService.WebAPI.*` vs `HackerRank1.*`), and the "layers" exist only as loose folders. This makes business rules, persistence, and HTTP concerns entangled, hard to test in isolation, and inconsistent with standard .NET N-Layer structure.

## What Changes

This change reorganizes the code into a single-project layered architecture (Presentation / Application / Domain / Infrastructure) using clear folders and namespaces, introducing repository interfaces so services no longer depend directly on `LibraryContext`, and DTOs so controllers stop exposing persistence entities. **Runtime behavior and endpoints are preserved exactly** (per decision: no stubbed method is completed, no route/status-code changes). This change supersedes the earlier `migration-n-layer-architecture` proposal (removed).

- Reorganize the `HackerRank1` project into layered folders: `Presentation/Controllers`, `Application/{DTOs,Interfaces,Services}`, `Domain/{Entities,Interfaces}`, `Infrastructure/{Data,Repositories,Migrations}`.
- **BREAKING (compile-time only)** — normalize namespaces to a single `LibraryService.*` root per layer (e.g., `LibraryService.Application.Services`, `LibraryService.Domain.Entities`, `LibraryService.Infrastructure.Repositories`); all `using`s updated. Project/assembly name and routes unchanged.
- Move `Book` and `Library` entities out of `Data/LibraryContext.cs` into `Domain/Entities`, keeping them independent of ASP.NET Core and EF configuration.
- Introduce repository interfaces (`IRepository<T>` base plus `ILibraryRepository`/`IBookRepository`) in `Domain/Interfaces` and their EF Core implementations in `Infrastructure/Repositories`; service implementations in `Application/Services` depend on these interfaces, not on `LibraryContext`.
- Introduce DTOs at the controller boundary (`LibraryDto`/`BookDto` mapping from `Library`/`Book`) with **manual mapping** (no mapping library) so controllers expose DTOs, not persistence entities.
- Move `LibraryContext`, EF Core + Npgsql/Supabase configuration, and migrations into `Infrastructure/Data`. Keep EF Core, Npgsql, Swagger, and DI registrations in `Startup.cs` unchanged in behavior.
- Move `AuthenticationService`, `TokenGenerator`, `JwtSettings` into the appropriate layers (Infrastructure/Domain as applicable) with namespace updates only.
- Update `LibraryService.Integration.Test` project reference/usings so it still builds and passes; no assertion changes. The orphaned `IntegrationTest/` (net6) folder is left untouched (out of scope).
- No changes to `appsettings.json` contents; the committed connection string is left exactly as-is (not removed, not re-committed as a new secret).

## Capabilities

### New Capabilities

- `layered-architecture`: Requirements defining the four-layer structure, dependency direction (inward toward Domain/Application abstractions), controller/service/repository responsibilities, DTO usage at the HTTP boundary, and preservation of the existing EF schema/migration.

### Modified Capabilities

None (no existing specs; no behavioral requirement of the running API changes).

## Impact

- **Code/structures**: `HackerRank1/` folders and namespaces reorganized; `Data/LibraryContext.cs` split (entities → `Domain/Entities`, context → `Infrastructure/Data`); services refactored to consume repository interfaces; controllers updated to use DTOs.
- **New files**: repository interfaces + implementations, DTOs, and updated service interfaces/implementations.
- **Existing behavior**: all HTTP routes, request/response bodies, status codes, and the `InitialCreate` migration/schema are preserved; the DB is not recreated, renamed, or deleted.
- **Dependencies**: unchanged package set (EF Core 8.0.2, Npgsql 8.0.2, JWT, Swagger, Newtonsoft.Json). No new NuGet dependencies (manual mapping).
- **Tests**: `LibraryService.Integration.Test` references/usings updated; assertions unchanged.
- **Supersedes**: `migration-n-layer-architecture` change removed.