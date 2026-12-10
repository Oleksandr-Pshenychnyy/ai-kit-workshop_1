# Dates in the API, and "today"

## Dates in responses

- Default (`CLAUDE.md` rule 10): a date in a response is a UTC `DateTime` (ISO 8601 with `Z`); the client converts
  it to local time. A `DateOnly` column is sent as `ToDateTime(TimeOnly.MinValue, DateTimeKind.Utc)`, as
  `StartingSoonFlowDto.StartDate` does.
- Exception, from task 1 (`ws/sasha-p-task1`): a pure **calendar day** may be returned as `DateOnly` when the ticket
  asks for it, because a UTC timestamp can show up as the day before in the browser:
  - `TypeFlowDto.StartDate` (`GET api/onboarding/types/{id}/flows`) — has a comment saying why;
  - `OverdueKnowledgeEvaluationDto.EvaluationDate` (`GET api/knowledge-evaluations/overdue`).
- Timestamps (`CreatedAt`, `ApprovedAt`, ...) are always UTC `DateTime`.

## "Today" comes from the browser

When the server filters or counts by a date relative to today (Overdue, Due today, Starting soon), the client sends
HR's local date as `today=yyyy-MM-dd`.

- **New endpoints require it**, with no server fallback; a missing `today` is a 400:
  - `GET api/knowledge-evaluations/overdue` — `[FromQuery, BindRequired] DateOnly today`;
  - `GET api/onboarding/flows/starting-soon` — `StartingSoonFilterModel.Today` is `[Required]`.
- **Legacy:** the onboarding Tasks page (`OnboardingTaskFilterModel.Today`) still falls back to
  `DateOnly.FromDateTime(DateTime.UtcNow)` in `OnboardingTaskQueries.TodayFor`. Don't copy that fallback.

Why: the server runs in UTC and can't know HR's local date. Status pills are computed in the browser from the local
date; with the server's UTC date, between about 00:00 and 03:00 Kyiv time the Overdue tab and its counts disagree
with the pills.

Rejected: server UTC, like the rest of the server. Simpler, but visibly wrong for a few hours a day.

Server-side "today" without a client is still UTC, e.g. `AddCarryOverAsync` stamps `AccomplishedOn` with the UTC date.
