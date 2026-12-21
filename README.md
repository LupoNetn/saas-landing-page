# SaaS Landing Page

A light-themed landing page for a fictional productivity SaaS, built with
Next.js (App Router), TypeScript, Tailwind CSS 3 and Framer Motion. The
page pitches a progress-tracking app ("Pathway to productivity") through a
hero, logo ticker, product showcase, pricing tiers, testimonials and a
call to action. All content is static and hard-coded in the section
components — there is no product, account system, or backend behind it.

## Sections & interactions

Composed in `src/app/page.tsx`:

- **Header** — sticky, blurred header with an announcement bar, logo, nav
  links (About, Features, Customers, Updates, Help) and a "Get for free"
  button; a menu icon shows on mobile.
- **Hero** — gradient headline, version tag, and floating cog/cylinder/
  noodle artwork animated with Framer Motion, including scroll-linked
  parallax (`useScroll` + `useTransform`).
- **LogoTicker** — horizontally scrolling row of company logos with a
  gradient mask.
- **ProductShowcase** — product screenshot with scroll-triggered motion
  and feature copy ("A more effective way to track progress").
- **Pricing** — three tiers (Free $0, Pro $9, Business $19 per month) from
  a `pricingTiers` array in the component, with a highlighted "popular"
  tier and animated badge; `tailwind-merge` handles the inverse styling.
- **Testimonials** — quote cards with avatars, revealed on scroll.
- **CallToAction** — "Sign up for free today" banner with motion artwork.
- **Footer** — logo, social icons and link columns.

## How it fits together

```mermaid
flowchart TD
    Page["src/app/page.tsx"] --> Header
    Page --> Hero["Hero<br/>Framer Motion parallax"]
    Page --> LogoTicker
    Page --> ProductShowcase
    Page --> Pricing["Pricing<br/>pricingTiers array"]
    Page --> Testimonials
    Page --> CallToAction
    Page --> Footer
    Assets["src/assets/<br/>logos, avatars, 3D shapes, SVGs"] --> Hero
    Assets --> LogoTicker
    Assets --> Testimonials
    Layout["src/app/layout.tsx<br/>fonts + metadata"] --> Page
```

## Tech stack

- Next.js 14.2 (App Router) + React 18 + TypeScript 5
- Tailwind CSS 3 with custom utilities in `src/app/globals.css`
- Framer Motion 11 for scroll/entrance animation
- `@svgr/webpack` so SVGs import as React components; `next/image` for
  raster artwork; `@/` path alias for `src/`

## Project structure

```text
src/
  app/
    layout.tsx        Root layout, fonts, metadata
    page.tsx          Section composition
    globals.css       Tailwind + shared classes (btn, card, tag, …)
  sections/           Header, Hero, LogoTicker, ProductShowcase, Pricing,
                      Testimonials, CallToAction, Footer
  assets/             Logos, avatars, product image, 3D shapes, SVG icons
  components/         (empty placeholder)
next.config.mjs       Next config (SVGR webpack rule)
tailwind.config.ts    Tailwind theme
```

## Running locally

```bash
npm install
npm run dev     # next dev, http://localhost:3000
npm run build   # production build
npm run start   # serve the production build
npm run lint    # next lint
```

No environment variables or API calls — the page is fully static.

## Design decisions / learnings

- Sections are self-contained client components where animation needs it
  (`"use client"` + Framer Motion), while header/footer stay server
  components — a clean split for a marketing page.
- Shared visual primitives (`.btn`, `.card`, `.tag`, `.section-title`) live
  in `globals.css` on top of Tailwind, keeping section JSX readable.
- Pricing is data-driven: one array drives all three tier cards, including
  the popular/inverse variant.

## Limitations (honest state of the code)

- Marketing mock-up only: nav links point to `#`, buttons ("Get for free",
  pricing CTAs) have no handlers or destinations, and there is no signup,
  auth, or app behind the page.
- Pricing, testimonials, logos and product claims are placeholder copy
  written into the components, not real plans or customers.
- The mobile menu icon in the header does not open a menu, and
  `src/components/` is an empty placeholder directory.
