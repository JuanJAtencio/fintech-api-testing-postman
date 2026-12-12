# Test Strategy

## Objective

Validate the principal API behaviours of a simulated fintech flow: authentication, customer information and transaction retrieval. The suite is designed as a portfolio example of maintainable API automation with Postman and Newman.

## Scope

| Area | Coverage |
| --- | --- |
| Authentication | Valid login, invalid password and missing credentials |
| Users | Successful retrieval, identifier and required-field validation, exclusion of password |
| Transactions | Successful retrieval, ownership, ARS amounts in centavos, movement type and missing-token rejection |
| Negative testing | Exact error status and message validation; non-existent resource behaviour |

## Test approach

- Each scenario validates an exact expected status instead of accepting multiple unrelated outcomes.
- Positive responses validate both payload type and relevant business fields.
- Negative responses validate the error message when the API provides one.
- Environment variables keep the base URL and test data outside request definitions.
- Newman provides repeatable command-line execution.
- GitHub Actions runs the collection on every push and pull request to `main`.

## Entry and exit criteria

Entry criteria:

- Project dependencies are installed with `npm ci` or `npm install`.

Exit criteria:

- All requests execute.
- All assertions pass.
- Newman exits with code `0`.
- The HTML report is generated when using the report command.

## Known limitations

- The local service is a controlled mock and not a real banking platform.
- Token expiration, authorization roles and persistence are outside the mock's scope.
- A non-existent user intentionally returns `200` with `null` to preserve the documented portfolio contract.
- Performance thresholds are excluded because this suite focuses on functional API automation.

## Risks not covered

- Token expiration and authorization roles.
- Idempotency and duplicate financial transactions.
- Concurrent balance updates and race conditions.
- Persistent data validation against a database.
- Load, stress and security testing.
