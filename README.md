# CampusFind — Smart Campus Lost & Found Portal

A hackathon project built with **React + Vite + JavaScript + CSS**, connected to
**Supabase** (auth, Postgres + RLS, Storage) and **Lucide** icons.

> **Status: frontend connected to Supabase.** Auth, item reports and photo
> uploads use the real database. Claim review and the `matches` writer are
> backend-only (Edge Function / service role) per `supabase/schema.sql`.

## Quick start

```powershell
npm run dev
```

Then open http://localhost:5173

Credentials live in `.env` (gitignored — never commit it):

```
VITE_SUPABASE_URL=https://gbiffkhzmwgfbmfdluak.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
```

Only the **publishable** key is used — safe for browsers. The secret
service-role key must never appear in frontend code.

## Pages

| Route | Page |
|---|---|
| `/` | Home — hero, search, live stats, latest items, how-it-works |
| `/browse` | Browse Items — search + filters (type, category, location) |
| `/report-lost` | Report Lost Item (login required) |
| `/report-found` | Report Found Item |
| `/matches` | Smart Matches — `matches` table, heuristic fallback on live data |
| `/items/:id` | Item Details — real photos when `image_url` is set |
| `/dashboard` | My Dashboard — your real reports from Supabase |
| `/login`, `/signup` | Supabase Auth (email confirmation aware) |
| `/admin` | Admin Dashboard — gated to `reviewer`/`admin` roles |

## Database

`supabase/schema.sql` is already applied to the project. Tables:
`profiles`, `items`, `item_private` (verification clues), `claims`,
`notifications`, `matches` — all RLS-protected. See section 11 of that
file for the policy-conflict review.

### One manual step remaining

Create a **public** Storage bucket named `item-photos`:
Dashboard → Storage → New bucket → name `item-photos` → public ON.
Without it, photo uploads show a clear error (reports still submit).

## Project structure

```
src/
  components/   Navbar, Footer, ItemCard, SearchBar, ReportForm, States, RequireAuth
  context/      AuthContext (Supabase Auth; demo fallback only if env missing)
  data/         sampleData.js — UI constants only (categories, locations, colors)
  lib/          supabase.js — the one client, publishable key only
  pages/        one file per route
  services/     itemService.js (items/matches/stats queries + row mapping),
                reportService.js (my reports, photo upload, delete)
supabase/
  schema.sql    full RLS schema (already applied)
```

## How data flows

- `getItems()` → `items` table, reporter name embedded only when the
  session allows it (`profiles` is private — anon sees "Campus member").
- `addReport()` → `items` insert (+ `item-photos` upload first if a photo
  is attached). RLS forces `reporter_id = auth.uid()`.
- `getMatches()` → `matches` table first; falls back to a heuristic
  scorer over live open items until an Edge Function writes matches.
- `getStats()` → real `count` queries for the hero stats strip.

## Smart Matches (Gemini Edge Function)

`/matches` can run real AI matching via `supabase/functions/match-items`.

### One-time setup

1. Get a Gemini API key: https://aistudio.google.com/apikey
2. In the project folder (needs Supabase CLI: `npm i -g supabase` or scoop):

```
supabase link --project-ref gbiffkhzmwgfbmfdluak
supabase secrets set GEMINI_API_KEY=your-key-here
supabase functions deploy match-items
```

3. Run `supabase/matches-upgrade.sql` in the SQL Editor (adds the
   `matching_factors` column).

No Gemini key ever touches the frontend � it lives only as a Supabase
secret used by the Edge Function.

### How it works

- Requires login (function verifies the user JWT).
- Fetches open lost/found items (public fields only � no claim
  messages, emails, reporter ids or private clues are sent to Gemini).
- Pre-filters to the top ~30 plausible pairs, asks Gemini for strict
  JSON `{lost_item_id, found_item_id, match_score 0-100, explanation,
  matching_factors}`, validates every field, then upserts into
  `matches` via the service role (the only writer � RLS blocks clients).
- Scores are stored as 0-1 (`numeric(4,3)`); the UI shows 0-100.
- AI suggestions are suggestions only � claims still require the
  private claim + staff review flow. Nothing auto-approves.

### Test it

1. Report at least one lost and one found item (similar category helps).
2. Log in ? `/matches` ? **Run AI matching**.
3. Check `matches` table in the dashboard � rows appear with
   `match_score`, `match_explanation`, `matching_factors`.
