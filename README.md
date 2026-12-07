# SmrtMart frontend

The Next.js storefront and admin pages for SmrtMart, an online electronics shop with prices in SEK including Swedish VAT. It talks to the SmrtMart REST API for products, cart and checkout, and handles sign-in with Better Auth.

The live site is [www.smrtmart.com](https://www.smrtmart.com).

## Related repositories

SmrtMart is split across several repositories:

| Repository | Part |
|---|---|
| [smartmart-next-frontend](https://github.com/bluehawana/smartmart-next-frontend) | This repo: Next.js storefront and admin pages |
| [smrtmart-next-cloudflare](https://github.com/bluehawana/smrtmart-next-cloudflare) | Cloudflare Workers API (Hono, D1) and auth service; includes this repo as a submodule |
| [smrtmart-backend-go-racknerd](https://github.com/bluehawana/smrtmart-backend-go-racknerd) | Earlier REST API in Go (Gin) and PostgreSQL, run on a VPS |
| [SmtMart-Next-Go-Mysql-Strip](https://github.com/bluehawana/SmtMart-Next-Go-Mysql-Strip) | First scaffold of the project (Next.js and Go) |

## Features

- Home page, product listing, product detail, search with autocomplete, product comparison and recently viewed products
- Cart kept in the browser (Zustand with persistence) and synced with the API
- Checkout through Stripe Checkout, with success and cancel pages
- Prices shown with Swedish VAT (25%) broken out (`src/lib/vat.ts`)
- Sign-in with Better Auth: email and password, magic link by email (Mailjet), Google and GitHub
- Account and profile pages
- Admin pages for products (create, edit), orders and users
- About, contact, support, privacy and terms pages

## Tech stack

Next.js 15 (App Router), React 18, TypeScript, Tailwind CSS, Zustand, Better Auth, Stripe.js, Mailjet, Playwright. Deployable to Cloudflare Pages (`@cloudflare/next-on-pages`) or Vercel.

## Running locally

```bash
npm install
cp .env.example .env.local    # then fill in the values
npm run dev                   # http://localhost:3000
```

Environment variables read by the code (names only):

- `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_IMAGE_BASE_URL`, `NEXT_PUBLIC_APP_URL`
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- `DATABASE_URL` (PostgreSQL, used by Better Auth)
- `BETTER_AUTH_SECRET`
- `MAILJET_API_KEY`, `MAILJET_SECRET_KEY`
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`

If `NEXT_PUBLIC_API_URL` is not set, the app falls back to the production API (`src/lib/config.ts`).

## Scripts

| Command | What it does |
|---|---|
| `npm run build` | Production build |
| `npm run cf:deploy` | Build with `@cloudflare/next-on-pages` and deploy to Cloudflare Pages |
| `npm run test:e2e` | Playwright end-to-end tests in `e2e/` (starts the dev server) |
| `npm run test:e2e:prod` | Run the same tests against production |

## Status

Personal project. The repository also contains working notes from development (the many `*.md` files at the root) and a few diagnostic API routes (`src/app/api/test-*`, `check-env`). Vitest is set up in `package.json`, but there are no unit tests in the repository yet.
