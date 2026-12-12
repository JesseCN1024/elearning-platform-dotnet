# E-Learning Platform (.NET 9 Full-Stack)

A full-stack e-learning management platform built with **.NET 9**, **Clean Architecture**, **ASP.NET Core Web API**, and **ASP.NET Core MVC**. Supports learner course discovery, enrollment, structured lessons/materials, interactive quizzes, progress tracking, and full administrative management.

## Highlights

- **Backend Scope:** 17 REST API controllers and 75 HTTP endpoint actions following Clean Architecture (`Domain`, `Application`, `Infrastructure`, `WebAPI`).
- **Frontend Scope:** ASP.NET Core MVC web application (`7` public learner controllers + `9` admin management controllers).
- **Automated Testing:** 740 passing unit tests (`89.2%` line coverage, `80.6%` branch coverage) with xUnit, Moq, and FluentAssertions, plus dedicated integration and UI automation test projects.
- **Performance & Reliability:** Hybrid L1/L2 caching with **FusionCache + Redis**, structured logging with **Serilog**, **FluentValidation**, global exception middleware, **JWT + Refresh Token** auth, and **Cloudinary** media storage.

## Architecture

```mermaid
flowchart LR
    Browser["Learner / Admin Browser"] --> UI["ELearningUI\n(ASP.NET Core MVC)"]
    UI --> API["ELearningAPI.WebAPI\n(17 Controllers, Scalar OpenAPI)"]
    API --> App["ELearningAPI.Application\n(Services, DTOs, FluentValidation, AutoMapper)"]
    App --> Domain["ELearningAPI.Domain\n(Entities & Interfaces)"]
    App --> Infra["ELearningAPI.Infrastructure\n(EF Core, Identity, Repositories)"]
    Infra --> SQL["SQL Server"]
    Infra --> Redis["Redis (FusionCache)"]
    Infra --> Cloud["Cloudinary & SMTP"]
```

## Core Features

- **Authentication & RBAC:** Registration, email confirmation, JWT access + refresh tokens, password reset, and Learner/Admin role-based access control.
- **Course & Category Management:** Browsing, filtering, slug-based routing, and full CRUD for courses, sections, and categories.
- **Lessons & Materials:** Structured lesson delivery, downloadable lesson materials, and completion/progress tracking.
- **Quizzes & Assessments:** Multi-question quizzes with answer submission and grading workflows.
- **Admin Dashboard:** Dedicated admin portal for managing users, courses, sections, lessons, quizzes, tags, and learning materials.

## Tech Stack

- **Backend:** .NET 9, C# 13, ASP.NET Core Web API, Entity Framework Core, SQL Server
- **Frontend:** ASP.NET Core MVC, Razor Views, Bootstrap/CSS, JavaScript
- **Caching & Messaging:** FusionCache, StackExchange.Redis, MailKit (SMTP)
- **Validation, Mapping & Docs:** FluentValidation, AutoMapper, Scalar OpenAPI
- **Storage & Logging:** Cloudinary, Serilog (structured JSON logs)
- **Testing & DevOps:** xUnit, Moq, FluentAssertions, Respawn, Docker Compose

## Repository Structure

```text
├── ELearningAPI/
│   ├── src/
│   │   ├── ELearningAPI.Domain/          # Entities, enums, repository interfaces
│   │   ├── ELearningAPI.Application/     # Services, DTOs, validators, mappings
│   │   ├── ELearningAPI.Infrastructure/  # EF Core DbContext, Identity, Redis, Cloudinary, Email
│   │   └── ELearningAPI.WebAPI/          # REST controllers, middleware, Scalar docs
│   └── test/
│       ├── ELearningAPI.UnitTest/        # 740 passing unit tests (~89.2% line coverage)
│       └── ELearningAPI.IntegrationTest/ # Integration test suite
├── ELearningUI/
│   ├── src/WebApp/                       # ASP.NET Core MVC (Learner + Admin areas)
│   └── test/
│       ├── ELearningUI.UnitTest/         # MVC controller & service unit tests
│       └── ELearningUI.AutomationTests/  # End-to-end UI automation tests
└── docker-compose.yml                    # Containerized API + MVC WebApp setup
```

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- SQL Server (local or Docker)
- Redis (optional for distributed cache; configurable in `appsettings.Development.json`)

### 1. Configure Local Settings

Update placeholders in `ELearningAPI/src/ELearningAPI.WebAPI/appsettings.Development.json` (or use `dotnet user-secrets`) for:
- `ConnectionStrings:DefaultConnection` (SQL Server)
- `Jwt:Key`
- `EmailConfiguration` (SMTP)
- `Cloudinary` (media storage)
- `Redis` (optional cache)

### 2. Apply Database Migrations

```bash
cd ELearningAPI/src/ELearningAPI.Infrastructure
dotnet ef database update --startup-project ../ELearningAPI.WebAPI
```

### 3. Run API and Web UI

```bash
# Terminal 1 — Backend API (https://localhost:7175, Scalar docs at /scalar)
cd ELearningAPI/src/ELearningAPI.WebAPI
dotnet run

# Terminal 2 — MVC Web UI
cd ELearningUI/src/WebApp
dotnet run
```

### 4. Run Unit Tests

```bash
dotnet test ELearningAPI/test/ELearningAPI.UnitTest/ELearningAPI.UnitTest.csproj
dotnet test ELearningUI/test/ELearningUI.UnitTest/ELearningUI.UnitTest.csproj
```

For detailed endpoint specifications, see [ELearningAPI/README.md](ELearningAPI/README.md).
