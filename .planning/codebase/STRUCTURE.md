# Codebase Structure

**Analysis Date:** 2026-02-09

## Directory Layout

```
FableDemoOnboarding/
├── .github/                    # Organization-level GitHub config
│   ├── profile/                # Org profile (README, etc.)
│   ├── privacy/ext/            # Privacy policies for extension
│   └── workflows/              # Shared CI/CD workflows (referenced by repos)
│
├── app/                        # Client-side application (React + TypeScript)
│   └── workspace/              # Yarn workspaces root
│       ├── packages/
│       │   ├── client/         # Main web application
│       │   │   ├── src/        # React components, containers, pages
│       │   │   ├── public/     # Static assets, manifest.json, favicons
│       │   │   └── package.json
│       │   │
│       │   ├── ext-tour/       # Browser extension for tour injection
│       │   │   ├── src/        # Extension source (popup, content scripts)
│       │   │   ├── public/     # Extension assets (manifest template)
│       │   │   ├── test_assets/# Test files for extension
│       │   │   └── package.json
│       │   │
│       │   └── common/         # Shared utilities and types
│       │       ├── src/        # Shared TypeScript code
│       │       ├── dist/       # Compiled output (committed)
│       │       └── package.json
│       │
│       ├── env.json            # Environment variable overrides per profile (local, dev, staging, prod)
│       ├── package.json        # Workspace root with yarn config
│       └── tsconfig.json       # Shared TypeScript configuration
│
├── api/                        # Java backend API (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/sharefable/api/
│   │   │   │   ├── controller/       # REST endpoint handlers
│   │   │   │   │   ├── v1/           # API v1 endpoints
│       │   │   │   │   │   ├── TourController.java
│       │   │   │   │   │   ├── ScreenController.java
│       │   │   │   │   │   ├── DemoEntityController.java
│       │   │   │   │   │   ├── DemoHubController.java
│       │   │   │   │   │   ├── MediaProcessingController.java
│       │   │   │   │   │   ├── IntegrationController.java
│       │   │   │   │   │   ├── LLMOpsController.java
│       │   │   │   │   │   ├── SubscriptionController.java
│       │   │   │   │   │   ├── WorkspaceController.java
│       │   │   │   │   │   └── vendor/  # Third-party integrations
│       │   │   │   │   │       ├── ZapierController.java
│       │   │   │   │   │       ├── CobaltController.java
│       │   │   │   │   │       ├── AppSumoController.java
│       │   │   │   │   │       └── EmbedlyController.java
│   │   │   │   │   └── HealthController.java     # Health/debug endpoints
│   │   │   │   │
│   │   │   │   ├── service/         # Business logic layer
│       │   │   │   │   ├── EntityService.java        # Core tour CRUD
│       │   │   │   │   ├── ScreenService.java        # Screen/step operations
│       │   │   │   │   ├── UserService.java          # User management
│       │   │   │   │   ├── WorkspaceService.java     # Org/workspace operations
│       │   │   │   │   ├── SubscriptionService.java  # Billing/plans
│       │   │   │   │   ├── MediaProcessingService.java
│       │   │   │   │   ├── IntegrationService.java
│       │   │   │   │   ├── LLMOpsService.java
│       │   │   │   │   ├── S3Service.java            # AWS S3 operations
│       │   │   │   │   ├── ProxyAssetService.java
│       │   │   │   │   ├── EntityConfigService.java
│       │   │   │   │   ├── NfHookService.java        # Notification service
│       │   │   │   │   ├── FirehoseService.java      # AWS Kinesis Firehose
│       │   │   │   │   ├── QMsgService.java          # Queue (SQS) operations
│       │   │   │   │   ├── OrgService.java
│       │   │   │   │   ├── ServiceBase.java          # Base class with common logic
│       │   │   │   │   └── vendor/
│       │   │   │   │       └── CobaltService.java
│   │   │   │   │
│   │   │   │   ├── repo/              # JPA repositories (data access)
│       │   │   │   │   ├── DemoEntityRepo.java
│       │   │   │   │   ├── ScreenRepo.java
│       │   │   │   │   ├── UserRepo.java
│       │   │   │   │   ├── OrgRepo.java
│       │   │   │   │   ├── JobRepo.java
│       │   │   │   │   ├── SubscriptionRepo.java
│       │   │   │   │   ├── LogRepo.java              # Activity logs
│       │   │   │   │   ├── ApiKeyRepo.java
│       │   │   │   │   ├── TenantIntegrationRepo.java
│       │   │   │   │   ├── EntityHoldingRepo.java
│       │   │   │   │   ├── EntityConfigKVRepo.java
│       │   │   │   │   ├── ProxyAssetRepo.java
│       │   │   │   │   ├── AppSettingsRepo.java
│       │   │   │   │   ├── PlatformIntegrationRepo.java
│       │   │   │   │   ├── LLMOpsRepo.java
│       │   │   │   │   └── (more repos...)
│   │   │   │   │
│   │   │   │   ├── entity/            # JPA @Entity domain objects
│       │   │   │   │   ├── DemoEntity.java           # Tours/journeys/demos
│       │   │   │   │   ├── Screen.java               # Tour steps
│       │   │   │   │   ├── User.java
│       │   │   │   │   ├── Org.java
│       │   │   │   │   ├── Subscription.java
│       │   │   │   │   ├── Job.java                  # Async job tracking
│       │   │   │   │   ├── Log.java                  # Activity logs
│       │   │   │   │   ├── LLMOps.java
│       │   │   │   │   ├── ApiKey.java
│       │   │   │   │   ├── TenantIntegration.java
│       │   │   │   │   ├── EntityHolding.java
│       │   │   │   │   ├── ProxyAsset.java
│       │   │   │   │   ├── PlatformIntegration.java
│       │   │   │   │   ├── EntityConfigKV.java
│       │   │   │   │   ├── Settings.java
│       │   │   │   │   ├── EntityBase.java           # Base class with id, timestamps
│       │   │   │   │   ├── EntityBaseWithOwnership.java  # Adds userId/orgId
│       │   │   │   │   └── EntityBaseWithReadableId.java # Adds readableId (RID)
│   │   │   │   │
│   │   │   │   ├── transport/        # DTOs (request/response contracts)
│       │   │   │   │   ├── req/              # Request objects
│       │   │   │   │   │   ├── ReqNewTour.java
│       │   │   │   │   │   ├── ReqRecordEdit.java
│       │   │   │   │   │   └── (other ReqXxx)
│       │   │   │   │   ├── resp/             # Response objects
│       │   │   │   │   │   ├── RespDemoEntity.java
│       │   │   │   │   │   ├── RespUser.java
│       │   │   │   │   │   ├── RespSubscription.java
│       │   │   │   │   │   └── (other RespXxx)
│       │   │   │   │   └── (transport value objects)
│   │   │   │   │
│   │   │   │   ├── common/           # Shared utilities
│       │   │   │   │   ├── ApiResp.java          # Standard response wrapper
│       │   │   │   │   ├── TopLevelEntityType.java  # Enum for entity types
│       │   │   │   │   ├── TourDeleted.java      # Soft delete marker
│       │   │   │   │   ├── LogForEntityCategory.java
│       │   │   │   │   └── (exception classes, enums)
│   │   │   │   │
│   │   │   │   ├── config/           # Spring configuration and beans
│       │   │   │   │   ├── AppConfig.java
│       │   │   │   │   ├── AppSettings.java     # Properties from application.yml
│       │   │   │   │   ├── S3Config.java
│       │   │   │   │   ├── vendor/
│       │   │   │   │   │   └── (vendor-specific configs)
│       │   │   │   │   └── SecurityConfig.java  # Auth0/JWT configuration
│   │   │   │   │
│   │   │   │   ├── auth/            # Authentication and authorization
│       │   │   │   │   ├── AuthUser.java        # Custom annotation for @AuthUser injection
│       │   │   │   │   └── (Auth0 client code)
│   │   │   │   │
│   │   │   │   └── (more top-level packages)
│   │   │   │
│   │   │   ├── com/sharefable/analytics/  # Analytics schema and operations
│   │   │   │   ├── controller/       # Analytics endpoints
│   │   │   │   │   └── v1/
│   │   │   │   ├── service/
│   │   │   │   ├── entity/           # Analytics database entities
│   │   │   │   ├── repo/             # Analytics repository layer
│   │   │   │   └── common/
│   │   │   │
│   │   │   └── resources/            # Non-source resources
│       │       └── data-schema/      # Database schema versioning
│       │           └── v=2023-01-10/
│       │               ├── org/
│       │               ├── demoHub/
│       │               ├── screen/
│       │               └── tour/
│   │   │
│   │   └── test/                     # Unit/integration tests
│       │   ├── java/com/sharefable/api/
│       │   │   ├── service/          # Service layer tests
│       │   │   ├── transport/        # DTO/contract tests
│       │   │   ├── integration/      # Integration tests
│       │   │   └── common/
│       │   └── resources/            # Test config/fixtures
│   │
│   ├── pom.xml                       # Maven POM with dependencies
│   ├── application.yml               # Spring Boot main config
│   ├── application-dev.yml           # Dev profile
│   ├── application-prod.yml          # Prod profile
│   │
│   ├── .mvn/wrapper/                 # Maven wrapper
│   ├── aws/                          # AWS infrastructure code
│   │   └── glue/                     # AWS Glue scripts
│   ├── auth0/                        # Auth0 configuration/schemas
│   ├── dev/                          # Development utilities
│   │   ├── nginx/                    # Local nginx config
│   │   ├── cobalt/                   # Cobalt integration test setup
│   │   └── migration_scripts/        # Database migration tools
│   ├── gen/                          # Generated code (TypeScript SDK, etc.)
│   ├── infra/                        # Infrastructure templates (CloudFormation, etc.)
│   └── schema/                       # Database schema definitions (versioned)
│
├── jobs/                             # Async job processor (TypeScript + Express)
│   ├── src/
│   │   ├── index.ts                  # Express HTTP server entry point
│   │   ├── main_msg_loop.ts          # SQS message polling loop
│   │   ├── api-contract.ts           # Auto-generated API contracts from backend
│   │   ├── db.ts                     # Database connection pooling
│   │   ├── log.ts                    # Logging wrapper
│   │   ├── api.ts                    # HTTP client for calling main API
│   │   │
│   │   ├── processors/               # Message handlers
│   │   │   ├── media/
│   │   │   │   ├── video_transcoder.ts    # FFmpeg video transcoding
│   │   │   │   ├── audio_transcoder.ts    # FFmpeg audio transcoding
│   │   │   │   └── image_resizer.ts       # (disabled/unused currently)
│   │   │   ├── cobalt.ts             # Cobalt integration events
│   │   │   ├── mics.ts               # Miscellaneous processors (SmartLeads, mailchimp)
│   │   │   ├── integrations.ts       # Third-party integrations
│   │   │   ├── upgrade-downgrade-sideffect.ts  # Subscription change handlers
│   │   │   └── delete_asset.ts       # Asset cleanup
│   │   │
│   │   ├── analytics/                # Analytics job processing
│   │   │   ├── event_router.ts       # Routes analytics job types to handlers
│   │   │   ├── job_ops.ts            # Analytics job operations/tracking
│   │   │   ├── analytics_jobs.ts     # Specific job implementations (materialized views, metrics)
│   │   │   └── (analytics query logic)
│   │   │
│   │   ├── http/                     # HTTP endpoint handlers
│   │   │   ├── llm-ops/              # LLM operations (Claude, OpenAI)
│   │   │   │   ├── index.ts          # Express route registration
│   │   │   │   ├── contract/         # LLM contract/types
│   │   │   │   └── prompts/          # Prompt templates (committed files)
│   │   │   ├── slack.ts              # Slack bot webhook handler
│   │   │   ├── audio-ops.ts          # Audio TTS operations
│   │   │   └── contract.ts           # HTTP contract types
│   │   │
│   │   ├── middlewares/              # Express middleware
│   │   │   ├── resolve-principal.ts  # Auth0 token verification
│   │   │   └── global-err-handler.ts # Global error handler
│   │   │
│   │   ├── json-schema/              # JSON schema generation/validation
│   │   │   └── (schema definitions)
│   │   │
│   │   ├── rt-relay.ts               # WebSocket relay for real-time connections
│   │   ├── cached-data.ts            # In-memory cache utilities
│   │   ├── consts.ts                 # Constants (CONCURRENCY, etc.)
│   │   ├── irrecoverable_err.ts      # Non-retryable error class
│   │   ├── retryable-err.ts          # Retryable error class
│   │   ├── sentry.ts                 # Sentry initialization
│   │   ├── (*.test.ts files)         # Jest tests co-located with sources
│   │   └── types.ts                  # Shared TypeScript types
│   │
│   ├── dist/                         # Compiled JavaScript (generated by tsc)
│   │   └── src/                      # Mirrors src/ structure
│   │
│   ├── scripts/
│   │   └── gen-json-schema.js        # Schema generation script
│   │
│   ├── package.json                  # NPM dependencies, build scripts
│   ├── tsconfig.json                 # TypeScript configuration
│   ├── jest.config.js                # Jest test configuration
│   └── .eslintrc.json                # ESLint configuration
│
└── .planning/                        # GSD planning documentation
    └── codebase/                     # Codebase analysis documents (this location)
        ├── ARCHITECTURE.md           # (this file)
        ├── STRUCTURE.md              # (this file)
        ├── STACK.md                  # Technology stack
        └── (other analysis documents)
```

## Directory Purposes

**app/workspace/packages/client:**
- Purpose: React web application for tour creation and management
- Contains: Redux state management, React Router setup, component library (Ant Design), visualization (D3, Recharts)
- Key files: `src/index.tsx` (entry), `src/container/` (page-level containers), `src/component/` (reusable components)

**app/workspace/packages/ext-tour:**
- Purpose: Chrome/Firefox browser extension for injecting tour players into target websites
- Contains: Extension manifest, popup UI, content script for page injection, background worker
- Key files: `src/popup/` (popup interface), manifest template for build system
- Distributed via: Chrome Web Store and Firefox Add-ons

**app/workspace/packages/common:**
- Purpose: Shared utilities, types, and contracts used by both client and ext-tour
- Contains: TypeScript interfaces, Amplitude analytics initialization, LLM function schemas
- Pattern: Compiled to `dist/` and published as npm package to workspace

**api/src/main/java:**
- Purpose: Spring Boot REST API backend
- Organized by domain: controller (HTTP routing) → service (business logic) → repo (data access) → entity (domain objects)
- Entry point: Spring Boot auto-configuration discovers @SpringBootApplication class
- Database: Supports MySQL and PostgreSQL via JDBC; schema versioned in resources/data-schema/

**api/src/main/java/com/sharefable/analytics:**
- Purpose: Separate analytics subsystem with its own database schema
- Mirrors main API structure (controller, service, entity, repo)
- Integration: Receives activity logs from main API via LogController; processes via scheduled analytics jobs

**jobs/src:**
- Purpose: Asynchronous job processing via SQS polling
- Entry: index.ts starts Express HTTP server (port 8081) + main_msg_loop() starts background SQS consumer
- Message types: Routed by msg.Body string (legacy: TRANSCODE_VIDEO, TRANSCODE_AUDIO; modern: JSON body with type field)
- Processors: Media transcoding, analytics aggregation, integration notifications, LLM operations

**jobs/src/processors:**
- Media: FFmpeg-based transcoding for video/audio assets
- Integrations: Third-party service event handling (Slack, Mailchimp, Cobalt, SmartLeads)
- Mics: Miscellaneous processors (upgrade/downgrade side effects, contact sync)

**jobs/src/http:**
- Purpose: HTTP endpoints for real-time operations (LLM chats, audio TTS, Slack commands)
- Auth: All routes under /v1/f/* require Auth0 bearer token via verifyAuthToken middleware
- WebSocket: Relay class handles bidirectional communication for real-time features

## Key File Locations

**Entry Points:**

- `app/workspace/packages/client/src/index.tsx`: React app root, Redux store initialization, router setup
- `app/workspace/packages/ext-tour/src/`: Extension manifest and content script entry
- `app/workspace/packages/common/src/`: Shared library exports
- `api/src/main/java/com/sharefable/api/`: Spring Boot auto-discovers this (standard convention)
- `jobs/src/index.ts`: Express HTTP server
- `jobs/src/main_msg_loop.ts`: SQS background polling

**Configuration:**

- `app/workspace/env.json`: Environment variables for client builds (local, dev, staging, prod profiles)
- `app/workspace/packages/client/public/manifest.json`: Web app manifest
- `api/application.yml`: Spring Boot main configuration
- `api/application-{dev,prod}.yml`: Environment-specific Spring profiles
- `jobs/package.json`: Node.js build and start scripts
- `jobs/.env`: Runtime environment variables (not committed, developer creates locally)

**Core Logic:**

- `api/src/main/java/com/sharefable/api/service/EntityService.java`: Tour/demo CRUD operations
- `api/src/main/java/com/sharefable/api/service/ScreenService.java`: Screen/step operations
- `api/src/main/java/com/sharefable/api/service/WorkspaceService.java`: Organization and workspace operations
- `jobs/src/main_msg_loop.ts`: Message routing and processor dispatch
- `jobs/src/processors/media/video_transcoder.ts`: Video transcoding logic
- `jobs/src/analytics/event_router.ts`: Analytics job routing

**Testing:**

- `api/src/test/java/com/sharefable/api/`: Mirrors src/main structure with test classes
- `jobs/src/**/*.test.ts`: Jest tests co-located with source files
- `app/workspace/packages/*/src/**/*.test.ts`: Jest tests for client packages

## Naming Conventions

**Files:**

- Java: PascalCase with .java extension (EntityService.java, DemoEntity.java)
- TypeScript: camelCase for utilities (apiClient.ts, eventRouter.ts); PascalCase for components (TourEditor.tsx)
- React Components: PascalCase for both file and export (TourEditor.tsx exports TourEditor)
- Container components: Named after their domain/page (tour-editor.tsx for tour editor page)
- Utilities: camelCase (entityProcessor.ts, uploadMediaToAws.ts)

**Directories:**

- Java packages: lowercase, dot-separated (com.sharefable.api.service)
- TypeScript directories: kebab-case (tour-editor/, ext-tour/, llm-ops/)
- Functional grouping: By domain first (api/, jobs/, app/), then by layer (service/, controller/, processor/)

**Classes & Interfaces:**

- Java: PascalCase; Service classes end with "Service" (EntityService); Repository classes end with "Repo" (DemoEntityRepo)
- Java entities: PascalCase matching domain concept (DemoEntity, Screen, User)
- Java DTOs: Prefix with Req/Resp (ReqNewTour, RespDemoEntity)
- TypeScript interfaces: PascalCase, often with I prefix or -able suffix (interface Completable, ActivityLog)
- React components: PascalCase (TourEditor, ScreenPicker)

**Database:**

- Tables: snake_case plural (demo_entities, screens, users)
- Columns: snake_case (created_at, readable_id, org_id)
- Foreign keys: {table}_id (demo_entity_id, screen_id)

**Routes & API Paths:**

- REST: /v1/{resource}/{action} pattern (GET /v1/tours, POST /v1/tours/new)
- Reserved paths: /health, /debug, /embed/, /live/, /p/ (preview)
- Job routes: /v1/f/* (authenticated) under jobs/src/http/

## Where to Add New Code

**New Tour/Entity Feature:**

- Database: Add entity class at `api/src/main/java/com/sharefable/api/entity/`
- Persistence: Add JPA repository at `api/src/main/java/com/sharefable/api/repo/`
- API: Add controller at `api/src/main/java/com/sharefable/api/controller/v1/`
- Business logic: Implement in `api/src/main/java/com/sharefable/api/service/`
- DTOs: Add ReqXxx and RespXxx classes to `api/src/main/java/com/sharefable/api/transport/{req,resp}/`
- Frontend: Add container at `app/workspace/packages/client/src/container/` for page-level state; components at `app/workspace/packages/client/src/component/`
- Tests: Add alongside source files with .test.ts or .java test suffix

**New Component/Module:**

- Shared component: Create at `app/workspace/packages/client/src/component/{feature-name}/`
- Container (page): Create at `app/workspace/packages/client/src/container/{feature-name}/`
- Component structure: Include index.tsx for export, sub-components as siblings or subdirs
- Extension: Add at `app/workspace/packages/ext-tour/src/components/` for shared extension components

**Utilities:**

- Shared (frontend): `app/workspace/packages/common/src/` for types/contracts; `app/workspace/packages/client/src/` for client-specific utils
- Backend: `api/src/main/java/com/sharefable/api/common/` for shared utilities
- Job processor: `jobs/src/processors/` for message handlers; `jobs/src/analytics/` for analytics operations

**Integration with External Service:**

- If asynchronous: Add message type in jobs/src/main_msg_loop.ts, create processor at `jobs/src/processors/{service-name}.ts`
- If synchronous: Add service at `api/src/main/java/com/sharefable/api/service/vendor/` and call from relevant controller
- Configuration: Add env vars in index.ts (jobs) or application.yml (API); reference in service class

**Analytics:**

- New metric: Add to `jobs/src/analytics/analytics_jobs.ts` as new case in routeAnalyticsJob
- Scheduled job: Create AnalyticsJobType enum variant and implement handler function
- Analytics endpoint: Controller at `api/src/main/java/com/sharefable/analytics/controller/`

## Special Directories

**node_modules:**
- Purpose: NPM dependencies
- Generated: Yes (yarn install)
- Committed: No

**api/target:**
- Purpose: Maven build output (compiled .class files, JARs)
- Generated: Yes (mvn compile/package)
- Committed: No

**api/gen:**
- Purpose: Generated API clients and schemas (TypeScript SDK, swagger codegen output)
- Generated: Yes
- Committed: Partially (important generated contracts)

**app/workspace/packages/*/dist:**
- Purpose: Compiled TypeScript output
- Generated: Yes (tsc)
- Committed: Yes for @fable/common (used as dependency)

**jobs/dist:**
- Purpose: Compiled TypeScript (JavaScript) ready for Node.js execution
- Generated: Yes (tsc -b; build script copies static assets like prompts/)
- Committed: No

**.env files:**
- Purpose: Local environment variables
- Committed: No (in .gitignore)
- Location: Root of each package/repo (api/, jobs/, app/workspace/)
- Template: See env.json in app/workspace/ for reference structure

**api/schema & api/src/main/resources/data-schema:**
- Purpose: Database schema versioning and migrations
- Versioned: Yes (v=YYYY-MM-DD naming)
- Committed: Yes (source of truth for database structure)
