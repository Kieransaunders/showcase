# Coding Conventions

**Analysis Date:** 2026-02-09

## Naming Patterns

**Files:**
- Components: PascalCase with directory structure matching component name (e.g., `progress-circle/index.tsx`)
- Utilities: camelCase (e.g., `utils.ts`, `api.ts`, `log.ts`)
- Types/Contracts: camelCase (e.g., `types.ts`, `api-contract.ts`)
- Styled components: suffixed with `styled.ts` (e.g., `global-config-editor/styled.ts`)
- Tests: same name as source with `.test.ts` or `.spec.ts` suffix, co-located with source
- Constants: SCREAMING_SNAKE_CASE in dedicated files (e.g., `consts.ts`)

**Functions:**
- camelCase for all functions (e.g., `getPostProcessType`, `isCrossOrigin`, `deepcopy`)
- Pure/utility functions export as named exports
- React components export as named exports with PascalCase function names (e.g., `export function ProgressCircle(props: Props)`)

**Variables:**
- camelCase for all local and module-level variables
- Temporary variables abbreviated (e.g., `i`, `e`, `d1` for date)
- Constants in SCREAMING_SNAKE_CASE when module-level: `const SER_DOC_SCHEMA_VERSION = 2`
- Boolean variables prefixed with `is` or `has` (e.g., `isCrossOrigin`, `isVisible`, `isShadeOfWhiteOrBlack`)

**Types:**
- PascalCase with semantic prefixes when needed (e.g., `Props` for component props, `IAnnotationConfig` for interfaces with `I` prefix)
- Type files use camelCase filenames: `types.ts`, `api-contract.ts`
- Record/dictionary types use PascalCase (e.g., `Record<string, IAnnotationConfig[]>`, `TMsgAttrs` with `T` prefix for type aliases)

## Code Style

**Formatting:**
- No Prettier found in repositories; formatting is enforced via ESLint
- 2-space indentation (configured in ESLint)
- Max line length: 120 characters (warn level in both client and jobs)
- Unix line breaks (`linebreak-style: ['error', 'unix']`)

**Linting:**
- **Client/ext-tour**: Airbnb base config extended with React and Jest plugins
  - Config: `app/workspace/packages/ext-tour/.eslintrc.json`
  - Quotes: Double quotes enforced
  - Max-len: 120 characters warning

- **Jobs**: ESLint recommended + TypeScript recommended
  - Config: `jobs/.eslintrc.json`
  - Quotes: Single quotes enforced with error level
  - Template literals preferred over string concatenation
  - Semicolons required
  - Comma-dangle: always-multiline for trailing commas

- **Common patterns**:
  - `@typescript-eslint/no-shadow`: Error (shadow detection)
  - `no-undef`: Off for TypeScript files
  - `prefer-destructuring`: Off (not enforced)
  - `no-underscore-dangle`: Off (allowed for internal/private markers)

## Import Organization

**Order:**
1. External dependencies (React, third-party libraries): `import React from 'react'`
2. Scoped packages: `import { Provider } from 'react-redux'`
3. Local absolute imports (from src): `import App from './container/app'`
4. Relative imports (utils, types): `import { IAnnotationConfig } from '@fable/common/dist/types'`
5. CSS/styling: `import './index.css'`

**Path Aliases:**
- `@fable/common/dist/types`: Common types shared across workspace
- `@fable/common/dist/utils`: Common utility functions
- `@fable/common/dist/sentry`: Sentry integration
- `@fable/ext-tour`: Browser extension tour package

**Import statements use:**
- Named imports when importing specific functions/types: `import { hexToRGB } from "@fable/common/dist/utils"`
- Default imports for components: `import App from './container/app'`
- Namespace imports for modules: `import * as log from './log'`

## Error Handling

**Patterns:**
- Try-catch blocks with explicit error logging to Sentry: `import * as Sentry from '@sentry/node'`
- Error objects cast to Error type: `catch (e) { log.err((e as Error).stack) }`
- Custom error classes for retryable vs non-retryable errors:
  - `RetryableErr` from `./retryable-err`: For transient failures that should retry
  - `NonRunnableErr` from `./irrecoverable_err`: For permanent failures
- Error handler middleware in Express (`jobs/src/middlewares/global-err-handler.ts`):
  - Returns 500 or `err.statusCode` with message and stack (only in development)
  - Logs via `req.log.fatal(err)` (pino-http integration)
- Retryable pattern with utility function:
  ```typescript
  withRetry<T>(fn: () => Promise<T>, maxRetry: number, retryIntervalMs = 3000)
  ```

## Logging

**Framework:** Custom console wrapper in `jobs/src/log.ts`:
- `log.info(...params)`: Info level with timestamp
- `log.err(...params)`: Error level with timestamp
- `log.warn(...params)`: Warning level with timestamp
- Timestamp format: ISO 8601 with milliseconds: `2026-02-09T15:32:45`

**Pino integration** (jobs only):
- `req.log.fatal(err)`: For fatal errors in middleware
- Supports pretty-printing in dev via `pino-pretty` package

**Patterns:**
- Log retry attempts: `log.info('Running with retry', '${i}/${maxRetry}')`
- Log errors with stack: `log.err((e as Error).stack)`
- External API calls logged before execution
- No console usage directly; use log module functions

## Comments

**When to Comment:**
- Complex algorithms or non-obvious logic (e.g., cookie matching, SVG IRI references)
- Browser/DOM quirks specific to recording extension: "Style tags behave differently if they have comment nodes"
- Limitations of approaches: "If the app being recorded is heavy with a lot of elements, batching was exceeding limit"
- TODO items for future work: `// TODO ability to blacklist elements from other popular extensions`

**JSDoc/TSDoc:**
- Minimal JSDoc usage observed; most functions lack documentation
- When present, describe what function does: `/** Adding fable ids to els */`
- No @param/@return patterns enforced
- Comments above functions preferred over inline docstrings

## Function Design

**Size:** No explicit size limits; functions range from 5 to 50+ lines. Complex functions (>30 lines) contain multiple logical sections.

**Parameters:**
- Named parameters preferred for objects: `params: { frameId: string | null, ... }`
- Type annotations required for all parameters: `fn: T, maxRetry: number`
- Generic types used for reusable patterns: `export function deepcopy<T>(obj:T): T`
- Rest parameters for variadic logging: `export const info = (...params: any[])`

**Return Values:**
- Explicit return type annotations: `function isCrossOrigin(url1: string, url2: string): boolean`
- Functions return Promise<T> for async operations
- Union types for multiple return types: `Promise<ReturnType<typeof fn>>`

## Module Design

**Exports:**
- Named exports for utilities: `export function getPostProcessType(serNode: SerNode)`
- Default exports for React components: `export default function Tabs(props: IProps)`
- Mixed usage: `export const sqsClient = new SQS(...)` and `export const qUrlResp = sqsClient.getQueueUrl()`

**Barrel Files:**
- `index.tsx` or `index.ts` used as component entry points (not re-exports of sibling files)
- Each component in its own directory: `component/progress-circle/index.tsx`
- Single responsibility per file

**File Organization:**
- Styled components separated into `styled.ts` file: `component/global-config-editor/styled.ts`
- Utils separated into `utils.ts`: `component/global-config-editor/utils.ts`
- Types in dedicated `types.ts` or inline in source

## Type System

**TypeScript Config:**
- Strict mode enabled: `"strict": true`
- JSX target: React 5/ES5
- Module resolution: node
- ESModule interop allowed

**Type Patterns:**
- Explicit `any` used sparingly but allowed: `@typescript-eslint/no-explicit-any: 0`
- Non-null assertion used liberally: `@typescript-eslint/no-non-null-assertion: off`
- Interface naming with `I` prefix for React props and data structures: `interface IProps`, `interface IAnnotationConfig`
- Discriminated unions for variant types: `PostProcess["type"]` (e.g., "iframe" | "object" | "inline-sprite" | "asset")

## Common Patterns

**Async/Promise Handling:**
- Async functions with `await` and proper error propagation
- Promises chained with `.then()` or `await` (both styles used)
- Try-catch for error handling in async functions
- Retry wrapper for failed operations

**DOM Manipulation (ext-tour):**
- Direct DOM methods: `querySelectorAll()`, `createElement()`, `appendChild()`
- Shadow DOM creation for isolated styles
- Attribute manipulation: `setAttribute()`, `classList.add()`
- Computed styles: `getComputedStyle(el)`

**Styling:**
- Styled-components for component-scoped CSS: `const TabsCon = styled.div\`...\``
- Inline styles for dynamic properties: `style={{ width: progressCircleSize }}`
- Ant Design components for complex UI (Progress, Input, Modal, etc.)

**State Management (client):**
- Redux for global state: `import { Provider } from 'react-redux'`
- Hooks for component state: `useState`, `useEffect`, `useCallback`, `useRef`
- Redux hooks for app-wide config

**Testing Data:**
- Mock data created inline in tests with typed objects
- Real implementations tested with actual data structures
- No factory libraries or fixture frameworks used

---

*Convention analysis: 2026-02-09*
