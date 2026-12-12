# Fintech API testing with Postman and Newman

[![API Tests](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/workflows/api-tests.yml/badge.svg)](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/workflows/api-tests.yml)

Can a client read transaction history without a token? This suite checks access to a simulated banking API, verifies transaction ownership and confirms that the customer response excludes the password. It runs locally with synthetic data.

[Execution report](docs/execution-report.md) · [Test strategy](docs/test-strategy.md) · [Collection](collections/fintech-api.postman_collection.json) · [Mock and runner](scripts/run-api-tests.js)

[![18 assertions passed on 12 December 2026](docs/results.svg)](docs/execution-report.md)

## Test coverage

| Module | Scenario | Expected result |
| --- | --- | --- |
| Authentication | Login with valid credentials | `201` and a non-empty token |
| Authentication | Login with an invalid password | `401` and an error message |
| Authentication | Login without credentials | `400` and an error message |
| Users | Retrieve user `1` | `200`, correct ID, required fields and no password |
| Users | Retrieve a non-existent user | `200` and `null`, per mock API behaviour |
| Transactions | Retrieve `/users/1/transactions` with the login token | `200`, matching owner, credit/debit type and positive integer amounts in ARS centavos |
| Transactions | Request movements without a token | `401` and an error message |

The mock stores amounts as integer centavos. For example, `50000` represents ARS 500.00. The token is a fixed demo value. The suite does not cover expiry, account roles or database persistence.

## How the suite works

```mermaid
flowchart TD
  A[Node.js runner] --> B[Local HTTP mock]
  A --> C[Newman]
  D[Postman collection and environment] --> C
  C -->|HTTP requests| B
  B -->|JSON or text| C
  C --> E[Assertions and exit code]
  C --> F[HTML report in CI]
```

The runner starts a mock on `127.0.0.1:3000`, runs the collection and closes the server. Login saves the token for the transaction request. A Newman error or a failed check produces a nonzero exit code.

## Run locally

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/JuanJAtencio/fintech-api-testing-postman.git
cd fintech-api-testing-postman
npm ci
npm test
```

No global Newman installation or external API is required. The test command starts the local mock, executes Newman and closes the server automatically.

Generate the HTML report with `npm run test:api:report` and open `reports/newman-report.html`.

## Continuous integration

The [GitHub Actions workflow](.github/workflows/api-tests.yml) runs on pushes and pull requests to `main` or by manual dispatch. Each run attempts to upload the Newman HTML report for 14 days. The badge shows current status. The chart links to the [dated report](docs/execution-report.md) for [this run](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49006673547).

[Juan José Atencio](https://github.com/JuanJAtencio) · QA Analyst, Banking & Fintech
