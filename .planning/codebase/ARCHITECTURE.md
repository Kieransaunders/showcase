# Architecture

**Analysis Date:** 2026-02-09

## Pattern Overview

**Overall:** Multi-repository microservices architecture with a client-heavy, API-driven design. The system separates concerns across four repositories: a React-based web client and browser extension (app), a Spring Boot REST API backend (api), and an event-driven TypeScript job processor that handles asynchronous workloads (jobs).

**Key Characteristics:**
- Multi-repo monorepo structure with independent CI/CD pipelines
- Client-server separation with REST API at the boundary
- Event-driven architecture for long-running operations (SQS-based)
- Modular npm workspaces on frontend (client, ext-tour, common)
- Spring Boot layered architecture on backend (controller → service → repository)
- Dual database support (MySQL/PostgreSQL) with analytics schema separation

## Layers

**Presentation Layer (Frontend):**
- Purpose: React-based UI for demo creation, management, and publishing
- Location: `app/workspace/packages/client/src/` and `app/workspace/packages/ext-tour/src/`
- Contains: React components, containers, hooks, Redux state, styled-components theming
- Depends on: @fable/common (shared utilities), Auth0, Analytics (Amplitude/PostHog), API client
- Used by: End users via browser

**Extension Layer (Browser Extension):**
- Purpose: Browser extension that injects tour players into target websites
- Location: `app/workspace/packages/ext-tour/`
- Contains: Extension manifest, popup UI, content scripts, messaging layer
- Depends on: @fable/common, Sentry error tracking
- Used by: End users viewing live tours on websites

**Shared Client Library:**
- Purpose: Shared types, contracts, analytics, and LLM function schemas
- Location: `app/workspace/packages/common/src/`
- Contains: TypeScript types, Amplitude analytics integration, LLM function schemas
- Depends on: @anthropic-ai/sdk, Amplitude, PostHog
- Used by: client and ext-tour packages

**REST API Layer (Backend):**
- Purpose: RESTful API serving all backend operations for demo management and viewing
- Location: `api/src/main/java/com/sharefable/api/controller/`
- Contains: Spring RestController endpoints organized by domain (TourController, DemoEntityController, etc.)
- Depends on: Service and Repository layers
- Used by: Frontend client, job processor, webhooks

**Service Layer (Backend):**
- Purpose: Business logic and orchestration across multiple repositories and external services
- Location: `api/src/main/java/com/sharefable/api/service/`
- Key services: EntityService (core tour/demo CRUD), ScreenService, UserService, S3Service, WorkspaceService, IntegrationService, LLMOpsService
- Depends on: Repository layer, external services (AWS S3, Auth0, Elasticsearch)
- Pattern: @Service stereotype with @Transactional boundaries, Lombok builders

**Repository Layer (Backend):**
- Purpose: JPA-based data access and persistence
- Location: `api/src/main/java/com/sharefable/api/repo/`
- Contains: Spring Data JPA repositories for DemoEntity, Screen, User, Org, Log, Job, Subscription, etc.
- Depends on: Entity layer, database (MySQL/PostgreSQL)
- Used by: Service layer

**Entity Layer (Backend):**
- Purpose: JPA-annotated domain objects with ownership and audit tracking
- Location: `api/src/main/java/com/sharefable/api/entity/`
- Contains: @Entity classes extending EntityBase, EntityBaseWithOwnership, EntityBaseWithReadableId
- Patterns: Lombok @Data, composite keys, soft deletes (via TourDeleted status), JSON columns for configs
- Used by: Repository and Service layers

**Job Processing Layer (Async):**
- Purpose: Event-driven processing of long-running operations (transcoding, analytics, integrations)
- Location: `jobs/src/`
- Contains: SQS message consumer, processor functions, middleware
- Depends on: Main API, AWS SQS, databases, external APIs (OpenAI, Slack, Cobalt)
- Entry point: `jobs/src/index.ts` (Express HTTP server) and `jobs/src/main_msg_loop.ts` (SQS consumer loop)

**Analytics Engine:**
- Purpose: Separate analytics database with event processing and metrics aggregation
- Location: `api/src/main/java/com/sharefable/analytics/` and `jobs/src/analytics/`
- Contains: Activity log ingestion, materialized view refresh jobs, entity metrics calculation
- Depends on: Separate analytics database schema, Firehose for streaming
- Pattern: Event router (routeAnalyticsJob) dispatches to specific job handlers

**Transport Layer (DTOs):**
- Purpose: Request/response contracts between frontend and backend
- Location: `api/src/main/java/com/sharefable/api/transport/`
- Contains: ReqNewTour, RespDemoEntity, RespUser, etc. organized in req/ and resp/ subdirectories
- Pattern: Request objects with normalizeDisplayName() and similar transformation methods
- Generated: Contracts also auto-generated in jobs/src/api-contract.ts via typescript-generator

## Data Flow

**Tour Creation & Editing Flow:**

1. User interacts with TourEditor component in client (`app/workspace/packages/client/src/container/tour-editor/`)
2. Client calls POST /v1/tours/new via API client
3. TourController.newTour() → EntityService.createNewEntity()
4. EntityService persists DemoEntity and Screen entities via repos
5. Client receives RespDemoEntity with tour metadata
6. Subsequent screen edits flow through ScreenController → ScreenService

**Player & Preview Flow:**

1. Public or embedded tour view (via /embed/, /live/, /p/ routes) loads Player container
2. Player fetches tour manifest via EntityService.getEntityByRid() (public endpoint)
3. Assets (images, videos) proxied through ProxyAssetService or served from S3
4. Activity events sent back via LogController for analytics
5. Events queued for analytics processing via Firehose or direct to jobs

**Media Processing Flow:**

1. User uploads media (image, video, audio) via MediaProcessingController
2. Presigned S3 URL returned to client
3. Client uploads directly to S3
4. Server queues SQS message with 'TRANSCODE_VIDEO' or 'TRANSCODE_AUDIO' body and metadata
5. jobs/main_msg_loop polls SQS at 15-second intervals
6. Appropriate processor (transcodeVideo, transcodeAudio) in jobs/src/processors/media/ executes
7. Result stored back in database via Job tracking

**Analytics Processing Flow:**

1. Client logs events via internal-events.ts and sends ReqActivityLog
2. LogController accepts batch activity logs
3. Events persisted in analytics database
4. Scheduled analytics jobs triggered via SQS messages with body 'TRIGGER_ANALYTICS_JOB'
5. jobs/src/analytics/event_router dispatches to:
   - refreshEntityMetricsMaterializedView
   - calculateEntitySubEntityMetrics
   - executeHouseLeadRefresh
   - refreshDailyEntityMetrics
   - truncateActivityDtData
6. Results update materialized views and entity metrics tables

**Integration & External Service Flow:**

1. Client initiates integration setup via IntegrationController
2. TenantIntegration entity stores credentials/tokens
3. Jobs triggered for specific integrations:
   - Slack: sendEventToCobalt via jobs/src/processors/cobalt.ts
   - Notifications: processEventsForDestination (mailchimp, etc.)
   - LLM: LLMOpsService coordinates with jobs/src/http/llm-ops for Claude/OpenAI calls

**State Management:**

- Frontend: Redux (Redux store initialized in store-config.ts)
- Backend: Database is source of truth; service layer ensures transactional consistency
- Jobs: SQS provides exactly-once delivery semantics; retry with exponential backoff
- Analytics: Eventual consistency via job-based aggregation

## Key Abstractions

**DemoEntity (Core Domain Object):**
- Purpose: Represents a tour, journey, or demo (polymorphic via TopLevelEntityType)
- Examples: `api/src/main/java/com/sharefable/api/entity/DemoEntity.java`
- Pattern: Owns Screen entities (1:N), tracks ownership (userId, orgId), soft-deletable
- Key fields: displayName, description, readableId (RID), deleted status, config (JSON)

**Screen (Tour Step):**
- Purpose: Represents a single step/slide within a tour
- Examples: `api/src/main/java/com/sharefable/api/entity/Screen.java`
- Pattern: Owned by DemoEntity, ordered, contains assets and annotations
- Related: ScreenAssets, ScreenAnnotation entities

**Activity Log (Event):**
- Purpose: Immutable event record for analytics and audit
- Examples: `api/src/main/java/com/sharefable/analytics/entity/` for analytics version
- Contract: InActivityLog in jobs/src/api-contract.ts
- Pattern: Normalized structure with entity ID, event type, timestamp, metadata

**Job (Async Work Item):**
- Purpose: Tracks long-running asynchronous operations
- Examples: `api/src/main/java/com/sharefable/api/entity/Job.java`
- Statuses: Pending → InProcess → Processed/Failed
- Fields: jobKey (unique), type (TRANSCODE_VIDEO, etc.), processingStatus, info/failureReason

**Organization & Workspace:**
- Purpose: Multi-tenancy boundary and access control
- Entities: Org (organization), Subscription (billing/plan)
- Pattern: All DemoEntity, User ownership scoped to orgId
- Used by: AuthUser context for authorization

**Subscription & Billing:**
- Purpose: Plan management and feature gating
- Entity: Subscription with paymentTerms, billing fields
- Pattern: Linked to Org, SubscriptionService enforces limits
- Integration: Chargebee webhook handling in client and API

## Entry Points

**Main API Application:**
- Location: `api/src/main/java/com/sharefable/api/` (auto-configured by Spring Boot)
- Startup: Spring Boot embedded Tomcat, managed by application.properties and Spring profiles
- Health check: GET /health
- API prefix: /v1 for all business endpoints

**Client Web App:**
- Location: `app/workspace/packages/client/src/index.tsx`
- Renders React root, initializes Redux store, sets up Sentry and Amplitude
- Entry routes: App component creates browser router with outlets (player, editor, etc.)
- Player preview routes: /embed/, /live/, /p/ (public, no auth required)
- Authenticated routes: / requires Auth0 login

**Browser Extension:**
- Location: `app/workspace/packages/ext-tour/src/`
- Manifest: build/manifest.json (webpack-generated from src/)
- Entry: Content script injects popup and tour player into page
- Messaging: Extension messaging API coordinates popup ↔ content script ↔ background

**Job Processor:**
- Location: `jobs/src/index.ts`
- Startup: Express HTTP server on port 8081 + mainMsgLoop() background polling
- SQS polling: Continuous loop at main_msg_loop.ts:52, 15-second intervals (configurable)
- Message router: Switch on msg.Body (legacy string keys: TRANSCODE_VIDEO, TRANSCODE_AUDIO, NF, CBE, etc.)

**Analytics API Endpoints (Jobs):**
- Location: `jobs/src/http/llm-ops/`, `jobs/src/http/slack/`, `jobs/src/http/audio-ops/`
- HTTP paths: /v1/f/* (authenticated via Auth0 bearer token)
- Middleware stack: verifyAuthToken → normalizeTokenForAuthOrigin → resolveUserIfAny → restoreRawToken → resolveFableUser

## Error Handling

**Strategy:** Layered error handling with retries, circuit breakers, and observability via Sentry.

**Patterns:**

- **Backend (API):** ResponseStatusException for HTTP errors; @ExceptionHandler catches and returns ApiResp with error details
- **Frontend:** Error boundary component (ErrorBoundary.tsx) catches React render errors; API errors logged and displayed via toast/modals
- **Jobs:** RetryableErr vs NonRunnableErr types; NonRunnableErr immediately deletes message; RetryableErr re-queues with exponential backoff (15 min delay, max 3 retries)
- **Database:** @Transactional handles rollback on exception; optimistic locking via version fields
- **External APIs:** HTTP client wrappers (S3Service, Auth0 client) with timeout and retry logic
- **Observability:** Sentry integration across API, frontend, and jobs; error sampling in prod

## Cross-Cutting Concerns

**Logging:**
- Frontend: console.log for dev; structured JSON via Sentry in prod
- Backend: Slf4j with Spring profiles (INFO/DEBUG per env)
- Jobs: pino-http for request logs (redacted headers); custom log.ts wrapper for consistency

**Validation:**
- Frontend: Form validation in component state; Ant Design Form rules
- Backend: Spring @Validated on controller args; custom validators in service layer
- Contracts: TypeScript interfaces in api-contract.ts provide compile-time contracts

**Authentication:**
- Strategy: Auth0 OAuth2; bearer tokens in Authorization header
- Backend: @AuthUser custom annotation resolves from JWT
- Frontend: @auth0/auth0-react provider manages login/token refresh
- Jobs: Same Auth0 issuer/audience; verifyAuthToken middleware validates

**Authorization:**
- Pattern: Ownership checks (user.getBelongsToOrg() == entity.orgId)
- Enforcement: Service layer before data access; @PreAuthorize commented out (removed in favor of runtime checks)
- Admin: Settings and configuration endpoints bypass ownership checks

**Cross-Origin:**
- CORS enabled on API and jobs servers
- Frontend uses relative paths for same-origin, external routes for analytics/payments

**Feature Gating:**
- Subscription tier checked in EntityService for entity limits
- Client-side: feature flags via Settings/AppConfig
- Canary deployments: env-based (local, dev, staging, prod) with env.json overrides
