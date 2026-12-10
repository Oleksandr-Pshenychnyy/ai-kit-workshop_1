# Knowledge evaluations

Slice `Features/KnowledgeEvaluations/`. The controller is behind the `KnowledgeEvaluation` feature flag
(`[FeatureGate]`), so every endpoint is 404 while the flag is off.

## Overdue evaluations (task 1, `ws/sasha-p-task1`)

`GET api/knowledge-evaluations/overdue?today=yyyy-MM-dd` (`Manage` policy):

- evaluations with status `Planned`, an `EvaluationDate`, and that date before `today`;
- ordered by evaluation date, then id;
- returns `List<OverdueKnowledgeEvaluationDto>(Id, EmployeeName, EvaluationDate as DateOnly)`, unpaged;
- employee names come from `IEmployeeLookup.GetNamesByIdsAsync`, so leavers keep their name; an unknown id gives
  an empty name.

`today` is required (`[BindRequired]`): see `api-dates-and-today.md`. Unpaged list and `DateOnly`: see
`api-lists.md`.
