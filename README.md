# Take3

Take3 is a multi-tenant Blazor Server business application built on Clean Architecture. The current implementation contains contact, document, product, picklist, tenant, identity, audit-trail, and system-log modules.

## Build and run

Install the .NET SDK required by the solution, then run `dotnet build CleanArchitecture.Blazor.slnx` and `dotnet test CleanArchitecture.Blazor.slnx`. Run the UI from `src/Server.UI`.

Database migrators are included for SQL Server, PostgreSQL, and SQLite. Configure database and identity settings outside source control.
