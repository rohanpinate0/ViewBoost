# ViewBoost

Mobile-first creator video discovery directory. It is not a view-exchange or engagement-reward service.

## Deploy to Vercel
Import this GitHub repository into Vercel. Root directory: `.`. Framework preset: Other. Build command: leave blank. Output directory: `.`.

## Connect Supabase
1. Open `app.js`.
2. Replace `PASTE_YOUR_SUPABASE_PROJECT_URL` with your Supabase Project URL.
3. Replace `PASTE_YOUR_SUPABASE_PUBLISHABLE_KEY` with your `sb_publishable_...` key.
4. Commit changes to GitHub; Vercel will redeploy.
Never place a service-role/secret key in browser code.

## Database
Run the SQL setup already executed in your Supabase SQL Editor. It creates profiles, campaigns, wallet ledger, withdrawal requests, Viewer ID trigger and RLS policies.

## Important
This starter currently supports email/password authentication, Viewer ID, video submission and approved video discovery. Wallet and withdrawal tables are not wired to the frontend. Do not credit balances from browser code. Before handling money, build secure server-side balance calculations, atomic withdrawal reservations, verified payment webhooks, admin MFA, audit logs, fraud controls and legal/compliance review.

Do not incentivize or automate YouTube views, likes, subscriptions, comments or watch time. Do not promise trending or guaranteed metrics.
