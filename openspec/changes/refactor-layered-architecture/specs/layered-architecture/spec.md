## Purpose

Defines the architectural and structural requirements for reorganizing the library service into a layered architecture while preserving its existing behavior, API contract, and database schema.

## ADDED Requirements

### Requirement: Preserved API behavior
The system MUST preserve all existing HTTP endpoints, request/response payloads, and status codes across the refactor. No route, payload shape, or status code SHALL change.

#### Scenario: Existing endpoints unchanged
- **WHEN** any existing route (`GET|POST|PUT api/libraries/...`, `GET api/libraries/{libraryId}/books`) is invoked after the refactor
- **THEN** the response status code and JSON payload are identical to the pre-refactor behavior

#### Scenario: Missing-resource handling unchanged
- **WHEN** a library that does not exist is requested
- **THEN** the response matches the pre-refactor behavior (e.g., `404 Not Found` where the original controller returned it)

### Requirement: Four-layer architecture
The system SHALL organize code into four layers: Presentation, Application, Domain, and Infrastructure. Controllers SHALL only handle HTTP concerns and MUST NOT contain business logic or direct Entity Framework queries. Application services SHALL coordinate application operations and MUST depend on repository interfaces rather than directly on the data context. Entities SHALL reside in the Domain layer, independent of ASP.NET Core, Entity Framework configuration, and controllers. Entity Framework configuration, the data context, migrations, and repository implementations SHALL reside in the Infrastructure layer.

#### Scenario: Controllers remain thin
- **WHEN** a Presentation controller is inspected
- **THEN** it contains no business rules and no direct Entity Framework operations; it only binds input, calls services, and produces HTTP responses

#### Scenario: Services use repository abstractions
- **WHEN** an Application service is inspected
- **THEN** it depends on repository abstractions and does not construct or consume the data context directly

#### Scenario: Entities are framework-independent
- **WHEN** the Domain entities are inspected
- **THEN** they have no reference to ASP.NET Core, Entity Framework, controllers, or infrastructure types

### Requirement: DTO boundary at the HTTP layer
The system SHALL expose DTOs at the HTTP boundary instead of persistence entities. Controllers MUST NOT expose or accept persistence entities directly.

#### Scenario: Controllers use DTOs
- **WHEN** a controller action is invoked
- **THEN** request bodies bind to DTOs and response bodies serialize DTOs rather than entity types

### Requirement: Dependency injection registration
The system SHALL register the data context, application services, and repositories through dependency injection in the composition root.

#### Scenario: Dependencies resolve at startup
- **WHEN** the application starts with the refactored registrations
- **THEN** controllers, services, and repositories resolve from the DI container and the application starts successfully

### Requirement: Schema and migration preservation
The system SHALL preserve the existing database schema and the `InitialCreate` migration. The schema MUST NOT be recreated, renamed, or deleted.

#### Scenario: Migration list unchanged
- **WHEN** `dotnet ef migrations list` is run after the refactor
- **THEN** the `InitialCreate` migration is still present with the same id and model snapshot

#### Scenario: Existing data intact
- **WHEN** the application connects to the existing Supabase-hosted PostgreSQL database
- **THEN** the existing `Libraries` and `Books` tables retain their structure and data, and no DDL is executed that recreates, renames, or drops them

### Requirement: Library–Book relationship preserved
The system SHALL preserve the relationship where a Library contains many Books and each Book belongs to exactly one Library.

#### Scenario: Relationship enforced
- **WHEN** a book is queried within a library
- **THEN** the book still resolves to its library through the existing foreign key and the schema keeps the one-to-many relationship

### Requirement: Build and tests remain green
The system SHALL build successfully after the refactor, and the existing integration tests SHALL continue to pass with no assertion changes.

#### Scenario: Solution builds
- **WHEN** `dotnet build` runs on the solution
- **THEN** the build completes without errors

#### Scenario: Integration tests pass
- **WHEN** the existing integration tests run
- **THEN** they pass with no changes to assertions or expected status codes
