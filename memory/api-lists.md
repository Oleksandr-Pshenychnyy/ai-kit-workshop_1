# List endpoints and paging

Default (`CLAUDE.md` rule 11): a list endpoint takes a filter model derived from `BaseFilterModel`
(`PageNumber`, `PageSize`) `[FromQuery]` and returns `PagedResult<T>` (`Shared/Models/Filter/`).

How paging is applied (`OnboardingFlowsService.GetStartingSoon` is a good example):

- count first, then order with a stable tie-breaker (`ThenBy(x => x.Id)`), then `Skip/Take`;
- page only when both `PageNumber` and `PageSize` are > 0; otherwise return everything;
- resolve employee names for the page's rows only, after the query.

## Allowed exceptions

A list that is small by nature may be a bare `List<T>`, with a one-line comment giving the bound. Anything that grows
with the company stays paged.

- `GET api/onboarding/types/{id}/flows` (task 1) — "a type has a few dozen flows at most".
- `GET api/knowledge-evaluations/overdue` (task 1) — overdue planned evaluations only; no comment in code.
- Older endpoints already return lists, e.g. `GET api/onboarding/flows` (the Flows page filters in the browser,
  see `onboarding.md`) and `GET api/knowledge-evaluations`. Don't page them unless a ticket asks.
