# Technology Stack

**Analysis Date:** 2026-02-09

## Languages

**Primary:**
- TypeScript 4.8.2 - Frontend application (`/app/workspace/packages/client/`), browser extension (`/app/workspace/packages/ext-tour/`), and job processor (`/jobs/`)
- Java 17 - Backend API services (`/api/`)

**Secondary:**
- JavaScript (ES2018 target) - Configuration and build scripts across all repos

## Runtime

**Environment:**
- **Node.js:** 18.16.1 (jobs processor) and 18-alpine3.18 (production), per `Dockerfile`
- **Java:** OpenJDK 17.0.1 (production), 17 source/target in Maven config
- **Package Managers:**
  - Yarn 1.22.22 (app workspace monorepo manager, `packageManager` in `/app/workspace/package.json`)
  - npm (jobs repo, `package.json`)
  - Maven 3.8.3 (Java build, via Dockerfile)

**Lockfiles:**
- Yarn present for app workspace
- npm package-lock expected for jobs repo

## Frameworks

**Frontend:**
- **React** 18.2.0 - Main UI framework (`/app/workspace/packages/client/`)
- **React Router** 6.22.3 - Client-side routing
- **Redux** 4.2.0 + Redux Thunk 2.4.1 - State management
- **Ant Design** 5.8.2 - Component library with Icons 4.8.0
- **Lexical** 0.12.2 (@lexical/react) - Rich text editor
- **D3.js** (v3 modules: array, drag, format, interpolate, scale, selection, shape, time, time-format, transition, zoom) - Data visualization
- **Recharts** 2.12.1 - Chart library
- **Framer Motion** 10.3.1 - Animation library
- **React Beautiful DnD** 13.1.1 - Drag-and-drop
- **Lottie** (@lottiefiles/react-lottie-player 3.5.3) - Animation playback
- **CodeMirror** 4.21.25 with HTML, JSON, and Nord theme support - Code editor
- **Styled Components** 5.3.5 - CSS-in-JS

**Browser Extension:**
- **Webpack** 5.75.0 - Module bundler
- **Babel** 7.20.2 + preset-react, preset-typescript - Transpilation
- Built with TypeScript for type safety

**Job Processor:**
- **Express** 4.18.2 - HTTP server and API routes
- **Node-Cron** 3.0.2 - Scheduled task execution
- **Pino + Pino-HTTP** 10.2.0 - Structured logging
- **WebSocket (ws)** 8.18.0 - Real-time relay support

**Backend API:**
- **Spring Boot** 3.0.8 (spring-boot-starter-parent) - REST API framework
- **Spring Security** - OAuth2 Resource Server with JWT
- **Spring Data JPA** - ORM and persistence
- **Hibernate 6.0** with Hypersistence Utils - Advanced ORM features
- **Lombok** - Boilerplate reduction

## Key Dependencies

**AI/LLM:**
- `@anthropic-ai/sdk` ^0.27.1 (jobs), ^0.26.1 (app common) - Claude API integration
- `openai` ^4.67.3 (jobs) - OpenAI GPT integration
- `@openai/realtime-api-beta` (jobs, custom fork) - OpenAI realtime audio/video

**AWS:**
- **Jobs:**
  - `@aws-sdk/client-sqs` ^3.354.0 - Message queue
  - `@aws-sdk/client-s3` ^3.354.0 - File storage
  - `@aws-sdk/client-elastic-transcoder` ^3.360.0 - Media transcoding
  - `@aws-sdk/client-glue` ^3.371.0 - Data catalog and ETL
  - `@aws-sdk/client-athena` ^3.370.0 - SQL query service
- **API:**
  - AWS SDK v1.12.13: SQS, S3, Amplify, STS, Kinesis Firehose
  - AWS SDK v2.15.0 (BOM): Used for dependency management

**Analytics & Monitoring:**
- `@sentry/node` ^7.64.0 (jobs)
- `@sentry/react` ^7.49.0 (app)
- `@sentry/browser` ^7.49.0 (extension)
- `@amplitude/analytics-browser` ^2.2.3 (app, common)
- `posthog-js` ^1.160.3 (app, common)
- **Java:** `sentry-spring-boot-starter-jakarta` 6.28.0

**Payment:**
- `chargebee-java` 3.8.0 (Java API)
- Configured via env vars: `CB_SITE_NAME`, `CB_API_KEY`

**Integrations:**
- `@mailchimp/mailchimp_marketing` ^3.0.80 (jobs) - Email marketing
- `@cobaltio/cobalt` ^1.0.2 (jobs) - Embedded form SDK
- `@cobaltio/react-cobalt-js` ^1.0.0-beta.18 (app) - React wrapper
- `com.slack.api:slack-api-client` 1.39.0 (Java API)
- Auth0 integration via `@auth0/auth0-react` 2.0.1 (app)

**Database:**
- **Jobs:** `mysql` 2.18.1, `pg` 8.12.0 - Dual database support
- **API:**
  - `mysql-connector-j` (runtime) - MySQL driver
  - `postgresql` 42.7.3 (runtime) - PostgreSQL driver
- **Java Search:** `elasticsearch-java` 8.4.3

**Utilities:**
- `uuid` ^9.0.1 (jobs, app)
- `string-hash` ^1.1.3 (jobs)
- `connection-string` ^4.3.6 (jobs) - Connection string parsing
- `handlebars` ^4.7.8 (jobs, app) - Template engine
- `jszip` ^3.10.1 (app) - ZIP file creation
- `body-parser` ^1.20.2 (jobs) - Middleware for parsing request bodies
- `cors` ^2.8.5 (jobs) - CORS middleware
- `dotenv` ^16.3.1 (jobs) - Environment variable loading
- `node-fetch` ^2.6.1 (jobs) - HTTP client
- `express-oauth2-jwt-bearer` ^1.6.0 (jobs) - JWT middleware

**UI Utilities:**
- `country-flag-icons` ^1.5.13 - Flag display
- `scroll-into-view` ^1.16.2 - Scroll utilities
- `react-type-animation` ^3.2.0 - Typing animation
- `react-animated-css` ^1.2.1 - CSS animations
- `hls.js` ^1.4.7 - HLS video streaming

## Configuration

**Environment:**
- **App:** Multi-environment config via `/app/workspace/packages/env.json` with env-cmd
  - Environments: local, dev, staging, prod, prod-from-local-be-extra-careful
  - Configures endpoints, CDN, Auth0 credentials, analytics keys

- **Jobs:** `.env.template` at `/jobs/.env.template` specifies required vars:
  - AWS config: `SQS_Q_NAME`, `AWS_S3_REGION`, `AWS_*` credentials
  - Database: `DB_CONN_URL`, `DB_USER`, `DB_PWD` (MySQL), `ANALYTICS_DB_*` (PostgreSQL)
  - Services: Mailchimp, Cobalt, Slack, Auth0, Anthropic, OpenAI
  - Deployment: `APP_ENV`, `API_SERVER_ENDPOINT`, Sentry DSN

- **API:** Spring profiles in `/api/src/main/resources/`
  - `application.properties` - Base config
  - `application-dev.properties` - Dev-specific (localhost endpoints, ngrok webhook)
  - `application-staging.properties` - Staging overrides
  - `application-prod.properties` - Production overrides
  - Key properties:
    - Dual datasources: MySQL for API, PostgreSQL for analytics
    - S3 bucket config with region overrides per environment
    - SQS queue, Chargebee, Cobalt, HubSpot, AppSumo vendor configs
    - Auth0: `auth0.audiences`, `spring.security.oauth2.resourceserver.jwt.issuer-uri`
    - Sentry integration with release tracking

**Build:**
- **App:** React Scripts 5.0.1 (CRA-based)
- **Jobs:** TypeScript 5.1.3 with multi-project build (`tsc -b`)
- **API:** Maven with TypeScript generator plugin (typescript-generator-maven-plugin 2.35.1025)
  - Generates `gen/api-contract.d.ts` from Java DTOs

**Linting & Formatting:**
- ESLint 8.31.0 with airbnb config (all repos)
- ESLint plugins: @typescript-eslint, jest, react, react-hooks, jsx-a11y
- JSCPD (3.5.9) for code duplication detection (app packages)

## Platform Requirements

**Development:**
- Node 18.x for app and jobs development
- Java 17+ with Maven 3.8.3+
- Yarn 1.22.22+ for app workspace
- TypeScript 4.8.2+ (app) and 5.1.3+ (jobs)

**Production:**
- **API:** OpenJDK 17.0.1-jdk-slim (Docker)
- **Jobs:** Node 18-alpine3.18 with GraphicsMagick for media processing
- **App:** Deployed as static assets via AWS S3 with CloudFront CDN

**Deployment Target:**
- AWS ECS (Elastic Container Service) - Terraform-defined infrastructure
- AWS Lambda (potential, for serverless components)
- AWS S3 + CloudFront for static assets (app)
- RDS for managed databases (MySQL, PostgreSQL)

---

*Stack analysis: 2026-02-09*
