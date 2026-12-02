# 13 — Deploy & Next Steps (Operational Guide)

This is the **run-it / ship-it** doc. It tells you how to run SurfCast locally, how to
hand-test the two endpoints that matter (`/api/forecast` and the alert cron), how to
deploy to Vercel step by step, and what to do next — as a checklist you can execute
top to bottom.

Sibling docs you'll want open while doing this:

- [04-architecture.md](04-architecture.md) — how the data flow and routes fit together
- [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) — the SMS/cron design and payloads
- [09-supabase.md](09-supabase.md) — the alert store, the gated RPCs, and the `CRON_SECRET` hash
- [06-design-system.md](06-design-system.md) / [07-surf-scoring.md](07-surf-scoring.md) — for the tuning/theme roadmap items

> Throughout this doc, secrets are referred to **by env-var name only** (e.g. `CRON_SECRET`).
> The real values live solely in `~/Development/surfcast/.env.local` (gitignored, `chmod 600`).
> Never paste a real value into a command you'll share, a commit, or a transcript.

---

## 1. Repo & prerequisites

| Thing | Value |
|---|---|
| Deployable repo | `/Users/connorrydel/Development/surfcast` |
| Memories (never deployed) | `/Users/connorrydel/Development/surfcast-MEMORIES` |
| Runtime | Node **v22**, npm **11** |
| Framework | Next.js **16.2.9** (App Router, `src/`, Turbopack default), React **19.2.4**, Tailwind **v4** |
| Hosting target | **Vercel** (the app is a **PWA**, add-to-home-screen — not a native iOS app) |
| Alert plumbing | Twilio (SMS) + Vercel Cron + Supabase (`surfcast` schema) |

The only `package.json` scripts are the stock Next.js ones:

```json
{
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "eslint"
}
```

There is **no port baked into `dev`** — pin it at call time with `PORT=…` (below).

---

## 2. Run it locally

```bash
# from the repo
cd ~/Development/surfcast
npm install                     # first time only

# dev server on a non-default port (3100) so it never collides with other projects
PORT=3100 npm run dev
# → open http://localhost:3100
```

Production-mode smoke test (what Vercel actually runs):

```bash
npm run build                   # must be green before you deploy
PORT=3100 npm run start         # serves the built output
```

What "working" looks like in the browser:

- The **wavy tide SVG** hero renders and scrolls horizontally across the ~15-day window.
- The **week date strip** pages left/right and arrow keys move the selected day.
- Selecting a day updates the **DayDetail** breakdown (surf score, peak wave, "Highest at",
  water temp, UV, air hi/lo, wind, tide times) and the **HourlySurf** row.
- The **theme** auto-picks Sun-Faded (06:00–19:00 local) vs Golden Hour, and the manual
  toggle flips it live.
- Search any town → it persists in `localStorage` and survives reload.

> **Env for local dev:** copy `.env.example` → `.env.local` and fill in the vars you have.
> The app is designed to run **fully without** Twilio/Supabase configured (texts simply
> return `{sent:false, reason}` instead of throwing), so you can develop the UI before any
> secret is set. You only need Twilio/Supabase set to test the alert chain end-to-end.

---

## 3. Hand-test the two endpoints that matter

### 3a. `/api/forecast` — the unified data bundle

With the dev (or start) server up on 3100:

```bash
# default location (Stone Harbor)
curl -s "http://localhost:3100/api/forecast" | head -c 600 ; echo

# a specific spot — pass through whatever query the route accepts
# (lat/lon + station are resolved server-side; see 04-architecture.md for the contract)
curl -s "http://localhost:3100/api/forecast?lat=39.0537&lon=-74.7574&stationId=8535581" | head -c 600 ; echo
```

Sanity checks (these match the live-validated baseline from 2026-06-11):

- The bundle covers **~15 days** (`PAST_DAYS=7` + `FORECAST_DAYS=7`).
- For Stone Harbor it returned **360 hourly tide points** and **57 tide extremes**.
- `seaSurfaceTemp` is in **°F** (the route converts Open-Meteo's Celsius — `F = C*9/5+32`).
- `todayKey`, `nowLocalISO`, `rangeStart`, `rangeEnd` are present; `days[]` carries
  `tideExtremes`, `tideSamples`, `surf`, `uvMax`, `airTempMax/Min`, `isPast`, etc.

If this endpoint is healthy, the whole upstream chain (NOAA tides + Open-Meteo marine/weather
+ nearest-station lookup) is healthy. Upstream responses are cached server-side for **30 min**
(`UPSTREAM_REVALIDATE=1800`), so a second call is fast.

### 3b. The surf-alert cron — `/api/cron/surf-alert`

Auth model (from [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md)):

- If `CRON_SECRET` is **unset** → the endpoint is open (dev convenience).
- If set → it accepts either `Authorization: Bearer <CRON_SECRET>` (this is what **Vercel Cron
  sends automatically**) **or** `?key=<CRON_SECRET>` (for manual testing in a browser/curl).

```bash
# manual test via the query-string key (don't echo the real secret; reference it from env)
curl -s "http://localhost:3100/api/cron/surf-alert?key=$CRON_SECRET" ; echo

# or simulate exactly what Vercel sends:
curl -s -H "Authorization: Bearer $CRON_SECRET" \
  "http://localhost:3100/api/cron/surf-alert" ; echo
```

A healthy run (Supabase configured) returns JSON like the end-to-end test that proved the
full chain without sending a text:

```json
{
  "mode": "subscriptions",
  "subscribers": 1,
  "sent": 0,
  "results": [
    { "phone": "...3686", "checked": "2026-06-12", "score": 36,
      "sent": false, "reason": "below-threshold" }
  ]
}
```

Reading it:

- `mode:"subscriptions"` → it read enabled subscribers from Supabase via the **gated read RPC**
  (passing `CRON_SECRET`). If Supabase/subs are absent it falls back to `mode:"env"` (single
  `ALERT_TO_NUMBER`).
- It checks **tomorrow** (`addDays(todayKey, 1)`), texts only when `score >= min_score` **and**
  `last_alerted_date != tomorrow`, then calls `mark_alerted` to dedupe.
- It **never throws to the client** — failures come back as `reason` strings.

To actually trigger a send during testing, you need a day whose tomorrow scores at/above the
subscriber's threshold (Connor's seed is `min_score 62`), valid Twilio creds, and that
day not already marked alerted.

---

## 4. Deploy to Vercel — step by step

> Do these in order. Boxes are a literal checklist.

### 4a. Get the repo onto a remote / into Vercel

- [ ] **Confirm `.env.local` is gitignored** (it is — never commit it). `.env.example` is the
      only env file that ships.
- [ ] The folder is currently a **plain directory** (no git remote yet). Pick one path:
  - **Option A — Git + GitHub (recommended, gives you push-to-deploy):**
    ```bash
    cd ~/Development/surfcast
    git init                       # if not already a repo
    git add -A
    git commit -m "Initial SurfCast"
    gh repo create surfcast --private --source . --push
    ```
    Then in Vercel: **Add New → Project → Import** the `surfcast` repo.
  - **Option B — Vercel CLI direct (no GitHub):**
    ```bash
    cd ~/Development/surfcast
    npx vercel            # first run: links/creates the project (preview deploy)
    npx vercel --prod     # promote to production
    ```
- [ ] Framework preset should auto-detect **Next.js**. Build command `next build`, output is
      handled by the Vercel Next adapter — no overrides needed.

### 4b. Set **every** env var in Vercel

Project → **Settings → Environment Variables**. Add each var from `.env.example`, with the
real values from your local `.env.local`. Set them for **Production** (and Preview if you want
previews to work end-to-end).

- [ ] `TWILIO_ACCOUNT_SID`
- [ ] `TWILIO_AUTH_TOKEN`
- [ ] `TWILIO_FROM_NUMBER`  *(E.164, e.g. `+1856…`)*
- [ ] `ALERT_TO_NUMBER`  *(Connor's cell, E.164)*
- [ ] `ALERT_LOCATION_NAME` *(default `Stone Harbor, NJ`)*
- [ ] `ALERT_LAT` *(`39.0537`)*
- [ ] `ALERT_LON` *(`-74.7574`)*
- [ ] `ALERT_STATION_ID` *(`8535581`)*
- [ ] `ALERT_TIMEZONE` *(`America/New_York`)*
- [ ] `ALERT_MIN_SCORE` *(`62`)*
- [ ] `CRON_SECRET`  *(the 64-hex value; **its SHA-256 is stored in Supabase** — see below)*
- [ ] `SUPABASE_URL` *(`https://vigbcnztxhgwduxexkwb.supabase.co`)*
- [ ] `SUPABASE_PUBLISHABLE_KEY` *(`sb_publishable_…`)*

> **Critical invariants:**
> - `SUPABASE_*` are **server-only** — do **NOT** prefix with `NEXT_PUBLIC_`. The browser must
>   never talk to Supabase directly.
> - `CRON_SECRET` in Vercel **must equal** the value whose SHA-256 is stored in
>   `surfcast.app_config.cron_secret_sha256` (see [09-supabase.md](09-supabase.md)). If you ever
>   rotate the secret, update that Supabase row in the same change or the gated RPCs will reject
>   the cron.

### 4c. Deploy & verify the build

- [ ] Trigger the production deploy (push to the default branch, or `npx vercel --prod`).
- [ ] Watch the build log — `next build` must succeed (it's green locally; the only historical
      gotcha was a barrel import, already fixed).
- [ ] Open the production URL; repeat the **browser "working" checks** from §2.
- [ ] Hit production `/api/forecast` once and confirm ~15 days come back.

### 4d. Verify the cron registers

- [ ] In Vercel → Project → **Settings → Cron Jobs**, confirm one job is listed:
      path `/api/cron/surf-alert`, schedule `0 22 * * *`. This comes from `vercel.json`:
      ```json
      {
        "$schema": "https://openapi.vercel.sh/vercel.json",
        "crons": [
          { "path": "/api/cron/surf-alert", "schedule": "0 22 * * *" }
        ]
      }
      ```
- [ ] Understand the timing: **`0 22 * * *` = 22:00 UTC = 6 PM EDT** (surf season is EDT, so the
      "sent ~6 PM the day before" promise holds). In EST it would land at 5 PM — fine, season is EDT.
- [ ] **Vercel Hobby allows once-daily cron** — this single daily job is within that limit. Don't
      add more cron entries on Hobby.
- [ ] Smoke-test the deployed endpoint manually (uses the query-string key path):
      ```bash
      curl -s "https://<your-app>.vercel.app/api/cron/surf-alert?key=$CRON_SECRET" ; echo
      ```
      Expect the same `{mode, subscribers, sent, results}` JSON shape as local.

### 4e. Add to the iPhone home screen (it's a PWA)

- [ ] On the iPhone, open the production URL in **Safari**.
- [ ] **Share → Add to Home Screen.** The manifest is served at `/manifest.webmanifest`
      (`manifest.ts`) and the icons are in `public/`, so it installs with the right name/icon and
      launches standalone (no browser chrome).

---

## 5. OPEN ITEMS — prioritized checklist

Do roughly in this order; the first two are blockers for "actually using it."

### P0 — Make alerts real

- [ ] **Validate Twilio with a real send.** The current Twilio creds were **copied from
      `casetracker/.env`** (a dev env) and **may be stale / dead** — they were wired without a
      validated live send. Easiest verification path: tap the **bell → "Turn on alerts"** in the
      app; `/api/alerts/subscribe` sends a **one-time confirmation text**. If it arrives, the
      creds are live. If not, mint fresh Twilio creds and replace `TWILIO_ACCOUNT_SID` /
      `TWILIO_AUTH_TOKEN` / `TWILIO_FROM_NUMBER` in both `.env.local` and Vercel.

### P0 — Ship it

- [ ] **Deploy to Vercel** (all of §4): repo → env vars → build → cron registers → home screen.
      This is the only thing standing between "built" and "in Connor's pocket every morning."

### P1 — Tune the experience

- [ ] **Tune surf thresholds with real-world feel.** The scoring in `lib/surf.ts` is calibrated
      to target ~1–3 genuinely good Stone Harbor mornings/week; once real alerts start landing,
      compare the texts against how the surf actually looked and nudge the thresholds
      (`ALERT_MIN_SCORE`, and the sub-score/gating constants documented in
      [07-surf-scoring.md](07-surf-scoring.md)).

### P2 — Roadmap features

- [ ] **Twilio STOP / opt-out compliance** — handle STOP/UNSTOP keywords and suppression so the
      alert system is compliant before it ever goes near anyone but Connor.
- [ ] **Per-location alert picker in the UI** — today the alerted beach is fixed via the
      `ALERT_*` env / a seeded subscription; let the bell sheet choose which saved location the
      texts are about.
- [ ] **Build the two un-built themes** Connor liked: **"Blueprint"** (minimal editorial) and
      **"Tidewatch"** (instrument/dive-computer). The theme system is already extensible via CSS
      vars + `@theme inline`; see [06-design-system.md](06-design-system.md).
- [ ] **Polish the Golden Hour (dark) theme.**

### P3 — Review-agent polish nits (small, known)

- [ ] Selected-day **highlight band is too faint in light** (Sun-Faded) mode.
- [ ] **Edge-fade clips** at the ends of the horizontal scrollers.
- [ ] **WeekStrip pill width** is slightly under the **44pt** iOS touch target — widen it.
- [ ] **Disable the floaty/pulse animations under `prefers-reduced-motion`.**

---

## 6. Operational quick-reference

| Task | Command |
|---|---|
| Dev server (port 3100) | `PORT=3100 npm run dev` |
| Production build (pre-deploy gate) | `npm run build` |
| Run built output locally | `PORT=3100 npm run start` |
| Lint | `npm run lint` |
| Test forecast API | `curl -s "http://localhost:3100/api/forecast" \| head -c 600` |
| Test cron (manual key) | `curl -s "http://localhost:3100/api/cron/surf-alert?key=$CRON_SECRET"` |
| Test cron (as Vercel sends it) | `curl -s -H "Authorization: Bearer $CRON_SECRET" http://localhost:3100/api/cron/surf-alert` |
| Deploy (CLI) | `npx vercel --prod` |
| Generate a new `CRON_SECRET` | `openssl rand -hex 32` *(then update the Supabase hash row!)* |

**Three things people get wrong:**

1. Forgetting to set **all** env vars in Vercel (the app degrades quietly — texts/Supabase just
   no-op — so a missing var can hide until alert day).
2. Rotating `CRON_SECRET` without updating `surfcast.app_config.cron_secret_sha256` → the cron's
   gated Supabase read starts failing.
3. Accidentally exposing Supabase to the browser by adding a `NEXT_PUBLIC_` prefix. Don't.
