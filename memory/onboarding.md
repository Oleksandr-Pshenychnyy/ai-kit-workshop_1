# Onboarding

Slices: `OnboardingFlows`, `OnboardingTypes`, `OnboardingTemplates`, `OnboardingSettings`. Class-level policies:
`OnboardingFlowsController`, `OnboardingTypesController` and `OnboardingSettingsController` use `OnboardingWrite`
(admin-only actions add `OnboardingAdmin`); `OnboardingTemplatesController` uses `OnboardingAdmin`;
`OnboardingTasksController` only `[Authorize]` (the default policy).

## Flow warnings come from one place

Every place that says "this flow needs attention" uses `FlowWarnings.Build(flow, isCompleted, context)` with the
context from `OnboardingFlowData.LoadWarningContext()`:

- the flows list and the flow detail (`warnings` on `OnboardingFlowDto`, via `OnboardingFlowMapper`);
- the banner and row icons on the Flows page (client, `onboarding-page.component.ts`, from the same `warnings`);
- the count in Settings → Flow Responsible Person, through `IOnboardingFlowWarnings.CountFlowsWithWarningsAsync`
  (`Shared/Onboarding/`, implemented by `OnboardingFlowWarningsService`, read by `OnboardingSettingsService`).

Don't count warnings with a separate query. The Settings line used to, skipped one warning kind, and showed a
different number from the Flows banner (IPR-4047, IPR-4077).

If the Employee API can't be read, `LoadWarningContext` returns an empty context and flows show without warnings.

## Flows page: search and filters (IPR-4071, done)

`onboarding-page` filters in the browser over `GET api/onboarding/flows` (one unpaged list):

- search box by new hire name; Status filter (Created, Created — Unresolved, Completed); Responsible HR filter;
  the two filters use the shared `app-multi-select-filter` (Responsible HR is hidden when no flow has one); all three combine;
- default view: active statuses (Created, Created — Unresolved); Responsible HR is preselected to the signed-in user
  only when they are HR, can read Manage data and are a responsible person on some flow (`DefaultHrFilterService`,
  matched by name), otherwise unfiltered. Filter state is in the URL (`searchTerm`, `status`, `responsible`);
  `ALL_HR_MANAGERS` in the URL keeps every HR;
- empty result shows "No flows match your filters"; no flows at all shows "No onboarding flows yet".

## Task 1 endpoints (`ws/sasha-p-task1`)

- `GET api/onboarding/flows/starting-soon?today=&pageNumber=&pageSize=` (`OnboardingAdmin`) — flows whose
  `StartDate` is from `today` to `today + 7` days inclusive, any status, ordered by start date then id. Returns
  `PagedResult<StartingSoonFlowDto>(Id, FullName, StartDate as UTC DateTime, ResponsiblePersonName)`.
- `GET api/onboarding/types/{id}/flows` (`OnboardingAdmin`) — all flows of a type, newest start date first; 404 for
  an unknown type. Returns `List<TypeFlowDto>(Id, FullName, StartDate as DateOnly)`, unpaged.

Why `today` is required and why the date/paging rules bend: `api-dates-and-today.md`, `api-lists.md`.
