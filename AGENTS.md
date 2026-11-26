# AGENTS.md — Bench Supply web

## Scope

This repository contains the Next.js web client and the backend contract for Bench Supply. The native Android app lives in a separate repository, `electronics-shop-mobile`; it uses the same Supabase project and calls this app's `/api/checkout`. Do not add Expo, React Native, or a second backend here.

Bench Supply is an electronics parts shop: boards, sensors, tools, and components. In scope: catalogue, category filter, product pages, cart, Google sign-in, checkout, order history, order detail, and confirmation emails. Out of scope: online payments, an admin dashboard, and unrelated features.

## Stack

- Next.js 15 App Router, React 19, TypeScript strict, npm, import alias `@/*`.
- `@supabase/ssr` and `@supabase/supabase-js`; Supabase Postgres and Auth with the Google provider.
- Mailgun REST API through plain server-side `fetch`; no Mailgun SDK.
- Plain CSS in `app/globals.css`; no Tailwind, component library, or `next/font/google`.
- Integer naira only. Never use floats for money. Supabase is the source of truth for prices, totals, and product names.

## Layout

Keep the existing structure:

- `app/`: `page.tsx`, `products/[slug]`, `cart`, `checkout`, `login`, `orders`, `orders/[id]`, `privacy`, `terms`, `api/checkout`, `auth/callback`, `auth/signout`, plus `loading.tsx`, `error.tsx`, and `not-found.tsx`.
- `components/`: header, cart provider and helpers, product cards, resistor art, Google button.
- `lib/`: config, formatting, resistor helpers, Mailgun, and Supabase browser/server/middleware clients.
- `supabase/`: schema, seed, cart, and image SQL.
- `middleware.ts`, `.env.example`, `README.md`, `package.json`, `tsconfig.json`, and `next.config.mjs`.

Route paths are part of the contract. Keep them stable unless the owner asks for a change.

## Data and backend rules

- Write SQL only to files in `supabase/`. Never run SQL against a live database. The owner applies it.
- Keep the SQL idempotent and keep row level security enabled on every table.
- `schema.sql` owns products, orders, order items, RLS policies, and `place_order`.
- `cart.sql` owns `cart_items` and `cart_add` for the cart shared with mobile. A customer may read and change only their own cart rows.
- Orders and order items may only be created through `place_order`. Never insert into those tables from route code.
- The browser sends product IDs and quantities only. It never supplies authoritative prices, totals, product names, or order ownership.
- Validate delivery fields, UUIDs, quantity limits, and line count before calling `place_order`.
- Return `P0001` messages as 400 responses with a clear next step. Log other errors without secrets and return a generic 500.
- Email failures must never undo or hide a saved order.
- Validate every `next` redirect with `safeNext`. Only paths starting with `/` and not `//` are allowed.

## Cart contract

- Signed-out visitors keep a local cart in `localStorage`, with quantities clamped to 1–20 and duplicate products merged.
- Signed-in customers use `cart_items` as the authoritative cart. Merge any local guest lines on sign-in, then let the database win.
- Refresh the cart on sign-in, on tab focus/visibility changes, and when cart or checkout is opened.
- Refresh product name, price, stock, slug, and image before displaying totals. Flag or remove unavailable lines and tell the customer.
- Keep the `cart_add` cap and RLS behaviour compatible with the mobile client.

## Authentication

- Use Supabase SSR with async cookies in Server Components and route handlers, and `createBrowserClient` only in client components.
- In Next 15, await `cookies()`, `params`, and `searchParams`.
- Google sign-in goes through Supabase Auth. `/auth/callback` exchanges the code and redirects to a validated `next` path.
- `/auth/signout` is a POST route that signs out and redirects with status 303.
- Middleware protects `/checkout`, `/orders`, and `/orders/*`, redirecting signed-out visitors to `/login?next=<path>`.
- Never trust client-side auth state for protected data.

## UI and accessibility

- Preserve the resistor colour-code identity: blue body, three interactive bands, gold tolerance band, live Ω value, and deterministic resistor art for products without images.
- Keep the existing palette and typography. Do not replace them with a generic template, gradients, cream/terracotta, or neon accents.
- Keep cart and order lines as ruled rows, not identical shadowed cards.
- Use plain sentence case. Buttons say what happens. Errors say what went wrong and what to do next. Empty states offer a next action.
- Include a skip link, visible focus, labels on every input, semantic HTML, `aria-live` for status messages, keyboard access, reduced-motion support, and a working layout down to 360 px.

## Working rules

- Inspect existing files before editing. Keep unrelated work. Delete nothing unrelated.
- Commit after each major step. Never push, deploy, force-reset Git, or delete data.
- Use placeholders for credentials. Never commit secrets or a real `.env` file.
- Only `NEXT_PUBLIC_*` values may reach the browser. Never expose Mailgun or service-role keys.
- Never log API keys, access tokens, OAuth codes, or passwords.
- The app must build without real credentials. Do not query Supabase, Google, or Mailgun at module load or build time.
- Verify with `npm run typecheck` and a placeholder-credential `next build` before finishing. Run the test suite when available.
- Ask the owner only when genuinely blocked, such as by a credential you cannot create here.
- Report changes, verification results, dependencies added, manual setup required, and anything not tested against real services.
