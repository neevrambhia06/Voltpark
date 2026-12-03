# VOLTpark

Book a parking slot or an EV charger, pay, and get a scannable pass — with separate portals for drivers, lot owners and admins.

**Live:** [voltpark-kappa.vercel.app](https://voltpark-kappa.vercel.app)

<!-- Add a screenshot or short GIF here: ![VOLTpark](docs/screenshot.png) -->

## What it does

- **Find a spot** — map search over nearby lots (Geoapify), with per-location details and pricing
- **Pick a slot** — visual slot layout per lot, vehicle type, date/time picker, EV charging options
- **Pay** — Razorpay checkout; orders created and signatures verified server-side
- **Show up** — booking pass rendered as a barcode
- **Cancel** — owner- and user-initiated cancellation, refunds handled by a Supabase Edge Function
- **Run a lot** — owner dashboard with bookings and analytics; admin portal for properties, bookings and owners

## Architecture

```
React (Vite) ──► Supabase  (Postgres + Auth + Storage, row-level security)
     │
     └──► /api  (Express on Vercel serverless)
              ├─ POST /api/create-order    Razorpay order
              └─ POST /api/verify-payment  HMAC signature check

Supabase Edge Function: process-refund
```

Core tables: `users`, `locations`, `bookings`, `payments` — see `supabase/supabase_schema.sql` and `supabase/migrations/`.

## Stack

`React` `Vite` `Tailwind CSS` · `Supabase` · `Express` `Razorpay` · `Geoapify` · `Vercel`

## Run locally

```bash
git clone https://github.com/neevrambhia06/Voltpark.git
cd Voltpark
npm install
cp .env.example .env   # fill in the values below
npm run dev
```

Database: run `supabase/supabase_schema.sql`, then the files in `supabase/migrations/`, in the Supabase SQL editor.

| Variable | Used by |
|:--|:--|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | client |
| `VITE_GEOAPIFY_KEY` | map search |
| `RAZORPAY_KEY_ID`, `RAZORPAY_SECRET` | `/api` |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | `process-refund` edge function |

## Project layout

```
api/                  serverless payment API (Vercel)
server/               same API as a standalone Express server
src/pages/            Home, Locations, Dashboards, Portals, Auth
src/components/       map, slot grid, barcode, analytics
src/utils/            pricing, geocoding, uploads
supabase/             schema, migrations, edge functions
```
