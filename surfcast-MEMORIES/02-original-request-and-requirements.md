# SurfCast — Original Request & Requirements Spec

This document reconstructs Connor's original ask for **SurfCast** and turns it into a clean,
numbered requirements specification: what was explicitly requested (functional), the constraints the
build had to honor (non-functional), and everything that was deliberately left open — deferred,
"negotiable later," or delegated to build-time judgment.

It is the "why we built it this way" reference. For how the pieces actually fit together, cross-link
out to the sibling docs as they appear (e.g. the design system, the data layer, Supabase, the cron).

---

## 1. The Original Request (reconstructed)

Connor — an iOS/mobile developer who surfs **Stone Harbor, NJ** — wanted a **personal** surf, tide,
and marine-weather tracker for his own use. Not a product, not multi-tenant: a single-user companion
he could glance at to decide whether tomorrow morning is worth paddling out.

The defining characteristics of the ask:

- **Tides as a single continuous wavy line, never a table.** This was the emotional center of the
  request: one flowing, horizontally scrollable curve that moves from past into future. A grid of
  numbers was explicitly *not* what he wanted.
- **A warm, analog, vintage-surf feel — taste matters a lot.** Connor cares deeply about design and
  wanted something nostalgic and sun-faded (60s/70s surf culture), explicitly **not** sleek, cold,
  neon, or "techy." (He later rejected a first dark/glassmorphic version on exactly these grounds.)
- **"Take the reins, build it, then iterate."** Connor's stated posture was to let the build proceed
  with judgment rather than spec every detail up front. Everything was framed as **negotiable** — get
  a working, tasteful app standing, then tune.
- **It should text him when surf is good.** A "good day is coming" SMS, sent the evening before, so he
  can plan the morning.
- **It's a PWA, not a native app.** Add-to-home-screen, opened in Chrome/Safari, deployed to Vercel —
  despite Connor being an iOS dev, native was explicitly out of scope.

Two design questions were posed up front, and Connor answered them:

1. **Light/dark behavior** → auto-switch by local time of day, with a manual override.
2. **SMS scope** → build the SMS pipeline *fully* now, and add the credentials later.

---

## 2. Functional Requirements

These are the capabilities Connor asked for, numbered for reference. Implementation notes point at the
relevant module so this spec stays anchored to the real codebase.

### 2.1 Tide visualization — the hero

| # | Requirement |
|---|---|
| FR-1 | Render tides as **one continuous, wavy SVG line** — never a table. |
| FR-2 | The curve is **horizontally scrollable** and flows **past → future** across a **~15-day window**. |
| FR-3 | The curve shows labeled **high/low extremes** and a **"NOW" marker** at the current moment. |
| FR-4 | Tide labels must **not overlap** — they are height-banded (NOW tag → day header → high labels → curve → low labels). |

- **Data:** NOAA CO-OPS datagetter provides both labeled extremes (`interval=hilo`) and hourly heights
  (`interval=h`) for the smooth curve, in feet (MLLW). Default station **8535581 – Stone Harbor, Great
  Channel, NJ**.
- **Component:** `TideChart.tsx` (the hero), fed by bundle-level `tideCurve` + `tideExtremes`.

### 2.2 Week date strip + day navigation

| # | Requirement |
|---|---|
| FR-5 | A **week strip** of day pills across the top, each showing weekday, day number, and a **tiny surf-rating dot**. |
| FR-6 | The strip supports **left/right paging** and **arrow-key day navigation**. |
| FR-7 | Selecting a day **syncs both** the tide chart and the day detail panel. |

- **Component:** `WeekStrip.tsx`. Arrow keys must not hijack Cmd/Alt browser shortcuts.

### 2.3 Day detail breakdown

When a day is selected, FR-8 requires a breakdown panel showing all of:

| # | Field |
|---|---|
| FR-8a | Surf **score**, **rating**, and human-readable **reasons** |
| FR-8b | **Peak wave** height |
| FR-8c | **Period** (swell period) |
| FR-8d | **"Highest at"** — the clock time of the day's peak wave |
| FR-8e | **Water temperature** (ocean / sea-surface temp) |
| FR-8f | **UV index** (0–11 severity) |
| FR-8g | **Air hi/lo** |
| FR-8h | **Wind** (speed + direction) |
| FR-8i | The day's **tide times** |

- **Component:** `DayDetail.tsx`.

### 2.4 Hourly surf evolution

| # | Requirement |
|---|---|
| FR-9 | An **hourly surf breakdown** so you can watch surf quality evolve through the day. |

- **Component:** `HourlySurf.tsx`, fed by `DayForecast.surfByHour`.

### 2.5 Ocean temperature, UV, wind, air

| # | Requirement |
|---|---|
| FR-10 | Show **ocean / sea-surface temperature** (in °F). |
| FR-11 | Show **UV index** with a 0–11 severity sense. |
| FR-12 | Show **wind** (speed in mph + compass direction). |
| FR-13 | Show **air high/low** temperatures (°F). |

- **Data:** Open-Meteo Marine (waves + sea-surface temp; SST arrives in **Celsius** and must be
  converted to °F) and Open-Meteo Forecast (UV, air temp, wind). See the data-layer doc.

### 2.6 Location search + persistence

| # | Requirement |
|---|---|
| FR-14 | Default location is **Stone Harbor**. |
| FR-15 | You can **search any town** and switch to it. |
| FR-16 | The chosen location **persists** (localStorage) and survives reload. |
| FR-17 | For an arbitrary town, the app finds the **nearest NOAA tide station**. |

- **Data:** Open-Meteo geocoding for the town; NOAA `stations.json` (type `tidepredictions`) + haversine
  for the nearest station.
- **Components/keys:** `LocationSearch.tsx`; localStorage key `surfcast.location`.

### 2.7 "Good day" SMS alerts (~6 PM the day before)

| # | Requirement |
|---|---|
| FR-18 | When a day's surf is **good enough**, send Connor an **SMS the evening before**. |
| FR-19 | Default send time is **~6 PM local** the day before. |
| FR-20 | The text is **short, plain-text** (no markdown): verdict, location, date, score, peak wave @ period, best window, water temp, UV, tide times. |
| FR-21 | Alerts are configurable from the UI: **phone**, **sensitivity** (Fair & up / Good & up / Only epic), enable/disable. |
| FR-22 | A subscriber is only texted **once per day** (dedupe), and only when the day clears their threshold. |
| FR-23 | The app **must work without Twilio configured** — a missing/broken SMS provider never breaks the app. |

- **Pipeline:** `lib/sms.ts` (Twilio, lazy import) → `composeAlert()` / `sendSurfText()`;
  `/api/cron/surf-alert` (driven by a Vercel Cron at `0 22 * * *` = 6 PM EDT); subscriptions stored in
  Supabase; `AlertSheet.tsx` for the UI; localStorage key `surfcast.alerts`.
- See the SMS/cron and Supabase docs for the full chain.

### 2.8 Units

| # | Requirement |
|---|---|
| FR-24 | US units throughout: **feet / Fahrenheit / mph**. |

---

## 3. Non-Functional Requirements

These are the constraints on *how* SurfCast had to be built — the qualities that mattered as much as
the features.

### 3.1 Data sources must be free, keyless, and cheap

| # | Requirement |
|---|---|
| NFR-1 | All weather/tide/marine data from **free** sources requiring **no API key**. |
| NFR-2 | Sources validated **live** before committing (done 2026-06-11 for Stone Harbor). |
| NFR-3 | Upstream responses **cached server-side** to stay within free-tier friendliness (30-min revalidate). |

- **Chosen sources:** NOAA CO-OPS (tides), Open-Meteo Marine (waves/SST), Open-Meteo Forecast
  (UV/air/wind), Open-Meteo geocoding. The only *paid* dependency is **Twilio** for SMS, which is
  optional and degrades gracefully (NFR tie-in with FR-23).

### 3.2 PWA on Vercel

| # | Requirement |
|---|---|
| NFR-4 | Ships as a **PWA** (add-to-home-screen, served from a web manifest at `/manifest.webmanifest`). |
| NFR-5 | Deploys to **Vercel**; alerts run on a **Vercel Cron** (Hobby tier: once-daily cron is sufficient). |
| NFR-6 | **Not** a native iOS app — opened in Chrome/Safari and pinned to the home screen. |

### 3.3 Great, warm, deliberate design

| # | Requirement |
|---|---|
| NFR-7 | The aesthetic is **warm, sun-faded, analog, 60s/70s surf culture** — nostalgic, film-grain. |
| NFR-8 | Explicitly **not** sleek/cold/neon/fintech/"techno-brainiac." (A first OLED/glassmorphic version was rejected on these grounds.) |
| NFR-9 | Light/dark themes **auto-switch by local hour** (daytime → light, else dark) with a **manual toggle**. |
| NFR-10 | Typography: a **warm wonky serif** for the wordmark/headings/big numbers + a clean sans for body/data. |

- Theme detail (the Sun-Faded / Golden Hour palettes, Tailwind v4 CSS-var mechanics, film grain, fonts)
  lives in the design-system doc. Design taste was treated as a **first-class requirement**, not a nicety.

### 3.4 Mobile-first

| # | Requirement |
|---|---|
| NFR-11 | **Mobile-first** layout — the app renders in a centered, narrow phone-width column. |
| NFR-12 | Touch targets and horizontal scrollers must feel right on a phone (no janky first-mount auto-scroll; pills should meet touch-target sizing). |

- The dashboard renders in a centered `max-w-[560px]` column; screenshots were verified at iPhone size.

### 3.5 Resilience & correctness

| # | Requirement |
|---|---|
| NFR-13 | One **unified** server endpoint (`/api/forecast`) assembles all sources into a single `ForecastBundle`, so the client makes one call. |
| NFR-14 | Times from the APIs are **local-naive ISO** (already in the spot's timezone); the first 10 chars are the local date key — bucketing must rely on this, not on UTC conversion. |
| NFR-15 | The app must not break when optional infra (Twilio, Supabase) is **absent or misconfigured**. |

---

## 4. Delegated to Judgment ("take the reins")

Connor explicitly chose **not** to specify these, delegating them to build-time judgment. They are
requirements only in the sense that *something reasonable and defensible* had to be chosen.

### 4.1 Surf scoring thresholds — the biggest judgment call

The entire **surf scoring model** was delegated. There was no spec for "what counts as good surf" — it
was researched and calibrated against the realities of NJ summer surf.

- **Goal (the one hard target):** roughly **1–3 genuinely good mornings per week** in a typical Stone
  Harbor summer — not daily, not monthly. This is the calibration anchor everything else was tuned to.
- **Delegated specifics:** the sub-score weights (wave / period / wind), the sweet-spot wave height,
  the offshore-wind geometry (Stone Harbor beach faces ~ESE; offshore wind ~WNW), the size-ceiling
  gating that keeps everyday slop out of the "good" band, and the rating cutoffs
  (flat / poor / fair / good / epic).
- **Research basis:** NJ summer averages 0–2 ft / 5–9 s windswell; best on SE swell + NW offshore wind;
  <10 s is windswell, 10–12 s is quality groundswell; beach breaks close out as size climbs.
- **Module:** `lib/surf.ts` (pure, no I/O, thresholds grouped and commented for later tuning).

> These thresholds are explicitly expected to be **re-tuned with real-world feel** — see §6.

### 4.2 Other judgment calls

- **Stack choice:** Next.js (App Router) + React + Tailwind v4 + TypeScript on Vercel, with Twilio,
  Supabase, and Open-Meteo/NOAA — selected, not dictated.
- **Forecast window:** chosen as **PAST_DAYS = 7 + FORECAST_DAYS = 7** (~15 days), bounded by marine
  models being reliable only ~7 days out.
- **Daylight window for scoring:** "best daylight hour" uses **06:00–19:00** (`DAY_START_HOUR` /
  `DAY_END_HOUR`).
- **Alert send time:** ~6 PM the day before was satisfied with cron `0 22 * * *` (22:00 UTC = 6 PM EDT),
  with a known DST caveat (5 PM in EST) deemed acceptable since surf season is EDT.
- **Theme internals:** the auto/manual theme switch boundary and the decision to keep internal theme
  ids `sunrise`/`deeptide` while re-skinning them warm.

---

## 5. Explicit Deferrals & "Negotiable Later"

Per "build it, then iterate," several items were intentionally pushed to a later pass. These are **not**
gaps in the build — they are deliberate deferrals.

| # | Deferred item | Why deferred |
|---|---|---|
| D-1 | **Validate Twilio with a real send.** | Connor chose "build SMS fully, add creds later." The wired-in keys came from another project and **may be stale** — they need a real confirmation text to prove out. |
| D-2 | **Deploy to Vercel** (push repo, set all env vars, confirm cron registers, add to iPhone home screen). | Build-first posture; deployment is the next concrete step. |
| D-3 | **Two additional themes — "Blueprint" (minimal editorial) and "Tidewatch" (instrument/dive-computer).** | Connor liked both but they were **not built**; the theme system was made extensible to allow them later. |
| D-4 | **Twilio STOP/opt-out compliance.** | Roadmap item for when SMS goes live for real. |
| D-5 | **Per-location alert picker in the UI.** | Alerts currently key off the seeded/default location; a picker is a later enhancement. |
| D-6 | **Surf threshold tuning with real-world feel.** | The model is calibrated to research; it's expected to be adjusted once Connor surfs against it. |
| D-7 | **Design polish nits** — faint selected-day band in light theme, edge-fade clipping at strip ends, WeekStrip pill width slightly under the 44pt touch target, and disabling floaty/pulse animations under reduced-motion. | Cosmetic follow-ups noted by the design review; everything functional already works. |

> Framing reminder: **everything in SurfCast was declared negotiable.** The items above are simply the
> ones consciously parked for a later iteration rather than chosen-and-shipped.

---

## 6. Acceptance Snapshot (as of 2026-06-11)

What was demonstrably true when this spec was reconstructed, mapped back to the requirements:

- ✅ **FR-1…FR-9, FR-24:** `/api/forecast` returned a full bundle for Stone Harbor — 15 days, 360
  hourly tide points, 57 extremes — feeding the wavy chart, week strip, day detail, and hourly surf.
- ✅ **NFR-1…NFR-3:** all three free/keyless APIs validated live; upstream caching in place.
- ✅ **NFR-7…NFR-10:** the warm Sun-Faded / Golden Hour themes shipped after the OLED look was
  rejected; screenshots captured at iPhone size in both themes.
- ✅ **FR-18…FR-23 (pipeline):** the full alert chain (auth → gated Supabase read → per-subscriber
  forecast → threshold → dedupe) was tested **end-to-end** without sending a text — tomorrow's score
  (36) fell below Connor's threshold (62), so `sent: false, reason: "below-threshold"`, exactly as
  designed.
- ⏳ **D-1:** a *real* Twilio send is still unproven — the one remaining gate before alerts are trusted.

---

*Sibling docs to cross-link as they land: the design system, the data layer (NOAA + Open-Meteo),
the surf-scoring model, the SMS/cron pipeline, and Supabase. This document is the requirements source
of truth; those describe the implementations that satisfy it.*
