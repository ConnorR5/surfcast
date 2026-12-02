# Build Process & Next.js 16 Gotchas

How SurfCast actually got built — the hand-authored foundation, the multi-agent
parallel build, the verify and design-review passes, the bugs that review caught,
and the live verification — followed by the Next.js 16 / React 19 / Tailwind v4
specifics that bit us (or would have, if we hadn't read the real docs).

This is the doc to read first if you're picking the project back up cold and want
to understand *why* the code is shaped the way it is, and which "obvious" patterns
from older Next.js will silently break here.

> Cross-links: [01-vision-and-overview.md](01-vision-and-overview.md) for the
> product story, [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) for the
> alert pipeline, and [09-supabase.md](09-supabase.md) for the alert store.

---

## 1. Philosophy: contracts first, leaves in parallel

The whole build hinges on one decision: **author the foundation and the contracts
by hand, then fan out the leaf modules to parallel agents that build against those
locked contracts.** The posture Connor set — "take the reins, build it, then
iterate" — made this work: there was a single coherent skeleton for everyone to
hang code on, so parallel work couldn't drift.

"Foundation" here is not boilerplate. It's the set of files that *define how every
other file must behave*, so they were written first and deliberately:

| Foundation file | Why it had to come first |
| --- | --- |
| `src/lib/types.ts` | The single source of truth for every shared type **and component prop contract** (`Location`, `TideSample`, `TideExtreme`, `MarineHour`, `WeatherHour`, `SurfScore`, `SurfHour`, `DayForecast`, `ForecastBundle`, `PlaceResult`, theme types). Lock this and agents can build against it in isolation. |
| `src/lib/config.ts` | `DEFAULT_LOCATION`, the API endpoints, `PAST_DAYS`/`FORECAST_DAYS`, the localStorage keys, `ALERT_SENSITIVITY`, `DAY_START_HOUR=6`/`DAY_END_HOUR=19`. Every module reads constants from here instead of hardcoding. |
| `src/lib/format.ts` | The shared formatting/date toolbox (`cn`, `dateKey`, `parseLocal`, `minutesOfDay`, weekday/month/long-date, `clockTime`, `shortHour`, `feet`, `temp`, `compass`, `addDays`, `nowLocalISO`, `todayKeyAt`). Centralizing this is what later let the review agent fix `compass()`/`clockTime()` in *one* place. |
| `src/app/globals.css` | The entire design system (Tailwind v4 CSS-first: `@theme inline`, the CSS vars, the custom utilities, film grain). |
| `src/app/layout.tsx` | Fonts, metadata, the anti-flash theme `<script>`, the `ThemeProvider`. |
| `src/app/manifest.ts` | PWA manifest (served at `/manifest.webmanifest`). |
| `vercel.json`, `scripts/gen-icons.mjs`, `public/` icons | Deploy + cron + asset generation seams. |

The point: by the time any leaf module was written, the *shape* of the data, the
*names* of every utility, the *theme tokens*, and the *route surface* were already
frozen. Agents couldn't invent incompatible interfaces because the interfaces
already existed.

---

## 2. Scaffold

The project was scaffolded with `create-next-app` (Next.js 16), giving the App
Router, the `src/` directory, the `@/* -> src/*` import alias, React 19, Tailwind
CSS v4, TypeScript, and Turbopack as the default bundler — running on Node 22 /
npm 11. Everything in §1 was then hand-authored *on top of* that scaffold for
coherence, rather than letting the generator's defaults stand.

---

## 3. The multi-agent build workflow

With the contracts locked, the leaf work was split across **8 build agents running
in parallel**, each owning a slice and each compiling only against `types.ts` /
`config.ts` / `format.ts` / `globals.css`:

1. **Surf scoring** (`lib/surf.ts`) — with live web research into NJ summer surf
   behavior to calibrate the thresholds (see [07-surf-scoring.md](07-surf-scoring.md)
   for the scoring model and its sources).
2. **Data layer + API routes** — `lib/data/{noaa,openMeteo,stations,forecast}.ts`
   plus `app/api/forecast/route.ts` and `app/api/location/search/route.ts`.
3. **SMS + cron** — `lib/sms.ts`, `app/api/cron/surf-alert/route.ts`.
4. **Theme provider + toggle** — `components/ThemeProvider.tsx`,
   `components/ThemeToggle.tsx`.
5. **TideChart** — `components/TideChart.tsx`, the hero continuous wavy SVG line.
6. **WeekStrip + LocationSearch** — the date strip and town search.
7. **DayDetail + HourlySurf** — the breakdown panel and the hourly surf evolution.
8. **Dashboard + hooks + page** — `components/Dashboard.tsx`, `hooks/useForecast.ts`,
   `hooks/useLocalStorage.ts`, `app/page.tsx`.

Because each agent targeted the same locked types, the modules assembled into a
working app on first integration with only mechanical glue to fix.

### 3a. Verify pass

A dedicated **verify agent** drove `next build` to green. The one real defect it
caught was a **barrel-import mismatch**: code imported from `@/lib/data` (a barrel
that didn't resolve the way the consumer expected) and was corrected to import
directly from `@/lib/data/forecast`. After that, `next build` passed.

### 3b. Design-review pass

A final **design-review agent** went through the running app and fixed genuine
bugs (not just cosmetics). These are worth remembering because they're the classic
class of error that unit-less "looks fine" testing misses:

| Bug | Symptom | Root cause / fix |
| --- | --- | --- |
| `compass()` returned `undefined` on negative bearings | Wind/swell direction blank for some headings | The bearing→compass math didn't normalize negative degrees into `0–359` before indexing. Fixed in `format.ts`. |
| `clockTime()` produced `"5:NaN"` | Garbled "Highest at"/tide times on minute-less timestamps | A timestamp with no minute component yielded `NaN` minutes; the formatter now handles missing minutes. |
| `WeekStrip` arrow keys hijacked Cmd/Alt shortcuts | Left/right day nav stole browser/OS keyboard shortcuts | Arrow-key handler now ignores events carrying modifier keys (Cmd/Alt), so day navigation only fires on bare arrows. |
| Janky first-mount auto-scroll "fly-in" | All three horizontal scrollers visibly snapped/flew on first paint | First-mount auto-scroll positioning was removed/neutralized so the scrollers don't animate into place. |

That `compass()` and `clockTime()` both lived in `format.ts` — and were fixable in
one place — is the payoff of the contracts-first approach: there was exactly one
implementation of each to repair.

---

## 4. Live verification

The build was not declared done on a green compile alone. It was verified against
the **real upstream APIs** and rendered in a **real browser**:

- **Forecast endpoint, live for Stone Harbor:** `/api/forecast` returned
  **15 days**, **360 hourly tide points**, and **57 tide extremes** — the expected
  shape for a `PAST_DAYS=7` + `FORECAST_DAYS=7` (~15-day) window with hourly tide
  heights for the smooth curve plus labeled hi/lo extremes.
- **Both themes screenshotted via Playwright at iPhone size** — the warm "Sun-Faded"
  light theme and the "Golden Hour" dark theme, captured at mobile width so the
  centered `max-w-[560px]` column and the PWA layout were validated as they'd
  actually appear added-to-home-screen.

This is the level of verification to repeat whenever the data layer or design
system changes: hit `/api/forecast` and confirm the counts; screenshot both themes
on a phone-sized viewport.

---

## 5. Next.js 16 / React 19 / Tailwind v4 gotchas

> **Read the bundled docs, not your memory.** Next.js 16 ships its own `AGENTS.md`
> that explicitly warns it differs from training data, and the *real* docs live in
> `node_modules/next/dist/docs` (verified present in the repo: `01-app`, `02-pages`,
> `03-architecture`, `04-community`, `index.md`). When something behaves
> unexpectedly, that directory is the authority — not general Next.js knowledge,
> which is mostly pre-16. This single habit prevented most of the gotchas below
> from becoming bugs.

### 5.1 Request APIs are async — you must `await`

In Next.js 16, the per-request inputs are **asynchronous**:

- `params`
- `searchParams`
- `headers()`
- `cookies()`

```ts
// Next.js 16: these are Promises — await them.
export async function GET(req: Request, ctx: RouteContext<'/api/...'>) {
  const { id } = await ctx.params;        // params is async
  const h = await headers();              // headers() is async
  const c = await cookies();              // cookies() is async
  // ...
}
```

Forgetting the `await` is the most common Next.js 16 trap: in older versions these
were synchronous, so any copied-in pattern that reads `params.id` directly will be
wrong. Treat *every* request input as a promise.

### 5.2 Route handlers: `route.ts`, exporting verbs, **not cached by default**

API endpoints are `route.ts` files exporting HTTP-verb functions (`GET`, `POST`,
…) — there is no `api/` pages-style handler. Critically, **route handlers are not
cached by default** in Next.js 16. SurfCast relies on this in two opposite ways:

- **Upstream caching is opt-in and explicit.** The forecast route caches the NOAA
  and Open-Meteo responses at the `fetch` layer with
  `next: { revalidate: UPSTREAM_REVALIDATE }` (1800s / 30 min). That's a deliberate
  choice on the *outbound* fetches, not a route-level default.

  ```ts
  const res = await fetch(url, { next: { revalidate: 1800 } }); // 30-min upstream cache
  ```

- **The cron route opts out of caching entirely** with
  `export const dynamic = 'force-dynamic'`, because it must run fresh every
  invocation (auth check + live forecast + per-subscriber threshold). See
  [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).

  ```ts
  export const dynamic = 'force-dynamic';
  ```

If you ever *want* a route fully static, that's `export const dynamic = 'force-static'`
— but for SurfCast the data is time-sensitive, so the model is "cache the upstream
fetches, keep the route dynamic."

> Related model detail: the API times are **local-naive ISO strings** already in
> the spot's timezone, so the first 10 characters are the local date key. The data
> layer buckets hourly rows by that key. This isn't a Next.js gotcha per se, but
> it's the assumption every route and component depends on.

### 5.3 Tailwind v4 is CSS-first — `@theme inline` + `@custom-variant`

There is **no `tailwind.config`**. The design system is authored entirely in
`globals.css`:

```css
@import "tailwindcss";

/* dark applies when .dark is on the element or any ancestor */
@custom-variant dark (&:where(.dark, .dark *));

:root {
  /* light "Sun-Faded" tokens: --bg, --surface, --text, --primary, --tide, ... */
}
.dark {
  /* "Golden Hour" overrides for the same variable names */
}

@theme inline {
  /* map CSS vars -> Tailwind utility tokens */
  --color-bg: var(--bg);
  --color-surface: var(--surface);
  --color-text: var(--text);
  --color-tide: var(--tide);
  /* ...etc -> bg-bg, bg-surface, text-text, text-tide, text-good/fair/poor, ... */
}
```

The crucial property of `@theme inline`: because the utilities resolve to
`var(--…)` at runtime, **flipping the `.dark` class re-themes the whole app live**
— light↔dark is just a class toggle, no rebuild, no component changes. This is
exactly why the big warm-aesthetic pivot was "mostly CSS-var work": the component
tree never had to be rewritten, only the variable values behind the tokens. The
internal theme ids stay `"sunrise"`/`"deeptide"` for `ThemeProvider`/bootstrap/
config even though they now render as Sun-Faded / Golden Hour — **do not rename
them.**

Custom utilities (`glass`/`glass-strong`, `tide-glow`, `tabular`, `no-scrollbar`,
`edge-fade-x`) and the film-grain overlay (`body::after`, SVG `fractalNoise`) all
live in this same CSS-first file. There's also a `--surface-solid` opaque token
for popovers so dropdowns don't show through.

### 5.4 Anti-flash theme bootstrap

To avoid a wrong-theme flash on first paint, `layout.tsx` runs a **synchronous
`<script>`** that sets the theme class on the document *before* paint (auto-picks
by local hour — sunrise 06:00–19:00, else the dark theme — or honors the saved
`surfcast.theme`). A synchronous inline script is the standard React/Next pattern
for this; it must run before hydration, not in an effect, or the flash returns.

### 5.5 Turbopack is the default bundler

Next.js 16 uses **Turbopack by default** — no opt-in flag. Generally invisible, but
worth knowing when debugging build behavior or reading the docs, since some older
webpack-specific guidance no longer applies.

### 5.6 `middleware` → `proxy`

Next.js 16 **renamed middleware to `proxy`**. SurfCast doesn't currently use one,
but if you reach for edge middleware, the file/convention is `proxy`, not
`middleware` — old tutorials will steer you wrong.

### 5.7 `manifest.ts` is served at `/manifest.webmanifest`

The PWA manifest is generated by `src/app/manifest.ts` and Next serves it at
**`/manifest.webmanifest`** (not `/manifest.json`). Link/reference that path. This
is what makes add-to-home-screen work as a PWA (the whole point — SurfCast is a
PWA, not a native iOS app).

### 5.8 Other Next.js 16 specifics that mattered

- **`revalidateTag` now takes a second `cacheLife` argument.** If you wire
  tag-based revalidation, the single-arg form is outdated.
- **`cacheLife` / `cacheTag` are stable** (no longer experimental) — safe to use.
- **`RouteContext` / `PageProps` global type helpers are generated by `next typegen`.**
  Don't hand-write route-context types; let typegen produce them and import the
  generated globals.

---

## 6. Lessons to carry forward

- **Lock the contracts (`types.ts`, `config.ts`, `format.ts`, the CSS tokens)
  before parallelizing.** It's what let 8 agents build simultaneously without
  integration chaos, and what made the review-pass bug fixes one-liners.
- **Centralize formatting/date math.** `compass()` and `clockTime()` bugs were
  fixed once because there was one implementation each.
- **Verify against live APIs and a real browser**, not just a green compile:
  forecast counts (15 / 360 / 57) and Playwright phone-sized screenshots of both
  themes.
- **For Next.js 16, trust `node_modules/next/dist/docs`, not your training data.**
  Async request APIs, uncached route handlers, CSS-first Tailwind, Turbopack,
  `proxy`, and `/manifest.webmanifest` are all places where the old mental model is
  actively wrong.

> General context (not project-specific): "App Router," server components, and
> file-based routing are broad Next.js concepts; the *version-specific* behaviors
> above (async `params`/`headers`/`cookies`, the `middleware`→`proxy` rename, the
> two-arg `revalidateTag`) are the ones verified for **this** Next.js 16 build and
> are what differ from most existing material online.
