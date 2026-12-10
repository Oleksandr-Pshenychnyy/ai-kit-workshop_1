# API errors and status codes

Services return `Result` / `Result<T>` (FluentResults); controllers call `.ToActionResult()`
(`Shared/Extensions/ResultExtensions.cs`). No exceptions for business failures.

## Status code map

`ResultExtensions.DetermineStatusCode` looks at the **first** error:

| Error (`Shared/Results/Errors/`) | Status |
|---|---|
| `NotFoundError` | 404 |
| `ForbiddenError` | 403 |
| `DuplicateResourceError` | 409, body has `errorCode: DUPLICATE_RESOURCE` |
| `ServiceUnavailableError` | 503 |
| anything else, usually `BusinessRuleError` | 400 |

DataAnnotations failures are 400 from `[ApiController]` before the service runs.

## 409 is only for duplicates

Every duplicate-resource failure returns 409 on every endpoint, through `DuplicateResourceError`. Everything else
that breaks a business rule is `BusinessRuleError` (400).

- Rules that look like duplicates but aren't (`OverallActiveSubmittedOnce`, `AlreadyCompletedInLevel` in
  `EmployeeActivityData`) stay 400.
- Don't add a separate conflict / in-use error class for 409.
- Covered by `LeoHR.Server.IntegrationTests/DuplicateHandlingTests.cs`.

History: IPR-4026 added a `ConflictError` just so a duplicate type name returned 409 while other duplicates returned
400. IPR-4040 deleted it.
