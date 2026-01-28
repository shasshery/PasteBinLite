# Test Documentation - Pastebin Lite

This document describes the unit tests and integration tests for the Pastebin Lite application.

## Table of Contents
- [Overview](#overview)
- [Test Structure](#test-structure)
- [Running Tests](#running-tests)
- [Unit Tests](#unit-tests)
- [Integration Tests](#integration-tests)
- [Test Coverage](#test-coverage)

## Overview

The test suite consists of two main categories:

1. **Unit Tests** (`__tests__/db.test.ts`) - Tests for utility functions and business logic
2. **Integration Tests** (`__tests__/api.test.ts`) - Tests for API endpoints and full application flow

## Test Structure

```
pastebin-lite/
├── __tests__/
│   ├── db.test.ts        # Unit tests for database utilities
│   └── api.test.ts       # Integration tests for API endpoints
├── vitest.config.ts      # Vitest configuration
└── package.json          # Test scripts
```

## Running Tests

### Install Dependencies
```bash
npm install
```

### Run All Tests
```bash
npm test
```

### Run Tests in Watch Mode
```bash
npm run test:watch
```

### Run Tests with Coverage
```bash
npm run test:coverage
```

### Run Integration Tests Against Deployed App
```bash
BASE_URL=https://your-app.vercel.app npm test
```

### Run Integration Tests Against Local Server
```bash
# Terminal 1: Start the dev server
npm run dev

# Terminal 2: Run tests
BASE_URL=http://localhost:3000 npm test
```

## Unit Tests

### File: `__tests__/db.test.ts`

These tests verify the core business logic and utility functions without requiring a database or server.

#### Test Suites

##### 1. `generatePasteId()`
Tests the paste ID generation function.

**Test Cases:**
- ✅ Should generate an 8-character ID
- ✅ Should generate IDs with alphanumeric characters only
- ✅ Should generate unique IDs

**Example:**
```typescript
const id = generatePasteId();
expect(id).toHaveLength(8);
expect(id).toMatch(/^[a-zA-Z0-9]+$/);
```

##### 2. `getCurrentTime()`
Tests the time handling function with support for deterministic testing.

**Test Cases:**
- ✅ Should return current system time when TEST_MODE is not set
- ✅ Should return system time when TEST_MODE is set but no header provided
- ✅ Should use x-test-now-ms header when TEST_MODE is set
- ✅ Should ignore header when TEST_MODE is not set

**Example:**
```typescript
process.env.TEST_MODE = '1';
const mockHeaders = new Headers();
mockHeaders.set('x-test-now-ms', '1609459200000');
const time = getCurrentTime(mockHeaders);
expect(time).toBe(1609459200000);
```

##### 3. `isPasteAvailable()`
Tests the paste availability logic based on TTL and view constraints.

**Test Cases:**

**With no constraints:**
- ✅ Should always be available

**With TTL constraint:**
- ✅ Should be available before expiry
- ✅ Should be unavailable at exact expiry time
- ✅ Should be unavailable after expiry
- ✅ Should handle very short TTL

**With view count constraint:**
- ✅ Should be available before reaching max views
- ✅ Should be unavailable at max views
- ✅ Should be unavailable after exceeding max views
- ✅ Should handle max_views of 1
- ✅ Should handle zero views correctly

**With combined constraints:**
- ✅ Should be unavailable when TTL expires even if views remain
- ✅ Should be unavailable when views exhausted even if TTL not expired
- ✅ Should be available when neither constraint is triggered
- ✅ Should handle the exact moment when first constraint triggers

**Edge cases:**
- ✅ Should handle paste with createdAt of 0
- ✅ Should handle very large timestamps
- ✅ Should handle maxViews of 0 as unavailable

**Example:**
```typescript
const paste: Paste = {
  id: 'test123',
  content: 'Test content',
  createdAt: 1000000,
  ttlSeconds: 60,
  maxViews: 5,
  viewCount: 3,
};

const currentTime = 1030000; // 30 seconds after creation
const isAvailable = isPasteAvailable(paste, currentTime);
expect(isAvailable).toBe(true); // Still available
```

## Integration Tests

### File: `__tests__/api.test.ts`

These tests verify the entire application stack including API endpoints, database operations, and HTTP responses.

#### Test Suites

##### 1. Health Check (`GET /api/healthz`)
Tests the health check endpoint.

**Test Cases:**
- ✅ Should return 200 status
- ✅ Should return valid JSON
- ✅ Should have correct Content-Type header

##### 2. Create Paste (`POST /api/pastes`)
Tests paste creation with various configurations.

**Test Cases:**
- ✅ Should create a paste with only content
- ✅ Should create a paste with TTL
- ✅ Should create a paste with max views
- ✅ Should create a paste with both constraints
- ✅ Should reject empty content
- ✅ Should reject missing content
- ✅ Should reject invalid ttl_seconds (zero)
- ✅ Should reject invalid ttl_seconds (negative)
- ✅ Should reject invalid max_views (zero)
- ✅ Should reject invalid max_views (negative)

**Example:**
```bash
curl -X POST http://localhost:3000/api/pastes \
  -H "Content-Type: application/json" \
  -d '{"content":"Hello World","ttl_seconds":3600,"max_views":5}'
```

##### 3. Fetch Paste (`GET /api/pastes/:id`)
Tests paste retrieval.

**Test Cases:**
- ✅ Should retrieve an existing paste
- ✅ Should return 404 for non-existent paste
- ✅ Should have correct Content-Type header

##### 4. View Count Enforcement
Tests that view limits are properly enforced.

**Test Cases:**
- ✅ Should enforce max_views = 1
- ✅ Should enforce max_views = 2
- ✅ Should not show negative remaining_views

**Example Flow:**
```typescript
// Create paste with max_views = 1
POST /api/pastes { content: "test", max_views: 1 }
→ Returns { id: "abc123", url: "..." }

// First fetch succeeds
GET /api/pastes/abc123
→ 200 OK { content: "test", remaining_views: 0, ... }

// Second fetch fails
GET /api/pastes/abc123
→ 404 Not Found
```

##### 5. TTL Enforcement
Tests time-based expiry with deterministic time testing.

**Test Cases:**
- ✅ Should allow access before expiry
- ✅ Should deny access after expiry

**Example:**
```typescript
// Create paste with 60 second TTL
POST /api/pastes { content: "test", ttl_seconds: 60 }

// Access before expiry (with test time header)
GET /api/pastes/abc123
Headers: { 'x-test-now-ms': '1000030000' } // 30 seconds later
→ 200 OK

// Access after expiry
GET /api/pastes/abc123
Headers: { 'x-test-now-ms': '1000061000' } // 61 seconds later
→ 404 Not Found
```

##### 6. Combined Constraints
Tests that both TTL and view limits work together correctly.

**Test Cases:**
- ✅ Should expire when TTL triggers first
- ✅ Should expire when view limit triggers first

##### 7. HTML View (`GET /p/:id`)
Tests the HTML paste viewing page.

**Test Cases:**
- ✅ Should return HTML content
- ✅ Should contain the paste content
- ✅ Should return 404 for non-existent paste

## Test Coverage

To generate a test coverage report:

```bash
npm run test:coverage
```

This will produce a coverage report showing:
- **Statements**: Percentage of code statements executed
- **Branches**: Percentage of conditional branches tested
- **Functions**: Percentage of functions called
- **Lines**: Percentage of code lines executed

### Expected Coverage

The test suite aims for:
- ✅ **80%+** overall code coverage
- ✅ **90%+** coverage of business logic functions
- ✅ **100%** coverage of critical paths (paste creation, retrieval, expiry)

## Testing Best Practices

### 1. Unit Tests
- Test each function in isolation
- Mock external dependencies (database, time)
- Test edge cases and boundary conditions
- Keep tests fast (< 1ms per test)

### 2. Integration Tests
- Test real API endpoints
- Test actual database operations
- Test error scenarios (404s, 400s)
- Use realistic data

### 3. Test Data
- Use descriptive test data that makes tests self-documenting
- Clean up test data after tests (if applicable)
- Use unique IDs to avoid conflicts

### 4. Assertions
- Be specific with assertions
- Test both success and failure cases
- Verify response structure, not just status codes

## Continuous Integration

These tests are designed to run in CI/CD pipelines:

```yaml
# Example GitHub Actions workflow
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm test
      - run: npm run test:coverage
```

## Troubleshooting

### Tests Failing Locally

1. **Check Node.js version**: Ensure you're using Node.js 18+
   ```bash
   node --version
   ```

2. **Clean install**:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **Check environment variables**: Ensure `.env.local` is configured correctly

### Integration Tests Failing

1. **Server not running**: Make sure the dev server is running for local tests
   ```bash
   npm run dev
   ```

2. **Database connection**: Verify KV credentials are correct

3. **Port conflicts**: Ensure port 3000 is available

### Slow Tests

1. **Reduce parallelism**: Vitest runs tests in parallel by default
   ```bash
   vitest --no-threads
   ```

2. **Run specific tests**:
   ```bash
   vitest db.test.ts
   ```

## Adding New Tests

### Template for Unit Test
```typescript
describe('MyFunction', () => {
  it('should do something specific', () => {
    // Arrange
    const input = 'test';
    
    // Act
    const result = myFunction(input);
    
    // Assert
    expect(result).toBe('expected');
  });
});
```

### Template for Integration Test
```typescript
describe('POST /api/my-endpoint', () => {
  it('should create a resource', async () => {
    const response = await fetch(`${BASE_URL}/api/my-endpoint`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ data: 'test' }),
    });
    
    expect(response.status).toBe(201);
    const data = await response.json();
    expect(data).toHaveProperty('id');
  });
});
```

## Resources

- [Vitest Documentation](https://vitest.dev/)
- [Next.js Testing Guide](https://nextjs.org/docs/testing)
- [Testing Best Practices](https://testingjavascript.com/)

## Support

If you encounter issues with tests:
1. Check this documentation
2. Review test output carefully
3. Run tests with `--verbose` flag for more details
4. Open an issue in the repository

---

**Last Updated**: January 2026
**Test Framework**: Vitest 1.6.0
