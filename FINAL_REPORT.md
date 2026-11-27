# Final Report

## Built

- Web repo `electronics-shop`: Next.js 15 App Router shop with catalogue, category filter, product pages, cart, Google sign-in, checkout, orders, order detail, auth callback/signout, and `/api/checkout`.
- Mobile repo `electronics-shop-mobile`: Expo/React Native Android client using the same Supabase project, Google accounts, products, cart, and orders.
- Shared `cart_items` table and `cart_add` RPC with RLS. Signed-in carts are database-backed; guest carts merge on sign-in.
- Orders and order items are created only through `place_order`. Mailgun confirmation email runs only in the web checkout route.
- Repository-specific `AGENTS.md` files and READMEs replaced/updated; both READMEs now link the two repositories.

## Changes from the original brief

- The single repository was split into two Git repositories. Canonical SQL stays in the web repo; the mobile app calls the deployed web API.
- Added `supabase/cart.sql` and `supabase/set_images.sql` alongside `schema.sql` and `seed.sql`.
- Added `/privacy`, `/terms`, product-photo tooling, and automated tests.
- Mobile npm package renamed to `electronics-shop-mobile`.
- No new runtime dependencies were added during the split.

## Manual setup still required

- Supabase: apply `schema.sql`, `seed.sql`, and `cart.sql`; optionally apply `set_images.sql`.
- Google Cloud Console and Supabase Auth: configure OAuth client, consent screen, provider, Site URL, and all web/mobile redirect URLs.
- Mailgun: configure domain, API key, API base, and approved recipients.
- Vercel: add every web environment variable and deploy.
- EAS/local Android build: configure `EXPO_PUBLIC_*` values, build the APK, and install it on a physical device.

## Not finished

- Live Supabase, Google, Mailgun, APK, physical-device, and second-account checks were not performed in this environment. They remain manual tests.

## Testing

- Web: `npm run typecheck`, `npm test` (30 tests), and placeholder-credential `next build` passed.
- Mobile: `npx tsc --noEmit` and `npm run lint` passed.
- No real external-service calls were made during verification.
