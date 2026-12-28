# BatchLine

BatchLine is an ASP.NET Core MVC application for managing day-to-day bakery inventory and sales. It tracks products and ingredients separately, records ingredient stock movements, and provides sales and low-stock summaries.

## Features

- **Dashboard:** product and ingredient totals, low-stock counts, daily and monthly sales, a monthly sales chart, and recent activity.
- **Products and categories:** maintain bakery products, prices, product stock quantities, categories, and product images/URLs.
- **Ingredients and suppliers:** maintain ingredients, units, reorder levels, and supplier contact information.
- **Ingredient stock movements:** record received stock with supplier and notes, or record stock used, damaged, expired, or removed for another reason. Stock-out entries are rejected when the requested quantity exceeds available ingredient stock.
- **Sales:** record a sale with a customer name, product, quantity, and payment method; the app creates an invoice and updates the product's stock quantity.
- **Reports:** filter sales by date range and review sales totals, transaction details, the top five products by revenue, and ingredients at or below their reorder levels.
- **Users:** create and remove user accounts, sign in, sign out, and change the current user's password.

## Technology

- ASP.NET Core MVC on .NET 9
- Entity Framework Core 9 with SQL Server
- Razor views, Bootstrap, jQuery, and Chart.js

## Requirements

- .NET 9 SDK
- A SQL Server instance that the application can access (local SQL Server is configured by default)

## Getting started

1. Clone the repository and open a terminal in its root directory.
2. Set the `ConnectionStrings:BakeryDbContext` value in `BatchLine/appsettings.json` to a connection string for your SQL Server. Keep credentials out of source control; use user secrets or environment-specific configuration if your database needs credentials.
3. Restore packages and start the application:

   ```powershell
   dotnet restore BatchLine/BatchLine.csproj
   dotnet run --project BatchLine/BatchLine.csproj
   ```

4. With the included `BatchLine` development launch profile, open `https://localhost:55949` or `http://localhost:55950`. The first request redirects to the login page.

At startup, the application attempts to apply the Entity Framework migrations and creates an initial administrator account if one does not already exist. For a fresh database, the seeded credentials are `admin` / `admin123`. **Change this password immediately after signing in**, and do not use the default credentials in a deployed environment. Database initialization errors are written to the application console; confirm the database is reachable if the tables or login are unavailable.

## Project layout

- `BatchLine/Controllers/` — MVC request handlers for accounts, dashboard, products, categories, ingredients, stock movements, sales, suppliers, users, and reports.
- `BatchLine/Models/` — Entity Framework entities, the database context, and dashboard/report view models.
- `BatchLine/Views/` — Razor pages grouped by feature, plus shared layout and validation views.
- `BatchLine/Migrations/` — Entity Framework schema migrations and model snapshot.
- `BatchLine/wwwroot/` — application styles, scripts, images, and client-side libraries.
- `BatchLine.slnx` — Visual Studio solution.

## Build

```powershell
dotnet build BatchLine/BatchLine.csproj
```
