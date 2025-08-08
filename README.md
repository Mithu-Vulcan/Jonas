# Mock E‑commerce (Portfolio) — Roadmap & Implementation Plan

> A focused, **portfolio-grade** mock e‑commerce site built with **Next.js + Tailwind**. Fully functional with authentication, carts, admin CRUD, and **Stripe test-mode payments**. No paid subscriptions required — all components can be implemented using free tiers and local/demo services.

---

## Project summary

Build a realistic, deployable mock e‑commerce site to showcase: product listings, search/filters, user auth (roles), shopping cart, checkout (Stripe in test mode), order management, and an admin panel for CRUD operations. This README is a high-level roadmap with estimated durations so you can track progress in GitHub.

---

## Goals & constraints

- **Portfolio ready**: clean UI, mobile responsive, and clear README/demo.
- **Mock payments only**: Stripe in **test mode** — clearly labelled as **TEST MODE** on the UI.
- **Free stack**: use free tiers (Vercel, PlanetScale/Neon/MongoDB Atlas, Cloudinary free tier, Stripe test mode) — no paid services required.
- **Keep it secure**: do not commit secrets. Provide `.env.example`.
- **Reproducible**: include seed script to populate demo products and an admin user.

---

## Recommended tech stack

- **Frontend / Fullstack framework**: Next.js (App or Pages router)
- **Styling**: Tailwind CSS (+ shadcn/ui or Headless UI optional)
- **Authentication**: NextAuth.js (with Prisma adapter) or custom credential flow
- **ORM / DB layer**: Prisma (works well with PlanetScale / Neon / Postgres)
- **Database**: PlanetScale (MySQL) or Neon (Postgres) — free tiers
- **Image hosting**: Cloudinary (free) or store demo images in `/public/`
- **Payments**: Stripe (test mode)
- **Hosting / Deployment**: Vercel (free)
- **Testing**: Jest + React Testing Library, (optional) Playwright/Cypress for E2E
- **CI**: GitHub Actions (lint, test, build)

> **Why Prisma?** Developer ergonomics, NextAuth adapter, migrations, and fast local workflow.

---

## Suggested repo layout

```
/ (repo root)
├─ README.md
├─ .env.example
├─ package.json
├─ prisma/
│  ├─ schema.prisma
│  └─ seed.ts
├─ public/ (demo product images)
├─ src/
│  ├─ app/ or pages/        # Next.js routes
│  ├─ components/
│  ├─ lib/                  # prisma client, auth helpers, stripe helpers
│  ├─ styles/               # tailwind config
│  ├─ admin/                # protected admin pages
│  └─ scripts/              # migration & helper scripts
├─ tests/
└─ .github/
   └─ workflows/            # CI
```

---

## Milestones & estimated durations

> **Estimates** assume a single developer working at a steady pace. These are high-level — adjust to your availability.

- **Milestone 1 — Project setup & scaffolding** — *4–8 hours*

  - Initialize Next.js + Tailwind, git repo, ESLint/Prettier, Husky (optional).
  - Add README, `.env.example`, basic folder structure, initial commit.

- **Milestone 2 — DB modelling & Prisma setup** — *8–16 hours (1–2 days)*

  - Design schema: `User`, `Product`, `Category`, `CartItem`, `Order`, `OrderItem`, `ProductImage`.
  - Setup Prisma, connect to free DB (PlanetScale/Neon), run migrations, create `seed` script to populate demo data.

- **Milestone 3 — Authentication & roles** — *4–8 hours*

  - Integrate NextAuth.js with Prisma adapter.
  - Create admin role flag and protect `/admin` routes via middleware.

- **Milestone 4 — Admin CRUD (products)** — *12–20 hours (2–3 days)*

  - Admin pages for Create / Read / Update / Delete products.
  - Image upload flow (Cloudinary or local), validations, and simple WYSIWYG/description field.

- **Milestone 5 — Product listing & product page** — *8–12 hours*

  - Public product listing, pagination or infinite scroll, filters (category, price), and product detail page.

- **Milestone 6 — Shopping cart & client state** — *6–12 hours*

  - Client-side cart stored in `localStorage` for guests and synced to DB for logged-in users.
  - Cart UI: add/remove/update quantities, price calculations.

- **Milestone 7 — Checkout & Stripe (test-mode)** — *12–20 hours*

  - Implement Stripe Checkout or Payment Intents in **test mode**.
  - Create order records upon simulated payment success; mark clearly as `payment_status: 'test'` in DB.
  - Implement stripe webhook handling (can be tested via Stripe CLI/local tunnels).

- **Milestone 8 — Orders & admin order management** — *6–8 hours*

  - Admin views to list orders, update status (Processing → Shipped → Delivered), and note internal comments.

- **Milestone 9 — Polishing UI/UX & responsiveness** — *12–24 hours*

  - Improve visuals, add mobile-first design, accessible components, product images, and micro-interactions.

- **Milestone 10 — Testing & CI** — *8–16 hours*

  - Add unit tests for critical utils, basic integration tests, and a GitHub Actions workflow for lint/test/build.

- **Milestone 11 — Deployment & env config** — *3–6 hours*

  - Deploy to Vercel, set env vars, connect DB, configure PlanetScale production branch or Neon connection, and test preview deployments.

- **Milestone 12 — Documentation & final README** — *3–6 hours*

  - Finalize README, add demo GIFs/screenshots, and seeding instructions. Prepare a short video demo (optional).

**Total estimated engineering time:** **\~86–156 hours** (\~2–4 weeks of focused work). If you work part-time (couple hours/day), plan accordingly (3–8 weeks).

---

## Acceptance criteria (per major milestone)

- **Setup:** repo builds and runs locally with `npm run dev` and no secret keys committed.
- **DB & seeds:** DB schema created, `prisma db push` / migration runs, `yarn seed` inserts sample data.
- **Auth:** Users can sign up / sign in; admin-only pages are blocked for non-admins.
- **Admin CRUD:** Products can be created/edited/deleted and persist in DB; images display correctly.
- **Cart + Checkout:** User can add items to cart, complete checkout in Stripe test-mode, and order record is created.
- **Deployment:** A public preview/deployment URL on Vercel that demonstrates core flows.

---

## Project management & tracking (how to use in GitHub)

- Create **Milestones** matching the major milestones above.
- Create Issues for each meaningful task. Example issue titles:
  - `setup: init next + tailwind and linting`
  - `db: prisma schema for product & order`
  - `feature: product CRUD (admin)`
  - `feature: stripe checkout (test mode)`
- Use labels: `setup`, `backend`, `frontend`, `infra`, `bug`, `enhancement`, `docs`.
- Branch naming: `feature/<short-desc>`, `fix/<short-desc>`, `chore/<short-desc>`.
- PR checklist (suggested):
  -

---

## .env.example (copy & adapt)

```
# Next.js / App URLs
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=changeme_secure_random_string

# Prisma / DB (example)
DATABASE_URL=mysql://<user>:<password>@<host>:<port>/<db>

# Stripe (test keys)
STRIPE_SECRET_KEY=sk_test_XXXXXXXXXXXXXXXX
STRIPE_PUBLISHABLE_KEY=pk_test_XXXXXXXXXXXXXXXX
STRIPE_WEBHOOK_SECRET=whsec_XXXXXXXXXXXXXXXX

# Cloudinary (optional)
CLOUDINARY_URL=cloudinary://<api_key>:<api_secret>@<cloud_name>

# Other
NEXT_PUBLIC_APP_NAME=Mock E‑commerce
```

> **Do not commit** your real keys — use environment variables in Vercel / GitHub for deployment.

---

## Helpful scripts (recommended entries in `package.json`)

- `dev` — run development server
- `build` — production build
- `start` — start production server
- `prisma:migrate` / `prisma:push` — run prisma migrations
- `seed` — run seed script to populate demo data
- `lint` — run ESLint
- `format` — run Prettier
- `test` — run tests

---

## Quick tips & gotchas

- **Stripe webhooks** require an HTTPS endpoint. Use `stripe-cli` or Vercel preview for local testing.
- **PlanetScale**: use a development branch to run migrations locally, then deploy to production branch. PlanetScale uses non-blocking schema changes — follow their docs for Prisma + PlanetScale patterns.
- **Image handling**: Next/Image requires `remotePatterns` in `next.config.js` if you use Cloudinary.
- **Auth sessions**: set secure cookie config for production and `NEXTAUTH_URL` correctly for preview deployments.
- **Seeding**: include a seeded `admin` user with a deterministic password you change locally (or create via `seed` then change before pushing to public demo).

---

## Demo checklist (final deliverables to mark done)

-

---

## Stretch goals (post‑MVP)

- Search suggestions & advanced filters (Elasticsearch or Algolia free tier trial)
- Reviews & ratings
- Coupons / discount codes
- Analytics (simple Google Analytics or Plausible)
- Multi-currency & internationalization
- PWA & offline cart sync

---

## Final notes

This roadmap is intentionally high-level so you can convert each bullet into an Issue and track progress. If you want, I can:

- generate a ready-to-copy `.env.example` file,
- produce a seed script template for Prisma,
- create GitHub Issues from these milestones, or
- convert this into a progress board (Kanban) file for GitHub Projects.

Pick one and I’ll generate it next.

