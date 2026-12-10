# Employee data: the Employee API

All employee data (names, emails, managers, active flag, history) comes from the Employee API
(`api.employee.leobit.co`), read-only, OAuth2 client credentials, registered by `AddEmployeeApi` in
`Shared/Employees/EmployeeApiServiceCollectionExtensions.cs`. It replaced the TimeTracking SQL Server database;
there is no `TimeTrackingDbContext` any more.

## Two layers

| Type | Returns | Use it for |
|---|---|---|
| `IEmployeeApiClient` (`EmployeeApiClient`, scoped) | `ApiEmployee`, active **and** former employees | history, names on old records |
| `IEmployeeLookup` (`EmployeeLookup`, scoped) | `EmployeeRef` | everything else |

`IEmployeeLookup` filters to **active** people in `GetAllActiveAsync`, `GetByIdAsync`, `GetByCompanyIdAsync`,
`GetByIdsAsync` and `SearchIdsByNameAsync`. It does **not** filter in `GetNamesByIdsAsync` and
`GetActiveFlagsByIdAsync`, so names of leavers still show on old records. Don't remove the `Active` filter from
`GetByIdAsync`: emails and "employee not found" checks depend on it.

Ids, not names: `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`. The API matches a
manager's name to an employee itself and leaves the id empty when the name is ambiguous. Names are kept only for
display, filters and the promotion's `HrManager` snapshot. The old name lookups (`GetEmailsByFullNamesAsync`,
`GetActiveByFullNameAsync`, `FindSingleEmailByName`) are removed (IPR-4126).

## Cache

`EmployeeApiClient.GetAllAsync` returns the whole list. Caching is switched by the `EmployeeDataCache` feature flag:
`true` in `appsettings.json` (Production), `false` in `appsettings.Test.json` and `appsettings.Development.json`.

With the flag on:

- key `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (default 60);
- a stale copy under `employee-api:all:stale`, kept **12 hours**. If a fetch fails and the stale copy exists, it is
  served with a warning in the log. With no copy at all, `GetAllAsync` throws;
- a static semaphore stops concurrent refreshes;
- `EmployeeCacheRefresher` (hosted service) refreshes every half lifetime, so requests don't wait on a cold fetch;
- per-user history (`GetHistoryAsync`) is cached under `employee-api:history:{userId}` and degrades to empty on error.

With the flag off (local dev, Test server), the list is fetched once per request: the scoped client keeps the first
fetch.

What follows:

- In Production an Employee API outage shorter than about 12 hours doesn't reach users; a longer one shows errors.
- Calling `GetAllAsync` several times in one request is cheap in both modes. Don't pass an already fetched list
  through services just to save a call.
- `EmployeeApiClient.GetByIdAsync` reads the same list and returns null instead of throwing when the API is down
  with no cached data.
- Features that must keep working without the directory catch the failure, e.g.
  `OnboardingFlowData.LoadWarningContext` shows flows without warnings (see `onboarding.md`).
