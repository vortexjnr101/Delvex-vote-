# DELVEX VOTE — Fresh Project

Premium mobile-first Nigerian voting contest website. React + Vite + Supabase.

## Important before launch
This is a deployment-ready starter, not a verified live service. Deploy and test both Edge Functions, payment confirmation, admin login, winner lockout, privacy, and backups before accepting real users.

## 1. Install
```bash
npm install
cp .env.example .env
```
Fill `.env` with your Supabase project URL, publishable/anon key and WhatsApp number.
```bash
npm run dev
```

## 2. Database
Run `supabase/schema.sql` in Supabase SQL Editor. The schema deliberately removes direct public write access. Use the Edge Functions for public registration and vote requests.

## 3. Edge Functions
Deploy:
```bash
supabase functions deploy public-api --no-verify-jwt
supabase functions deploy admin-api --no-verify-jwt
```
Set secrets:
```bash
supabase secrets set DELVEX_ADMIN_PIN="REPLACE_WITH_A_LONG_UNIQUE_PIN"
supabase secrets set DELVEX_ADMIN_JWT_SECRET="REPLACE_WITH_RANDOM_SECRET_AT_LEAST_32_CHARACTERS"
```
Supabase provides `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` to deployed Edge Functions. Never put the service role key in frontend `.env`.

## 4. Integration status
The Join and Vote forms call `public-api` actions `register` and `vote_request`. Admin operations call `admin-api`. Both functions are deployed with gateway JWT verification disabled because they perform their own request authentication/validation; keep the service-role key only in Supabase Edge Function secrets. Before production, test end-to-end and add rate limiting / abuse controls. Do not launch with real payments until concurrency and security testing is complete.

## 5. Admin
Logo tap shortcut opens the admin login panel. The admin PIN is checked by `admin-api`; no PIN or service key belongs in frontend code. Change the default PIN before deployment.

## Business rules
- Entry fee: ₦200.
- Vote fee: ₦100 each.
- OPay: Abraham Peace, 9038783945.
- WhatsApp support: 09038783945.
- First contestant to 100 confirmed votes wins.
- Prize pool starts at ₦5,000 and can be changed by admin.
- Contestant email and WhatsApp are not exposed in the public leaderboard view.
