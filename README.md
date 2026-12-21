# GraphQL API Testing Suite

[![GraphQL API Tests](https://github.com/kushanparikh/graphql-testing-framework/actions/workflows/graphql.yml/badge.svg)](https://github.com/kushanparikh/graphql-testing-framework/actions/workflows/graphql.yml)

**Portfolio Project 2:** Comprehensive GraphQL API testing framework demonstrating modern API testing expertise.

---
###### 📖 New to this portfolio? visit: [Portfolio Overview](https://github.com/users/kushanparikh/projects/3/views/5?pane=info)
---

## 🎯 Project Overview

This project is a standalone GraphQL API testing framework built with TypeScript and Jest. It demonstrates comprehensive testing capabilities across multiple public GraphQL APIs, covering queries, mutations, schema validation, error handling, authentication, and performance testing.

---

## 🚀 Tech Stack

| Category | Technology | Purpose |
|----------|------------|---------|
| **Language** | TypeScript | Type-safe test development |
| **Testing Framework** | Jest | Industry-standard JavaScript testing |
| **GraphQL Client** | graphql-request | Lightweight, testing-focused GraphQL client |
| **Test Client Wrapper** | GraphQLTestClient | Custom wrapper with enhanced testing features |
| **CI/CD** | GitHub Actions | Automated test execution |
| **Coverage** | Jest Coverage | Code coverage reporting |

---

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Git

---

## 🛠️ Installation

### 1. Clone the repository
```bash
git clone https://github.com/kushanparikh/graphql-testing-framework.git
cd graphql-testing-framework
```

### 2. Install dependencies
```bash
npm install
```

### 3. Verify installation
```bash
npm test
```

---

## 📦 Project Dependencies

### Runtime Dependencies
```json
{
  "graphql": "^16.8.1",
  "graphql-request": "^6.1.0",
  "dotenv": "^17.2.4"
}
```

### Development Dependencies
```json
{
  "@types/jest": "^29.5.11",
  "@types/node": "^20.10.6",
  "jest": "^29.7.0",
  "ts-jest": "^29.1.1",
  "typescript": "^5.3.3"
}
```

---

## 🏗️ Project Structure

```
graphql-testing-framework/
├── tests/                          # Test specifications
│   ├── queryOpsForCountries.test.ts    # Countries API query tests
│   ├── queryOpsForSpaceX.test.ts       # SpaceX API query tests
│   ├── queryOpsForRickAndMorty.test.ts # Rick & Morty API query tests
│   ├── mutationOpsForSpaceX.test.ts    # SpaceX API mutation tests
│   ├── queryOpsForGitHubAuth.test.ts   # GitHub API authentication tests (6)
│   ├── errors/                         # Error handling tests
│   │   └── error-handling.test.ts
│   ├── performance/                    # Performance benchmarks
│   │   └── performance.test.ts
│   └── schema/                         # Schema validation tests
│       ├── countries-schema.test.ts
│       └── spacex-schema.test.ts
├── utils/                          # Utility modules
│   ├── graphql-client.ts           # GraphQLTestClient wrapper
│   └── schema-introspection.ts     # Schema introspection utilities
├── docs/                           # Documentation
│   ├── ARCHITECTURE.md             # Framework architecture and patterns
│   ├── LEARNING_NOTES.md           # GraphQL testing insights and reference
│   ├── API_COVERAGE.md             # Coverage matrix and API details
│   └── DESIGN_DECISIONS.md         # Technology choices and trade-offs
├── jest.config.js                  # Jest configuration (ESM)
├── tsconfig.json                   # TypeScript configuration
├── package.json                    # Dependencies and scripts
├── CHANGELOG.md                    # Version history
└── README.md                       # This file
```

---

## 🧪 Test Coverage

This framework demonstrates comprehensive GraphQL testing capabilities:

| Category | Test File | Tests | Description |
|----------|-----------|-------|-------------|
| **Query Operations** | `queryOpsForCountries.test.ts` | 6 | Basic queries, variables, nested data, filtering |
| **Query Operations** | `queryOpsForSpaceX.test.ts` | 2 | Negative tests during upstream outage (`[KNOWN OUTAGE]`) |
| **Query Operations** | `queryOpsForRickAndMorty.test.ts` | 9 | Fragments, aliases, pagination, nested traversal, multi-resource, filtering |
| **Mutation Operations** | `mutationOpsForSpaceX.test.ts` | 4 | Hasura-style mutations (insert, update, delete) + validation-error test |
| **Authentication** | `queryOpsForGitHubAuth.test.ts` | 6 | Authenticated queries, rate limits, invalid tokens, token scopes |
| **Error Handling** | `errors/error-handling.test.ts` | 7 | Invalid inputs, syntax errors, type violations |
| **Performance** | `performance/performance.test.ts` | 5 | Query benchmarks, comparative timing |
| **Schema Validation** | `schema/countries-schema.test.ts` | 24 | Types, fields, relationships, queries |
| **Schema Validation** | `schema/spacex-schema.test.ts` | 28 | Types, fields, queries, mutations, relationships |
| **Utility Helpers** | `tests/utils/` (2 files) | 16 | Client methods, network failures, schema helper lookups |
| **Total** | | **107** | |

### Test Categories

| Category | Status | Details |
|----------|--------|---------|
| **Query Operations** | ✅ Implemented | Basic queries, variables, nested objects, arrays, filtering, fragments, aliases, pagination, nested traversal, multi-resource queries |
| **Mutation Operations** | ✅ Implemented | Hasura-style CRUD mutations (API returns null - read-only) + validation-error test |
| **Error Handling** | ✅ Implemented | Invalid inputs, syntax errors, missing variables |
| **Performance Testing** | ✅ Implemented | Query timing with `measureQuery()` |
| **Response Validation** | ✅ Implemented | Status codes, content-type headers via `rawRequest()` |
| **Schema Validation** | ✅ Implemented | Type existence, field validation, relationships via introspection |
| **Authentication** | ✅ Implemented | GitHub API with token auth, rate limits, error handling, token scopes |

### GraphQLTestClient Wrapper Methods

The framework includes a custom `GraphQLTestClient` wrapper that provides specialized methods for different testing scenarios:

| Method | Use Case | Returns |
|--------|----------|---------|
| `request()` | Data-only tests (90% of cases) | Just the data |
| `rawRequest()` | Need headers, status, metadata | Full response with auto-validation |
| `requestExpectingError()` | Negative/error tests | void (asserts throw) |
| `measureQuery()` | Performance testing | `{ data, time }` in milliseconds |
| `batchRequests()` | Multiple queries at once | Array of data |
| `setHeaders()` | Dynamic header updates | void |
| `setAuthToken()` | Authentication testing | void |

### Schema Introspection Utilities

The framework includes `utils/schema-introspection.ts` for validating GraphQL schemas:

| Function | Purpose | Returns |
|----------|---------|---------|
| `getSchemaTypes()` | List all types in schema | `string[]` |
| `getTypeDetails()` | Get type kind, fields, metadata | `TypeDetails` |
| `getTypeFields()` | Get field names for a type | `string[]` |
| `getFieldInfo()` | Get specific field details | `FieldInfo` |
| `getAvailableQueries()` | List query operations | `string[]` |
| `getAvailableMutations()` | List mutation operations | `string[]` |
| `typeExists()` | Check if type exists | `boolean` |
| `getTypeKind()` | Get type kind (OBJECT, SCALAR, etc.) | `string` |

---

## 🎓 Skills Demonstrated

### GraphQL Expertise
- Query and mutation operations
- Schema introspection and validation
- Variables and fragments
- Error handling patterns
- Authentication with JWT tokens
- WebSocket subscriptions (optional)

### API Testing Skills
- Comprehensive test coverage strategies
- Data-driven testing patterns
- Performance benchmarking
- Error handling and edge cases
- Mock server integration

### Software Engineering
- TypeScript best practices
- Clean code architecture
- CI/CD integration
- Professional documentation
- Design decision rationale

---

## 🔗 Target APIs

This framework tests against multiple public GraphQL APIs:

### Currently Implemented

| API | Endpoint | Features Tested |
|-----|----------|-----------------|
| **Countries API** | https://countries.trevorblades.com/ | Queries, variables, nested data, filtering, error handling |
| **SpaceX API** | https://spacex-production.up.railway.app/ | Paginated queries (negative tests during upstream outage), Hasura-style mutations |
| **Rick and Morty API** | https://rickandmortyapi.com/graphql | Fragments, aliases, pagination, nested traversal, multi-resource queries, filtering |
| **GitHub GraphQL API** | https://api.github.com/graphql | Authentication, rate limiting, token validation, repo queries |

---

## 📚 Available Commands

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage report
npm run test:coverage

# Run specific test file
npm test -- queryOpsForCountries
```

> **Note:** Use `npm test` (not `npx jest`). The test script is configured with required Node.js flags for ESM support. See [DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md#3-jest-esm-configuration) for details.

---

## 📖 Documentation

- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Framework architecture, design patterns, and data flows
- **[LEARNING_NOTES.md](docs/LEARNING_NOTES.md)** - GraphQL testing concepts, patterns, and troubleshooting
- **[API_COVERAGE.md](docs/API_COVERAGE.md)** - Coverage matrix, per-API details, and feature breakdown
- **[DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md)** - Technology choices and trade-offs
- **[CHANGELOG.md](CHANGELOG.md)** - Version history and updates

---

## 📊 Portfolio Project Tracking

This is **Project 2** of a 5-project SDET portfolio demonstrating modern test automation expertise.

**View complete portfolio roadmap:**  
[📖 SDET Portfolio Tracker - All 5 Projects](https://github.com/users/kushanparikh/projects/3/views/5?pane=info)

**Portfolio Status:**
- ✅ **Project 1**: Playwright + TypeScript Framework (Complete - 86 tests)
- ✅ **Project 2**: GraphQL API Testing Suite (Complete - v1.0.1) ← *You are here*
- 📋 **Project 3**: gRPC Testing Harness (Planned - Feb 2026)
- 📋 **Project 4**: Authentication Testing Framework (Planned - Feb-Mar 2026)
- 📋 **Project 5**: Unified Test Reporting Platform (Planned - Mar 2026

---

## 🔄 Project Status

**Current Phase:** Complete (v1.0.1; known issues open)
- ✅ Project structure created with category-based test organization
- ✅ Dependencies installed
- ✅ Jest + TypeScript + ESM configured
- ✅ Design decisions documented
- ✅ Query operations tests implemented (23 tests across 4 APIs)
- ✅ Rick & Morty API query operations implemented (9 tests: fragments, aliases, pagination, nested traversal, multi-resource, filtering)
- ✅ Mutation operations tests implemented (4 tests)
- ✅ Error handling suite with cross-API coverage (7 tests)
- ✅ Performance benchmarking suite with comparative tests (5 tests)
- ✅ JSDoc documentation added to all test files
- ✅ GraphQLTestClient wrapper implemented with multiple testing methods
- ✅ Schema introspection utilities created
- ✅ Schema validation tests implemented (52 tests)
- ✅ CI/CD pipeline implemented (GitHub Actions)
- ✅ GitHub API authentication tests implemented (6 tests)
- ✅ ARCHITECTURE.md — Framework design, patterns, data flows, CI/CD architecture
- ✅ LEARNING_NOTES.md — GraphQL concepts, patterns, troubleshooting, quick reference
- ✅ API_COVERAGE.md — Coverage matrix, per-API details, feature matrix

**Open items (see TODO.md):**
- Restore SpaceX positive tests when the upstream recovers
- Test the `batchRequests` success path (no suite API supports batching)

---

## Design notes

**What it is.** A Jest + TypeScript integration suite against four public GraphQL APIs (Countries, SpaceX, Rick and Morty, GitHub). It covers queries, mutations, schema introspection, auth, errors and response time.

**Key choices**
- **One thin client wrapper.** `GraphQLTestClient` sits over `graphql-request` with a method per kind of test: `request()` returns data, `rawRequest()` also checks HTTP 200 and a JSON content type, `requestExpectingError()` for negative cases, `measureQuery()` for timing. Errors are rewrapped with the endpoint, a query snippet and the variables, and timeouts are told apart from network failures, so a CI failure says what was sent.
- **Schema tests through introspection.** `utils/schema-introspection.ts` reads `__schema` and `__type`, so tests check that types, fields and operations exist. That catches a breaking schema change a data query might never touch.
- **The wrapper is tested offline**: an unreachable local port for network errors and a local server that never answers for timeouts.
- **Secrets stay out of the repo.** GitHub auth tests read `GITHUB_TOKEN` (from `.env` locally, the Actions token in CI) and skip when it's missing.
- **Outages are modelled, not hidden.** SpaceX's upstream is down, so those tests are tagged `[KNOWN OUTAGE]` and assert the failure. They will fail when it recovers, which is the cue to restore them.

**CI.** GitHub Actions on Ubuntu, on push, PR, manual and a daily schedule. Jest runs one file at a time because parallel workers trip the Countries API's rate limit. Coverage, with an 80% threshold, runs on everything but the schedule. The HTML report, coverage and a Jest JSON for unified-test-reporting are uploaded.

**Trade-offs.** Public APIs give real network behaviour but flaky upstreams. The 2 to 3 second latency checks are smoke checks, not benchmarks. ESM needs `--experimental-vm-modules`, so tests must run through `npm test`.

**Next.** A local mock GraphQL server for the mutation and batching paths the public APIs can't serve, and a check that diffs the introspected schema against a stored snapshot.

---

## 🤝 Design Philosophy

### Why Jest over Vitest?
78% of SDET job descriptions mention Jest explicitly. Industry standard > Technical superiority for portfolio purposes.

### Why graphql-request over Apollo Client?
Purpose-built for testing scenarios. 28x smaller package size (5KB vs 140KB), cleaner API, faster test execution.

**See [DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md) for complete rationale.**

---

## 📝 Version History

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

**Current Version:** v0.9.0 - Documentation (ARCHITECTURE.md, LEARNING_NOTES.md, API_COVERAGE.md)

---

## ⚙️ Jest Configuration

This project uses Jest with TypeScript in ESM (ECMAScript Modules) mode. Key configuration details:

| Setting | Value | Purpose |
|---------|-------|---------|
| **Config File** | `jest.config.js` | ESM-compatible JavaScript config |
| **Preset** | `ts-jest/presets/default-esm` | TypeScript + ESM support |
| **Test Runner** | `node --experimental-vm-modules` | Required for ESM in Jest |
| **Transform** | `ts-jest` with `useESM: true` | Compiles TypeScript to ESM |

```javascript
// jest.config.js
export default {
  preset: 'ts-jest/presets/default-esm',
  testEnvironment: 'node',
  extensionsToTreatAsEsm: ['.ts'],
  transform: {
    '^.+\\.tsx?$': ['ts-jest', { useESM: true }]
  }
};
```

> See [DESIGN_DECISIONS.md](docs/DESIGN_DECISIONS.md#3-jest-esm-configuration) for the full rationale behind these choices.

---

## 📬 Contact

**Kushan Parikh**  
SDET Portfolio Project  
GitHub: [@kushanparikh](https://github.com/kushanparikh)

---

## 📄 License

This project is part of a professional portfolio and is available for review and learning purposes.

---

*Last Updated: February 8, 2026*
