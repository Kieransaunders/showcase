# External Integrations

**Analysis Date:** 2026-02-09

## APIs & External Services

**Large Language Models:**
- **Anthropic (Claude)** - Used in job processor and app
  - SDK: `@anthropic-ai/sdk` ^0.27.1 (jobs), ^0.26.1 (app)
  - Integration: `jobs/src/http/llm-ops/anthropic.ts`
  - Auth: `ANTHORIPC_KEY` (env var, note: typo in .env.template)
  - Purpose: AI-powered demo generation and enhancement

- **OpenAI (GPT)** - Used in job processor
  - SDK: `openai` ^4.67.3
  - Integration: `jobs/src/http/audio-ops.ts`, `jobs/src/index.ts`
  - Auth: `OPENAI_KEY` (env var)
  - Purpose: Audio transcription, text generation

- **OpenAI Realtime API (Beta)** - Custom fork
  - Package: `@openai/realtime-api-beta` (jobs, custom GitHub fork)
  - Currently commented out: `jobs/src/rt-relay.ts`
  - Purpose: Real-time audio/video streaming (experimental)

**Email & Marketing:**
- **Mailchimp** - User communication
  - SDK: `@mailchimp/mailchimp_marketing` ^3.0.80 (jobs)
  - Auth: `MAILCHIMP_API_KEY`, `MAILCHIP_SERVER_PREFIX` (env vars)
  - Integration: `jobs/src/processors/` (likely email dispatch)

**Third-Party Integrations:**
- **Cobalt.io** - Embedded form SDK
  - SDKs:
    - Backend: `@cobaltio/cobalt` ^1.0.2 (jobs) - `jobs/src/processors/cobalt.ts`
    - Frontend: `@cobaltio/react-cobalt-js` ^1.0.0-beta.18 (app)
  - Auth: `COBALT_API_KEY`, `COBALT_WEBHOOK_ID` (env vars)
  - Purpose: Form handling and data collection integration

- **Chargebee** - Billing & Subscription Management
  - SDK: `chargebee-java` 3.8.0 (API)
  - Integration: `api/src/main/java/com/sharefable/api/service/SubscriptionService.java`
  - Auth: `CB_SITE_NAME`, `CB_API_KEY` (properties)
  - Purpose: Subscription lifecycle, invoice management, hosted pages

- **Auth0** - Identity & Access Management
  - SDKs: `@auth0/auth0-react` 2.0.1 (app) for React hooks
  - Integration: `app/workspace/packages/client/src/container/protected-routes/`
  - Auth: Configured per environment (dev, staging, prod)
    - Dev: `dev-vsfoa2y1lhzvmfic.us.auth0.com`
    - Prod: `sharefable.us.auth0.com`
  - Config in API: `application-*.properties` files with `auth0.audiences` and issuer URI
  - Backend: Spring Security OAuth2 Resource Server validates JWT tokens
  - Token format: Special prefix support (`orgId:token`) in `SecurityConfig.java`

- **Slack** - Team Communication
  - SDK: `com.slack.api:slack-api-client` 1.39.0 (API)
  - Integration: `api/src/main/java/com/sharefable/api/service/vendor/SlackMsgService.java`
  - Auth: `SLACK_FABLE_BOT_BOT_USER_TOKEN`, `SLACK_WEBHOOK_URL` (env vars)
  - Purpose: Notifications, team alerts, bot messaging

- **HubSpot** - CRM Integration
  - Auth: `HUBSPOT_CLIENT_SECRET` (env var)
  - Webhook validation: App has public endpoint config for validation (`com.sharefable.api.self.public-endpoint`)
  - Integration: Likely contact/deal sync

- **AppSumo** - Deal/Marketplace Integration
  - Auth: `APPSUMO_CLIENT_ID`, `APPSUMO_CLIENT_SECRET` (env vars)
  - Purpose: Partnership and marketplace transactions

- **Smart Lead** - Lead Management (Optional)
  - Auth: `SMART_LEAD_API_KEY` (env var)

## Data Storage

**Databases:**
- **MySQL** (Primary application database)
  - Default database: `fable_tour_app`
  - Connection: `DB_CONN_URL`, `DB_USER`, `DB_PWD` (jobs)
  - Schema: Managed by Spring Data JPA + Hibernate in API
  - Driver: `mysql-connector-j` (API), `mysql` npm package (jobs)
  - Usage: Core domain models, tours, users, subscriptions

- **PostgreSQL** (Analytics database)
  - Connection: `ANALYTICS_DB_CONN_URL`, `ANALYTICS_DB_USER`, `ANALYTICS_DB_PWD`, `ANALYTICS_DB_NAME`
  - Driver: `postgresql` (API), `pg` npm package (jobs)
  - Client: Pool-based connections in `jobs/src/db.ts`
  - Purpose: Analytics, event tracking, aggregated metrics

**File Storage:**
- **AWS S3** - Asset and media storage
  - Buckets:
    - Primary: Configured via `AWS_ASSET_FILE_S3_BUCKET` (jobs), `ASSET_BUCKET_NAME` (API)
    - Private assets: `pvt-mics` bucket (Mumbai region)
    - Analytics outputs: `AWS_S3_ATHENA_OUTPUT_BUCKET`
  - Regions: `AWS_S3_REGION`, `AWS_ASSET_FILE_S3_BUCKET_REGION`, `ap-south-1` default
  - CDN: S3 bucket with CloudFront (dev: `fable-tour-app-gamma.s3.ap-south-1.amazonaws.com`, prod: `scdna.sharefable.com`)
  - SDK: `@aws-sdk/client-s3` (jobs), AWS Java SDK (API)

**Caching:**
- Not explicitly detected; likely Redis for session/cache if present (not in manifest)

**Search/Analytics:**
- **Elasticsearch** 8.4.3 - Full-text search and analytics
  - Client: `elasticsearch-java` 8.4.3 (API)
  - Purpose: Likely demo/content search, analytics queries

- **AWS Glue** - Data catalog and ETL
  - SDKs: `@aws-sdk/client-glue` (jobs)
  - Config: `AWS_GLUE_REGION`, `AWS_GLUE_DB_NAME`, `AWS_GLUE_CRAWLER_NAME`, `AWS_GLUE_TABLE_NAME`, `AWS_GLUE_USER_ASSIGN_CRAWLER_NAME`
  - Purpose: Data discovery, table schema management

- **AWS Athena** - SQL queries on S3
  - SDK: `@aws-sdk/client-athena` (jobs)
  - Config: `AWS_ATHENA_OUTPUT_LOCATION`, `AWS_ATHENA_REGION`, `AWS_S3_ATHENA_OUTPUT_ROOT_DIR`
  - Purpose: Analytics queries on structured data

## Authentication & Identity

**Auth Provider:**
- **Auth0** (Primary)
  - Type: OAuth2/OpenID Connect
  - Frontend implementation: React hook-based via `@auth0/auth0-react`
  - Backend validation: Spring Security OAuth2 Resource Server with JWT decoding
  - Issuer URLs:
    - Dev: `https://dev-vsfoa2y1lhzvmfic.us.auth0.com/`
    - Prod: `https://sharefable.us.auth0.com/`
  - Audience validation: Configured as `auth0.audiences` in properties
  - Token format: Supports custom `orgId:token` prefix with org context extraction
  - Configuration location: `api/src/main/java/com/sharefable/api/config/SecurityConfig.java`

**OAuth2 Integration:**
- **OAuth2 JWT Bearer** token validation
  - Jobs: `express-oauth2-jwt-bearer` ^1.6.0 for Express middleware
  - Purpose: Job processor API authentication

## Monitoring & Observability

**Error Tracking:**
- **Sentry** - Error and exception monitoring
  - SDKs:
    - Backend: `sentry-spring-boot-starter-jakarta` 6.28.0 (API)
    - Jobs: `@sentry/node` ^7.64.0
    - Frontend: `@sentry/react` ^7.49.0 (app), `@sentry/browser` ^7.49.0 (extension)
  - Auth: `SENTRY_DSN` (env var)
  - Configuration:
    - API: `application-*.properties` with release tracking, traces sampling (1.0 in dev)
    - Jobs/App: DSN from env, custom transaction reporting
  - Integration examples:
    - `jobs/src/sentry.ts` - Initialization and config
    - App error boundaries and component integration

**Logs:**
- **Pino** - Structured logging
  - SDKs: `pino-http` ^10.2.0 (jobs), `pino-pretty` ^11.2.2 (dev)
  - Purpose: HTTP request/response logging, structured JSON output
  - Usage: `jobs/src/main_msg_loop.ts`, job processors

- **Spring Logging** - Backend logs
  - Framework: SLF4J + Logback (via Spring Boot)
  - Configuration: `application.properties`
    - Root level: WARN
    - Fable API: INFO
  - Purpose: API request/response, service layer debugging

**Analytics:**
- **Amplitude** - Product analytics
  - SDK: `@amplitude/analytics-browser` ^2.2.3 (app, common)
  - Auth Key: `REACT_APP_AMPLITUDE_KEY` (configured per environment)
  - Purpose: User behavior tracking, feature adoption

- **PostHog** - Product analytics & feature flags
  - SDK: `posthog-js` ^1.160.3 (app, common)
  - Auth Key: `REACT_APP_POSTHOG_KEY` (same key across environments)
  - Purpose: Session recording, cohort analysis, feature flags

## CI/CD & Deployment

**Hosting:**
- **AWS Infrastructure** (Terraform-managed)
  - VPC: `fbl_ecs_vpc-prod` (CIDR: 10.32.0.0/16) in us-east-2
  - ECS: Container orchestration for API and jobs
  - RDS: Managed MySQL and PostgreSQL databases
  - S3: Static asset hosting with CloudFront CDN
  - Elastic IPs: Load balancer endpoints
  - Security Groups: ALB (port 80, 443), API (port 8080), Jobs (port 8081)

**Containerization:**
- **Docker**
  - API: Multi-stage build with Maven 3.8.3 + OpenJDK 17, exposes port 8080
  - Jobs: Multi-stage with Node 18.16.1 → 18-alpine3.18, includes GraphicsMagick, exposes port 8081
  - App: Static build artifacts deployed to S3 (no container)

**CI Pipeline:**
- Not detected in current .github structure (no workflows found)
- Likely uses GitHub Actions or external CI but not visible in monorepo
- Deployment: Manual or external trigger to ECS/S3

## Environment Configuration

**Required env vars (from `/jobs/.env.template`):**

**AWS:**
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` - Credentials
- `SQS_Q_NAME`, `SQS_Q_REGION` - Message queue
- `AWS_S3_REGION`, `AWS_ASSET_FILE_S3_BUCKET`, `AWS_ASSET_FILE_S3_BUCKET_REGION` - Asset storage
- `AWS_GLUE_REGION`, `AWS_GLUE_DB_NAME`, `AWS_GLUE_CRAWLER_NAME`, `AWS_GLUE_TABLE_NAME`, `AWS_GLUE_USER_ASSIGN_CRAWLER_NAME` - Data catalog
- `AWS_ATHENA_OUTPUT_LOCATION`, `AWS_ATHENA_REGION`, `AWS_S3_ATHENA_OUTPUT_ROOT_DIR`, `AWS_S3_ATHENA_OUTPUT_BUCKET` - Analytics queries
- `ETS_REGION`, `TRANSCODER_PIPELINE_ID` - Media transcoding

**Databases:**
- `DB_CONN_URL`, `DB_USER`, `DB_PWD`, `DB_DB` - MySQL primary
- `ANALYTICS_DB_CONN_URL`, `ANALYTICS_DB_USER`, `ANALYTICS_DB_PWD`, `ANALYTICS_DB_NAME` - PostgreSQL analytics

**Services:**
- `MAILCHIMP_API_KEY`, `MAILCHIP_SERVER_PREFIX` - Email
- `COBALT_API_KEY`, `COBALT_WEBHOOK_ID` - Forms
- `SLACK_FABLE_BOT_BOT_USER_TOKEN`, `SLACK_WEBHOOK_URL` - Messaging
- `SENTRY_DSN` - Error tracking
- `AUTH0_AUDIENCES`, `AUTH0_ISSUER_URL` - Authentication
- `ANTHORIPC_KEY` - Anthropic Claude API
- `OPENAI_KEY` - OpenAI API
- `SMART_LEAD_API_KEY` - Lead management

**Application:**
- `APP_ENV` - Environment name (local, dev, staging, prod)
- `API_SERVER_ENDPOINT` - API base URL

**Secrets location:**
- Environment variables (via `.env` or CI/CD secrets management)
- Docker build-time injection
- AWS Secrets Manager (likely for production)

## Webhooks & Callbacks

**Incoming:**
- **Slack** - Webhook URL for bot messages and alerts
- **Chargebee** - Event webhooks for subscription changes (via SubscriptionController)
- **Cobalt** - Form submission webhooks (configured with `COBALT_WEBHOOK_ID`)
- **HubSpot** - Domain validation webhook (requires public endpoint: `com.sharefable.api.self.public-endpoint`)

**Outgoing:**
- **Slack** - Notifications via webhook
- **Email/Mailchimp** - Transactional emails
- **Analytics** - Amplitude and PostHog event tracking

**Event Stream:**
- **AWS SQS** - Async event processing
  - Queue: Configurable via `SQS_Q_NAME`
  - Processing: `jobs/src/main_msg_loop.ts` listens for messages
  - Event types: Subscription changes, demo creation, media transcoding

---

*Integration audit: 2026-02-09*
