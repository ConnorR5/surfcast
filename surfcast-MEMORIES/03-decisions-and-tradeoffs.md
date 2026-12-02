# SurfCast — Decisions and Tradeoffs

A decision log for SurfCast, the personal surf + tide + marine-weather PWA for Stone Harbor, NJ. Each entry captures **the choice**, **the alternatives** that were on the table, and **the reasoning** — including the honest downsides and anything still provisional. The intent is that six months from now, you (Connor) or anyone extending this can understand *why* the app is shaped the way it is, not just *what* it does.

Sibling docs cross-link by filename. For the surf scoring model see [07-surf-scoring.md](07-surf-scoring.md) (referenced by topic); for the alert/data security details see [09-supabase.md](09-supabase.md) where it exists. Where a referenced doc does not yet exist, treat the filename as the planned home for that topic.

---

## Table of contents

- [1. Framework + hosting: Next.js 16 on Vercel](#1-framework--hosting-nextjs-16-on-vercel)
- [2. Data sources: free APIs (NOAA + Open-Meteo) vs paid](#2-data-sources-free-apis-noaa--open-meteo-vs-paid)
- [3. Server proxy: /api/forecast vs calling APIs from the client](#3-server-proxy-apiforecast-vs-calling-apis-from-the-client)
- [4. UI location persistence: localStorage vs a database](#4-ui-location-persistence-localstorage-vs-a-database)
- [5. The design pivot: OLED "Deep Tide" -> warm "Sun-Faded"](#5-the-design-pivot-oled-deep-tide---warm-sun-faded)
- [6. Auto theme by time of day](#6-auto-theme-by-time-of-day)
- [7. Alert store: Supabase + secret-gated RPCs vs service-role](#7-alert-store-supabase--secret-gated-rpcs-vs-service-role)
- [8. Cron config source: env fallback vs DB-driven subscriptions](#8-cron-config-source-env-fallback-vs-db-driven-subscriptions)
- [9. Build method: hand-authored foundation + multi-agent leaf build](#9-build-method-hand-authored-foundation--multi-agent-leaf-build)
- [10. Still provisional / open questions](#10-still-provisional--open-questions)

---

## 1. Framework + hosting: Next.js 16 on Vercel

**Choice.** Build SurfCast as a **Next.js 16 (App Router, `src/` dir) PWA** deployed to **Vercel**, with **React 19**, **Tailwind CSS v4**, **TypeScript**, and **Turbopack** as the default bundler.

**Alternatives considered.**

| Option | Why not |
| --- | --- |
| Native iOS app (Swift/SwiftUI) | This is your day job, but it's overkill for a personal tracker: App Store friction, signing, slow iterate-and-ship loop. A PWA you add to the home screen gets ~90% of the "feels like an app" benefit with none of the release ceremony. |
| Plain SPA (Vite + React) + a separate function host | Would still need a server tier for the API proxy and the cron. Next + Vercel collapses the frontend, the server routes, and the cron into one deployable. |
| Astro / SvelteKit | Fine choices, but Next.js + Vercel is the most frictionless first-party combo, and the App Router gives server route handlers and built-in fetch caching that the data layer leans on directly. |

**Reasoning.** The single most important property here is **one repo, one deploy, server + client + cron together**. The app needs (a) a browser UI, (b) a server tier to proxy and cache upstream APIs, and (c) a scheduled job to send alerts. Vercel gives all three: static/SSR hosting, route handlers as serverless functions, and **Vercel Cron** (Hobby tier allows one daily cron, which is exactly the alert cadence). A PWA — add-to-home-screen via `manifest.ts` served at `/manifest.webmanifest` — is the right delivery vehicle for a single-user phone app without store overhead.

**Tradeoffs / provisional.** Next.js 16 is recent enough that **its behavior differs from model training data** — the bundled `AGENTS.md` explicitly warns about this, and the authoritative docs ship in `node_modules/next/dist/docs`. Several Next 16 specifics bit during the build and had to be honored: `params` / `searchParams` / `headers()` / `cookies()` are **async** (must `await`); route handlers are **not cached by default** (you opt in with `fetch` `next: { revalidate }` or `dynamic`); Tailwind v4 is **CSS-first** (no `tailwind.config`); middleware is renamed to **proxy**; `revalidateTag` now needs a second `cacheLife` arg. Being on the leading edge means future upgrades may surface more of these. The Hobby-tier **one-cron-per-day** limit is fine today but caps how granular alerting can get without upgrading.

---

## 2. Data sources: free APIs (NOAA + Open-Meteo) vs paid

**Choice.** Use **only free, no-API-key** sources, all validated live on 2026-06-11:

- **Tides** — NOAA CO-OPS datagetter (`product=predictions`, `datum=MLLW`, `time_zone=lst_ldt`, `units=english`). Default station **8535581** ("Stone Harbor, Great Channel, NJ"). `interval=hilo` for labeled extremes, `interval=h` for the hourly heights that draw the smooth curve.
- **Nearest station for arbitrary towns** — NOAA `mdapi` `stations.json?type=tidepredictions` + a haversine nearest-station lookup.
- **Waves / ocean temp** — Open-Meteo **Marine** API (`wave_height`, `wave_period`, swell/wind-wave components, `sea_surface_temperature`).
- **UV / air / wind** — Open-Meteo **Forecast** API.
- **Geocoding** — Open-Meteo geocoding search.

**Alternatives considered.** Paid marine/surf data (Surfline, Stormglass, and similar). These offer richer, surf-tuned forecasts and sometimes spot-level breaks rather than gridded models.

**Reasoning.** This is a **single-user personal app**, and the free tier is genuinely good enough: NOAA tide predictions are authoritative for US stations, and Open-Meteo's marine + weather models gave plausible, validated numbers for Stone Harbor (a swell event building Jun 14–15 ~3.5 ft; water ~21–24 °C ≈ 70–75 °F; UV peaking ~7–8 midday). No key means **no billing, no quota juggling, no secret to rotate** for the core data path — the app is fully functional offline of any paid relationship. Paid data would add recurring cost and operational surface for marginal benefit at the scope of "one surfer, one beach."

**Tradeoffs / provisional.**

- **Unit traps.** Open-Meteo returns `sea_surface_temperature` in **Celsius** even when imperial units are requested elsewhere — it must be converted (`F = C * 9/5 + 32`). This is exactly the kind of silent-wrong bug to watch for when extending the data layer.
- **Forecast horizon.** The window is `PAST_DAYS=7` + `FORECAST_DAYS=7` (~15 days), but **marine models are only reliable ~7 days out**; the far edge of the forecast is decorative more than dependable.
- **Gridded, not spot-tuned.** Open-Meteo is a model grid, not a surf-cam-calibrated break forecast. The scoring model (see [07-surf-scoring.md](07-surf-scoring.md)) compensates with NJ-specific gating, but it will never be as break-aware as a paid surf service.
- **No SLA.** Free public APIs can change shape or rate-limit without notice; the 30-minute server-side cache (next section) softens this but does not eliminate it.

---

## 3. Server proxy: /api/forecast vs calling APIs from the client

**Choice.** The browser talks to **one server route, `/api/forecast`**, which fans out to NOAA + Open-Meteo (+ nearest-station lookup) **in parallel on the server**, buckets hourly rows by local date key, scores surf, and returns **one unified `ForecastBundle`**. Upstream responses are cached server-side with `fetch` `next: { revalidate: UPSTREAM_REVALIDATE = 1800 }` (30 min).

**Alternatives considered.** Have the client call NOAA and the two Open-Meteo endpoints directly and assemble the bundle in the browser.

**Reasoning.**

1. **One round trip, one shape.** The client gets a single coherent `ForecastBundle` (`location`, `todayKey`, `days[]`, bundle-level `tideCurve`, `tideExtremes`) instead of orchestrating three different APIs, three response schemas, and three failure modes. Components consume a stable contract from `lib/types.ts`.
2. **Caching that actually shares.** Server-side `revalidate` means *all* requests share a 30-minute cache, so the upstream APIs get hit at most ~twice an hour regardless of how often the app is opened or reloaded — gentler on free endpoints and faster for the user.
3. **Heavy work off the phone.** Date bucketing by local key, surf scoring, and assembling `DayForecast[]` happen once on the server, not repeatedly in the browser.
4. **The cron reuses the exact same path.** `lib/data/forecast.buildForecast(location)` is the shared core for both `/api/forecast` and the alert cron, so the UI and the SMS see **identical** numbers. Keeping the assembly server-side is what makes that reuse clean.
5. **Future-proofs secrets.** Today the data APIs need no key, but if a future source needs one, it stays server-side; the proxy boundary is already in place.

**Tradeoffs / provisional.** The server route is a **single point of failure** for the whole UI — if `/api/forecast` errors, there's no partial degradation to "tides only." There's also a small latency cost from the extra hop on a cold cache. Both are acceptable for the simplicity and consistency gained, but a future iteration could return per-source partials so the chart can render even if, say, the UV source is down.

---

## 4. UI location persistence: localStorage vs a database

**Choice.** The **active UI location lives in `localStorage`** (key `surfcast.location`), via an SSR-safe `useLocalStorage` hook with cross-tab sync. The default is Stone Harbor; searching any town updates and persists it, and it reloads on next open. The database (Supabase) is used **only** for the alert store, not for UI state.

**Alternatives considered.** Persist the selected location (and theme, and alert prefs) server-side in Supabase, keyed to a user.

**Reasoning.** SurfCast is **single-user with no accounts** — there is no login, no multi-device identity to reconcile. For UI state that only matters on *this device*, `localStorage` is the right tool: zero network, zero auth, instant reads, works offline, and survives reloads. Putting it in a DB would invent an authentication problem the app deliberately doesn't have. The same logic covers the other client keys: `surfcast.theme` and `surfcast.alerts` also live in `localStorage`.

**Tradeoffs / provisional.** Location preference **does not sync across devices** — set it on the iPhone and the desktop browser still defaults to Stone Harbor. For a personal app that's a non-issue (you surf one beach), but it's a real limitation if SurfCast ever grows multi-user or multi-device. Note the deliberate split: **alert subscriptions** *must* be server-side (the cron runs without a browser and needs the phone number + threshold + beach), so those live in Supabase, while ephemeral UI preferences stay local. That boundary — "the server needs it -> DB; only this device needs it -> localStorage" — is the rule to keep applying.

---

## 5. The design pivot: OLED "Deep Tide" -> warm "Sun-Faded"

**Choice.** Pivot the entire aesthetic from a dark, glassmorphic, premium "Deep Tide" look (v1) to a **warm, sun-faded, 60s/70s surf-culture** direction: cream paper, faded coral, seafoam teal, sepia ink, **film grain**, and **Fraunces** (a wonky warm serif, often italic) for the wordmark/headings/big numbers paired with **DM Sans** for body and data.

**Alternatives considered.** Keep and polish the original v1 — a dark OLED/glassmorphic "premium" UI.

**Reasoning.** This is the **central design story of the project**, and the reasoning is taste-driven and explicit: Connor **rejected** the v1 OLED look as *too techy / fintech / sterile* ("techno brainiac") and supplied vintage-surf reference photos (60s Mustang + longboards Kodachrome, pastel surfboards, golden-hour surfer, rocky shore + gulls). The product is a *surf* app for a person who cares a lot about design taste; a cold, neon, instrument-panel vibe actively fights the subject matter. **Warm, nostalgic, analog, film-grain** matches both the references and the emotional register of dawn-patrol surfing.

The pivot was made structurally cheap by an earlier architecture decision: the design system is **CSS-variable-first** (Tailwind v4 `@theme inline` mapping CSS vars -> utility tokens like `bg-bg`, `text-tide`, `text-good`). Because components reference *tokens* not raw colors, re-skinning was **mostly CSS-var work** — the two warm themes ("Sun-Faded" light, "Golden Hour" dark) dropped in **without rewriting components**. That is the payoff of theming through variables instead of hardcoded palettes.

> **Naming caution for future edits:** the internal theme **ids stay `"sunrise"` and `"deeptide"`** (used by `ThemeProvider`, the anti-flash bootstrap script, and `config`). They now *render* as "Sun-Faded" and "Golden Hour" — **do not rename the ids**, only their presentation.

**Tradeoffs / provisional.** Taste is subjective and the direction could shift again — the brief frames *everything* as negotiable. The dark "Golden Hour" theme is acknowledged as **needing more polish**, and there are known light-mode nits (the selected-day band is too faint in light; edge-fade clipping at strip ends). Film grain via `body::after` + `mix-blend` is a deliberate analog touch but is exactly the kind of effect to **disable under `prefers-reduced-motion`/reduced transparency** (an open item). Two future themes Connor liked — **"Blueprint"** (minimal editorial) and **"Tidewatch"** (instrument/dive-computer) — are intentionally **not built**; the system is extensible for them.

---

## 6. Auto theme by time of day

**Choice.** **Auto-switch** themes by the spot's local hour — light "Sun-Faded" from **06:00–19:00**, dark "Golden Hour" otherwise — with a **manual toggle** override. An anti-flash synchronous `<script>` in `layout.tsx` sets the theme class **before paint**.

**Alternatives considered.** A single fixed theme; or following the OS `prefers-color-scheme`; or manual-only.

**Reasoning.** A surf app is checked at **dawn and dusk** — the moments when "what does the sky look like right now" and "what does the screen look like" should agree. Tying the theme to **local time of day** makes the app feel like it belongs to the moment you're using it (bright cream in daylight, warm dusk amber at golden hour). It's also thematically perfect for the sun-faded concept. OS `prefers-color-scheme` was the obvious alternative, but it tracks the *user's system setting*, not the *time at the beach*, and many people leave their phone in permanent dark mode — which would defeat the daylight theme entirely. The **manual toggle** preserves user agency for when the auto choice is wrong.

The **anti-flash script** is non-negotiable for quality: without setting the theme class synchronously before first paint, you'd get a jarring flash of the wrong theme on every load. This is a well-known pattern for theme bootstrapping (general web background, not SurfCast-specific) and was implemented deliberately.

**Tradeoffs / provisional.** The 06:00/19:00 boundaries are **fixed**, not true sunrise/sunset — near the solstices in NJ they'll be slightly off from the actual sky. That's a reasonable approximation, but a future refinement could compute real civil-twilight times from the spot's lat/lon (the data is already available). The manual override's persistence interacts with the auto logic, so any change there needs care to avoid "the toggle doesn't stick" bugs.

---

## 7. Alert store: Supabase + secret-gated RPCs vs service-role

**Choice.** Store alert subscriptions in **Supabase**, in a **dedicated `surfcast` schema** (the project's DB is shared with another app, StackMerge). The table has **RLS enabled with no policies** (fully locked), and **all** access flows through **public `SECURITY DEFINER` functions gated by a shared secret** — each RPC calls `surfcast.check_secret(p_secret)`, comparing the SHA-256 of the passed secret to a hash stored in `surfcast.app_config`. The app's server uses the **publishable key** (`sb_publishable_...`) plus the secret; **the browser never talks to Supabase**.

**Alternatives considered.**

| Option | Why not |
| --- | --- |
| **Service-role key** in the server | Works, but the service-role key bypasses RLS entirely and is a catastrophic leak if it ever escapes the server. The secret-gated-RPC model means even the key in use (publishable) can't read phone numbers or insert rows without *also* knowing the secret. |
| **RLS policies** scoped to a user | There are no user accounts to scope to — single-user app, no auth identity. |
| A separate tiny DB (SQLite/KV) | Supabase was already available in the connected "SideProjects" account and gives a real Postgres with RPCs and a security advisor for free. |

**Reasoning.** The data being protected is **Connor's phone number** plus the ability to **enqueue SMS** — both worth locking down hard. The design gives **defense in depth**:

- RLS on + **no policies** -> clients cannot touch the tables directly, even with the publishable key.
- All reads/writes go through three `SECURITY DEFINER` RPCs (`surfcast_upsert_subscription`, `surfcast_active_subscriptions`, `surfcast_mark_alerted`), each **gated by `check_secret`**, with a **fixed `search_path`**, `EXECUTE` granted to `anon`/`authenticated`. `anon` also gets `USAGE` on the schema (needed for the composite return type) but **no table privileges**.
- Net effect: *even with the publishable key in hand, nobody can read phone numbers or insert spam without the secret.* The secret lives only in `CRON_SECRET` (env) and its **SHA-256 hash** in `app_config` — the secret itself is never stored.

A real security-advisor pass drove a hardening fix: the **upsert originally lacked the gate** (a spam-insert vector the advisor flagged), closed by the `surfcast_gate_upsert` migration. After hardening, the only advisor findings on SurfCast objects are the **intentional** `rls_enabled_no_policy` INFOs on the deliberately-locked tables; all WARN findings belong to pre-existing StackMerge objects. Full detail lives in [09-supabase.md](09-supabase.md).

**Tradeoffs / provisional.** A **single shared secret** is a coarse auth model — it's all-or-nothing, and rotating it means **also updating the `cron_secret_sha256` row** in `app_config` (easy to forget; document it). Using `SECURITY DEFINER` functions correctly requires the fixed `search_path` discipline to avoid privilege-escalation footguns. And the schema is **co-tenant** with another app in the same DB, which is why the dedicated `surfcast` schema isolation matters — but it does mean the advisor output is noisier (StackMerge findings mixed in).

---

## 8. Cron config source: env fallback vs DB-driven subscriptions

**Choice.** The alert cron (`/api/cron/surf-alert`) is **DB-driven first, env-fallback second**. In **`subscriptions` mode** it reads enabled rows from Supabase, builds **one forecast per unique beach**, finds **tomorrow** (`addDays(todayKey, 1)`), and texts each subscriber when *tomorrow's score >= their `min_score`* **and** *`last_alerted_date` != tomorrow*, then calls `mark_alerted` to dedupe. If Supabase/subscriptions are absent, it falls back to **`env` mode**: a single `ALERT_TO_NUMBER` at the `ALERT_*` env location. The route **never throws to the client**.

**Alternatives considered.** Env-only (a single hardcoded recipient from environment variables) — simpler, no DB.

**Reasoning.** **Env-only** is great for *getting started* and for a guaranteed-working single-recipient path that needs **no database at all** — which is why it's kept as the fallback (and why the SMS layer returns `{sent:false, reason}` instead of throwing when Twilio is unconfigured: the app must work without it). But it can't scale past one number, one threshold, one beach, and it can't be changed without a redeploy. The **DB-driven** path makes subscriptions **first-class, editable data**: multiple subscribers, per-subscriber `min_score`, per-beach forecasts computed once and shared, and **idempotent dedupe** via `last_alerted_date` so a subscriber gets at most one text per qualifying day. Building one forecast per *unique* beach (not per subscriber) keeps upstream calls down.

Auth is layered to be both secure and testable: the route is **open if `CRON_SECRET` is unset**, otherwise it accepts `Authorization: Bearer <CRON_SECRET>` (what **Vercel Cron sends**) **or** `?key=<CRON_SECRET>` for manual testing. The schedule is `"0 22 * * *"` = **22:00 UTC = 6 PM EDT**, i.e. "sent ~6 PM the day before."

**Tradeoffs / provisional.**

- **DST caveat:** the fixed UTC cron is 6 PM in **EDT** but **5 PM in EST**. Surf season is EDT, so 6 PM holds in practice — but it's a known seam, called out so no one is surprised in winter.
- **Hobby tier = one cron/day**, so the cadence can't be tightened without a plan change.
- The **env fallback can mask a misconfigured DB** — if Supabase creds are wrong, the cron silently drops to single-recipient env mode rather than erroring. That's intentional (resilience over loudness) but worth remembering when debugging "why didn't subscriber X get a text."
- **End-to-end proven, not yet live-sent:** a real cron run returned `{"mode":"subscriptions","subscribers":1,"sent":0,...,"reason":"below-threshold"}`, exercising the full chain (auth -> gated Supabase read -> per-sub forecast -> threshold) **without sending an SMS**. The actual Twilio send path is still unvalidated (see next section).

---

## 9. Build method: hand-authored foundation + multi-agent leaf build

**Choice.** **Hand-author the foundation and every integration seam** for coherence, then use a **multi-agent workflow to build the leaf modules in parallel** against locked contracts, followed by a **verify** pass and a **design-review** pass.

- *Hand-authored:* `types.ts` (all shared types + component prop contracts), `config.ts`, `format.ts`, the `globals.css` design system, `layout.tsx`, `manifest.ts`, `vercel.json`, icons.
- *Parallel agents (8):* surf scoring (with web research), data layer + API routes, SMS + cron, theme provider + toggle, `TideChart`, `WeekStrip` + `LocationSearch`, `DayDetail` + `HourlySurf`, `Dashboard` + hooks + page.
- *Then:* a **verify** agent made `next build` pass; a **design-review** agent fixed real bugs.

**Alternatives considered.** Build everything sequentially by hand (slow), or hand the whole app to a single agent end-to-end (loses architectural coherence and invites contract drift between modules).

**Reasoning.** The **contracts are the load-bearing decision.** Because `types.ts` (shared types *and* component prop shapes) and `config.ts` were authored **first and by hand**, the parallel agents could each build a leaf module against a **frozen interface** without coordinating with each other — `TideChart` and the data layer never had to negotiate, they both just honored `ForecastBundle`/`DayForecast`. That's what makes parallelism safe: **lock the seams, parallelize the leaves.** Hand-authoring the design system and layout up front is also what made the later [design pivot](#5-the-design-pivot-oled-deep-tide---warm-sun-faded) cheap.

The **verify** and **review** passes were essential and caught genuine defects, not cosmetics:

- a barrel import `@/lib/data` -> `@/lib/data/forecast` (build break);
- `compass()` returned **undefined on negative bearings**;
- `clockTime()` produced **"5:NaN"** on minute-less timestamps;
- `WeekStrip` arrow keys **hijacked Cmd/Alt shortcuts**;
- a janky first-mount **auto-scroll "fly-in"** on all three horizontal scrollers.

The live verification (15 days, 360 hourly tide points, 57 extremes for Stone Harbor; both-theme screenshots via Playwright at iPhone size) confirmed the assembled whole actually worked.

**Tradeoffs / provisional.** Parallel agents are **only as good as the contracts** — any ambiguity in `types.ts` would have produced modules that compile but disagree at runtime, which is precisely why the verify/review stages are mandatory, not optional. The approach front-loads a lot of human design effort into the foundation; that's the cost of buying coherence. It worked here because the contracts were tight and the leaves were genuinely independent — a more entangled feature set would parallelize less cleanly.

---

## 10. Still provisional / open questions

These are the explicitly *unfinished* or *unvalidated* decisions — the honest edges of the project as of 2026-06-11.

- **Twilio is unvalidated.** Credentials (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`) were copied file-to-file from another project (`casetracker/.env`, a *dev* env) and **may be stale** — no real send has succeeded yet. The whole alert chain is proven *except the final SMS hop*. **Next step:** tap the bell -> "Turn on alerts" to trigger the one-time confirmation text; if dead, drop in fresh creds. The app is designed to work fine without working Twilio (sends return `{sent:false, reason}`), so this is a known gap, not a blocker.
- **Not deployed yet.** No git remote / Vercel project yet. Deploy requires pushing the repo, setting **all** `.env.local` vars in Vercel, and confirming the cron registers — then add to the iPhone home screen.
- **Surf thresholds are a first calibration.** The scoring model is tuned to *roughly* 1–3 good mornings/week for a typical Stone Harbor summer and passes synthetic calibration checks, but it has **not been validated against real-world feel** over a season. Expect tuning (see [07-surf-scoring.md](07-surf-scoring.md)).
- **Forecast horizon honesty.** The ~15-day window is real, but marine reliability drops off past ~7 days — the far edge is best treated as indicative.
- **Theme polish & accessibility.** "Golden Hour" (dark) needs more polish; the light selected-day band is faint; edge-fade clips at strip ends; `WeekStrip` pill width is slightly under the **44pt** touch target; and floaty/pulse animations + film grain should be **disabled under reduced-motion**. The **"Blueprint"** and **"Tidewatch"** themes are designed-in-spirit but unbuilt.
- **Compliance & UX gaps.** No Twilio **STOP/opt-out** handling yet; no per-location alert picker in the UI; cron **DST** seam (6 PM EDT vs 5 PM EST) is accepted, not solved.
- **Secret rotation discipline.** Rotating `CRON_SECRET` requires also updating the `cron_secret_sha256` row in `surfcast.app_config` — easy to forget, documented here and in [09-supabase.md](09-supabase.md).

---

*General-background note: standard web/PWA, REST, and Postgres/RLS concepts referenced above (e.g., anti-flash theme bootstrapping, `SECURITY DEFINER` semantics, `prefers-color-scheme`) are widely-known platform behavior, framed as context — every SurfCast-specific fact (file names, station IDs, env var names, thresholds, validated samples) comes from the project brief.*
