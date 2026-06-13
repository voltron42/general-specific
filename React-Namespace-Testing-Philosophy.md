# React-Namespace Testing Philosophy

Testing for zero-build-react applications using importNamespace dependency injection and mock.js + Mockabilly for granular control.

## Philosophy: Clojure-Inspired Namespace Mocking

The importNamespace framework mimics Clojure's import management by resolving dependencies at the namespace registration level. This philosophy extends to testing: **mock at the dependency injection layer, not the module level**.

Instead of mocking entire modules (Jest's `jest.mock()`), you mock the *specific dependencies* a namespace needs:

```javascript
// Production
namespace("userService", {
  "apiClient": "api",
  "cache": "cache"
}, function({api, cache}) {
  return { getUser: function(id) { /* ... */ } };
});

// Test: Mock only the dependencies this namespace uses
let mockApi = Mockabilly.mockFunction()
  .addParam("id", "number")
  .thenReturn({ id: 1, name: "Alice" });

let service = global.import("userService", {
  "apiClient": { fetch: mockApi.build() },
  "cache": { invalidate: mockCache.build() }
}, false); // false = no fallback to real imports
```

This approach:
- ✓ Mirrors Clojure's explicit import resolution
- ✓ Forces visibility into dependencies (can't accidentally import real services)
- ✓ Enables 1:1 test parity with Clojure's namespace testing
- ✓ Works with any test runner (Mocha, Jest, custom)

---

## Core Mocking Infrastructure

### mock.js (Test-Mode Import System)

Provides an alternative `global.import()` function that:
1. Maintains a namespace registry
2. Accepts mocked dependencies as a second parameter
3. Replaces dependencies before invoking the namespace factory
4. Throws error if required dependencies aren't provided (when `allowImports=false`)

**Usage:**
```javascript
// Register namespace (happens in production code)
namespace("userService", {
  "apiClient": "api",
  "cache": "cache"
}, function({api, cache}) {
  return { getUser: id => api.fetch(id) };
});

// In tests, provide mocks
let service = global.import("userService", {
  "apiClient": { fetch: mockApiFn },
  "cache": { get: mockCacheFn }
}, false);
```

### Mockabilly (Function Verification Framework)

Provides granular function mocking with:
- Parameter tracking and type validation
- Configurable return behaviors
- Call metering (count, parameters, return values)

**Key Methods:**
```javascript
let mock = Mockabilly.mockFunction()
  .addParam("id", "number")          // Parameter name and type
  .addParam("options", "object")
  .thenReturn({ success: true })     // Return on first call
  .thenReturn({ cached: true });     // Return on second call (cycles)

mock.build();                         // Returns the callable mock function

// Verification
mock.meter.getCallCount();            // How many times called?
mock.meter.getCall(0);                // Get specific call details
mock.meter.getLastCall();             // Get last call
mock.meter.getCall(0).getParameter("id");     // Get parameter value
mock.meter.getCall(0).getReturnValue();       // Get return value
```

---

## File Structure

```
src/
  services/
    userService.js          # Namespace definition
    userService.test.js     # Unit tests (1:1 mapping)
    apiClient.js            # Namespace definition
    apiClient.test.js       # Unit tests
  components/
    UserCard.js             # Namespace definition
    UserCard.test.js        # Unit tests
    Header.js
    Header.test.js
tests/
  setup/
    test-helpers.js         # Common setup, test utilities
    mock-registry.js        # Namespace registry initialization
  integration/
    userWorkflow.test.js    # Multi-namespace workflows
    authFlow.test.js
  e2e/
    user-creation.spec.js   # Browser automation (Playwright)
    login.spec.js
  fixtures/
    users.json              # Mock data
    responses.json
lib/
  mock.js                   # Test-mode import system (from gizmo-atheneum)
  mockabilly.js             # Function mocking framework (from gizmo-atheneum)
package.json
```

### 1:1 Mapping Rule

Every source file gets a corresponding test file:
- `src/services/userService.js` → `src/services/userService.test.js`
- `src/components/UserCard.js` → `src/components/UserCard.test.js`

This mirrors C#/.NET, Clojure, and Angular patterns, ensuring clear visibility into what's tested.

---

## Test Execution Pipeline

### 1. Test Setup (Runs Before All Tests)

**tests/setup/test-helpers.js:**
```javascript
const { mock } = require('../lib/mock.js');
const { Mockabilly } = require('../lib/mockabilly.js');

// Load ALL source namespaces (they auto-register with the framework)
require('../../src/services/userService.js');
require('../../src/services/apiClient.js');
require('../../src/components/UserCard.js');
require('../../src/components/Header.js');

// Make utilities globally available for all tests
global.Mockabilly = Mockabilly;

// Helper to create mocked services
global.createMockService = function(serviceName, dependencyMocks) {
  let mocks = {};
  Object.entries(dependencyMocks).forEach(([depName, mockSpec]) => {
    mocks[depName] = Mockabilly.mockFunction()
      .addParam(...mockSpec.params)
      .thenReturn(mockSpec.returns)
      .build();
  });
  return global.import(serviceName, mocks, false);
};

// Helper for assertions (optional, for framework-agnostic testing)
global.assert = {
  equals: (actual, expected, message) => {
    if (actual !== expected) throw new Error(`${message}: expected ${expected}, got ${actual}`);
  },
  isTrue: (value, message) => {
    if (!value) throw new Error(message);
  },
  throws: (fn, message) => {
    try {
      fn();
      throw new Error(`${message}: expected exception but none thrown`);
    } catch (e) {
      // Expected
    }
  }
};
```

### 2. Individual Unit Test

**src/services/userService.test.js:**
```javascript
describe("userService", function() {
  
  it("should fetch user from API", function() {
    // Create mock API function
    let mockApi = Mockabilly.mockFunction()
      .addParam("id", "number")
      .thenReturn({ id: 1, name: "Alice" });
    
    // Import service with mocked dependencies
    let service = global.import("userService", {
      "apiClient": { fetch: mockApi.build() },
      "cache": { get: Mockabilly.mockFunction().thenReturn(null).build() }
    }, false);
    
    // Call the service method
    let result = service.getUser(1);
    
    // Verify behavior
    if (result.id !== 1) throw new Error("Expected user ID to be 1");
    if (mockApi.meter.getCallCount() !== 1) throw new Error("API should be called once");
    if (mockApi.meter.getLastCall().getParameter("id") !== 1) throw new Error("Wrong ID passed");
  });
  
  it("should return cached user if available", function() {
    let mockCache = Mockabilly.mockFunction()
      .addParam("userId", "number")
      .thenReturn({ id: 1, name: "Alice", cached: true });
    
    let mockApi = Mockabilly.mockFunction()
      .thenReturn(null);
    
    let service = global.import("userService", {
      "apiClient": { fetch: mockApi.build() },
      "cache": { get: mockCache.build() }
    }, false);
    
    let result = service.getUser(1);
    
    if (!result.cached) throw new Error("Expected cached result");
    if (mockApi.meter.getCallCount() !== 0) throw new Error("API should not be called when cache hit");
  });
  
});
```

### 3. Integration Test (Multi-Namespace)

**tests/integration/userWorkflow.test.js:**
```javascript
describe("User Creation Workflow", function() {
  
  it("should create user, cache it, and notify subscribers", function() {
    // Create mocks for external dependencies
    let mockApi = Mockabilly.mockFunction()
      .addParam("userData", "object")
      .thenReturn({ id: 1, created: true });
    
    let mockCache = Mockabilly.mockFunction()
      .addParam("userId", "number")
      .addParam("user", "object")
      .thenReturn(true);
    
    // Import userService with mocked external API
    let userService = global.import("userService", {
      "apiClient": { create: mockApi.build() },
      "cache": { set: mockCache.build() }
    }, false);
    
    // Import notificationService with REAL userService (integration)
    let notifier = global.import("notificationService", {
      "userService": userService
    }, false);
    
    // Execute workflow
    let result = notifier.notifyUserCreated({ name: "Bob", email: "bob@example.com" });
    
    // Verify interactions
    if (mockApi.meter.getCallCount() !== 1) throw new Error("API create not called");
    if (mockCache.meter.getCallCount() !== 1) throw new Error("Cache set not called");
    if (!result.notified) throw new Error("User should be notified");
  });
  
});
```

### 4. E2E Test (Browser Automation)

**tests/e2e/user-creation.spec.js (using Playwright):**
```javascript
const { test, expect } = require('@playwright/test');

test.describe('User Creation Flow', () => {
  test('should create and display new user', async ({ page }) => {
    await page.goto('http://localhost:3000');
    
    // Fill form
    await page.fill('input[name="name"]', 'Alice');
    await page.fill('input[name="email"]', 'alice@example.com');
    
    // Submit
    await page.click('button:has-text("Create User")');
    
    // Verify
    await expect(page.locator('text=User created successfully')).toBeVisible();
    await expect(page.locator('text=Alice')).toBeVisible();
  });
});
```

---

## Test Execution Commands

### Babel Configuration for JSX Testing

Since zero-build-react uses Babel on-the-fly (like Scullery Plateau and Catchpenny Colonnade), tests must also transform JSX at runtime.

**.babelrc:**
```json
{
  "presets": ["@babel/preset-react"]
}
```

**tests/setup/babel-register.js:**
```javascript
require("@babel/register")({
  presets: ["@babel/preset-react"],
  extensions: [".js", ".jsx"]
});
```

**tests/setup/test-helpers.js:**
```javascript
// MUST load Babel before importing any JSX
require('./babel-register.js');

const { Mockabilly } = require('../lib/mockabilly.js');

// Load all namespace definitions (which may contain JSX)
require('../../src/services/userService.js');
require('../../src/components/UserCard.js');

global.Mockabilly = Mockabilly;

// Helper utilities...
global.createMockService = function(serviceName, dependencyMocks) {
  // ...
};
```

**.mocharc.json:**
```json
{
  "require": ["tests/setup/babel-register.js"],
  "spec": ["src/**/*.test.js", "tests/integration/**/*.test.js"],
  "watch-files": ["src/**/*.js", "tests/**/*.js"]
}
```

**Result:** Babel transforms JSX before Mocha runs tests, matching how JSX is transformed in the browser during development.

### package.json Scripts

```json
{
  "scripts": {
    "test": "mocha 'src/**/*.test.js'",
    "test:watch": "mocha 'src/**/*.test.js' --watch",
    "test:unit": "mocha 'src/**/*.test.js'",
    "test:integration": "mocha 'tests/integration/**/*.test.js'",
    "test:all": "npm run test:unit && npm run test:integration",
    "coverage": "nyc mocha 'src/**/*.test.js'",
    "e2e": "playwright test tests/e2e/",
    "start": "node index.js"
  },
  "devDependencies": {
    "@babel/core": "^7.x.x",
    "@babel/register": "^7.x.x",
    "@babel/preset-react": "^7.x.x",
    "mocha": "^10.2.0",
    "nyc": "^15.1.0",
    "playwright": "^1.40.0"
  }
}
```

**.mocharc.json** is automatically loaded by Mocha, so you don't need `--require` flags in scripts anymore. Babel register is applied automatically.

### Developer Workflow

**During active development:**
```bash
# Terminal 1: Watch tests (instant feedback)
npm run test:watch

# Terminal 2: Code your feature
# Edit src/services/myService.js
# Edit src/services/myService.test.js
# Watch detects changes and re-runs tests
```

**Before committing:**
```bash
npm run test:all      # Run unit + integration
npm run coverage      # Generate coverage report
npm run e2e           # Run browser tests (optional pre-commit)
```

**Coverage Report:**
```bash
npm run coverage

# Generates:
# coverage/index.html           (HTML coverage report)
# coverage/lcov.info            (For CI systems)
```

---

## CI/CD Integration (GitHub Actions)

**.github/workflows/test.yml:**
```yaml
name: Tests

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:unit
      
  integration-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:integration
      
  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run e2e
      
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run coverage
      - uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info
          fail_ci_if_error: false
```

This setup runs all test suites in parallel, providing fast feedback. Coverage reports upload to Codecov for tracking trends.

---

## Key Principles

### 1:1 Code-to-Test Mapping
Every source namespace has a corresponding test file. This ensures test coverage is obvious and gaps are visible.

### Mock at the DI Layer
Mocking happens when importing the namespace, not when requiring modules. This forces explicit dependency awareness and mirrors Clojure's philosophy.

### Granular Mocking with Mockabilly
Mock individual functions with:
- Parameter validation
- Configurable return sequences
- Call metering for verification

### Three-Layer Test Architecture
1. **Unit Tests**: Single namespace in isolation, all external dependencies mocked
2. **Integration Tests**: Multi-namespace workflows, external dependencies mocked
3. **E2E Tests**: Full browser workflows, real backend (or staging)

### Test ASAP Discipline (Automatic)
When implementing a namespace:
1. Write the namespace function/method
2. Write tests immediately (same action)
3. Verify tests pass
4. Code + tests = one atomic unit of work

---

## Advantages of This Approach

✓ **No build step required** — Tests run directly in Node.js with zero compilation  
✓ **Framework-agnostic** — Use Mocha, Jest, or custom test runner  
✓ **Clojure-aligned** — Namespace mocking mirrors Clojure's import management  
✓ **Self-contained** — mock.js + Mockabilly, no external DI frameworks  
✓ **Composable** — Test complex workflows by combining mocked and real namespaces  
✓ **Fast execution** — No browser overhead for unit/integration tests  
✓ **Watch mode** — Instant feedback during development  
✓ **Method verification** — Mockabilly tracks actual calls, not just line coverage  
✓ **Parallel CI** — Unit, integration, e2e run independently  
✓ **1:1 parity with Clojure** — Same principles, different syntax  

---

## Example: Complete Service + Tests

### Source: userService.js

```javascript
namespace("userService", {
  "apiClient": "api",
  "cache": "cache"
}, function({api, cache}) {
  return {
    getUser: function(id) {
      let cached = cache.get(id);
      if (cached) return cached;
      
      let user = api.fetch(id);
      cache.set(id, user);
      return user;
    },
    
    createUser: function(userData) {
      let user = api.create(userData);
      cache.invalidate();
      return user;
    }
  };
});
```

### Tests: userService.test.js

```javascript
describe("userService", function() {
  
  it("should return cached user on subsequent calls", function() {
    let mockApi = Mockabilly.mockFunction()
      .addParam("id", "number")
      .thenReturn({ id: 1, name: "Alice" });
    
    let mockCache = Mockabilly.mockFunction()
      .addParam("id", "number")
      .thenReturn(null)  // First call: cache miss
      .thenReturn({ id: 1, name: "Alice" }); // Second call: cache hit
    
    let service = global.import("userService", {
      "apiClient": { fetch: mockApi.build() },
      "cache": {
        get: mockCache.build(),
        set: Mockabilly.mockFunction().thenReturn(true).build()
      }
    }, false);
    
    // First call: hits API
    let result1 = service.getUser(1);
    if (mockApi.meter.getCallCount() !== 1) throw new Error("API called on first getUser");
    
    // Second call: hits cache
    let result2 = service.getUser(1);
    if (mockApi.meter.getCallCount() !== 1) throw new Error("API should not be called twice");
  });
  
  it("should create user and invalidate cache", function() {
    let mockApi = Mockabilly.mockFunction()
      .addParam("userData", "object")
      .thenReturn({ id: 2, name: "Bob" });
    
    let mockCache = Mockabilly.mockFunction()
      .thenReturn(true);
    
    let service = global.import("userService", {
      "apiClient": { create: mockApi.build() },
      "cache": { invalidate: mockCache.build() }
    }, false);
    
    let result = service.createUser({ name: "Bob", email: "bob@example.com" });
    
    if (result.id !== 2) throw new Error("User not created");
    if (mockCache.meter.getCallCount() !== 1) throw new Error("Cache not invalidated");
  });
  
});
```

---

## Comparison to Other Approaches

| Aspect | React-Namespace | Jest with Moq | Angular TestBed |
|--------|-----------------|---------------|-----------------|
| **Mocking Strategy** | DI-layer (namespace registration) | Module-level (jest.mock) | Dependency injection (TestBed) |
| **Framework Requirement** | None (Mocha, Jest, custom) | Jest required | Angular TestBed required |
| **Test Organization** | 1:1 namespace mapping | 1:1 file mapping | 1:1 service mapping |
| **Dependency Specification** | Explicit in namespace import | Implicit in jest.mock | Explicit in TestBed |
| **Build Step** | None | None | None |
| **Browser Compatibility** | Node.js only for units | Node.js only for units | Browser (via Karma) |
| **Clojure Alignment** | Mirrors Clojure imports | Modern JS approach | Angular convention |

---

## Resources

- [importNamespace Framework](https://github.com/gizmo-atheneum/gizmo-atheneum.github.io/tree/gh-pages/structure/importnamespace)
- [mock.js Source](https://github.com/gizmo-atheneum/gizmo-atheneum.github.io/blob/gh-pages/structure/importnamespace/mock.js)
- [Mockabilly Framework](https://github.com/gizmo-atheneum/gizmo-atheneum.github.io/blob/gh-pages/testing/Mockabilly/mockabilly.js)
- [Mocha Test Framework](https://mochajs.org/)
- [Playwright for E2E Testing](https://playwright.dev/)
- [NYC (nyc) Coverage Tool](https://github.com/istanbuljs/nyc)
