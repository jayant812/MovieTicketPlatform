# MovieTicket Platform — .NET 8 + React + SQL Server

## Included projects
- `MovieTicket.API`: ASP.NET Core REST API, Swagger
- `MovieTicket.Admin`: ASP.NET Core MVC admin UI (movie catalogue)
- `MovieTicket.Customer`: React + TypeScript + Vite customer booking UI
- `MovieTicket.Domain`: domain entities
- `MovieTicket.Application`: use cases and ports
- `MovieTicket.Infrastructure`: EF Core SQL Server repositories and mock payment adapter
- `MovieTicket.Contracts`: API DTOs

## Prerequisites
.NET 8 SDK, SQL Server LocalDB (or SQL Server), Node.js 20+.

## Run backend
1. Check connection string in `src/MovieTicket.API/appsettings.json`.
2. From repository root:
   `dotnet restore MovieTicketPlatform.sln`
   `dotnet run --project src/MovieTicket.API`
3. Swagger: `https://localhost:7041/swagger` (use the actual URL printed by `dotnet run`).

The API creates the database schema on startup for this starter. For production, replace `EnsureCreated` with EF Core migrations.

## Run admin
In a second terminal:
`dotnet run --project src/MovieTicket.Admin`
Configure `ApiBaseUrl` in `src/MovieTicket.Admin/appsettings.json` to the API URL.

## Run customer frontend
In a third terminal:
`cd src/MovieTicket.Customer`
`npm install`
Copy `.env.example` to `.env` and set `VITE_API_BASE_URL` to the API base URL (without trailing slash).
`npm run dev`
Open the Vite URL, normally `http://localhost:5173`.

## Important demo scope
This is a starter full-stack reference implementation. Payment is mock-only; demo user ID is fixed in the React UI. Authentication/JWT, admin authorization, robust atomic seat locking, show/screen validation, payment webhooks/idempotency, cancellation/refunds, QR tickets, email/SMS, production migrations, audit trail and automated tests must be implemented before real commercial use. Seat availability currently returns seat catalogue and does not yet compute confirmed-booking state in the response.
