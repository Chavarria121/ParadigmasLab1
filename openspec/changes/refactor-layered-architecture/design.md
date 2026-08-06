## Context

See proposal.md - Why. Current state that shapes the approach:

- Single ASP.NET Core Web API project `HackerRank1` (SDK `Microsoft.NET.Sdk.Web`, targets **net8.0**, EF Core **8.0.2**, Npgsql **8.0.2**), hosting a Supabase PostgreSQL database. Despite the README stating ".NET 6", the codebase is net8.0 in every csproj — the design keeps net8.0.
- Entities `Book`/`Library` are currently defined **inside** `Data/LibraryContext.cs` (not in `Entities/`, which only holds `JwtSettings`).
- Namespaces are inconsistent: `LibraryService.WebAPI.Data/Services/DTO/Controllers` and `HackerRank1.DTO/Entities/Helpers/Services/Controllers`.
- Services (`LibrariesService`, `BooksService`) are bound directly to `LibraryContext`; `AuthenticationService` is hardcoded (`admin`/`1234`).
- Several methods are stubs throwing `NotImplementedException`; controllers are missing the DELETE library / POST book endpoints. **Decision: behavior preserved exactly — stubs stay, no new endpoints.**
- Existing integration test (`LibraryService.Integration.Test`) uses `WebApplicationFactory<Program>` + `Startup` and swaps in an in-memory `LibraryContext` via DI; assertions must stay unchanged.
- A committed Supabase connection string (including password) exists in `appsettings.json`. **Constraint:** it is left unchanged and must not be re-committed/leaked anywhere else.

## Goals / Non-Goals

**Goals:**
- Single-project N-Layer structure: `Presentation`, `Application`, `Domain`, `Infrastructure` folders with normalised `LibraryService.<Layer>` namespaces and dependencies pointing inward.
- Controllers only handle HTTP concerns; no business logic, no direct EF; they bind DTOs and return DTOs.
- Application services coordinate use cases and depend on repository interfaces (never directly on `LibraryContext`).
- Domain entities (`Library`, `Book`) framework-independent; one-to-many Library→Books preserved.
- Infrastructure owns `LibraryContext`, EF config, migrations, and repository implementations.
- Everything registered via DI; existing registrations/lifetimes preserved; behavior and JSON payloads unchanged; `dotnet build` and existing tests pass.

**Non-Goals:**
- No completed stubs, no new routes, no status-code or payload changes.
- No framework downgrade (stays net8.0 / EF Core 8).
- No mapping library (manual mapping only), no repository "generic service" layer beyond what's needed.
- No new secret-handling tooling; `appsettings.json` contents are untouched.
- The orphaned `IntegrationTest/` (net6) folder is left alone (out of scope).

## Decisions

**D1. DTOs at the boundary (reuse existing form types).**
Controllers will expose DTOs, not persistence entities. The existing `BookForm`/`LibraryForm`/`User` (in `DTO/`) already declare the exact JSON shape and are referenced by the integration tests, so they are reused and relocated to `Application/DTOs` rather than inventing new `BookDto`/`LibraryDto` types. Properties are kept byte-for-byte identical so camelCase JSON output is unchanged.
- *Alternative:* brand-new `BookDto`/`LibraryDto`. Rejected — duplicates existing, correctly-shaped types and adds churn.

- **D1a. Mapping** is manual (a small static `Mapper`/extension in Application, or inline in controllers using the existing form types), converting entity → DTO at the controller layer so services keep returning domain entities. No AutoMapper.

- **D2. Repository pattern, thin and faithful.**
Domain declares minimal repository contracts (`IRepository<T>` base plus `ILibraryRepository` and `IBookRepository`) with method shapes mirroring the **current** service operations exactly (e.g. `Get(int[] ids)`, `Add`, `AddRange`, `Update`, `Delete`; `IBookRepository.GetByLibrary(int libraryId, int[] ids)`, `Add`, `Update`, `Delete`) so no behavioral signature drifts. Infrastructure implements them over EF Core (`EFLibraryRepository`, `EFBookRepository`). Services in Application consume these interfaces instead of `LibraryContext`.
- *Alternative: generic `IRepository<T>` used everywhere with UoW.* Rejected — the existing services have specific shapes; a thin per-entity repository minimises risk. The generic base is retained purely as the shared contract.

- **D3. Namespace normalization (`LibraryService.*`).**
One root per layer, no reserved compression of existing names:
  - `LibraryService.WebAPI` (Program, Startup — unchanged namespace so `WebApplicationFactory<Program>`/`Startup` keep working) and `.Controllers`.
  - `LibraryService.Application` (`.Interfaces`, `.Services`, `.DTOs`).
  - `LibraryService.Domain` (`.Entities`, `.Interfaces`).
  - `LibraryService.Infrastructure` (`.Data`, `.Repositories`, `.Migrations`).
All `using`s across source and the test project are updated. This is a compile-time only change; assembly name stays `HackerRank1` (minimal change, matches project reference in tests).

- **D4. DI registrations preserved.** `Startup.ConfigureServices` imports the new namespaces and otherwise keeps the same sequence: `AddSingleton(jwtSettings)`, `AddScoped<IAuthenticationService, AuthenticationService>`, JWT bearer, authorization, CORS, `AddTransient` for libraries/books services, `AddDbContextPool<LibraryContext>`, controllers, Swagger. Adds repository registrations (`AddScoped` for each concrete repository). `db.Database.Migrate()` in `Configure` stays.

- **D5. Auth lives in the layers.** `IAuthenticationService` and its implementation move to Application; `TokenGenerator` (JWT util) and `JwtSettings` move to Infrastructure. AuthController stays in Presentation, only referencing Application/Infrastructure types.

## Risks / Trade-offs

- [Entities moved out of `LibraryContext.cs` change DbSet discovery subtly] → Keep entity namespaces/EF configurations identical; the `DbSet<Library> Libraries`/`DbSet<Book> Books` declarations resolve to the relocated classes. Build + `dotnet ef migrations list` verifies the snapshot is unchanged; **do not regenerate any migration**.
- [Moving migrations to `Infrastructure/Data` breaks `dotnet ef` target discovery] → Migrate call in Startup uses the DI context; if `dotnet ef` can't find the context, add an `IDesignTimeDbContextFactory` in Infrastructure pointing to the Supabase connection string.
- [DTO swap silently changes JSON shape] → DTOs keep identical property names/types; verified against existing integration tests (anchored status codes) and manual Swagger inspection of payloads.
- [Rebinding services to repositories alters query behavior] → Repository methods replicate the exact `AsQueryable()`/`Where`/`ToListAsync()` calls currently in each service; any filtering/ordering is copied verbatim.
- [Credential exposure] → No new file references the Supabase connection string; hands-off `appsettings.json`. Design/tasks documentation refers to "Supabase connection string" without values.
- [Swap to a singleton `LibraryContext` in tests breaks with repos] → Repositories are scoped and injected; test infra swaps a singleton context still injected by DI, so scoped repos resolve the swapped instance; assertions unchanged. If pool/scope mismatch surfaces, tests are re-verified (reference update only, no assertion edits).

## Migration Plan

1. Create the four folder trees and move files (namespace-first, then project references compile).
2. Split `Data/LibraryContext.cs` → `Domain/Entities/{Library,Book}.cs`; relocate `LibraryContext` → `Infrastructure/Data`; move migrations to `Infrastructure/Data/Migrations`.
3. Add repository interfaces (Domain) and EF implementations (Infrastructure); rewire `LibrariesService`/`BooksService` to depend on repos.
4. Move DTOs to `Application/DTOs`; update controllers to bind/return DTOs with manual mapping.
5. Move auth (service→Application, TokenGenerator/JwtSettings→Infrastructure); update `Startup` registrations (add repo scopes) — no DB/schema change.
6. Update `LibraryService.Integration.Test` project references/usings.
7. Verify: `dotnet build`, `dotnet test`, `dotnet ef migrations list` (unchanged model), manual Swagger smoke of existing endpoints and payloads.

**Rollback:** pure code move + rename, fully recoverable via `git revert`; remote Supabase schema/data untouched. No migration-run against the database; `Migrate()` only applies pre-existing `InitialCreate` (already applied).

## Open Questions

- None for the spec/approach/tasks. (Minor intra-file organization, e.g., exact static mapper class name/location, is decided during implementation without affecting the architecture.)