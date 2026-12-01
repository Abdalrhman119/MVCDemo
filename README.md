# MVCDemo: Employee & Department Management (ASP.NET Core MVC)

An ASP.NET Core 8 MVC application for managing employees and departments, with user accounts and roles. Built as a layered solution while learning MVC, Entity Framework Core and Identity.

## Features

- CRUD for **Departments** and **Employees** (name, age, address, salary, active flag, email, phone, hiring date, gender, employee type, department, photo)
- Employee image upload (attachment service)
- Account pages: register, log in, log out, forgot password and reset password by email
- User and role management pages (list, create, edit, delete, users in role) using ASP.NET Core Identity
- EF Core migrations for the schema, including the Identity tables

## Architecture

```
Demo.Peresentation   MVC controllers, views, view models
Demo.BusinessLogic   services, DTOs, AutoMapper profiles, factories
Demo.DataAccess      DbContext, entities, configurations, repositories, Unit of Work, migrations
```

Patterns used: Generic Repository, Unit of Work, DTOs with AutoMapper, service layer.

## Stack

C#, .NET 8, ASP.NET Core MVC, Entity Framework Core 8 (SQL Server), ASP.NET Core Identity, AutoMapper, Razor views, Bootstrap-style CSS and jQuery.

## Run

1. Install the .NET 8 SDK and SQL Server (or LocalDB).
2. Set `ConnectionStrings:DefaultConnection` in `Demo.Peresentation/appsettings.json` to your server.
3. Apply migrations: `dotnet ef database update --project Demo.DataAccess --startup-project Demo.Peresentation`
4. Configure your own SMTP credentials for the password reset email (see `Helper/EmailSettings.cs`; use user secrets or environment variables, do not commit them).
5. `dotnet run --project Demo.Peresentation`
