# CI and tests

## Test suites

| Suite | Run locally | In CI |
|---|---|---|
| Backend integration tests, `LeoHR.Server.IntegrationTests/` (xUnit, `LeoHrApiFactory`) | `dotnet test LeoHR.Server.IntegrationTests` — starts Postgres with Testcontainers, needs Docker | `integration-test` job |
| E2E, `e2e/` (Playwright) | `cd e2e && npm ci && npx playwright test`; see `e2e/README.md` for the access token | `e2e-test` job, manual, against the deployed Test |
| Frontend unit tests, `leohr.client` (`ng test`) | `npm test` — only a few `*.spec.ts` under `promotions/` | not run |

Set `LEOHR_TEST_CONNECTION_STRING` to run the integration tests against an existing Postgres instead of a container.

## Pipeline (`.gitlab-ci.yml`)

- Build jobs run `dotnet format --verify-no-changes`; a format warning fails the build.
- `integration-test` runs on every MR, on `develop` and on `master`; a failing test fails the pipeline.
- `deploy-to-test` (`develop`) needs only `build-test`: the Test deploy doesn't wait for the tests. The MR is the gate.
- `deploy-to-production` (`master`, manual) needs `build-production` **and** `integration-test`.
- `e2e-test` is manual, `allow_failure`, and tests what is already deployed on Test, not the branch.

## Why the integration tests run without Docker in CI

- Our runners can't run Docker inside a job, so Testcontainers can't start Postgres there. The job uses `postgres:16`
  as a GitLab service and sets `LEOHR_TEST_CONNECTION_STRING`; `LeoHrApiFactory` uses that database when it's set.
- `dotnet test` runs with `-p:ShouldRunNpmInstall=false`, because the SDK image has no Node and the client `.esproj`
  would try `npm install`.
- No `retry:` on the job, so a flaky test isn't hidden.

Rejected: Docker-in-Docker or mounting the Docker socket. Both need a runner admin change and give every job control
of the host.
