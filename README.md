# Fintech API testing with Postman and Newman

[![API Tests](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/workflows/api-tests.yml/badge.svg)](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/workflows/api-tests.yml)

Can a client read transaction history without a token? This suite checks access to a simulated banking API, verifies transaction ownership and confirms that the customer response excludes the password. It runs locally with synthetic data.

[Execution report](docs/execution-report.md) · [Test strategy](docs/test-strategy.md) · [Collection](collections/fintech-api.postman_collection.json) · [Mock and runner](scripts/run-api-tests.js)

## Execution evidence

[![Newman results for all seven requests](docs/run-details.svg)](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49007875919)

[View the source run](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49007875919) · [Earlier execution report](docs/execution-report.md) · [Coverage chart](docs/results.svg)

### Explore the 7 requests

The two HTTP 401 responses and the HTTP 400 response are expected. Expand a request to see the checks recorded by Newman.

<details>
<summary>Login - Valid credentials · HTTP 201 · 3 checks</summary>

`POST /auth/login`

- Status code is 201
- Response is JSON
- Authentication token is returned

</details>

<details>
<summary>Get user data · HTTP 200 · 4 checks</summary>

`GET /users/1`

- Status code is 200
- Requested user is returned
- User contains required fields
- User response excludes password

</details>

<details>
<summary>Get transactions by user · HTTP 200 · 4 checks</summary>

`GET /users/1/transactions`

- Status code is 200
- Transactions array is not empty
- Every transaction belongs to user 1
- Every transaction has required fields

</details>

<details>
<summary>Login - Invalid credentials · HTTP 401 · 2 checks</summary>

`POST /auth/login`

- Status code is 401
- Error message describes invalid credentials

</details>

<details>
<summary>Login - Missing credentials · HTTP 400 · 2 checks</summary>

`POST /auth/login`

- Status code is 400
- Error message identifies missing credentials

</details>

<details>
<summary>Get user - Non-existent ID · HTTP 200 · 2 checks</summary>

`GET /users/9999`

- Status code is 200 as defined by the mock API
- Non-existent user returns null

</details>

<details>
<summary>Transactions without token · HTTP 401 · 1 check</summary>

`GET /users/1/transactions`

- Missing token returns 401

</details>

For the full HTML dashboard, download `newman-html-report` from the [run artifacts](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49007875919#artifacts) while available, or run `npm run test:api:report` locally.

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

The [GitHub Actions workflow](.github/workflows/api-tests.yml) runs on pushes and pull requests to `main` or by manual dispatch. Each run attempts to upload the Newman HTML report for 14 days. The badge shows current status. The [earlier report](docs/execution-report.md) documents [a previous run](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49006673547).

[Juan José Atencio](https://github.com/JuanJAtencio) · QA Analyst, Banking & Fintech
