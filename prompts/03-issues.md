# GitHub Issues: Product Showcase Page with Hero Banner

---

## Issue #1 — Project Setup & Configuration

**Title:** Set up Next.js 14 project with TypeScript and Tailwind CSS

**Description:**
Initialize the project repository with Next.js 14 (App Router), TypeScript, and Tailwind CSS. This is the foundation all other issues depend on.

**Acceptance Criteria:**
- [ ] `npx create-next-app` scaffolded with TypeScript and Tailwind CSS enabled
- [ ] App Router directory structure in place (`app/`, `public/`)
- [ ] Tailwind config includes custom breakpoints (mobile, tablet, desktop)
- [ ] Project runs locally with `npm run dev` without errors
- [ ] Deployed to Vercel with a working preview URL

**MVP Scope:** No custom components, no CMS, no analytics — baseline project only.

---

## Issue #2 — Contentful CMS Setup & Content Model

**Title:** Configure Contentful content model for hero banner

**Description:**
Create a Contentful space and define the content type that will drive the hero banner. Connect it to the Next.js project via environment variables.

**Acceptance Criteria:**
- [ ] Contentful space created with content type `HeroBanner` containing fields:
  - `headline` (Short text, required)
  - `subheadline` (Short text, required)
  - `backgroundImage` (Media, required)
  - `ctaPrimaryLabel` (Short text, required)
  - `ctaPrimaryUrl` (Short text, required)
  - `ctaSecondaryLabel` (Short text, optional)
  - `ctaSecondaryUrl` (Short text, optional)
- [ ] Contentful SDK installed (`contentful`)
- [ ] `.env.local` variables documented in `.env.example`: `CONTENTFUL_SPACE_ID`, `CONTENTFUL_ACCESS_TOKEN`
- [ ] `lib/contentful.ts` utility fetches and returns `HeroBanner` entry

**MVP Scope:** Single entry only. No preview mode, no draft content.

---

## Issue #3 — Hero Banner Component

**Title:** Build responsive HeroBanner component

**Description:**
Implement the hero banner UI component using data fetched from Contentful. Must be full-width, above the fold, with a background image, headline, subheadline, and primary CTA button.

**Acceptance Criteria:**
- [ ] `HeroBanner` component accepts props: `headline`, `subheadline`, `backgroundImage`, `ctaPrimaryLabel`, `ctaPrimaryUrl`
- [ ] Background image rendered via Next.js `<Image>` with `priority` and `fill` layout
- [ ] Semi-transparent overlay ensures text legibility over any image
- [ ] Headline and subheadline render with correct typographic hierarchy
- [ ] "Learn More" CTA button is visible, keyboard-focusable, and navigates to `ctaPrimaryUrl`
- [ ] Fully responsive: mobile, tablet, desktop
- [ ] All images include descriptive `alt` text
- [ ] Color contrast meets WCAG 2.1 AA

**MVP Scope:** Static image background only. No video, no secondary CTA, no animation.

---

## Issue #4 — Product Showcase Page

**Title:** Build product showcase page with hero banner and highlights section

**Description:**
Assemble the full page at `/` using the `HeroBanner` component and a product highlights section below the fold. Page data is fetched from Contentful at build time (SSG).

**Acceptance Criteria:**
- [ ] `app/page.tsx` fetches `HeroBanner` data via `generateStaticParams` / `fetch` at build time
- [ ] `HeroBanner` rendered at the top of the page
- [ ] Product highlights section below the fold with at least 3 feature items (title + description)
- [ ] Page passes Next.js build (`npm run build`) without errors
- [ ] Page renders correctly on mobile, tablet, and desktop

**MVP Scope:** Hardcoded feature highlights are acceptable for v1. No animations, no additional sections.

---

## Issue #5 — Performance Optimisation

**Title:** Optimise hero banner for LCP ≤ 2.5s

**Description:**
Ensure the hero banner image meets the Core Web Vitals LCP target of 2.5 seconds or less on a standard connection.

**Acceptance Criteria:**
- [ ] Hero `<Image>` has `priority` prop set (preloads in `<head>`)
- [ ] Image served in WebP or AVIF format (verified in Network tab)
- [ ] Image has correct `sizes` attribute for responsive srcset
- [ ] Lighthouse LCP score ≤ 2.5s on desktop (Chrome DevTools, throttled to Fast 3G)
- [ ] No layout shift from image loading (CLS = 0 for hero area)

**MVP Scope:** Desktop Lighthouse check only. No RUM (Real User Monitoring) tooling.

---

## Issue #6 — Analytics: CTA Click Tracking

**Title:** Track "Learn More" CTA click event in GA4

**Description:**
Instrument the primary CTA button to fire an analytics event when clicked, so we can measure click-through rate against the 15% target.

**Acceptance Criteria:**
- [ ] GA4 measurement ID configured via `NEXT_PUBLIC_GA_ID` environment variable
- [ ] `@next/third-parties` or `gtag.js` integrated into the app layout
- [ ] Click on "Learn More" fires a `cta_click` event with parameter `label: "learn_more"`
- [ ] Event visible in GA4 DebugView during local testing
- [ ] No analytics loaded when `NEXT_PUBLIC_GA_ID` is not set (local dev safe)

**MVP Scope:** Single event only. No pageview customisation, no scroll depth tracking.

---

## Issue #7 — Accessibility Audit

**Title:** Verify page meets WCAG 2.1 AA accessibility standards

**Description:**
Run an accessibility audit on the completed page and fix any violations before launch.

**Acceptance Criteria:**
- [ ] All images have meaningful `alt` text
- [ ] All interactive elements (CTA buttons, links) are keyboard-navigable and have visible focus states
- [ ] Color contrast ratio ≥ 4.5:1 for all text over the hero background
- [ ] Page passes axe DevTools or Lighthouse accessibility audit with 0 critical violations
- [ ] Semantic HTML used throughout (`<header>`, `<main>`, `<section>`, `<h1>` hierarchy)

**MVP Scope:** Manual + automated audit. No screen reader testing required for v1.

---

## Issue #8 — Vercel Production Deployment

**Title:** Configure production deployment on Vercel

**Description:**
Set up the production environment on Vercel with all required environment variables and verify the live deployment is functioning correctly.

**Acceptance Criteria:**
- [ ] Production environment variables set in Vercel dashboard (`CONTENTFUL_SPACE_ID`, `CONTENTFUL_ACCESS_TOKEN`, `NEXT_PUBLIC_GA_ID`)
- [ ] `main` branch auto-deploys to production URL
- [ ] PR branches generate preview deployments automatically
- [ ] Production page loads without errors and hero banner content displays from Contentful
- [ ] Vercel deployment passes build step cleanly

**MVP Scope:** Single production environment. No staging environment, no custom domain required for v1.

---

## Dependency Order

```
#1 Setup → #2 CMS → #3 Hero Component → #4 Page
                                       → #5 Performance
                                       → #6 Analytics
                                       → #7 Accessibility
                                       → #8 Deployment
```
