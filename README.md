# CleanArchMVC

Product and category catalog built with ASP.NET Core MVC to practice Clean Architecture, CQRS and domain-driven design. This is a study project.

## What it does

- Create, list, edit and delete products and categories
- Sign-up and login with ASP.NET Core Identity
- Product deletion restricted to the `Admin` role

## Structure

| Project | Responsibility |
| --- | --- |
| `CleanArchMVC.Domain` | Entities, validation rules and repository interfaces |
| `CleanArchMVC.Application` | DTOs, services, and MediatR commands, queries and handlers |
| `CleanArchMVC.Infra.Data` | EF Core context, migrations, repositories and Identity |
| `CleanArchMVC.Infra.IoC` | Dependency injection setup |
| `CleanArchMVC.WebUI` | MVC controllers and views |
| `CleanArchMvc.Domain.Tests` | Unit tests for the domain entities |

Products go through CQRS: `ProductService` sends commands and queries with MediatR, and each one has its own handler.

## Stack

.NET 5, ASP.NET Core MVC, EF Core 5, SQL Server, MediatR, AutoMapper, xUnit, FluentAssertions

## Running locally

You need the .NET 5 SDK, the `dotnet-ef` tool and a SQL Server instance.

1. Set `DefaultConnection` in `CleanArchMVC.WebUI/appsettings.json`. The default uses Windows authentication on `localhost`, so no password is stored in the repository.
2. Create the database:

   ```bash
   dotnet ef database update --project CleanArchMVC.Infra.Data --startup-project CleanArchMVC.WebUI
   ```

3. Start the application:

   ```bash
   dotnet run --project CleanArchMVC.WebUI
   ```

Run the tests with `dotnet test`.

## Next steps

- Upgrade from .NET 5, which is out of support, to a current LTS version
- Add tests for the application layer
