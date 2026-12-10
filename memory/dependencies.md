# Dependencies: .NET and EF Core

Current (`LeoHR.Server.csproj`, checked 2026-12-10): .NET 10 / C# 14, `Microsoft.EntityFrameworkCore` 10.0.14
(resolved), `Microsoft.EntityFrameworkCore.Tools` 10.0.14, `Npgsql.EntityFrameworkCore.PostgreSQL` 10.0.3,
`EFCore.NamingConventions` 10.0.1.

## Upgrade EF Core together with .NET

When the .NET major version goes up, upgrade `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions` and
`Microsoft.EntityFrameworkCore.Tools` to the matching major in the same change. Keep Tools on the same version as the
resolved `Microsoft.EntityFrameworkCore`.

Why: a C# version ahead of EF Core breaks queries at run time, with no build warning. C# 14 binds
`array.Contains(x)` to `MemoryExtensions.Contains(ReadOnlySpan<T>, T)`, and EF Core 9 can't translate it. That gave
500s on Test on 22–23 Oct 2026 (`GET /api/integrations/activities`, adding activities to a promotion) until IPR-4093
moved us to EF Core 10.

On EF Core 10, arrays in `Contains` are fine. Don't bring back the array-to-list workaround from before the upgrade;
it was reverted.

Also bump `DOTNET_VERSION` in `.gitlab-ci.yml` with the .NET major.
