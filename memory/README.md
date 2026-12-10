# LeoHR team memory

What the code alone doesn't tell you: decisions, traps, and where the other docs are out of date.
Every file here was checked against the code on 2026-12-10 (sasha-p), including the task 1 work on branch
`ws/sasha-p-task1`.

## Precedence

1. **A ticket wins** over the repository (code, docs, these notes). Record the exception in the topic file.
2. **Code wins** over docs and notes. When they disagree, fix the doc or note in the same MR.
3. These notes win over `CLAUDE.md` and the READMEs where `docs-corrections.md` says the docs are out of date.

## Topics

| File | Read it when you touch |
|---|---|
| `docs-corrections.md` | anything — lists where `CLAUDE.md` and the READMEs no longer match the code |
| `personal-data.md` | logging, error messages, exports, new endpoints, authorization |
| `api-errors.md` | `Result` errors and HTTP status codes |
| `api-dates-and-today.md` | dates in responses, filters relative to "today" |
| `api-lists.md` | list endpoints, paging |
| `employee-api.md` | employee data, `IEmployeeApiClient`, `IEmployeeLookup`, the employee cache |
| `emails.md` | `EmailService`, recipients, manager resolution, events from other apps (English app) |
| `promotion-activities.md` | employee activities, promotions, carry-over |
| `onboarding.md` | onboarding flows, flow warnings, the Flows page, onboarding types |
| `knowledge-evaluations.md` | knowledge evaluations |
| `dependencies.md` | NuGet upgrades, EF Core, .NET version |
| `ci-and-tests.md` | `.gitlab-ci.yml`, integration tests, e2e tests |

## Writing a note

- One topic per file, kebab-case name, under 200 lines. Add a row to the table above.
- Name the code a statement depends on (class, method, file), so the next reader can check it.
- State each fact once. If two topics need it, keep it in one file and link from the other.
- Mark history as history ("Before IPR-4126 ..."); the main text describes the code as it is now.
- No personal data: no real names or email addresses, not even in log examples.
- A to-do or a finished ticket is not memory. Put to-dos in the tracker.

## Archive

`archive/` holds the original dated notes as the team wrote them (2026-10-08 … 2026-11-08). They are kept
for history only and are **not** current: several contradict the code or each other. Don't follow them;
every point that still holds is in the topic files above. What happened to each:

| Archived note | Now in | Change |
|---|---|---|
| `2026-10-08-employee-data.md` | `personal-data.md` | Added the known logging gap in `SmtpHttpClient` |
| `2026-10-16-carried-from-promotion.md` | `promotion-activities.md` | `MoveOpenActivitiesAsync` is now `AdoptOrphanedAsync`; `DeleteForDeletedPromotionAsync` no longer exists; added the `RevertApprovalAsync` issue |
| `2026-10-19-duplicate-errors.md` | `api-errors.md` | Verified; added the full status-code map |
| `2026-10-27-employee-api-client.md` | `employee-api.md` | Stale copy is kept 12 h, not 24 h; added the `EmployeeDataCache` flag and the background refresher |
| `2026-10-27-flow-warnings.md` | `onboarding.md` | Verified; added the failure behaviour |
| `2026-10-28-english-app-emails.md` | `emails.md` | Removed a person's email address; LeoHR (not the English app) turns an empty level into `-` |
| `2026-10-28-today-in-filters.md` | `api-dates-and-today.md` | Task 1: new endpoints require `today`; the UTC fallback is legacy |
| `2026-10-29-ef-core-upgrade.md` | `dependencies.md` | Verified; recorded current versions |
| `2026-10-31-flows-page-filters.md` | `onboarding.md` | It was a ticket (IPR-4071) and it is done; only the resulting behaviour is kept |
| `2026-11-05-managers-by-id.md` | `emails.md`, `employee-api.md` | Verified |
| `2026-11-06-ci-integration-tests.md` | `ci-and-tests.md` | The job also runs on `master` and gates the Production deploy |
| `2026-11-08-manager-lookup.md` | `emails.md` | **Wrong, dropped:** it said leavers still resolve and get the email; `IEmployeeLookup.GetByIdAsync` returns active people only |
