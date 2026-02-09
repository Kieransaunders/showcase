# Fable Rebuild

## What This Is

An interactive product demo platform rebuilt from the ground up with Convex and React. Sales and marketing teams at B2B SaaS companies use a browser extension to capture their product screens, edit and annotate them in a web editor, then share polished interactive tours via links or embeddable snippets. This is a rebuild of the open-sourced Fable platform, fixing known pain points with a modern, simplified architecture.

## Core Value

A user can capture screens from their product, edit them into a guided tour, and share it — the complete capture-edit-share loop must work reliably.

## Requirements

### Validated

- ✓ Capture-edit-share flow is proven valuable — existing Fable reference implementation
- ✓ Browser extension capture approach validated by Fable's user base
- ✓ B2B SaaS sales/marketing is the right market for this product

### Active

- [ ] Browser extension captures screens from any website without conflicting with the host page
- [ ] Cross-tab capture works reliably (Fable's extension only captured the first tab)
- [ ] Web app provides a tour editor for arranging and annotating captured screens
- [ ] Editor supports text annotations, highlights, click targets, and tooltips
- [ ] Bulk image upload as a manual capture fallback
- [ ] Tours are shareable via standalone public links
- [ ] Tours are embeddable via iframe/snippet code
- [ ] Embedded and shared tours have proper full-screen support (desktop and mobile)
- [ ] Tour viewer supports step navigation with clickable elements to jump between steps
- [ ] User authentication (sign up, log in, manage account)
- [ ] Basic billing with paid plans (Stripe integration)
- [ ] Basic AI assist for generating annotation copy and tour descriptions
- [ ] Responsive tour viewer that works well on mobile

### Out of Scope

- Branching journeys (multi-path demos) — defer to v2, focus on linear tours first
- Video/audio demos with transcoding — complex media pipeline, defer to v2
- Team workspaces with roles and permissions — solo accounts for v1, teams later
- Live site injection (extension overlaying tours on actual product) — v2 feature
- Analytics dashboard with materialized views — basic view counts for v1, full analytics later
- Elasticsearch or full-text search — Convex indexing sufficient for v1
- Integrations (Slack, Mailchimp, HubSpot, Cobalt) — no third-party integrations for v1
- Chargebee billing — using Stripe instead for simplicity
- OAuth/social login — email/password sufficient for v1

## Context

**Reference codebase:** The original Fable platform is open-sourced across 4 repos (app, api, jobs, .github) at github.com/sharefable. The existing architecture uses React + Redux frontend, Spring Boot Java API, TypeScript job processor with SQS, and a browser extension. This rebuild replaces all backend infrastructure with Convex.

**Why Fable failed (user complaints from AppSumo):**
- Chrome extension was too invasive — conflicted with Gmail, Google Drive, WhatsApp Web
- Cross-tab capture broken — only captured first tab
- No bulk operations when capture failed — tedious one-by-one editing
- Embedded tours had tiny/missing full-screen buttons, especially on mobile
- Limited interactivity — no clickable step navigation, no media playback, shallow HTML editing
- Company went silent on support post-December 2024

**Architecture simplification:** The original Fable used 4 repos, 2 languages (TypeScript + Java), 2 databases (MySQL + PostgreSQL), AWS SQS for job queuing, S3 for storage, and Elastic Transcoder for media. This rebuild consolidates everything into Convex (database, file storage, server functions, scheduling) + React frontend + browser extension.

**Codebase analysis:** Full mapping available in `.planning/codebase/` — 7 documents covering stack, architecture, structure, conventions, testing, integrations, and concerns.

## Constraints

- **Tech stack**: Convex + React for the web app and backend — this is a firm decision
- **Browser extension**: Chrome extension for screen capture — must be built with minimal host page interference
- **Reference only**: The existing Fable codebase is reference material, not code to migrate. Building fresh.
- **Solo developer**: Building as a single developer — architecture must stay simple
- **Billing**: Stripe for payments (not Chargebee)
- **Auth**: Convex-compatible auth solution (Clerk, Auth0, or Convex Auth)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Convex + React | Simplifies architecture from 4 repos / 2 languages / multiple AWS services to one unified platform | — Pending |
| Linear tours only for v1 | Branching journeys add significant complexity; validate core flow first | — Pending |
| Solo accounts first | Multi-tenancy is a major scope increase; solo users prove the product | — Pending |
| Stripe over Chargebee | Simpler integration, better developer experience, widely supported | — Pending |
| Skip video demos for v1 | Media transcoding pipeline is the most complex part of Fable; defer it | — Pending |
| Fix extension conflicts as priority | #1 user complaint about Fable; extension must be minimally invasive | — Pending |

---
*Last updated: 2026-02-09 after initialization*
