# Bible Reading Plans

## Project overview
A collection of self-contained HTML reading plans. Each plan is a single HTML file —
no build step, no dependencies beyond a CDN-loaded Supabase client and Google Fonts.

Serve locally for testing:
```bash
python3 -m http.server 8000
# then open http://localhost:8000/<plan-file>.html
# or from phone on same wifi: http://<your-local-ip>:8000/<plan-file>.html
```

## Current plans
- `acts-pauls-letters.html` — Acts + Paul's letters in chronological order, one chapter/day, starts June 1 2026

## Architecture
Each plan file is fully self-contained and includes:
- **Supabase** for cloud-synced progress (survives device switches, browser eviction)
- **Bible app deep links** — YouVersion, Olive Tree, Blue Letter Bible (user picks in UI)
- **Email-based identity** — no passwords; user enters email once per device, stored in
  localStorage and reflected in the URL (`?u=email`) so Home Screen shortcuts auto-load

### Supabase
- Project URL: `https://lelzupgipgyiaxommudy.supabase.co`
- Publishable (client) key: `sb_publishable_a6iOR_nVp-HVExh_VSnIfw_tu8QBTtE`
- Table: `reading_progress` with columns `user_key` (text, lowercased email),
  `plan` (text), `data` (jsonb), `updated_at` (timestamptz)
- Primary key is `(user_key, plan)` — one row per email+plan combination
- RLS is permissive (open read/write) — acceptable for low-stakes devotional data

### Per-plan constants (top of each file's `<script>`)
```js
const PLAN_ID     = 'acts-pauls-letters'; // must be unique per file; matches filename
const YV_VERSION  = 59;      // YouVersion translation: 59=ESV 111=NIV 1=KJV 116=NLT
const BLB_VERSION = 'esv';   // Blue Letter Bible translation code
const START_UTC   = Date.UTC(2026, 5, 1); // plan start date (month is 0-indexed)
```

When creating a new plan, change all four. `PLAN_ID` should match the filename
(without `.html`).

## Adding a new plan
1. Copy an existing plan file and rename it (e.g. `sermon-on-the-mount.html`)
2. Update the four constants at the top of the script
3. Replace the `phases` array with the new plan's readings
4. Update the `<title>`, `<h1>`, subtitle, and intro text
5. Update the `bookCodes` map if the new plan uses books not already listed
6. No Supabase or RLS changes needed — the `plan` column handles isolation automatically

## Bible app link config
Book codes are mapped in `bookCodes` object:
- `usfm` — YouVersion (bible.com) uses USFM codes (e.g. `ACT`, `1CO`, `PHP`)
- `blb`  — Blue Letter Bible uses lowercase codes (e.g. `act`, `1co`, `phl`)
- Olive Tree uses the full book name lowercased with spaces encoded as `%20`

Default translation is ESV. To change: update `YV_VERSION` (numeric) and
`BLB_VERSION` (string) at the top of the script.

## Key behaviors
- **Pace tracking** — shows days ahead/behind based on today's date vs START_UTC;
  no false "ahead" before the plan starts (expected baseline is clamped to 0)
- **Save debounce** — checkbox changes debounce 600ms before writing to Supabase;
  a save indicator ("✓ Saved" / "⚠ Couldn't save") appears next to the email
- **Cache-first** — on load, Supabase is the authoritative source; no local state cache
- **Email change** — "change" link clears email from localStorage and URL,
  resets in-memory state, and shows the entry prompt again

## Hosting (TBD)
Hosting solution not yet decided. The files are static HTML and work on any static host
(Codeberg Pages, Neocities, Cloudflare Pages, self-hosted nginx/Caddy, etc).
Supabase doesn't care where the page is served from.

For a public URL accessible from phone anywhere (not just local wifi), the host needs
to be internet-reachable. HTTPS is recommended (required for some PWA features).

Self-hosted git: bare repo or Forgejo/Gitea for private repos.
