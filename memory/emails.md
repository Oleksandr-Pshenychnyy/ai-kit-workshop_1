# Emails

All email goes through `IEmailService` (`Shared/Email/EmailService.cs`) and `SmtpHttpClient`. Templates live in the
`email_templates` table and HR can edit them; ids are in `EmailTemplateCatalog`.

## Recipient resolution

A template lists recipient roles for To and CC. `EmailService` resolves each role from the employee:

| Role | Resolved as |
|---|---|
| `Employee` | the employee |
| `HrManager` / `ProjectManager` | `IEmployeeLookup.GetByIdAsync(employee.HrManagerId / ManagerId)` |
| `HrManagersManager` / `ProjectManagersManager` | that manager's `ManagerId`, the same way |
| anything else (e.g. `EnglishTeacher`) | passed in by the caller as `extraRoles` |

- `GetByIdAsync` returns **active people only**. A manager who has left, or an empty id, leaves the role
  unresolved: it is dropped with a warning `Email {TemplateId} for employee {EmployeeId} is sent without {Role}:
  no active person found`.
- If no To recipient is left, the send fails with `BusinessRuleError` (400).
- Namesakes: the Employee API leaves the manager id empty when the name is ambiguous, so a namesake is never emailed
  and LeoHR has no "exactly one match" check of its own.
- CC drops addresses already in To.

Why ids (IPR-4126): with name matching, a renamed manager or a namesake made emails go out without them.

Known gap: a renamed manager is still missed while the HR spreadsheet behind the Employee API keeps the old name.
Accepted for now.

## Events from other apps (`POST api/integrations/events`)

`Features/Notifications/`, `Integrations` policy (scope `leohr.integrations`). The request format, required
parameters and status codes are in `LeoHR.Server/README.md`, "Employee events from other apps" (its lines about
name matching are outdated, see `docs-corrections.md`).

### The English app sends no email

`leo-english-blazor` has no email code. It reports events, and LeoHR sends every English email:

- level changed → `EnglishLevelChanged` → template `english_level_changed`;
- student added to a group → `EnglishGroupAssigned` → template `english_group_assigned`.

Decided in IPR-4091. What isn't visible from LeoHR's code (the English app side was not re-checked here):

- The English app calls LeoHR after its own save, once, with no retry. If LeoHR is down, that email is lost.
- It sends plain text; LeoHR HTML-encodes every value and builds the HTML (`NotificationsService`). Lists are joined
  with `\n`; empty optional values are left out. LeoHR renders an empty or missing level as `-`.
- A new English email means a new LeoHR event type and template, not code in the English app.
- Release order: LeoHR first, then the English app; an event type LeoHR doesn't know yet is rejected with 400.
- The teacher (`teacherId`) is optional; an unknown one only costs the email its teacher sender and recipient.

If a student says the email never came, search the LeoHR log for
`Employee event {EventType} for employee {EmployeeId} could not be emailed` and for the `SmtpHttpClient`
`Failed to send email` line around the same time.
