# Data Sources & APIs — The Bible

> Everything SurfCast knows about the ocean and the sky comes from **four free, no-API-key
> public endpoints**: NOAA CO-OPS (tides + nearest-station lookup) and three Open-Meteo
> services (Marine, Forecast, Geocoding). This document is the canonical reference for each:
> the exact base URL, every parameter we pass, the response shape, units, time semantics,
> caching, the 15-day window, and the values we validated live on **2026-06-11** for
> Stone Harbor, NJ.

All four providers are **keyless and free**. Nothing in this file is a secret; every example
URL below is copy-pasteable into a browser or `curl` as-is. This is deliberate — the whole
point of choosing these sources was to avoid credential management for read data. (The only
secrets in the app are Twilio + Supabase + the cron secret; see
[10-environment-and-secrets.md](10-environment-and-secrets.md) and
[09-supabase.md](09-supabase.md).)

The code that calls these endpoints lives in `src/lib/data/`:
`noaa.ts` (tides), `openMeteo.ts` (marine + weather), `stations.ts` (nearest-station), and
`forecast.ts` (the assembler that fans out to all of them in parallel and returns one unified
`ForecastBundle`). See [04-architecture.md](04-architecture.md)
for how those modules wire together.

---

## Table of contents

1. [Cross-cutting conventions](#1-cross-cutting-conventions) — window, units, time, caching
2. [NOAA CO-OPS — Tides](#2-noaa-co-ops--tides)
3. [NOAA mdapi — Nearest tide station](#3-noaa-mdapi--nearest-tide-station)
4. [Open-Meteo Marine — Waves & sea temperature](#4-open-meteo-marine--waves--sea-temperature)
5. [Open-Meteo Forecast — UV, air, wind](#5-open-meteo-forecast--uv-air-wind)
6. [Open-Meteo Geocoding — Town search](#6-open-meteo-geocoding--town-search)
7. [The Celsius trap and other gotchas](#7-the-celsius-trap-and-other-gotchas)
8. [Quick reference card](#8-quick-reference-card)

---

## 1. Cross-cutting conventions

These rules apply to **every** data source. Read them once; they explain why the per-endpoint
sections look the way they do.

### 1.1 The 15-day window (`PAST_DAYS` / `FORECAST_DAYS`)

SurfCast shows a rolling window centered on *today*: **7 days behind, 7 days ahead** (plus the
current day), for a **~15-day** span. The constants live in `src/lib/config.ts`:

| Constant | Value | Meaning |
| --- | --- | --- |
| `PAST_DAYS` | `7` | History fetched (so you can see how a swell built) |
| `FORECAST_DAYS` | `7` | Future fetched |

**Why 7 forward and not more?** Marine wave models are only reliable about **7 days out** —
beyond that, swell forecasts degrade into noise. We deliberately don't ask for a 16-day marine
forecast we couldn't trust. The past week is kept so the tide line and the WeekStrip can show
recent context (the wavy SVG flows past → future).

Open-Meteo accepts `past_days` and `forecast_days` directly. NOAA has no such param, so for
tides we compute explicit `begin_date` / `end_date` (see §2.2).

### 1.2 Units — US everywhere

Connor is in NJ and wants US units: **feet / Fahrenheit / mph**. We push the unit choice into
the request wherever the API supports it, so we get the numbers back already converted:

| Quantity | Unit we request | How |
| --- | --- | --- |
| Tide height | feet (MLLW) | NOAA `units=english`, `datum=MLLW` |
| Wave height | feet | Open-Meteo Marine `length_unit=imperial` |
| Air temp | °F | Open-Meteo Forecast `temperature_unit=fahrenheit` |
| Wind speed | mph | Open-Meteo Forecast `wind_speed_unit=mph` |
| **Sea surface temp** | **°C (!)** | **Not unit-configurable on Marine — convert in code** |

The one exception is the **sea surface temperature**, which Open-Meteo Marine returns in
**Celsius regardless** of `length_unit`. We convert with `F = C * 9/5 + 32` in `openMeteo.ts`.
This is the single most important gotcha in the whole data layer — see §7.

### 1.3 Time semantics — local-naive ISO strings

This is subtle and worth internalizing, because the entire date-bucketing logic depends on it.

- We always pass `time_zone=lst_ldt` (NOAA) and `timezone=<spot tz>` (Open-Meteo) so every
  timestamp comes back **already in the surf spot's local time**.
- Open-Meteo hourly timestamps look like `"2026-06-11T05:00"` — **no `Z`, no offset**. They are
  **local-naive**: the clock time at the spot, with the zone implied, not stamped.
- Because of that, **the first 10 characters of any timestamp are the local date key**
  (`"2026-06-11"`). The forecast assembler buckets every hourly row into a day by slicing
  `time.slice(0, 10)` — no timezone math, no `Date` parsing, no off-by-one at midnight. This is
  why `parseLocal()` / `dateKey()` in `src/lib/format.ts` treat the strings as wall-clock.

> **Do not** feed these strings into `new Date(...)` expecting UTC. They are wall-clock at the
> beach. If you ever switch a provider param away from local time, the day buckets will smear
> across midnight and the WeekStrip will mislabel days.

### 1.4 Caching — `revalidate: 1800`

Every upstream `fetch` in the data layer uses Next.js 16 fetch caching:

```ts
fetch(url, { next: { revalidate: UPSTREAM_REVALIDATE } }); // UPSTREAM_REVALIDATE = 1800
```

`UPSTREAM_REVALIDATE = 1800` seconds = **30 minutes**. The server caches each upstream response
for half an hour, so a burst of dashboard loads collapses to one NOAA hit + one Open-Meteo hit
per spot per 30 min. This is plenty fresh for tide/marine data (which these models update on the
order of hours) and keeps us comfortably inside the providers' fair-use posture. Remember: in
Next.js 16, route handlers are **not** cached by default, so this per-`fetch` directive is what
actually does the caching — not the route.

### 1.5 No keys, ever

None of the four endpoints require authentication. We *do* send a courtesy
`application=surfcast` identifier to NOAA (it asks callers to identify themselves), but that is
not a credential and carries no value. **Never** add an API key to these calls; if a future
version needs one (e.g. a paid marine model), document it in
[10-environment-and-secrets.md](10-environment-and-secrets.md), not here.

---

## 2. NOAA CO-OPS — Tides

The tide curve and the labeled highs/lows both come from NOAA's CO-OPS (Center for Operational
Oceanographic Products and Services) **datagetter** API. Code: `src/lib/data/noaa.ts`.

### 2.1 Base URL

```
https://api.tidesandcurrents.noaa.gov/api/prod/datagetter
```

### 2.2 Parameters

We make **two** calls to this same endpoint per spot, differing only in `interval`: one for the
**smooth hourly curve** and one for the **labeled extremes** (the H/L tags on the chart).

| Param | Value | Notes |
| --- | --- | --- |
| `product` | `predictions` | Tide *predictions* (astronomical), not observed water level |
| `application` | `surfcast` | Courtesy caller ID (NOAA requests this); not a key |
| `datum` | `MLLW` | Mean Lower Low Water — the standard tide reference; 0 ft = MLLW |
| `station` | `<ID>` | Default `8535581` (Stone Harbor, Great Channel, NJ) |
| `time_zone` | `lst_ldt` | Local Standard / Local Daylight time → local-naive output |
| `units` | `english` | Feet (vs `metric` = meters) |
| `format` | `json` | (also supports `xml`, `csv`) |
| `begin_date` | `YYYYMMDD` | Window start = today − `PAST_DAYS` |
| `end_date` | `YYYYMMDD` | Window end = today + `FORECAST_DAYS` |
| `interval` | `h` **or** `hilo` | `h` = hourly heights (curve); `hilo` = labeled extremes |

- **`interval=h`** → one sample per hour. These build the **continuous wavy SVG line**
  (`tideCurve` / `tideSamples`).
- **`interval=hilo`** → only the high/low turning points, each tagged `type: "H" | "L"`. These
  become the **labeled extremes** (`tideExtremes`) — the "H 4.9 ft 5:55 PM" callouts and the day
  tide times in the detail panel.

> **Date format quirk:** `begin_date` / `end_date` are bare `YYYYMMDD` (no dashes) — unlike the
> dashed local-naive ISO strings Open-Meteo returns. Don't confuse the two formats.

### 2.3 Response shape

```jsonc
{
  "predictions": [
    { "t": "2026-06-11 05:11", "v": "3.905", "type": "H" },
    { "t": "2026-06-11 11:24", "v": "0.182", "type": "L" },
    { "t": "2026-06-11 17:55", "v": "4.914", "type": "H" }
  ]
}
```

| Field | Meaning | Type in payload |
| --- | --- | --- |
| `t` | Local timestamp `"YYYY-MM-DD HH:MM"` (space-separated, local time) | string |
| `v` | Height in **feet** above MLLW | **string** — parse to number |
| `type` | `"H"` (high) or `"L"` (low) — **present only when `interval=hilo`** | string |

Notes that bit us once and will bite again:

- **`v` is a string.** Always `parseFloat`/`Number` it before charting or comparing.
- **`type` only exists on the `hilo` call.** The hourly (`interval=h`) rows have no `type`.
- The `t` separator is a **space**, not a `T`. NOAA's format differs from Open-Meteo's ISO.
  `parseLocal()` in `format.ts` normalizes both. The minute portion is always present here; the
  historical `clockTime()` "5:NaN" bug came from *other* timestamps lacking minutes (fixed in the
  design-review pass), but treat any minute-less time defensively.
- On error NOAA returns `{ "error": { "message": "..." } }` instead of `predictions`. Code
  should check for the `predictions` array before mapping.

These rows map to the shared types in `src/lib/types.ts`:
`TideSample { time, height }` (from `interval=h`) and
`TideExtreme { time, height, type: "H" | "L" }` (from `interval=hilo`).

### 2.4 Validated sample (Stone Harbor, station 8535581, Jun 11 2026)

| Type | Height | Local time |
| --- | --- | --- |
| H | 3.905 ft | 05:11 |
| L | 0.182 ft | 11:24 |
| H | 4.914 ft | 17:55 |

Full-day height range ran roughly **−0.2 ft to 5.7 ft**. A live `/api/forecast` call for Stone
Harbor returned **360 hourly tide points** and **57 extremes** across the 15-day window — exactly
what you'd expect (~24 hourly samples/day × 15 ≈ 360; ~3–4 extremes/day × 15 ≈ 57).

### 2.5 Copy-pasteable examples

Hourly curve (`interval=h`):

```
https://api.tidesandcurrents.noaa.gov/api/prod/datagetter?product=predictions&application=surfcast&datum=MLLW&station=8535581&time_zone=lst_ldt&units=english&format=json&interval=h&begin_date=20260604&end_date=20260618
```

Labeled extremes (`interval=hilo`):

```
https://api.tidesandcurrents.noaa.gov/api/prod/datagetter?product=predictions&application=surfcast&datum=MLLW&station=8535581&time_zone=lst_ldt&units=english&format=json&interval=hilo&begin_date=20260604&end_date=20260618
```

---

## 3. NOAA mdapi — Nearest tide station

Open-Meteo will give marine/weather data for *any* lat/lon, but NOAA tides require a **station
ID**. When Connor searches an arbitrary town (§6), we need to find the closest NOAA tide-
prediction station to that town's coordinates. That's the **mdapi** (metadata API). Code:
`src/lib/data/stations.ts`.

### 3.1 Base URL

```
https://api.tidesandcurrents.noaa.gov/mdapi/prod/webapi/stations.json
```

### 3.2 Parameters

| Param | Value | Notes |
| --- | --- | --- |
| `type` | `tidepredictions` | Only stations that publish **tide predictions** (not all are usable) |

That single param returns the full catalog of tide-prediction stations. We don't filter
server-side beyond `type`.

### 3.3 Response shape & nearest-station logic

```jsonc
{
  "stations": [
    {
      "id": "8535581",
      "name": "Stone Harbor, Great Channel",
      "lat": 39.0517,
      "lng": 74.7668
      /* ...other metadata... */
    }
    /* ...hundreds more... */
  ]
}
```

We then pick the nearest station to the searched coordinates with a **haversine** great-circle
distance over every station's `lat`/`lng`, taking the minimum. The winning `id` becomes the
`Location.stationId` (and `name` → `stationName`) used for all subsequent NOAA tide calls. The
result is persisted in `localStorage` (`surfcast.location`) so a returning visit skips the
lookup.

> **Field name gotcha:** mdapi uses `lng` for longitude here, while the rest of the app and
> `Location` use `lon`. Don't typo across them.

### 3.4 Validated default

For Stone Harbor we resolve to **station `8535581` — "Stone Harbor, Great Channel, NJ"**, which
is the `DEFAULT_LOCATION` station baked into `config.ts`.

### 3.5 Copy-pasteable example

```
https://api.tidesandcurrents.noaa.gov/mdapi/prod/webapi/stations.json?type=tidepredictions
```

---

## 4. Open-Meteo Marine — Waves & sea temperature

Everything about the **water itself** — wave height, period, direction, swell vs wind-wave
breakdown, and sea-surface temperature — comes from the Open-Meteo **Marine** API. Code:
`src/lib/data/openMeteo.ts`.

### 4.1 Base URL

```
https://marine-api.open-meteo.com/v1/marine
```

### 4.2 Parameters

| Param | Value | Notes |
| --- | --- | --- |
| `latitude` | `<lat>` | Spot latitude |
| `longitude` | `<lon>` | Spot longitude |
| `hourly` | (see below) | Comma-separated hourly variables |
| `daily` | (see below) | Comma-separated daily aggregates |
| `length_unit` | `imperial` | Heights in **feet** |
| `timezone` | `<spot tz>` | Local-naive timestamps (e.g. `America/New_York`) |
| `past_days` | `7` | = `PAST_DAYS` |
| `forecast_days` | `7` | = `FORECAST_DAYS` |

**Hourly variables we request:**

```
wave_height, wave_period, wave_direction,
sea_surface_temperature,
swell_wave_height, swell_wave_period,
wind_wave_height
```

**Daily variables we request:**

```
wave_height_max, wave_period_max, wave_direction_dominant
```

The swell-vs-wind-wave split (`swell_wave_*` vs `wind_wave_height`) matters for surf quality:
groundswell (long period) surfs far better than wind-wave slop. The surf scorer
(`src/lib/surf.ts`) leans on `wave_height` + `wave_period` + wind to decide ratings; see
[07-surf-scoring.md](07-surf-scoring.md).

### 4.3 Response shape

```jsonc
{
  "latitude": 39.05,
  "longitude": -74.77,
  "timezone": "America/New_York",
  "hourly_units": {
    "wave_height": "ft",
    "wave_period": "s",
    "sea_surface_temperature": "°C"      // <-- CELSIUS, even with length_unit=imperial
  },
  "hourly": {
    "time": ["2026-06-11T00:00", "2026-06-11T01:00", /* ... */],
    "wave_height": [1.8, 1.9, /* ... */],
    "wave_period": [6.2, 6.4, /* ... */],
    "wave_direction": [120, 118, /* ... */],
    "sea_surface_temperature": [22.4, 22.3, /* ... */],   // Celsius
    "swell_wave_height": [1.2, 1.3, /* ... */],
    "swell_wave_period": [8.1, 8.3, /* ... */],
    "wind_wave_height": [0.9, 0.9, /* ... */]
  },
  "daily": {
    "time": ["2026-06-11", "2026-06-12", /* ... */],
    "wave_height_max": [2.3, 3.5, /* ... */],
    "wave_period_max": [9.0, 10.2, /* ... */],
    "wave_direction_dominant": [125, 130, /* ... */]
  }
}
```

The hourly block is **columnar**: parallel arrays indexed by position, where
`hourly.time[i]` corresponds to `hourly.wave_height[i]`, etc. `openMeteo.ts` zips these into
per-hour `MarineHour` objects and buckets them by `time.slice(0, 10)` (the local date key).
Heights come back in **feet** (because `length_unit=imperial`); periods in **seconds**;
directions in **degrees**.

### 4.4 Units summary

| Variable | Unit returned | Conversion needed |
| --- | --- | --- |
| `wave_height`, `swell_wave_height`, `wind_wave_height` | feet | none |
| `wave_period`, `swell_wave_period` | seconds | none |
| `wave_direction`, `wave_direction_dominant` | degrees (0–360) | none |
| **`sea_surface_temperature`** | **°C** | **`F = C * 9/5 + 32`** |

### 4.5 Validated sample (Stone Harbor, Jun 2026)

- A **swell event building Jun 14–15** to roughly **3.5 ft** — visible in `wave_height_max`
  climbing across those days.
- Water temperature ~**21–24 °C**, i.e. ~**70–75 °F** after conversion.

### 4.6 Copy-pasteable example

```
https://marine-api.open-meteo.com/v1/marine?latitude=39.0517&longitude=-74.7668&hourly=wave_height,wave_period,wave_direction,sea_surface_temperature,swell_wave_height,swell_wave_period,wind_wave_height&daily=wave_height_max,wave_period_max,wave_direction_dominant&length_unit=imperial&timezone=America/New_York&past_days=7&forecast_days=7
```

---

## 5. Open-Meteo Forecast — UV, air, wind

The **sky** — UV index, air temperature, and wind — comes from the standard Open-Meteo
**Forecast** API (a different host from Marine). Code: `src/lib/data/openMeteo.ts` (same module,
second call).

### 5.1 Base URL

```
https://api.open-meteo.com/v1/forecast
```

### 5.2 Parameters

| Param | Value | Notes |
| --- | --- | --- |
| `latitude` | `<lat>` | Spot latitude |
| `longitude` | `<lon>` | Spot longitude |
| `hourly` | (see below) | Comma-separated hourly variables |
| `daily` | (see below) | Comma-separated daily aggregates |
| `temperature_unit` | `fahrenheit` | Air temp in **°F** |
| `wind_speed_unit` | `mph` | Wind in **mph** |
| `timezone` | `<spot tz>` | Local-naive timestamps |
| `past_days` | `7` | = `PAST_DAYS` |
| `forecast_days` | `7` | = `FORECAST_DAYS` |

**Hourly variables:**

```
uv_index, temperature_2m,
wind_speed_10m, wind_direction_10m, wind_gusts_10m
```

**Daily variables:**

```
uv_index_max, temperature_2m_max, temperature_2m_min
```

`wind_speed_10m` + `wind_direction_10m` feed both the surf scorer (offshore/onshore logic
around `COAST_FACING_DEG`) and the day detail. `uv_index` drives the 0–11 UV severity readout.

> **Wind temperature units actually convert at the API.** Unlike Marine's sea temp, the Forecast
> API honors `temperature_unit=fahrenheit` and `wind_speed_unit=mph`, so air temp and wind come
> back already in US units. **Only Marine's `sea_surface_temperature` needs manual conversion.**

### 5.3 Response shape

```jsonc
{
  "timezone": "America/New_York",
  "hourly_units": {
    "uv_index": "",
    "temperature_2m": "°F",
    "wind_speed_10m": "mp/h"
  },
  "hourly": {
    "time": ["2026-06-11T00:00", /* ... */],
    "uv_index": [0.0, 0.0, /* ...peaks ~7-8 midday... */],
    "temperature_2m": [68.2, 67.9, /* ... */],
    "wind_speed_10m": [6.1, 5.8, /* ... */],
    "wind_direction_10m": [200, 210, /* ... */],
    "wind_gusts_10m": [9.0, 8.7, /* ... */]
  },
  "daily": {
    "time": ["2026-06-11", /* ... */],
    "uv_index_max": [7.6, 8.1, /* ... */],
    "temperature_2m_max": [78.0, 80.2, /* ... */],
    "temperature_2m_min": [62.0, 63.5, /* ... */]
  }
}
```

Same **columnar / parallel-array** structure as Marine; zipped into `WeatherHour` objects and
bucketed by the date-key slice. Maps onto `DayForecast.uvMax`, `airTempMax`, `airTempMin`, and
the per-hour wind/UV used by `HourlySurf`.

### 5.4 Units summary

| Variable | Unit returned | Conversion |
| --- | --- | --- |
| `uv_index`, `uv_index_max` | unitless index (0–11+) | none |
| `temperature_2m`, `temperature_2m_max/min` | °F | none (requested) |
| `wind_speed_10m`, `wind_gusts_10m` | mph | none (requested) |
| `wind_direction_10m` | degrees (0–360) | none |

### 5.5 Validated sample (Stone Harbor, Jun 2026)

- **UV peaks ~7–8 midday** — solidly into the "high" band on the 0–11 scale we render.

### 5.6 Copy-pasteable example

```
https://api.open-meteo.com/v1/forecast?latitude=39.0517&longitude=-74.7668&hourly=uv_index,temperature_2m,wind_speed_10m,wind_direction_10m,wind_gusts_10m&daily=uv_index_max,temperature_2m_max,temperature_2m_min&temperature_unit=fahrenheit&wind_speed_unit=mph&timezone=America/New_York&past_days=7&forecast_days=7
```

---

## 6. Open-Meteo Geocoding — Town search

When Connor types a town name into the search box (`LocationSearch.tsx`), we resolve it to
coordinates with the Open-Meteo **Geocoding** API, then run the §3 nearest-station lookup on the
result. Code path: `src/app/api/location/search/route.ts` → geocoding.

### 6.1 Base URL

```
https://geocoding-api.open-meteo.com/v1/search
```

### 6.2 Parameters

| Param | Value | Notes |
| --- | --- | --- |
| `name` | `<query>` | The typed town/place name |
| `count` | `8` | Cap results to 8 for the dropdown |
| `language` | `en` | English place names |
| `format` | `json` | |

### 6.3 Response shape

```jsonc
{
  "results": [
    {
      "name": "Stone Harbor",
      "latitude": 39.0537,
      "longitude": -74.7646,
      "country": "United States",
      "admin1": "New Jersey",
      "timezone": "America/New_York"
      /* ...id, population, etc... */
    }
    /* ...up to 8... */
  ]
}
```

Each result carries `latitude`, `longitude`, **and `timezone`** — which is exactly what we need:
the timezone feeds the Open-Meteo `timezone=` param for that spot, and the lat/lon feed both
Open-Meteo and the nearest-station lookup. These map to the `PlaceResult` type and ultimately
build a full `Location { name, lat, lon, stationId, stationName?, timezone }`.

> **Empty queries:** when `name` is blank/too short, the API may omit `results` entirely (no
> `results` key) rather than returning `[]`. Handle the missing key, not just an empty array.

### 6.4 Copy-pasteable example

```
https://geocoding-api.open-meteo.com/v1/search?name=Stone%20Harbor&count=8&language=en&format=json
```

---

## 7. The Celsius trap and other gotchas

A consolidated list of the things that will quietly produce wrong numbers if you forget them.

### 7.1 Sea surface temperature is Celsius (the big one)

Open-Meteo **Marine** returns `sea_surface_temperature` in **°C even when
`length_unit=imperial`** — because `length_unit` governs *lengths* (wave heights), not
temperatures, and Marine has no temperature-unit param. We convert in `openMeteo.ts`:

```ts
const tempF = celsius * 9 / 5 + 32;
```

If a water-temp readout ever shows ~22 instead of ~72, this conversion was skipped. (By contrast,
the **Forecast** API's air temp *does* honor `temperature_unit=fahrenheit` — only Marine's sea
temp is the exception.)

### 7.2 Local-naive times, not UTC

All timestamps are wall-clock at the spot (`"2026-06-11T05:00"`, no `Z`). The first 10 chars are
the date key. Never `new Date()` them as UTC, or day buckets smear across midnight. (§1.3)

### 7.3 NOAA `v` is a string; `t` uses a space

Tide `v` (height) is a **string** — parse it. NOAA's `t` separator is a **space**
(`"2026-06-11 05:11"`), unlike Open-Meteo's `T`. `parseLocal()` normalizes both.

### 7.4 `type` only on the `hilo` call

The hourly tide call (`interval=h`) rows have **no** `type` field; only `interval=hilo` tags
H/L. Two separate NOAA calls, two different shapes.

### 7.5 mdapi says `lng`, the app says `lon`

The nearest-station response uses `lng`; the rest of the codebase uses `lon`. Easy to fat-finger.

### 7.6 Missing keys vs empty arrays

Geocoding may omit `results`, and NOAA may return an `error` object instead of `predictions`.
Check for presence, not just length.

### 7.7 Don't out-run the marine model

`FORECAST_DAYS = 7`. Wave forecasts past ~7 days are unreliable; don't bump this expecting
trustworthy swell data. The past side (`PAST_DAYS = 7`) is free history and safe to keep.

### 7.8 Caching is per-`fetch`, not per-route

In Next.js 16, route handlers aren't cached by default. The 30-minute freshness comes entirely
from `next: { revalidate: 1800 }` on each upstream `fetch`. Remove it and you'll hammer NOAA /
Open-Meteo on every dashboard load.

---

## 8. Quick reference card

| Source | Base URL | Gives us | Units (as returned) | Key params |
| --- | --- | --- | --- | --- |
| **NOAA datagetter** | `api.tidesandcurrents.noaa.gov/api/prod/datagetter` | Tide curve + H/L extremes | feet (MLLW), local time | `product=predictions`, `datum=MLLW`, `interval=h`\|`hilo`, `time_zone=lst_ldt`, `units=english` |
| **NOAA mdapi** | `api.tidesandcurrents.noaa.gov/mdapi/prod/webapi/stations.json` | Nearest tide station | lat/`lng` | `type=tidepredictions` |
| **Open-Meteo Marine** | `marine-api.open-meteo.com/v1/marine` | Waves, swell, **sea temp** | ft, s, deg, **°C (temp!)** | `length_unit=imperial`, `timezone`, `past_days`/`forecast_days` |
| **Open-Meteo Forecast** | `api.open-meteo.com/v1/forecast` | UV, air temp, wind | index, °F, mph, deg | `temperature_unit=fahrenheit`, `wind_speed_unit=mph`, `timezone` |
| **Open-Meteo Geocoding** | `geocoding-api.open-meteo.com/v1/search` | Town → lat/lon/tz | — | `name`, `count=8`, `language=en` |

**Constants** (`src/lib/config.ts`): `PAST_DAYS = 7`, `FORECAST_DAYS = 7`,
`UPSTREAM_REVALIDATE = 1800` (30 min). **Default station:** `8535581` (Stone Harbor, Great
Channel, NJ). **All keyless. All free.** Convert **only** sea-surface temp from °C to °F.

---

*See also:* [04-architecture.md](04-architecture.md) (how these feed
the `ForecastBundle`), [07-surf-scoring.md](07-surf-scoring.md) (what we do with waves + wind),
[10-environment-and-secrets.md](10-environment-and-secrets.md) (the secrets these endpoints
pointedly do *not* need).
