# Codebase Concerns

**Analysis Date:** 2026-02-09

## Tech Debt

### Large Monolithic Components (Client App)

**Problem:** Multiple React components exceed safe size thresholds, making them difficult to maintain, test, and refactor.

**Files:**
- `app/workspace/packages/client/src/component/tour-canvas/index.tsx` (3,451 lines)
- `app/workspace/packages/client/src/action/creator.ts` (3,265 lines)
- `app/workspace/packages/client/src/component/screen-editor/index.tsx` (2,711 lines)
- `app/workspace/packages/client/src/utils.ts` (2,594 lines)
- `app/workspace/packages/client/src/component/screen-editor/annotation-creator-panel.tsx` (2,239 lines)

**Impact:** Difficult to navigate, test, debug, and reason about code. Higher risk of bugs. Performance issues from rendering large components.

**Fix approach:** Break these files into smaller, focused modules using composition. Extract utility functions to dedicated files. Consider using custom hooks for stateful logic.

### Redux State Management Duplication

**Problem:** Multiple overlapping state trees for the same concepts (remote + local state).

**Files:**
- `app/workspace/packages/client/src/reducer/default-reducer.ts` (lines 105-114)

**Code References:**
```typescript
// Local and remote edits stored separately
localEdits: Record<string, EditItem[]>;
remoteEdits: Record<string, EditItem[]>;

// TODO comments indicate unresolved design
// TODO remote + local edits in one state for one time consumption
// TODO remote + local annotation changes in one state for one time consumption
// TODO remote + local opts changes in one state for one time consumption
```

**Impact:** Synchronization bugs, complex state reconciliation logic, difficult to ensure consistency between local and remote state.

**Fix approach:** Implement unified state structure with metadata indicating source/status. Consider using Immer or similar for immutable updates.

### Widespread TODO Comments (170+ TODOs)

**Problem:** Significant number of unresolved TODOs scattered across codebase indicating incomplete work and decisions.

**Critical TODOs:**
- `jobs/src/rt-relay.ts` (lines 19, 23-25, 72, 105): WebSocket relay is incomplete - missing connection cleanup, authentication, system prompt management
- `jobs/src/middlewares/resolve-principal.ts` (lines 37-38): User resolution via API not implemented
- `jobs/src/main_msg_loop.ts` (line 230): Exponential backoff not implemented, using fixed polling interval
- `jobs/src/http/audio-ops.ts` (line 48): Quilly credit validation missing before audio operations
- `app/workspace/packages/client/src/container/create-tour/utils.ts` (line 820): Extension release-related code still marked FIXME
- `app/workspace/packages/client/src/reducer/default-reducer.ts` (lines 105-114): Fundamental state design issues

**Impact:** Code is incomplete, features may not work as intended, unfinished refactoring paths remain.

**Fix approach:** Create tracking ticket for each TODO. Prioritize by impact. Implement or remove within defined time window.

### Inconsistent Error Handling

**Problem:** Error handling patterns vary across codebase. Many catch blocks log but don't propagate or handle errors appropriately.

**Files:**
- `app/workspace/packages/common/src/api.ts` (lines 39, 45-49): Incomplete error handling with fallback to logout
- `app/workspace/packages/ext-tour/src/content.ts` (lines 403, 430): Generic "Error installing msg listeners" without context
- `jobs/src/processors/integrations.ts`: Multiple catch blocks with console.error only
- `app/workspace/packages/client/src/container/tours/index.tsx`: Error logs with insufficient context

**Pattern found:**
```typescript
// Incomplete error handling - catches all exceptions without recovery
try {
  // operation
} catch (e) {
  // TODO error handling in case the user is not logged in or there is a token invalidation exception
  console.log('>> login again. msg', (e as Error).message);
  window.location.replace(`/logout?t=${LogoutType.AccessTokenInvalidated}`);
}
```

**Impact:** Silent failures, user experience degradation, difficult debugging, lost error context.

**Fix approach:** Implement centralized error handling. Create error types hierarchy. Add structured logging with context. Implement retry logic where appropriate.

## Known Bugs

### AuthToken Organization Prefix Parsing

**Problem:** Token parsing in jobs service assumes specific format (orgId:token) but has minimal validation.

**Files:**
- `jobs/src/middlewares/resolve-principal.ts` (lines 17-29)

**Code:**
```typescript
export function normalizeTokenForAuthOrigin(req: Request, res: Response, next: NextFunction) {
  const [, mixedToken] = req.headers.authorization!.split(/\s+/);
  const [orgId, token] = mixedToken.split(':');

  if (!token) return res.status(401).json({ message: 'Invalid authorization token' });

  req.relay = {
    orgId: Number.isFinite(+orgId) ? +orgId : 0,  // Defaults to 0 if invalid
    rawToken: req.headers.authorization!,
  };
}
```

**Trigger:** If authorization header contains colons without proper orgId prefix, orgId defaults to 0, potentially bypassing org isolation.

**Workaround:** Ensure client always sends properly formatted tokens.

**Impact:** Organization isolation may be violated if incorrect token format is sent.

### LocalStorage Usage Without Validation

**Problem:** localStorage values parsed without validation, potentially causing runtime errors.

**Files:**
- `app/workspace/packages/common/src/amplitude.ts`: Unsafe JSON.parse with non-null assertion
- `app/workspace/packages/client/src/utils.ts`: Multiple unsafe localStorage.getItem calls

**Code Pattern:**
```typescript
const data = JSON.parse(localStorage.getItem('fable/ep')!);  // Will throw if parsing fails
```

**Trigger:** Corrupted localStorage data, manual user edits to browser storage, Cross-site scripting.

**Impact:** Application crashes on startup or during runtime.

### Extension Background Script Locking Mechanism (Insufficient)

**Problem:** Simple polling-based lock implementation without timeout or deadlock prevention.

**Files:**
- `app/workspace/packages/ext-tour/src/background.ts` (lines 86-100)

**Code:**
```typescript
const LOCKS: Record<string, number> = {};
async function acquireLock(key: string) {
  return new Promise(resolve => {
    const timer = setInterval(async () => {
      const isLockAlreadyAcquired = LOCKS[key];
      if (isLockAlreadyAcquired) {
        // wait, until the lock is released
      } else {
        LOCKS[key] = 1;
        clearTimeout(timer);  // BUG: should be clearInterval
        resolve(1);
      }
    }, 5);
  });
}
```

**Bugs:**
1. No timeout - lock waiters could wait indefinitely
2. clearTimeout used on setInterval result (wrong API)
3. No lock release mechanism visible
4. Memory leak: LOCKS object grows indefinitely

**Impact:** Background script may deadlock, extension may become unresponsive.

## Security Considerations

### Disabled SSL Certificate Validation

**Problem:** ProxyAssetService deliberately disables SSL certificate validation for all HTTPS proxied requests.

**Files:**
- `api/src/main/java/com/sharefable/api/service/ProxyAssetService.java` (lines 69-84)

**Code:**
```java
TrustStrategy acceptingTrustStrategy = (X509Certificate[] chain, String authType) -> true;
SSLContext sslContext = org.apache.http.ssl.SSLContexts.custom()
  .loadTrustMaterial(null, acceptingTrustStrategy)
  .build();
```

**Risk:** Man-in-the-middle attacks possible on proxied asset requests. Any attacker on network path can intercept and modify responses.

**Current mitigation:** Limited to proxy assets (images, stylesheets, fonts), not core API traffic.

**Recommendations:**
1. Re-enable certificate validation
2. Create whitelist of trusted CAs if needed
3. Only apply to specific domains that require it (not blanket disable)
4. Add monitoring/alerting for proxied asset requests

### Incomplete Authentication in WebSocket Relay

**Problem:** Real-time relay service (OpenAI integration) has no authentication implemented.

**Files:**
- `jobs/src/rt-relay.ts` (lines 23, 26-40)

**Code:**
```typescript
// TODO auth
async connectionHandler(ws: WebSocketServer, req: IncomingMessage) {
  if (!req.url) {
    this.log('No URL provided, closing connection.');
    ws.close();
    return;
  }
  // No validation of req.url beyond checking existence
  // No token validation
  // No rate limiting
}
```

**Risk:** Unauthenticated users can connect to real-time relay, potentially hijacking OpenAI API calls or consuming credits.

**Impact:** Cost exposure, service disruption, unauthorized API usage.

**Fix approach:**
1. Implement JWT validation using same Auth0 tokens
2. Add per-connection rate limiting
3. Verify orgId from token matches request context

### localStorage Used for Sensitive Auth Data

**Problem:** Organization ID and token-related data stored in localStorage without encryption.

**Files:**
- `app/workspace/packages/common/src/api.ts` (line 42)
- `app/workspace/packages/client/src/component/auth/login.tsx`: Session storage used for user data

**Code:**
```typescript
const orgId = localStorage.getItem('fable/oid');
// Later used to build auth header
(headers as any).Authorization = `Bearer ${prefix}${token}`;
```

**Risk:** XSS attacks can steal orgId and tokens. Browser extension could read this data. Forensic recovery from deleted browsers possible.

**Recommendations:**
1. Store only in memory or sessionStorage (cleared on close)
2. Implement Content Security Policy (CSP) to prevent inline scripts
3. Add X-Frame-Options headers
4. Use HttpOnly cookies for tokens (if API allows)

### Dynamic Import Using eval()

**Problem:** ESM module imported dynamically using eval() to work around CommonJS/ESM mismatch.

**Files:**
- `jobs/src/rt-relay.ts` (line 70)

**Code:**
```typescript
const { RealtimeClient } = await eval('import(\'@openai/realtime-api-beta\')');
```

**Risk:** Potential code injection vector. While the string is hardcoded here, this pattern is dangerous if extended to dynamic data.

**Better approach:** Use dynamic import syntax directly:
```typescript
const { RealtimeClient } = await import('@openai/realtime-api-beta');
```

**Impact:** Low current risk, but establishes bad pattern.

### Type Casting to Any (Widespread)

**Problem:** Numerous `as any` casts throughout codebase bypass type safety.

**Files:**
- `app/workspace/packages/common/src/api-contract.ts`: ~60+ uses of `any` type
- `app/workspace/packages/client/src/component/integrations/integration-card.tsx` (line 155)
- Various other locations

**Code:**
```typescript
{/* TODO this has been written in a hurry */}
{/* Force casting to any because RespPlatformIntegration does not have content property */}
```

**Risk:** Type errors not caught until runtime. Refactoring becomes fragile.

**Fix approach:** Define proper types. If truly dynamic, use `unknown` and narrow types explicitly.

## Performance Bottlenecks

### Redux Selector Performance in Player Component

**Problem:** Large component (1,495 lines) with complex calculations executed on every state change.

**Files:**
- `app/workspace/packages/client/src/container/player/index.tsx` (lines 157, 486)

**Code:**
```typescript
// TODO: this calculation is done every time any state changes in the redux. For performance
// this calculation should be done when the screen changes. Implementing memozied selectors would help.

// TODO [optimization]: get prev n next screens to prerender in one function call
```

**Impact:** Potential UI lag during demo playback, especially with complex multi-screen tours.

**Fix approach:**
1. Use memoized selectors (reselect library)
2. Split screen loading into separate effects
3. Implement virtual scrolling for screen lists
4. Profile with React DevTools Profiler

### Database N+1 Query Pattern Risk

**Problem:** Migration scripts use simple queries without relationship loading optimization.

**Files:**
- `api/dev/migration_scripts/edits_file.js` (lines 67-89)

**Code:**
```javascript
async function processBatch(offset, limit, conn) {
  const res = await new Promise((resolve, reject) => {
    conn.query(`select asset_prefix_hash from tour LIMIT ${limit} OFFSET ${offset}`, ...);
  });
  const tasks = res.map(async (row) => {
    const exists = await checkIfPathExists(`fahumithazeerin/tour/${row.asset_prefix_hash}/edits.json`);
    // Additional S3 call per row
  });
}
```

**Impact:** Sequential S3 calls for each tour. If 1000+ tours, could take significant time.

**Fix approach:**
1. Batch S3 operations
2. Use Promise.allSettled with controlled concurrency
3. Profile actual performance with production data

### Font List Static Asset (1,550 lines)

**Problem:** Huge font list hardcoded as TypeScript file in critical rendering path.

**Files:**
- `app/workspace/packages/client/src/component/screen-editor/utils/font_list.ts` (1,550 lines)

**Impact:** Increases bundle size. May be loaded even when font selection UI not visible.

**Fix approach:**
1. Move to separate lazy-loaded module
2. Consider server-side font list with caching
3. Implement virtual scrolling for font selector

## Fragile Areas

### WebSocket Real-Time Relay Incomplete Implementation

**Files:**
- `jobs/src/rt-relay.ts`

**Why fragile:**
1. No reconnection logic (TODO on line 25)
2. Message queue implemented but no overflow handling
3. Single client connection per relay (TODO on line 25)
4. No metrics/monitoring of relay health
5. Error handling only logs, doesn't retry

**Safe modification:**
1. Write integration tests with mock OpenAI client
2. Add connection timeout handling
3. Implement exponential backoff for reconnects
4. Add metrics for message queue depth, latency

**Test coverage:** No test files identified for rt-relay.ts

### Main Message Processing Loop

**Files:**
- `jobs/src/main_msg_loop.ts`

**Why fragile:**
1. Fixed 15-second polling interval (line 230) - TODO notes exponential backoff needed
2. Message routing is "little bit tricky" with legacy format handling (line 75)
3. Deferred error throwing pattern (lines 45-50) could lose errors
4. CONCURRENCY limit not validated against SQS quotas

**Safe modification:**
1. Write unit tests for getMsgAttrMaps() function
2. Add integration tests with mock SQS
3. Document message format version compatibility
4. Add metrics for message processing times

**Test coverage:** No specific test files for main_msg_loop.ts

### Chrome Extension Background Script

**Files:**
- `app/workspace/packages/ext-tour/src/background.ts` (833 lines)

**Why fragile:**
1. Locks implementation has bugs (clearTimeout vs clearInterval, no timeout)
2. Frame data processing uses frame IDs without validation
3. Storage keys are string literals (multiple places - risk of typos)
4. Recording state machine not formally defined

**Safe modification:**
1. Replace lock mechanism with proper semaphore
2. Add frameId validation at entry points
3. Consolidate storage key definitions into constants
4. Write tests for recording lifecycle

**Test coverage:** None identified

### Entity Processor (Demo Data Transformation)

**Files:**
- `app/workspace/packages/client/src/entity-processor.ts` (1,692 lines)

**Why fragile:**
1. Two unimplemented errors (lines 364, 872): `throw new Error('TODO not yet implemented')`
2. Type casting and null handling inconsistent
3. Complex transformation logic without clear specification
4. No test file identified

**Safe modification:**
1. Implement missing functionality or remove code path
2. Add TypeScript strict mode checks
3. Write unit tests for each transformation
4. Document data structure assumptions

**Test coverage:** File exists but basic (entity-processor.test.ts)

## Scaling Limits

### Single MySQL Connection Per Migration Script

**Problem:** Migration scripts use single connection, not connection pooling.

**Files:**
- `api/dev/migration_scripts/edits_file.js`
- `api/dev/migration_scripts/frame_settings.js`
- All other migration scripts

**Current capacity:** Works for dataset size up to ~10,000 records (typical batch process), but will be slow for larger datasets.

**Limit:** If datasets grow to millions of records, migration will timeout.

**Scaling path:**
1. Implement connection pooling
2. Use batch queries instead of per-row operations
3. Parallel processing with controlled concurrency
4. Consider using ORM with connection management (TypeORM, Sequelize)

### SQS Message Processing Concurrency

**Problem:** Fixed CONCURRENCY constant without consideration for queue depth or message processing time.

**Files:**
- `jobs/src/main_msg_loop.ts` (line 62, uses CONCURRENCY)
- `jobs/src/consts.ts` (defines CONCURRENCY)

**Current capacity:** Processes CONCURRENCY messages in parallel, 15-second polling cycle.

**Limit:** If message production rate exceeds processing capacity, queue backs up.

**Scaling path:**
1. Make CONCURRENCY dynamic based on message processing time
2. Implement priority queues (high-priority messages processed first)
3. Add consumer group scaling
4. Monitor queue depth and adjust worker count

### Browser Storage Limits

**Problem:** localStorage and sessionStorage used without size management.

**Files:**
- Multiple files storing tour/demo data in localStorage

**Current capacity:** Most browsers support 5-10MB per origin. If user edits large demo, could hit limit.

**Scaling path:**
1. Implement cleanup of old data
2. Move to IndexedDB for larger datasets
3. Add compression for stored JSON
4. Add size monitoring and user warnings

## Dependency Risks

### Deprecated Ant Design Collapsible API

**Problem:** Code uses deprecated collapsible property pattern.

**Files:**
- `app/workspace/packages/client/src/component/demo-hub-editor/editor-tab/see-all-tab/index.tsx` (line 875)
- `app/workspace/packages/client/src/component/demo-hub-editor/editor-tab/qualification-tab/entry-editor.tsx` (line 583)

**Risk:** Future Ant Design major version will remove this. Code will break.

**Fix approach:** Update to current collapsible="disabled" syntax now.

### Outdated HTTP Client Libraries

**Problem:** Multiple HTTP client versions in api project.

**Files:**
- `api/src/main/java/com/sharefable/api/service/ProxyAssetService.java`: Uses apache-hc-client5

**Risk:** Apache HttpClient libraries periodically have security updates. Need regular patching.

**Fix approach:** Track library versions, subscribe to security advisories.

### unaudited scroll-into-view Library

**Problem:** Scroll utility library used but noted as unaudited.

**Files:**
- `app/workspace/packages/client/src/component/annotation/lifecycle-manager.ts` (line 605)

**Code:**
```typescript
// scroll-into-view library. This library is not audited. TODO Later on, fix this ourself
```

**Risk:** Security vulnerability possible in unaudited code.

**Fix approach:** Audit library or implement scroll-to-element using native API.

## Missing Critical Features

### API Error Handling Not Implemented

**Problem:** Generic error handling placeholder in main API wrapper.

**Files:**
- `app/workspace/packages/common/src/api.ts` (lines 11, 39, 46)

**Code:**
```typescript
// TODO handle common error here like 500, 403, 401 etc
```

**What's missing:**
1. 500 errors only throw generic message (line 95)
2. 403 handling redirects to logout (could be permission-specific error)
3. Rate limiting (429) not handled
4. Network timeout handling missing
5. Retry logic absent

**Impact:** Poor user experience for error conditions. No ability to show specific error messages.

### Analytics Integration Incomplete

**Problem:** Multiple TODOs in analytics and event tracking.

**Files:**
- `app/workspace/packages/client/src/analytics/types.ts` (line 3)
- `app/workspace/packages/client/src/component/preview-demo-hub/preview-header-options.tsx` (lines 55, 85)

**Missing:**
1. Analytics property definitions not complete
2. Share modal not implemented
3. Setup analytics commented out

## Test Coverage Gaps

### Minimal Test Files Across Codebase

**Total test files found:** 8 (spread across 300+ source files)

**Test distribution:**
- `app/workspace/packages/ext-tour/src/utils.test.ts`: Utility tests
- `app/workspace/packages/ext-tour/src/doc.test.ts`: DOM utility tests
- `app/workspace/packages/common/src/utils.test.ts`: Common utility tests
- `app/workspace/packages/client/src/entity-processor.test.ts`: Entity processor (marked as TODO - tests incomplete)
- `api/src/test/`: 7 Java test files

**Untested areas:**
- Main API controllers (no tests found)
- Jobs processor (45 TypeScript files, no tests)
- Redux reducers and actions
- React component logic (only utilities tested)
- WebSocket real-time relay (rt-relay.ts)
- Message loop and queue processing

**Risk areas with no tests:**
- `app/workspace/packages/client/src/container/create-tour/index.tsx` (2,202 lines)
- `app/workspace/packages/client/src/component/tour-canvas/index.tsx` (3,451 lines)
- `app/workspace/packages/client/src/action/creator.ts` (3,265 lines)
- `jobs/src/` (entire directory - 45 files)
- `api/src/main/java/com/sharefable/api/controller/` (all controllers)

**Priority for testing:**
1. Jobs message loop (affects all async operations)
2. API authentication middleware (security-critical)
3. Entity processor (complex transformation logic)
4. Create tour flow (core user workflow)

---

*Concerns audit: 2026-02-09*
