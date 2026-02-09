# Showcase

Interactive product demo platform built with Convex and React.

Capture screens from any website using a browser extension, edit and annotate them in a web editor, then share polished interactive tours via links or embeddable snippets.

## Stack

- **Frontend:** React + TypeScript
- **Backend:** Convex (database, server functions, file storage, scheduling)
- **Extension:** Chrome browser extension for screen capture
- **Auth:** Convex-compatible auth (Clerk/Auth0)
- **Billing:** Stripe

## Features (v1)

- Browser extension screen capture (non-invasive, cross-tab support)
- Tour editor with annotations, highlights, click targets, and tooltips
- Bulk image upload as manual capture fallback
- Shareable public tour links
- Embeddable iframe/snippet code
- Responsive tour viewer with full-screen support and step navigation
- Basic AI-assisted copy generation
- User accounts with Stripe billing

## Background

This project is a ground-up rebuild inspired by [Fable](https://github.com/sharefable), an open-sourced interactive demo platform. The rebuild simplifies the original multi-repo, multi-language architecture into a single Convex + React codebase.

## Development

```bash
npm install
npx convex dev
npm run dev
```

## License

MIT
