# tricho-astr — Vandhara Agrotech

Astro 6.3.6 + Tailwind CSS v4 + Cloudflare Pages — Vandhara Agrotech website (organic fertilizer brand).

## Commands

| `npm run dev` | Dev server at `localhost:4321` |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run astro` | Pass-through to Astro CLI |

Tests & linting
- No test runner, linters, or formatting tooling set up.
- CI runs `npm run build` only (see `.github/workflows/ci.yml`).
- Accessibility CI (`.github/workflows/a11y.yml`) runs Lighthouse, axe, pa11y on PRs.

## Pages (16 total, file-based routing)

| Route | Page |
|---|---|
| `/` | Home (hero, products, sustainability stats, CTA) |
| `/products` | Product overview + comparison table |
| `/products/soil-recharge` | Soil Recharge detail (B2B/B2C toggle) |
| `/products/root-guard` | Root Guard detail (B2B/B2C toggle) |
| `/products/agni` | Agni detail (B2B/B2C toggle) |
| `/products/vaayu` | Vaayu detail (B2B/B2C toggle) |
| `/about` | About Us + manufacturing process timeline |
| `/sustainability` | Sustainability pillars + circular economy |
| `/contact` | Contact form w/ Farmer/Dealer toggle (Web3Forms) |
| `/partner` | Partner/Dealer opportunities |
| `/blog` | Learning Center (blog listing) |
| `/blog/[slug]` | Dynamic blog posts (5 articles, Content Layer API) |
| `/testimonials` | Placeholder farmer testimonials |
| `/legal/privacy` | Privacy Policy |
| `/legal/terms` | Terms & Conditions |
| `/legal/refund` | Shipping & Refund Policy |

## Key components

- `Navigation.astro` — responsive nav with mobile hamburger (Alpine.js), "Products" mega menu on desktop, accordion on mobile
- `Footer.astro` — 4-column footer with social icons (WhatsApp/YouTube/Facebook/Instagram/LinkedIn), legal links
- `FloatingCTA.astro` — sticky "Get a Quote" button (bottom-right)
- `WhatsAppBubble.astro` — floating WhatsApp chat button (bottom-left), links to `wa.me/916359299124`
- `B2BToggle.astro` — Farmer/Dealer tab switcher (Alpine.js)
- `BrochureButton.astro` — download link for `public/brochures/vandhara-catalog.pdf`
- `Layout.astro` — shared head, nav, footer, floating CTA, WhatsApp bubble

## Product data

Product data lives in `src/data/products.json` — a Content Layer `file()` loader collection (Zod schema in `src/content.config.ts`). `src/data/products.ts` is a thin `getProducts()` accessor that maps entries to `{ ...data, slug: id }` and pins display order. A single dynamic `[slug].astro` renders all 4 products. Add a `youtubeUrl` field to a product and add images to `public/images/products/` to activate video and image sections.

## Tailwind v4 theme (`global.css`)

`@theme` custom colors: `brand-green` (#166534), `brand-green-light` (#22C55E), `brand-gold` (#92400e), `brand-gold-light` (#FDE68A), `neutral-warm` (#FAFAF5). Custom `xs` breakpoint at 480px. `x-cloak` and `line-clamp-2` utilities defined globally.

## Content & contact form

- B2B/B2C content toggle on every product page (Alpine.js `x-data`)
- "Get a Quote" form posts to **Web3Forms** API — set `access_key` in `src/pages/contact.astro`
- Form emails sent to `vandharaagrotech@gmail.com`
- Farmer fields: name, phone, email, product, crop, land area, current fertilizer
- Dealer fields: name, phone, email, product, shop name, GST, village, mandal, district, state, pincode

## Cloudflare deployment

- **Output**: `output: 'static'` in `astro.config.mjs` — all 19 pages pre-rendered to `dist/`
- **Target**: Worker `vandhara-agro` (static assets only, no server code) — config in `wrangler.jsonc`
- **Domains**: `vandharaagrotech.com` and `www.vandharaagrotech.com` are declared as `custom_domain` routes in `wrangler.jsonc`; dropping them from that file unbinds them on the next deploy. A zone redirect rule sends apex → `www` (301). Canonical host is `www`.
- **Deploy workflow**: `.github/workflows/deploy.yml` runs `npx --yes wrangler@4 deploy` on pushes to `master`
- **Required repo secrets**: `CLOUDFLARE_API_TOKEN` (must have Workers Scripts:Edit), `CLOUDFLARE_ACCOUNT_ID`
- **Manual deploy**: `npm run build && npx wrangler deploy`
- **Note**: `vite` is pinned to `^7.3.6` in `package.json` to avoid Vite 8/Rolldown incompatibility with `@tailwindcss/vite`

## Notable details

- **Node >=22.12.0** required.
- **`dist/`** (build output) and **`.astro/`** (generated types) are gitignored.
- `.astro/types.d.ts` auto-generated — re-run `astro build` / `astro dev` if type errors appear.
- **CI**: `.github/workflows/ci.yml` runs build on PRs and pushes to master. `.github/workflows/a11y.yml` runs accessibility checks (Lighthouse, axe, pa11y) on PRs.
- **Brochure PDF**: `public/brochures/vandhara-catalog.pdf` — manually download from Google Drive (`README.md` in that folder has the link).
- **Social links**: `Footer.astro` ships only the live WhatsApp link; YouTube/Facebook/Instagram/LinkedIn are omitted until real URLs exist (add them to the `socialLinks` array).
- **SEO**: JSON-LD structured data on product + about + partner pages. `@astrojs/sitemap` generates `sitemap-index.xml`.
- **Images**: when real raster photos are added, import them into `src/` and render with `astro:assets` (`<Image>`) instead of raw `<img>` from `public/` for automatic optimization/responsive sizing — all current images are SVG placeholders.
- **GEO targets**: South Indian states (Karnataka, Tamil Nadu, Andhra, Telangana, Kerala) mentioned in contact sidebar and partner page.
- VS Code debugging: "Development server" launch config runs `./node_modules/.bin/astro dev`.
