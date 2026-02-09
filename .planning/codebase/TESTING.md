# Testing Patterns

**Analysis Date:** 2026-02-09

## Test Framework

**Runner:**
- Jest [v25.5.4 for ext-tour/common, v29.7.0 for jobs]
- Config locations:
  - `app/workspace/packages/ext-tour/jest.config.js`: Basic ts-jest preset
  - `app/workspace/packages/common/jest.config.js`: Basic ts-jest preset
  - `jobs/jest.config.js`: ts-jest with jest-expect-message setup

**Assertion Library:**
- Jest's built-in expect API

**Run Commands:**
```bash
# ext-tour, common packages
yarn test                    # Run all tests with verbose output
jest --verbose              # Explicit verbose mode
node --inspect-brk ./node_modules/.bin/jest  # Debug mode (ext-tour only)

# jobs
npm run test                # Run all tests (jest command)
```

**Additional Setup:**
- `jest-expect-message` package installed (jobs): Allows custom error messages with expect
- ESLint integration: `jest` environment set in ESLint config for global test functions

## Test File Organization

**Location:**
- Co-located with source files in same directory
- Example: `src/utils.ts` → `src/utils.test.ts`

**Naming:**
- `.test.ts` suffix for TypeScript unit tests
- Example: `utils.test.ts`, `doc.test.ts`, `cached-data.test.ts`, `creator-actions.test.ts`

**Structure by repo:**

**ext-tour package** (`app/workspace/packages/ext-tour/src/`):
- `utils.test.ts`: 157 lines - URL utilities, cookie handling
- `doc.test.ts`: 114 lines - DOM serialization utilities

**common package** (`app/workspace/packages/common/src/`):
- `utils.test.ts`: 27 lines - Time display formatting

**client package** (`app/workspace/packages/client/src/`):
- `entity-processor.test.ts`: 76 lines - Screen grouping logic (mostly commented out)
- `screen-adjacency-list.test.ts`: 183 lines - Graph creation and path finding
- `component/screen-editor/utils/creator-actions/creator-actions.test.ts`: 160 lines - DOM hiding/showing

**jobs** (`jobs/src/`):
- `cached-data.test.ts`: 66 lines - Caching and eviction behavior

## Test Structure

**Suite Organization:**

```typescript
describe("utils", () => {
  describe("#getCookieHeaderForUrl", () => {
    it("should extract create cookie header for correct domain", () => {
      // Test implementation
    });
  });
});
```

Nested `describe` blocks organize related test cases by function. Top-level describe for module name.

**Patterns:**

**Setup/Teardown:**
- `beforeEach()`: Creates fresh parent element before each test (creator-actions tests)
- `afterEach()`: Cleans up DOM elements after each test
- No explicit `afterEach()` needed for pure function tests

Example from `creator-actions.test.ts`:
```typescript
describe('hideChildren', () => {
  let parentElement: HTMLElement;

  beforeEach(() => {
    parentElement = document.createElement('div');
    // ... setup
  });

  afterEach(() => {
    parentElement.remove();
  });

  test('hides all children elements', () => {
    // ...
  });
});
```

**Assertion Patterns:**

Single assertions per test case:
```typescript
expect(absoluteUrl).toEqual("https://api.acme.com/calendar/_/web/calendar-static/_/ss/k");
```

Multiple assertions for related checks:
```typescript
expect(val._stat.cacheHit).toBe(false);
expect(val._stat.currentNoOfRecordInCache).toBe(1);
expect(called).toBe(1);
```

Comparison assertions:
```typescript
expect(val.data).toBe(val2.data);  // Reference equality
expect(val.data).not.toBe(val3.data);  // Negative assertion
expect(setCookieStr.split(";").map((_) => _.trim()).sort()).toEqual(exp.sort());  // Array comparison
```

Matchers for numbers:
```typescript
expect(genStat.evictCalledAt).toBeGreaterThanOrEqual(t1);
expect(dateStr).toBe('Just now');
```

**Custom Error Messages (jobs only):**
```typescript
(expect as any)(val.data.startsWith('key1::'),
  `Retruned value: ${JSON.stringify(val, null, 2)}`).toBeTruthy();
```
Uses jest-expect-message to provide context when assertion fails.

## Mocking

**Framework:** Jest's built-in mocking (no external mocking library)

**Patterns:**

**Data Mocking (in-line):**
```typescript
const allCookies: chrome.cookies.Cookie[] = [
  {
    domain: ".google.com",
    expirationDate: 1672995089,
    hostOnly: false,
    // ... full object
  },
];
```

Mock data created as literal objects matching expected interfaces. Arrays of mock data for batch testing.

**Function Mocking (test setup):**
```typescript
const cache = new CachedData<string>(
  async(key: string) => {
    called++;
    await sleep(1000);
    return `${key}::${Math.random()}`;
  },
  { maxNoOfRecordToCache: 5 },
);
```

Mock functions passed as constructor arguments. Track call counts with outer variable.

**No Jest Mock Functions Detected:**
- `jest.mock()` not used
- `jest.spyOn()` not used
- `jest.fn()` not used
- Focus on testing actual implementations with real data structures

**What to Mock:**
- External data sources: Replace with in-line test data
- Async operations: Pass mock async functions as parameters
- DOM (jsdom): Use jsdom's real DOM simulation rather than mocking

**What NOT to Mock:**
- Pure functions: Test with actual inputs
- Utility functions: Test actual implementations
- Built-in objects: Use real Date, URL, etc.

## Fixtures and Factories

**Test Data:**

Test data created as constants within test file:

```typescript
function getLinearConfigForAnnotationAndScreen():
  [P_RespScreen[], Record<string, IAnnotationConfig[]>] {
  const allScreens = [
    { id: 1 },
    { id: 2 },
    // ...
  ] as P_RespScreen[];

  return [allScreens, allAnnotations];
}
```

**Helper Functions:**
- Create typed test data via functions returning tuples
- No factory library (factory_bot, etc.)
- No fixtures directory; data created in test file

**Location:**
- All test data defined in `.test.ts` file, before test suites
- Helper functions extracted to module level if used across multiple tests
- Mock data objects match real type signatures

## Coverage

**Requirements:**
- No coverage enforcement detected
- No coverage configuration in jest.config files
- No CI requirements for coverage percentage

**View Coverage:**
```bash
# Not configured in npm/yarn scripts
# Would need manual flag: jest --coverage
```

## Test Types

**Unit Tests:**
- Scope: Pure functions and utility functions with isolated inputs/outputs
- Approach: Test expected behavior with various inputs
- Example: `utils.test.ts` tests URL handling with multiple URL formats
- Implementation: Function → arrange mock data → assert output

```typescript
it('should return the absolute url if the url is already relative', () => {
  const absoluteUrl = getAbsoluteUrl(
    "calendar/_/web/calendar-static/_/ss/k",
    "https://api.acme.com/u/0/user/"
  );
  expect(absoluteUrl).toEqual(
    "https://api.acme.com/u/0/user/calendar/_/web/calendar-static/_/ss/k"
  );
});
```

**Integration Tests:**
- Scope: Data structures with dependencies (graph creation, caching behavior)
- Approach: Set up complex object graphs → verify interconnections
- Example: `screen-adjacency-list.test.ts` creates screen/annotation graphs
- Implementation: Build data → create class instance → verify graph properties

```typescript
const [allScreens, allAnnotations] = getLinearConfigForAnnotationAndScreen();
const graph = create(allScreens, allAnnotations);
expect(graph.nodes).toHaveLength(1);
expect(graph.edges[0].target).toBe('2/b2');
```

**DOM/Browser Tests:**
- Scope: Client-side DOM manipulation and styling
- Approach: Create DOM elements → run function → verify DOM state
- Example: `creator-actions.test.ts` tests element visibility manipulation
- Environment: jsdom (configured in jest.config for test environment)

```typescript
test('hides all children elements', () => {
  const parentElement = document.createElement('div');
  const child = document.createElement('div');
  parentElement.appendChild(child);

  hideChildren(parentElement);

  const style = child.style;
  expect(style.getPropertyValue('visibility')).toBe('hidden');
  expect(style.getPropertyPriority('visibility')).toBe('important');
});
```

**E2E Tests:**
- Not used in this codebase
- No Cypress, Playwright, or Selenium configuration found

## Common Patterns

**Async Testing:**

```typescript
test('Should fetch data if not exists and cache it for subsequent run', async () => {
  let called = 0;
  const cache = new CachedData<string>(
    async(key: string) => {
      called++;
      await sleep(1000);
      return `${key}::${Math.random()}`;
    },
    { maxNoOfRecordToCache: 5 },
  );

  const val = await cache.get('key1', '1', () => {});
  expect(val._stat.cacheHit).toBe(false);
});
```

Async functions tested with `await` on function call. Mock async functions passed as parameters. Sleep utility used for timing.

**Error Testing:**

Limited error testing observed. Pattern used:
```typescript
try {
  const url = new URL(urlStr);
  return url.href;
} catch {
  // ... fallback logic
}
```

No dedicated error assertions; mostly testing happy path.

**Disabled/Skipped Tests:**

Entire test suites commented out for incomplete features:
```typescript
describe('#groupScreens', () => {
  it('should group screens based on common ancestor', () => {
    // const screens = [ ... ]; // All test code commented
    // const groupedScrn = groupScreens(screens);
  });
});
```

Pattern: Use `it()` but comment all assertions. Not using `it.skip()` or `describe.skip()`.

**Testing React Components:**

No dedicated React component tests found. Client package has no component `.test.tsx` files. Testing focuses on utilities and pure functions only.

## Test Coverage Gaps

**Untested Areas:**

1. **React Components** (`client/src/component/`):
   - 0% test coverage for components like ProgressCircle, Tabs, GlobalConfigEditor
   - No snapshot tests
   - No prop validation tests
   - Risk: Component regressions undetected

2. **API Integration** (`jobs/src/api.ts`):
   - HTTP error handling untested
   - API contract violations not verified
   - Risk: Silent failures in request/response handling

3. **Database Operations** (`jobs/src/db.ts`):
   - No connection or query tests
   - No transaction tests
   - Risk: Schema mismatches and data corruption

4. **Middleware** (`jobs/src/middlewares/`):
   - Error handler middleware untested
   - Request logging untested
   - Risk: Error responses malformed in production

5. **Processor Jobs** (`jobs/src/processors/`):
   - Complex business logic in video/audio transcoders, integrations untested
   - No mocking of external services
   - Risk: Job failures silently dropped

6. **Message Routing** (`jobs/src/main_msg_loop.ts`):
   - SQS message processing untested
   - Retry logic untested (despite withRetry utility existing)
   - Risk: Stuck messages, loss of data

**Priority:** High - API and processor layers are critical paths for data integrity.

---

*Testing analysis: 2026-02-09*
