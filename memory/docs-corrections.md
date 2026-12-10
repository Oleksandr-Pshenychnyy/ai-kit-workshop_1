# Where the docs no longer match the code

Checked 2026-12-10. Until the docs are fixed, the code (and this file) wins. Fix a doc line when you are in that
area anyway and remove it from this list.

## `CLAUDE.md`

| Doc says | Code says |
|---|---|
| Two databases; `TimeTrackingDbContext` (SQL Server) is the read-only source of employee data | There is no `TimeTrackingDbContext`. Employee data comes from the Employee API through `IEmployeeApiClient` / `IEmployeeLookup` (`Shared/Employees/`). See `employee-api.md` |
| `secrets.{Env}.json` holds the TimeTracking connection string | It holds the Employee API client secret (`EmployeeApi:Auth:ClientSecret`) and SMTP credentials (`Email:Credentials`); see `LeoHR.Server/secrets.template.json` |
| The dev server proxies `/v1` to TimeTracking | `src/proxy.conf.js` proxies only `/api` and the XHR `/connect/*` calls |
| Two authorization policies, `Default` and `Manage` | `Shared/Extensions/Authentication/Policies.cs` also has `ManageRead`, `ManageAdmin`, `OnboardingTasks`, `OnboardingWrite`, `OnboardingAdmin`, `Integrations` |
| No backend test project, no frontend tests, no `*.spec.ts` files | `LeoHR.Server.IntegrationTests/` exists and runs in CI; `e2e/` has Playwright tests; `leohr.client` has a few `*.spec.ts` under `promotions/`. See `ci-and-tests.md` |
| Rule 10: never return `DateOnly` | Task 1 returns `DateOnly` for calendar days on two endpoints. See `api-dates-and-today.md` |
| Rule 11: never return a bare `List<T>` | Several existing and task 1 endpoints do. See `api-lists.md` |

`CLAUDE.md` already flags that `LeoHR.Server/README.md` section 11 is outdated; that note is correct.

## Root `README.md`

The architecture table, "Config, secrets, auth", "Set up secrets" and "Environment summary" still describe the
TimeTracking database (`LeobitTimetracking*`) and two policies. Same corrections as above.

## `LeoHR.Server/README.md`

- Section 3 folder layout lists `TimeTrackingDbContext` under `Data/`. Only `LeoHrDbContext` and its factory are there.
- Section 11 describes exceptions and a global exception middleware. The code uses FluentResults; see `api-errors.md`.
- "Employee events from other apps" says an HR manager is skipped when the name "matches several active employees".
  Managers are resolved by id now; see `emails.md`.

## `.github/copilot-instructions.md`

Says "do not add any unnecessary comments". `CLAUDE.md` rule 8 is the current rule: one line for a non-obvious *why*.
