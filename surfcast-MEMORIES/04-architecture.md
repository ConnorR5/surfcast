# SurfCast — Architecture Reference

This is the map of how SurfCast is wired: how a request travels from the browser to the
upstream APIs and back, how time and dates are modeled (the single most important mental
model in the codebase), the full `src/` file tree, the React component map, the hooks, the
API routes, and the shared TypeScript contracts that hold it all together.

If you are coming back to this six months from now to extend or rebuild it, read this doc
first, then dive into the source. For the *why* behind the data sources and the surf math,
see the sibling docs cross-linked throughout.

> Related docs: [00-README.md](00-README.md) · design system in
> [06-design-system.md](06-design-system.md) · data sources in
> [05-data-sources-and-apis.md](05-data-sources-and-apis.md) · surf scoring in
> [07-surf-scoring.md](07-surf-scoring.md) · SMS/cron in [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) ·
> Supabase in [09-supabase.md](09-supabase.md).

---

## 1. The big picture

SurfCast is a **Next.js 16 App Router PWA** (React 19, Tailwind v4, TypeScript, Turbopack).
The browser renders a single client `Dashboard`. All the heavy lifting — fetching tides,
waves, and weather, bucketing them by day, and scoring the surf — happens **server-side** in
one route, `/api/forecast`, which returns a single unified `ForecastBundle` JSON.

The guiding principle: **the client is dumb, the server route is the brain.** The browser never
talks to NOAA, Open-Meteo, or Supabase directly. It hits our own API routes, which fan out to
the upstreams, normalize everything, and hand back one coherent payload. This keeps API quirks
(Celsius water temp, naive timestamps, station lookups, response caching) in one place and lets
the UI stay purely presentational.

There are two server-driven flows:

1. **The interactive forecast** — `browser → /api/forecast → buildForecast() → upstreams → ForecastBundle → UI`.
2. **The daily SMS alert** — `Vercel Cron → /api/cron/surf-alert → buildForecast() (per beach) → Twilio`.
   This shares the exact same `buildForecast()` brain. See [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).

---

## 2. Request / data flow

### 2.1 ASCII data-flow diagram

```
                         BROWSER (PWA, max-w-[560px] column)
   ┌───────────────────────────────────────────────────────────────────────┐
   │  page.tsx ──renders──▶ <Dashboard/>                                     │
   │                          │                                              │
   │     useLocalStorage(surfcast.location)   useForecast(location)          │
   │              │                                  │                       │
   │              ▼                                  ▼ fetch (abortable)     │
   └──────────────┼──────────────────────────────────┼──────────────────────┘
                  │                                   │
                  │ (location search)                 │ GET /api/forecast?lat&lon&station&tz…
                  ▼                                   ▼
        GET /api/location/search           ┌──────────────────────────────────┐
                  │                         │  app/api/forecast/route.ts        │
                  ▼                         │  (server, fetch-cached upstream)  │
        Open-Meteo Geocoding               │            │                      │
                                           │            ▼                      │
                                           │  lib/data/forecast.buildForecast()│
                                           └────────────┬──────────────────────┘
                                                        │  (runs in PARALLEL)
                        ┌───────────────────────────────┼───────────────────────────────┐
                        ▼                               ▼                                ▼
              lib/data/noaa.ts             lib/data/openMeteo.ts            lib/data/stations.ts
              (tide predictions)           (marine + weather hourly)        (nearest tide station)
                        │                               │                                │
                        ▼                               ▼                                ▼
            NOAA CO-OPS datagetter      Open-Meteo Marine + Forecast        NOAA mdapi stations.json
            (hilo extremes + hourly)    (waves, SST°C, UV, air, wind)       (haversine nearest)
                        └───────────────────────────────┼───────────────────────────────┘
                                                        ▼
                              assemble → score (lib/surf.ts) → bucket by local date key
                                                        ▼
                                          ONE unified ForecastBundle (JSON)
                                                        │
                                                        ▼
                                          back to useForecast → Dashboard state
                                                        ▼
                          ┌──────────────┬──────────────┬───────────────┬──────────────┐
                          ▼              ▼              ▼               ▼              ▼
                     WeekStrip      TideChart       DayDetail      HourlySurf     AlertSheet
                   (date pills)   (the hero wave)  (breakdown)   (hour-by-hour)  (SMS prefs)
```

### 2.2 Step by step

1. **Mount.** `app/page.tsx` renders `<Dashboard/>` inside a centered `max-w-[560px]` column.
   `Dashboard` reads the saved `Location` from `localStorage` (key `surfcast.location`) via
   `useLocalStorage`, falling back to `DEFAULT_LOCATION` (Stone Harbor) on first run.

2. **Fetch.** `useForecast(location)` issues an abortable `GET /api/forecast` with the location's
   lat/lon/station/timezone. When the location changes, the in-flight request is aborted and a new
   one fires.

3. **Server orchestration.** `app/api/forecast/route.ts` calls
   `lib/data/forecast.buildForecast(location)`, which runs three data fetchers **in parallel**:
   - `noaa.ts` → tide extremes (`interval=hilo`) **and** hourly heights (`interval=h`) for the
     smooth curve.
   - `openMeteo.ts` → marine hourly (wave height/period/direction, swell, sea-surface temp) plus
     weather hourly (UV, air temp, wind), with `past_days=7` + `forecast_days=7`.
   - `stations.ts` → only when an arbitrary town has no station yet, finds the nearest NOAA tide
     station by haversine. (For Stone Harbor the station is already known: `8535581`.)

4. **Assemble + score.** `buildForecast()` buckets every hourly row by its **local date key**
   (§3), builds a `DayForecast[]`, runs `lib/surf.ts` to compute an hourly `SurfScore` and a
   per-day summary, and attaches bundle-level `tideCurve` (the continuous wavy line) and
   `tideExtremes` (labeled highs/lows). It returns ONE `ForecastBundle`.

5. **Caching.** Upstream `fetch` calls use `next: { revalidate: UPSTREAM_REVALIDATE }` (1800s /
   30 min), so repeated loads within the window are served from Next's data cache instead of
   re-hitting NOAA / Open-Meteo. See [05-data-sources-and-apis.md](05-data-sources-and-apis.md).

6. **Render.** The JSON returns to `useForecast`, lands in `Dashboard` state, and flows down as
   props. `Dashboard` owns the **selected day** index; `WeekStrip`, `TideChart`, `DayDetail`, and
   `HourlySurf` all read from that single source of truth, so picking a pill, scrolling the chart,
   and the detail panel stay in sync.

---

## 3. The time model (read this twice)

This is the concept that, if misunderstood, breaks the whole app. **Every timestamp from the
upstream APIs is a LOCAL-NAIVE ISO string** — it represents wall-clock time *at the surf spot*,
with no timezone offset and no `Z`. NOAA is requested with `time_zone=lst_ldt` (local standard /
local daylight) and Open-Meteo with an explicit `timezone`, so both return times already in the
spot's local zone.

Consequences, all of which the code relies on:

- **The date key is just the first 10 characters of the ISO string.** `"2026-06-14T05:11"` →
  date key `"2026-06-14"`. No `Date` object, no `getTimezoneOffset()`, no UTC math. Bucketing
  hourly rows into days is a substring + group. This is why `lib/format.ts` exposes `dateKey()`
  and `parseLocal()` — parse the naive string as local, never as UTC.
- **Never call `new Date(isoString)` expecting UTC semantics** on these values. They are
  intentionally offset-free; treat them as local wall time. `parseLocal` does this correctly.
- **"Today" is computed in the spot's local frame**, not the server's. `format.ts` has
  `nowLocalISO()` and `todayKeyAt()` for this; the bundle carries `todayKey` and `nowLocalISO`
  so the client doesn't have to recompute and risk drift.
- **`isPast` on each `DayForecast`** is derived by comparing its date key to `todayKey`. The
  tide chart flows past → future across the ~15-day window (`PAST_DAYS=7` + `FORECAST_DAYS=7`).
- **The cron's "tomorrow"** is `addDays(todayKey, 1)` — pure string-date arithmetic on keys, no
  timezone surprises. See [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).

The day window for surf summaries and the hourly breakdown is gated by
`DAY_START_HOUR=6` / `DAY_END_HOUR=19` (daylight surf hours), so a glassy 3 a.m. reading never
becomes the "best window."

---

## 4. Directory tree (`src/`) with per-file purpose

```
src/
├── app/                                  # App Router: routes, layout, global CSS, PWA manifest
│   ├── layout.tsx                        # Root layout: next/font (Fraunces + DM Sans), <head>
│   │                                     #   metadata, the anti-flash theme <script>, ThemeProvider
│   ├── page.tsx                          # Home route: renders <Dashboard/> in a centered
│   │                                     #   max-w-[560px] column
│   ├── globals.css                       # The design system: Tailwind v4 @import, @custom-variant
│   │                                     #   dark, CSS vars (light + .dark), @theme inline token map,
│   │                                     #   glass utilities, film-grain overlay
│   ├── manifest.ts                       # PWA manifest, served at /manifest.webmanifest
│   ├── favicon.ico                       # App favicon
│   └── api/                              # Server route handlers (route.ts files)
│       ├── forecast/route.ts             # GET: the brain — calls buildForecast(), returns the
│       │                                 #   unified ForecastBundle (fetch-cached upstream)
│       ├── location/search/route.ts      # GET: proxies Open-Meteo geocoding → PlaceResult[]
│       ├── cron/surf-alert/route.ts      # GET (force-dynamic): the daily SMS cron entry point
│       └── alerts/subscribe/route.ts     # POST: validate phone, upsert subscription, confirm text
│
├── components/                           # All React UI (client components)
│   ├── Dashboard.tsx                     # The integrator: owns location + selected-day state,
│   │                                     #   wires useForecast/useLocalStorage to every child
│   ├── TideChart.tsx                     # THE HERO: one continuous wavy SVG tide line,
│   │                                     #   horizontally scrollable across ~15 days
│   ├── WeekStrip.tsx                     # Top week date strip: day pills (weekday + day # + rating
│   │                                     #   dot), paging arrows, arrow-key day nav
│   ├── LocationSearch.tsx                # Town search box + dropdown (hits /api/location/search)
│   ├── DayDetail.tsx                     # Selected-day breakdown: score, peak wave, "Highest at",
│   │                                     #   water temp, UV, air hi/lo, wind, tide times
│   ├── HourlySurf.tsx                    # Hour-by-hour surf evolution for the selected day
│   ├── ThemeProvider.tsx                 # Theme context: auto sunrise/deeptide by local hour + toggle
│   ├── ThemeToggle.tsx                   # Manual light/dark toggle button
│   └── AlertSheet.tsx                    # Bottom sheet: phone input + sensitivity prefs → subscribe
│
├── hooks/
│   ├── useForecast.ts                    # Fetch the ForecastBundle; reload + abort on location change
│   └── useLocalStorage.ts                # SSR-safe localStorage state with cross-tab sync
│
└── lib/
    ├── types.ts                          # ALL shared types + component prop contracts (the contract hub)
    ├── config.ts                         # DEFAULT_LOCATION, endpoints, PAST/FORECAST_DAYS, LS keys,
    │                                     #   ALERT_SENSITIVITY, DAY_START_HOUR/DAY_END_HOUR, revalidate
    ├── format.ts                         # cn, dateKey, parseLocal, minutesOfDay, weekday/month/long
    │                                     #   date, clockTime, shortHour, feet, temp, compass, addDays,
    │                                     #   nowLocalISO, todayKeyAt
    ├── surf.ts                           # Pure surf scoring: scoreHour, summarizeDay, ratingOf
    ├── sms.ts                            # Twilio: composeAlert, sendText, sendSurfText (graceful no-op)
    ├── supabase.ts                       # Server-only Supabase client (publishable key)
    ├── subscriptions.ts                  # RPC wrappers: upsert/list/markAlerted, rowToLocation
    └── data/
        ├── noaa.ts                       # NOAA CO-OPS tides: hilo extremes + hourly heights
        ├── openMeteo.ts                  # Open-Meteo marine + forecast (waves, SST°C→°F, UV, air, wind)
        ├── stations.ts                   # Nearest NOAA tide station (mdapi + haversine)
        └── forecast.ts                   # buildForecast(): orchestrate, bucket, score, assemble bundle
```

Repo root (outside `src/`, summarized): `vercel.json` (the cron schedule), `.env.example`
(documented placeholders), `.env.local` (gitignored, chmod 600), `scripts/gen-icons.mjs`
(sharp icon generation), and `public/` (PWA icons).

---

## 5. Component map

`Dashboard` is the **integrator** — the only component that holds state and talks to hooks.
Everything else is presentational and driven by props. The shared source of truth is
*location* (persisted) and *selected day index* (ephemeral).

| Component | Role | Reads | Emits |
|---|---|---|---|
| **Dashboard** | Integrator; owns location + selected-day state | `useForecast`, `useLocalStorage`, `ForecastBundle` | passes props + setters down |
| **WeekStrip** | Week date strip; day pills w/ rating dot; paging + arrow-key nav | `days[]`, `selectedKey` | `onSelectDay(key)` |
| **TideChart** | The hero: one continuous wavy SVG tide line, scrollable across the window | `tideCurve`, `tideExtremes`, `todayKey`, `nowLocalISO` | scroll syncs selected day |
| **DayDetail** | Selected-day overview (score, peak wave, "Highest at", temps, UV, wind, tides) | selected `DayForecast` | — |
| **HourlySurf** | Hour-by-hour surf evolution for the selected day | `day.surfByHour` | — |
| **LocationSearch** | Town search + dropdown (z-50, opaque popover) | typed query | `onPickLocation(Location)` |
| **AlertSheet** | Bottom sheet for SMS prefs (phone + sensitivity) | `LS_ALERTS` prefs | POST `/api/alerts/subscribe` |
| **ThemeProvider** | Theme context: auto `sunrise`/`deeptide` by local hour + manual override | local hour, `surfcast.theme` | sets `.dark` class |
| **ThemeToggle** | Manual light/dark switch button | theme context | toggles theme |

The internal theme ids stay `"sunrise"` (light / "Sun-Faded") and `"deeptide"` (dark / "Golden
Hour") for backward compatibility with `ThemeProvider`, the anti-flash bootstrap script, and
`config.ts` — **do not rename them.** They render as warm themes now; see
[06-design-system.md](06-design-system.md).

---

## 6. Hooks

```ts
// useForecast(location) — fetch the unified bundle, abort the previous request on change
const { bundle, loading, error, reload } = useForecast(location);
```

- **`useForecast.ts`** — issues `GET /api/forecast` for the given `Location`, holds
  `{ bundle, loading, error }`, exposes `reload()`, and uses an `AbortController` so a fast
  location change cancels the stale request instead of racing it into state.

- **`useLocalStorage.ts`** — SSR-safe `localStorage`-backed state. It avoids hydration
  mismatches (reads only after mount) and subscribes to the `storage` event for **cross-tab
  sync**, so changing the location or theme in one tab updates the others. Used for
  `surfcast.location`, `surfcast.theme`, and `surfcast.alerts` (see keys in `config.ts`).

---

## 7. API routes

All routes are App Router `route.ts` handlers exporting `GET`/`POST`. In Next.js 16 these are
**not cached by default** — caching comes from the upstream `fetch(..., { next: { revalidate }})`
inside `buildForecast()`, not from the route itself.

| Route | Method | Purpose |
|---|---|---|
| `/api/forecast` | `GET` | Calls `buildForecast(location)`; returns the unified `ForecastBundle`. The single data endpoint the UI consumes. |
| `/api/location/search` | `GET` | Proxies Open-Meteo geocoding → `PlaceResult[]` for the town search box. |
| `/api/cron/surf-alert` | `GET` | `force-dynamic`. Vercel Cron entry point. Auth via `CRON_SECRET` (Bearer header or `?key=`); builds a forecast per unique beach, checks **tomorrow** vs each subscriber's threshold, texts + dedupes. See [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md). |
| `/api/alerts/subscribe` | `POST` | Validates/normalizes phone to E.164, upserts the subscription via the secret-gated Supabase RPC, sends a one-time confirmation text. Returns `{ ok, phone, persisted, confirmation, reason }`. See [09-supabase.md](09-supabase.md). |

> **Next.js 16 note:** `params`, `searchParams`, `headers()`, and `cookies()` are **async** —
> `await` them. `dynamic = "force-dynamic"` opts the cron route out of any static optimization so
> auth and freshness are evaluated per request.

---

## 8. Key TypeScript types (`lib/types.ts`)

`lib/types.ts` is the **contract hub** — every component prop shape and every data structure
lives here, which is why the parallel build agents could work against locked interfaces without
stepping on each other. The essentials:

```ts
// ── Location & geocoding ───────────────────────────────────────────────
interface Location {
  name: string;
  lat: number;
  lon: number;
  stationId: string;       // NOAA tide station (e.g. "8535581" Stone Harbor)
  stationName?: string;
  timezone: string;        // spot-local zone (drives local-naive timestamps)
}

interface PlaceResult {    // a geocoding search hit (before it becomes a Location)
  name: string;
  lat: number;
  lon: number;
  // + admin/country context for disambiguation in the dropdown
}

// ── Tides ──────────────────────────────────────────────────────────────
interface TideSample  { time: string; height: number; }           // smooth-curve point
interface TideExtreme { time: string; height: number; type: "H" | "L"; }  // labeled hi/lo

// ── Marine & weather (one row per local hour) ──────────────────────────
interface MarineHour  { /* wave height/period/direction, swell, sea-surface temp */ }
interface WeatherHour { /* uv_index, air temp, wind speed/direction/gusts */ }

// ── Surf scoring (from lib/surf.ts) ────────────────────────────────────
interface SurfScore {
  score: number;                 // 0–100
  rating: SurfRating;            // flat | poor | fair | good | epic
  label: string;
  factors: { /* wave / period / wind sub-scores */ };
  reasons: string[];
}
interface SurfHour { /* an hour's conditions + its SurfScore */ }

// ── A single day ───────────────────────────────────────────────────────
interface DayForecast {
  date: string;                 // local date key "YYYY-MM-DD"
  weekday: string;
  tideExtremes: TideExtreme[];
  tideSamples: TideSample[];    // this day's slice of the smooth curve
  marine: MarineHour[];
  weather: WeatherHour[];
  surfByHour: SurfHour[];       // feeds HourlySurf
  seaSurfaceTemp: number;       // °F (converted from Open-Meteo's °C)
  uvMax: number;
  airTempMax: number;
  airTempMin: number;
  surf: SurfScore;              // the day's best-daylight summary
  isPast: boolean;              // date < todayKey
}

// ── The unified payload the UI consumes ────────────────────────────────
interface ForecastBundle {
  location: Location;
  todayKey: string;             // local "today" at the spot
  nowLocalISO: string;          // local-naive "now"
  rangeStart: string;
  rangeEnd: string;
  days: DayForecast[];          // the ~15-day window
  tideCurve: TideSample[];      // continuous wavy line across the whole window
  tideExtremes: TideExtreme[];  // all labeled highs/lows across the window
}
```

Also in `types.ts`: the theme types (the `sunrise` / `deeptide` ids and the theme context shape)
and the component prop interfaces (e.g. `WeekStripProps`, `TideChartProps`, `DayDetailProps`,
`AlertSheetProps`). Treat this file as the single source of truth — change a shape here and the
type checker walks you through every call site.

---

## 9. Why it's shaped this way

- **One server route, one payload.** Folding NOAA + Open-Meteo + station lookup into a single
  `buildForecast()` keeps every upstream quirk (Celsius water temp, naive timestamps, two NOAA
  intervals, station discovery) in one auditable place and lets the client be pure presentation.
- **Local-naive everywhere.** Modeling time as wall-clock-at-the-spot turns hard timezone math
  into string slicing (`dateKey`, `addDays`), which is both simpler and less buggy than juggling
  UTC offsets across 15 days that may straddle a DST boundary.
- **`buildForecast()` is shared by UI and cron.** The SMS alert scores tomorrow with the *exact
  same* logic the dashboard shows, so what you see is what you get texted. See
  [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).
- **`types.ts` as a contract.** Locked interfaces let the original multi-agent build proceed in
  parallel and still compile; they remain the cleanest entry point for any future change.
- **The server never leaks secrets to the browser.** Supabase and Twilio are touched only by
  server routes; the client only ever sees the sanitized `ForecastBundle`. See
  [09-supabase.md](09-supabase.md).
