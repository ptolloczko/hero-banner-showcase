# Tech Stack: Product Showcase Page with Hero Banner

## Summary

| Layer | Choice | Rationale |
|---|---|---|
| Framework | Next.js 14 (SSG) | SEO, performance, LCP ≤ 2.5s target |
| Language | TypeScript | Type safety |
| Styling | Tailwind CSS | Responsive, no runtime CSS overhead |
| CMS | Contentful | Non-developer content editing |
| Analytics | GA4 / Plausible | CTA click tracking |
| Hosting | Vercel | Zero-config Next.js deployment |

---

## Frontend

- **Next.js 14** (App Router, SSG) — statically generated public page for optimal Core Web Vitals
- **TypeScript** — type safety across all components
- **Tailwind CSS** — utility-first styling with responsive breakpoints out of the box

## CMS

- **Contentful** — manages hero headline, subheadline, background image, and CTA label/URL without requiring a developer; supports image transformations for WebP/AVIF delivery
- Alternative: **Sanity** if a more customizable editing experience is preferred

## Media & Performance

- **Next.js `<Image>`** — automatic WebP/AVIF conversion, responsive srcset; hero image set to `priority` to meet LCP ≤ 2.5s
- **Cloudinary** (optional) — if advanced video asset management is needed for banner background

## Analytics

- **Google Analytics 4** or **Plausible** (privacy-friendly) — CTA "Learn More" click tracked via `onClick` event

## Hosting & Deployment

- **Vercel** — native Next.js platform, CDN, automatic preview deployments per PR
