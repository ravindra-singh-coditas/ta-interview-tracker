# ADR 0004: Hash routing, hosted on GitHub Pages

Status: Proposed · Date: 2026-12-16 · Deciders: tech lead

## Context

The app has two pages (Security and TA, FR-5.1) and no backend (ADR 0002). It needs a free https URL for the demo. https is also needed for the camera, which browsers allow only on secure pages (spec 05).

## Options considered

1. **GitHub Pages + hash routes** (`#/security`, `#/ta`). Free, https, deploys from the same repo through Actions. Pages can't rewrite paths, which hash routes don't need.
2. **GitHub Pages + normal routes** (`/security`). Needs a `404.html` redirect trick for deep links. Fragile.
3. **Netlify / Vercel / AWS S3 + CloudFront.** Proper rewrites and PR previews, but another account and service to manage. S3 + CloudFront would also need IaC beyond the GitHub provider.

## Decision

Option 1. `HashRouter`, `base: '/ta-interview-tracker/'` in Vite, and deploy with the official Pages actions from `main`. Pages settings are managed in Terraform (T-09.3).

## Consequences

+ Free, https, no extra accounts. Deep links and refresh work on any page.
+ The repo is public, so Pages is available on the free plan.
- URLs contain `#`. Acceptable for an internal demo.
- No built-in PR preview deployments. Add Netlify or Vercel previews later if reviews need them.
- Pages can't set HTTP headers, so the security headers go in a CSP `<meta>` tag instead (see best-practices/security.md).

## Revisit when

We need server-side headers, PR previews, or custom routing. Then move to S3 + CloudFront with Terraform, in a new ADR.
