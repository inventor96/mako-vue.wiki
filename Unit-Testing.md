The tests in this project are organized into two main categories: backend unit tests for the PHP code and frontend unit tests for the Vue code. Each category has its own testing framework and configuration, allowing for efficient and targeted testing of different parts of the application. The backend tests focus on pure unit tests without database integration, while the frontend tests cover Vue components and logic.

## Backend (PHP)
Backend unit tests for the PHP code are located under `app/tests/Unit`. They use PHPUnit and can be run via composer scripts.

```bash
docker compose exec backend composer test # run all test suites
docker compose exec backend composer test:unit # run unit tests only
docker compose exec backend composer test:coverage # run unit tests with coverage
```

Current baseline covers pure unit tests only (no database integration tests yet).

The `test:coverage` script writes a browsable HTML coverage report to `coverage/index.html`.

## Frontend (Vue)
Frontend unit tests for the Vue code are located under `app/resources/js/tests`. They use Vitest and can be run via npm scripts.

```bash
npm test # run tests once
npm run test:watch # run tests in watch mode
npm run test:coverage # run tests with coverage
```

Coverage output is written to `coverage/frontend/index.html`.