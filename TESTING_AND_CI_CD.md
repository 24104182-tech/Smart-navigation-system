# Testing & CI/CD Implementation Guide

## Testing Framework Setup

### Backend Testing (Jest)

**Configuration**: `backend/jest.config.js`
- TypeScript support via ts-jest
- Test environment: Node.js
- Coverage: src/**/*.ts

**Test Files Created**:
- `backend/src/__tests__/setup.ts` - Test environment configuration
- `backend/src/__tests__/auth.test.ts` - Authentication tests (6 test cases)
- `backend/src/__tests__/routes.test.ts` - Route planning API tests
- `backend/src/__tests__/traffic.test.ts` - Traffic events API tests
- `backend/src/__tests__/vehicles.test.ts` - Vehicle tracking API tests
- `backend/src/__tests__/analytics.test.ts` - Analytics endpoint tests

**Running Backend Tests**:
```bash
cd backend

# Run all tests once with coverage
npm test

# Run tests in watch mode (development)
npm run test:watch

# Run in CI mode (single run, optimized)
npm run test:ci
```

**Test Coverage**:
- Auth module: Token generation/verification, password hashing, role-based access
- Routes module: Calculate, list, reroute with traffic integration
- Traffic module: CRUD events, severity validation, location-based filtering
- Vehicles module: Location tracking, history retrieval, GPS updates
- Analytics module: Dashboard metrics, user analytics, 30-day aggregation

### Frontend Testing (Vitest)

**Configuration**: `frontend/vitest.config.ts`
- TypeScript support via ts-jest
- DOM environment via jsdom
- React Testing Library for component testing
- Coverage provider: V8

**Test Files Created**:
- `frontend/src/__tests__/setup.ts` - Test environment setup (localStorage mock, fetch mock)
- `frontend/src/__tests__/auth.test.ts` - Authentication store tests
- `frontend/src/__tests__/routes.test.ts` - Routes store tests
- `frontend/src/__tests__/App.test.tsx` - Application component tests

**Running Frontend Tests**:
```bash
cd frontend

# Run all tests once with coverage
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with UI dashboard
npm run test:ui
```

**Test Coverage**:
- Auth store: Login/logout, token storage, error handling
- Routes store: Route calculation, selection, rerouting
- App component: Auth flow (login/logout), UI rendering, theme toggle

---

## CI/CD Pipeline Setup

### GitHub Actions Workflow

**File**: `.github/workflows/ci-cd.yml`

**Pipeline Stages** (runs on push to main/develop and all PRs):

#### 1. **Lint Job** (ubuntu-latest)
- Runs ESLint on backend and frontend
- Checks code formatting with Prettier
- Ensures code style consistency

#### 2. **Test Job** (ubuntu-latest)
- PostgreSQL 15 + PostGIS 3.4 service container
- Backend tests with Jest (NODE_ENV=test)
- Frontend tests with Vitest
- Codecov coverage upload for both

#### 3. **Build Job** (ubuntu-latest)
- TypeScript type checking (--noEmit)
- Front-end production build verification
- Ensures all dependencies resolve correctly

#### 4. **Security Job** (ubuntu-latest)
- npm audit on backend and frontend
- Checks for moderate/high severity vulnerabilities
- Non-blocking (reports but doesn't fail)

#### 5. **Docker Build Job** (main branch only)
- Builds Docker images for backend, frontend, AI service
- Pushes to GitHub Container Registry (ghcr.io)
- Uses Docker layer caching
- Tags: git ref, version, commit SHA

#### 6. **Integration Test Job** (main branch only)
- PostgreSQL service container
- Runs database migrations
- Starts backend server
- Executes API integration tests
- Non-blocking test execution

#### 7. **Deploy Job** (main branch, after all other jobs)
- Placeholder for Azure Container Instances deployment
- Health check endpoint validation
- Slack notification on completion
- Requires: AZURE_CREDENTIALS secret

---

## Setting Up CI/CD for Your Repository

### Prerequisites

1. **GitHub Secrets** (Settings → Secrets and variables):
   ```
   AZURE_CREDENTIALS - Azure service principal JSON (for deployment)
   SLACK_WEBHOOK - Slack webhook URL (for notifications)
   ```

2. **Enable Actions**:
   - Settings → Actions → General
   - Allow all actions and reusable workflows

### Workflow Triggers

- **Automatic**: On push to `main` or `develop` branches
- **Automatic**: On all pull requests to `main` or `develop`
- **Manual**: Via Actions tab → CI/CD Pipeline → Run workflow

### Test Database Configuration

The CI environment uses:
- **Image**: postgis/postgis:15-3.4
- **Database**: smart_nav_test (unit tests) / smart_nav_int_test (integration tests)
- **Connection**: localhost:5432
- **Credentials**: postgres/testpass (unit tests) / postgres/inttest (integration tests)

---

## Local Development Workflow

### Running All Checks Locally

```bash
# 1. Lint and format
cd backend && npm run lint && npm run format
cd frontend && npm run lint && npm run format

# 2. Run tests with coverage
cd backend && npm test
cd frontend && npm test

# 3. Type check
cd backend && npx tsc --noEmit
cd frontend && npx tsc --noEmit

# 4. Build
cd frontend && npm run build

# 5. Security audit
cd backend && npm audit
cd frontend && npm audit
```

### Using Docker Compose for Testing

```bash
# Start full stack with test database
docker-compose up

# In separate terminal, run integration tests
cd backend && npm run test:integration
```

---

## Coverage Goals

**Target Coverage**: 80%+ line and branch coverage

**Current Coverage**:
- **Backend**:
  - Auth module: ✅ Complete (token generation, verification, hashing)
  - Routes module: 🟡 Structured (placeholders for integration tests)
  - Traffic module: 🟡 Structured (mock API responses)
  - Vehicles module: 🟡 Structured (location update flows)
  - Analytics module: 🟡 Structured (aggregation logic)

- **Frontend**:
  - Auth store: ✅ Complete (login/logout, token handling)
  - Routes store: ✅ Complete (route calculation, selection)
  - App component: ✅ Complete (auth UI, dashboard rendering)

### Expanding Test Coverage

1. **Backend**: Replace mock responses with database test fixtures
2. **Frontend**: Add component interaction tests (user clicks, form submission)
3. **E2E**: Add Playwright tests for critical user journeys
4. **Performance**: Add load testing for API endpoints under traffic simulation

---

## Debugging Failed Workflows

### Common Issues

**Tests fail locally but pass in CI**:
- Check Node version mismatch (CI uses 20.x)
- Verify database connection string
- Check environment variables (NODE_ENV=test)

**Docker build fails**:
- Ensure Dockerfile references are correct
- Check that all dependencies are in package.json
- Verify .dockerignore excludes node_modules

**Coverage upload fails**:
- Verify codecov integration is authorized
- Check coverage file paths in matrices
- Ensure jest/vitest coverage is enabled

**Deployment fails**:
- Verify Azure credentials secret is set
- Check Azure resource group exists
- Review deployment script for correct service names

### Re-running Failed Workflows

```bash
# Via GitHub UI:
1. Go to Actions tab
2. Click failed workflow run
3. Click "Re-run failed jobs"

# Or use GitHub CLI:
gh run rerun <run_id>
```

---

## Next Steps

1. **Add database migration tests** in CI pipeline
2. **Implement Playwright E2E tests** for critical user flows
3. **Add performance benchmarks** for API response times
4. **Setup SonarQube** integration for code quality analysis
5. **Configure Slack notifications** for test failures
6. **Add staging deployment** as separate job before production

---

## References

- Jest Documentation: https://jestjs.io/docs/getting-started
- Vitest Documentation: https://vitest.dev/
- GitHub Actions: https://docs.github.com/en/actions
- React Testing Library: https://testing-library.com/docs/react-testing-library/intro
- PostgreSQL Docker: https://Hub.docker.com/_/postgres
