# Fintech API execution report

**12 December 2026 · 18 assertions across 7 requests passed · 0 failures**

[GitHub Actions run](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49006673547) · [Tested revision `ffd5369`](https://github.com/JuanJAtencio/fintech-api-testing-postman/tree/ffd5369f4013edc468a107e64d59ba77288b08f8) · [Project overview](../README.md)

![Passing assertions by area](results.svg)

## Recorded results

| Request | Scenario | HTTP | Time |
| --- | --- | ---: | ---: |
| POST /auth/login | Valid login | 201 | 20ms |
| GET /users/1 | Customer profile | 200 | 2ms |
| GET /users/1/transactions | Authenticated history | 200 | 1ms |
| POST /auth/login | Invalid password | 401 | 2ms |
| POST /auth/login | Empty credentials | 400 | 1ms |
| GET /users/9999 | Unknown user | 200 | 1ms |
| GET /users/1/transactions | Missing token | 401 | 1ms |

The two 401 responses and the 400 response were expected. The local mock returns 200 with a null body for an unknown user. Timings describe one local run and are unsuitable for estimating production latency.

## Newman assertion log

```text
✓  Status code is 201
✓  Response is JSON
✓  Authentication token is returned
✓  Status code is 200
✓  Requested user is returned
✓  User contains required fields
✓  User response excludes password
✓  Status code is 200
✓  Transactions array is not empty
✓  Every transaction belongs to user 1
✓  Every transaction has required fields
✓  Status code is 401
✓  Error message describes invalid credentials
✓  Status code is 400
✓  Error message identifies missing credentials
✓  Status code is 200 as defined by the mock API
✓  Non-existent user returns null
✓  Missing token returns 401
```

## Reproduce the evidence

Run `npm ci` and then `npm run test:api:report` from the project root. Inspect `reports/newman-report.html`. GitHub Actions retains the uploaded files for 14 days. This summary is a dated snapshot of the run linked above.
