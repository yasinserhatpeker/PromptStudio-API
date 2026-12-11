# PromptStudio API

The backend for **PromptStudio**, a Chrome extension that lets you save, organize and reuse prompts across ChatGPT, Claude and Gemini.

Built with **ASP.NET Core 9**, Entity Framework Core and PostgreSQL. The extension lives in [PromptStudio-UI](https://github.com/yasinserhatpeker/PromptStudio-UI).

## Features

- **Prompts:** create, update, delete and list your saved prompts, with optional tags.
- **Collections:** group prompts into named collections.
- **Authentication:** registration and login with JWT access tokens and refresh tokens; passwords are hashed with BCrypt.
- **Per-user data:** every prompt and collection belongs to the signed-in user, and protected endpoints require a valid token.
- **CORS** configured for the browser extension.
- **Logging** with Serilog.

## Architecture

```
PromptStudio.Domain          # Entities: User, Prompt, PromptCollection, RefreshToken
PromptStudio.Application     # DTOs, service interfaces, AutoMapper profiles
PromptStudio.Infrastructure  # EF Core DbContext and service implementations
PromptStudio.API             # Controllers, authentication, Swagger and DI setup
```

## Tech Stack

| Area | Technologies |
|---|---|
| Framework | ASP.NET Core 9 Web API, C# |
| Data | Entity Framework Core, PostgreSQL |
| Auth | JWT Bearer, refresh tokens, BCrypt |
| Libraries | AutoMapper, Serilog |
| Docs | Swagger / OpenAPI |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and receive access and refresh tokens |
| POST | `/api/auth/refresh` | Get a new access token |
| POST | `/api/auth/logout` | Revoke a refresh token |
| POST | `/api/prompt` | Save a prompt |
| GET | `/api/prompt/me` | List your prompts |
| GET / PUT / DELETE | `/api/prompt/{id}` | Get, update or delete a prompt |
| POST | `/api/promptcollection` | Create a collection |
| GET | `/api/promptcollection/me` | List your collections |
| GET / PUT / DELETE | `/api/promptcollection/{id}` | Get, update or delete a collection |
| GET / PUT / DELETE | `/api/user`, `/api/user/{id}` | Manage the user account |

Full request and response schemas are available in Swagger when the app is running.

## Getting Started

**Requirements:** .NET 9 SDK, PostgreSQL

1. Set the configuration with .NET user secrets:

   ```bash
   cd PromptStudio.API
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=promptstudio;Username=postgres;Password=your_password"
   dotnet user-secrets set "Jwt:Key" "a-long-random-secret-key"
   dotnet user-secrets set "Jwt:Issuer" "PromptStudio"
   dotnet user-secrets set "Jwt:Audience" "PromptStudioUsers"
   dotnet user-secrets set "AllowedOrigins" "chrome-extension://<your-extension-id>"
   ```

2. Create the database schema and run the API:

   ```bash
   dotnet ef migrations add InitialCreate --project ../PromptStudio.Infrastructure
   dotnet ef database update --project ../PromptStudio.Infrastructure
   dotnet run
   ```

3. Open Swagger at `http://localhost:5119/swagger`.
