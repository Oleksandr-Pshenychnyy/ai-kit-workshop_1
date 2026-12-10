# Personal data (GDPR)

LeoHR holds employee records, promotions, activities and onboarding data. Under GDPR that is personal data.

## Rules

- Never log personal fields (names, emails) and never put them in error messages. Log the employee id instead,
  as `EmailService` does (`Email {TemplateId} for employee {EmployeeId} ...`).
- Treat logging, exports and new endpoints as sensitive.
- Only the roles that need the data should see it. Pick the narrowest policy from `Policies.cs` for a new
  endpoint, and flag any change that widens who can see data.
- No real names or email addresses in docs, notes, test data or log examples.

## Known gaps

- `SmtpHttpClient.SendAsync` logs the recipient addresses and subject when a send fails
  (`Failed to send email to {Recipients} ...`). Don't copy this pattern. The deploy job in `.gitlab-ci.yml`
  prints only the log lines since the restart for this reason ("older lines can hold email addresses").
- `PromotionsService` leaver cleanup logs employee ids, which is fine.
