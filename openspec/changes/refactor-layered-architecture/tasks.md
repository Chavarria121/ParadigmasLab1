# File & Folder Inventory

Target layer tree within the `HackerRank1/` project (single project, assembly name unchanged):

```
HackerRank1/
├── Presentation/                       (namespace LibraryService.WebAPI)
│   └── Controllers/
│       ├── AuthController.cs             [moved: Controllers/AuthController.cs]
│       ├── BooksController.cs           [moved: Controllers/BooksController.cs]
│       └── LibrariesController.cs       [moved: Controllers/LibrariesController.cs]
├── Application/                        (namespace LibraryService.Application)
│   ├── DTOs/
│   │   ├── BookForm.cs                 [moved: DTO/BookForm.cs]
│   │   ├── LibraryForm.cs              [moved: DTO/LibraryForm.cs]
│   │   └── User.cs                     [moved: DTO/User.cs]
│   ├── Interfaces/
│   │   ├── IBooksService.cs            [moved & split: Services/BookService.cs]
│   │   ├── ILibrariesService.cs        [moved & split: Services/LibraryService.cs]
│   │   └── IAuthenticationService.cs   [moved: Services/AuthenticationService.cs]
│   ├── Mapping/
│   │   └── BookFormMapper.cs           [created]
│   │   └── LibraryFormMapper.cs        [created]
│   └── Services/
│       ├── BooksService.cs             [moved: Services/BookService.cs - impl)]  (.cs)
│       ├── LibrariesService.cs         [moved: Services/LibraryService.cs]
│       └── AuthenticationService.cs    [moved: Services/AuthenticationService.cs - impl)]
├── Domain/                             (namespace LibraryService.Domain)
│   ├── Entities/
│   │   ├── Book.cs                     [created - extracted from Data/LibraryContext.cs]
│   │   └── Library.cs                  [created - extracted from Data/LibraryContext.cs]
│   └── Interfaces/
│       ├── IRepository.cs              [created - generic base contract]
│       ├── ILibraryRepository.cs       [created]
│       └── IBookRepository.cs          [created]
├── Infrastructure/                     (namespace LibraryService.Infrastructure)
│   ├── Data/
│   │   ├── LibraryContext.cs           [moved: Data/LibraryContext.cs - context only]
│   │   ├── JwtSettings.cs              [moved: Entities/JwtSettings.cs]
│   │   └── Migrations/                 [moved: Migrations/*]
│   │       ├── 20260528004745_InitialCreate.cs
│   │       ├── 20260528004745_InitialCreate.Designer.cs
│   │       └── LibraryContextModelSnapshot.cs
│   ├── Repositories/
│   │   ├── EFLibraryRepository.cs      [created - impl of ILibraryRepository]
│   │   └── EFBookRepository.cs         [created - impl of IBookRepository]
│   └── Helpers/
│       └── TokenGenerator.cs           [moved: Helpers/TokenGenerator.cs]
├── Program.cs                          [unmodified behavior; using updates]
├── Startup.cs                          [modified: usings + repository DI registrations]
└── appsettings.json                    [UNTOUCHED - no secret change, no re-commit]
```

Removed/renamed:
- `Data/LibraryContext.cs` → removed (entities split out; context body relocated to Infrastructure).
- `Services/LibraryService.cs`, `Services/BookService.cs`, `Services/AuthenticationService.cs` → removed (replaced by Application interfaces + service impls).
- `DTO/*`, `Entities/JwtSettings.cs`, `Helpers/TokenGenerator.cs` → relocated.
- `Migrations/*` → relocated to Infrastructure/Data/Migrations (source move only, no regeneration).

Modified but not newly created/moved:
- `LibraryService.Integration.Test.csproj` and `IntegrationTest.cs` → project reference/using updates only (no assertion changes).
- `Startup.cs` → namespace usings + repository registration lines.

---

# Implementation Tasks

## 1. Domain layer

- [ ] 1.1 Create `Helpers/Data/LibraryContext.cs` split: extract `Library` class into `Domain/Entities/Library.cs` (namespace `LibraryService.Domain.Entities`), remove from context file
- [ ] 1.2 Extract `Book` class into `Domain/Entities/Book.cs` (namespace `LibraryService.Domain.Entities`, preserving the `LibraryId` FK and `virtual Library Library` navigation)
- [ ] 1.3 Create `Domain/Interfaces/IRepository.cs` with the generic contract (ids-filtered `Get`, `Add`, `AddRange`, `Update`, `Delete`)
- [ ] 1.4 Create `Domain/Interfaces/ILibraryRepository.cs` inheriting the generic base with library-specific `Get(int[] ids)`
- [ ] 1.5 Create `Domain/Interfaces/IBookRepository.cs` with `GetByLibrary(int libraryId, int[] ids)`, `Add`, `Update`, `Delete`
- [ ] 1.6 Verify Domain has no EF Core, ASP.NET Core, or Web references (namespace/using check + build)

## 2. Application layer

- [ ] 2.1 Move `DTO/User.cs`, `DTO/BookForm.cs`, `DTO/LibraryForm.cs` into `Application/DTOs/` (namespaces `LibraryService.Application.DTOs`); keep property names and JsonProperty attributes unchanged
- [ ] 2.2 Create `Application/Interfaces/ILibrariesService.cs` and `IBooksService.cs` with the **current** public method signatures; move `IAuthenticationService` to `Application/Interfaces`
- [ ] 2.3 Create `Application/Services/LibrariesService.cs` and `BooksService.cs` that depend on `ILibraryRepository`/`IBookRepository` (not `LibraryContext`), preserving exact query behavior
- [ ] 2.4 Create `Application/Services/AuthenticationService.cs` (implementation) depending on nothing but the DTO; preserve hardcoded `admin`/`1234` behavior
- [ ] 2.5 Create `Application/Services/BookFormMapper.cs` and `LibraryFormMapper.cs` for manual entity→DTO/→entity conversion (no mapping library)

## 3. Infrastructure layer

- [ ] 3.1 Move `LibraryContext` into `Infrastructure/Data/LibraryContext.cs` (namespace `LibraryService.Infrastructure.Data`), `DbSet<Library> Libraries` / `DbSet<Book> Books` now resolve from Domain; no model change
- [ ] 3.2 Move `Entities/JwtSettings.cs` → `Infrastructure/Data/JwtSettings.cs` and `Helpers/TokenGenerator.cs` → `Infrastructure/Helpers/TokenGenerator.cs` (namespace updates)
- [ ] 3.3 Move `Migrations/*` (3 files) into `Infrastructure/Data/Migrations/` unchanged; verify the `LibraryContextModelSnapshot` still matches the model
- [ ] 3.4 Create `Infrastructure/Repositories/EFLibraryRepository.cs` implementing `ILibraryRepository` over `LibraryContext` with async EF calls (verbatim `AsQueryable()/Where/ToListAsync()/SingleAsync`)
- [ ] 3.5 Create `Infrastructure/Repositories/EFBookRepository.cs` implementing `IBookRepository` with async EF calls
- [ ] 3.6 Verify Infrastructure references only Application/Domain (no web SDK packages)

## 4. Presentation layer

- [ ] 4.1 Move `Controllers/*` to `Presentation/Controllers/` (namespace `LibraryService.WebAPI.Controllers`); update `using` imports
- [ ] 4.2 Update `LibrariesController` to bind/return `LibraryForm` (via `LibraryFormMapper`) instead of `Library`; keep all routes, status codes, and 404 behavior identical
- [ ] 4.3 Update `BooksController.GetAll` to return `BookForm` via `BookFormMapper`; keep `[Authorize]`, route, and 200/404 behavior identical
- [ ] 4.4 Update `AuthController` to use `IAuthenticationService` + `User` DTO + `TokenGenerator` from the new namespaces; keep `/login` behavior identical
- [ ] 4.5 Update `Program.cs` and `Startup.cs` `using`s for new namespaces
- [ ] 4.6 Add repository DI registrations in `Startup.ConfigureServices` (`AddScoped` for `EFLibraryRepository`, `EFBookRepository`); leave all other registrations/lifetimes unchanged; keep `db.Database.Migrate()` in `Configure`

## 5. Tests & cleanup

- [ ] 5.1 Update `LibraryService.Integration.Test` project file to the new project reference (assembly unchanged so likely no csproj edit) and fix `using` for `LibraryContext`, `Book`, `Library`, DTOs
- [ ] 5.2 Verify test asserts `StatusCode`s are unchanged (do not edit assertions)
- [ ] 5.3 Remove now-empty/moved source files (old `Data/LibraryContext.cs` entity classes, `Services/*`, `DTO/*`, `Entities/`, `Helpers/` as applicable) — no dead code left behind
- [ ] 5.4 Grep repo for any `HackerRank1.*` / old-namespace references remaining

## 6. Verification

- [ ] 6.1 `dotnet build` on the solution — clean
- [ ] 6.2 `dotnet test` on `LibraryService.Integration.Test` — all pass (no assertion edits)
- [ ] 6.3 `dotnet ef migrations list` — confirms `InitialCreate` present with unchanged id/snapshot; no new migration generated
- [ ] 6.4 Manual Swagger smoke: confirm Swagger UI loads; hit `GET api/libraries`, `GET api/libraries/{id}/books` and confirm payloads/status codes unchanged
- [ ] 6.5 Confirm `appsettings.json` connection string/password not present in any new/edited file or commit
- [ ] 6.6 If design-time context discovery fails for `dotnet ef`, add `IDesignTimeDbContextFactory` in Infrastructure (do not alter the model or generate a migration)