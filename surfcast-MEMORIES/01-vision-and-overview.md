# 🌊 SurfCast — Vision & Overview

> The "why" behind everything else in this folder. Read this first to understand what SurfCast
> is trying to be — then the rest of the docs explain how each piece delivers on it.

**Owner:** Connor Rydel · **Started:** 2026-06-11 · **Status:** Built & working locally; not yet deployed.

---

## What SurfCast is, in one breath

SurfCast is a **personal surf, tide, and marine-weather tracker** — a warm, sun-faded web app
that opens on a phone and answers a single question fast:

> **Is it worth paddling out?**

It pulls live tide predictions, wave heights, swell period, ocean temperature, UV, and wind for a
beach, **scores each day's surf**, and presents it all in a calm, scrollable, film-grained interface.
The hero of the screen is a single continuous **wavy tide line** you scroll through time — never a
table. And the evening before a good day, it can **text you** so you don't have to remember to check.

It is built first and foremost for **Connor**, an iOS/mobile developer who surfs **Stone Harbor, NJ**,
and it defaults to that break — but you can search any town and it will find the nearest tide station
and re-localize everything around it.

## Who it's for

- **Primary user:** Connor — one surfer, one phone, one home break, checked habitually.
- **Form factor:** a **PWA** (Progressive Web App) you add to your iPhone home screen and open in
  Chrome/Safari. It looks and feels app-like, but it is **not** a native iOS app — it deploys to
  Vercel and updates the instant you ship. (See [04-architecture.md](04-architecture.md) and
  [13-deploy-and-next-steps.md](13-deploy-and-next-steps.md).)
- **Scale:** intentionally personal. This is not a product for thousands of users; it's a sharp,
  opinionated tool tuned to one person's break, taste, and routine.

> _General context (not a project specific): a PWA is just a website that declares a web app manifest
> and meets a few criteria so a browser will offer "Add to Home Screen," giving it an icon, a splash
> screen, and a chrome-less window. SurfCast uses this instead of the App Store because it's a personal
> tool — no review queue, no native build, instant deploys._

## The problem it solves

Surf forecasting data exists everywhere, but it's **scattered and noisy**. To decide whether tomorrow
morning is worth a dawn patrol, you normally end up cross-referencing:

- a **tide chart** (when's the low? is it pushing or dropping?),
- a **swell/wave source** (how big, how long is the period — groundswell or windslop?),
- a **wind source** (offshore and clean, or onshore and blown out?),
- and a **weather/UV/water-temp source** (wetsuit or trunks? sunscreen?).

Each lives in a different app or site, each with its own units and its own visual language, and
none of them just **tells you the answer**. New Jersey makes this worse: summer surf is mostly
**0–2 ft windswell on 5–9 s periods**, with only roughly **1–3 genuinely good mornings a week** —
so most days the honest answer is "not really," and the signal you care about is rare and easy to miss.

SurfCast collapses all of that into **one screen, one verdict, one tap** — and then closes the loop by
**pushing** the good days to you instead of making you go looking. (The scoring model that produces the
verdict is documented in [07-surf-scoring.md](07-surf-scoring.md); the alert that pushes it is in
[08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).)

## Guiding principles

These are the north stars. When a future decision is ambiguous, lean on these.

### 1. Warm and analog, never sleek or techy

This is the principle Connor cares about **most**. The very first build shipped a dark, glassy,
OLED "premium fintech" look — and Connor **rejected it outright** as too cold, sterile, and
"techno brainiac." The pivot, driven by vintage-surf reference photos (a 60s Mustang beside
longboards in Kodachrome, pastel surfboards, a golden-hour surfer, a rocky shore with gulls), set
the real direction:

> **Warm, sun-faded, 60s/70s surf-culture, analog and nostalgic, with film grain — _not_ cold,
> neon, or tech.**

The whole design system exists to honor this: two warm themes — **"Sun-Faded"** (a cream, peach,
and seafoam daytime look) and **"Golden Hour"** (a dusky teal-brown with an amber horizon glow) —
a wonky warm serif (Fraunces) for headings and big numbers, and a subtle film-grain overlay over
everything. The story of that pivot, and the full palette, is in [06-design-system.md](06-design-system.md).
**Taste is a feature here, not a coat of paint.**

### 2. Phone-first

SurfCast is checked standing in a kitchen or a parking lot, on a phone, often one-handed. So the
layout is a single **centered, narrow column (~560px max)**; the primary interactions are **scroll**
(drag the tide line through time) and **tap** (pick a day). Everything is sized and spaced for a
thumb. It's a PWA precisely so it can live on the home screen and feel like an app.

### 3. "Is it worth paddling out?"

Every feature is justified by how directly it serves that one question. The app doesn't dump raw
numbers and make you interpret them — it **scores** the surf, gives it a **rating and a label**, and
shows the **reasons**. Tides are drawn as an intuitive wavy line, not a spreadsheet. The alert only
fires for days **above your threshold**. If a feature doesn't help you decide whether to grab the
board, it probably doesn't belong.

### 4. Free data, no lock-in

All forecast data comes from **free, no-API-key public sources** — NOAA for tides and Open-Meteo for
waves, ocean temperature, UV, wind, and geocoding. No paid feed, no key to rotate, no quota to babysit.
The exact endpoints, parameters, units, and validated sample data are in
[05-data-sources-and-apis.md](05-data-sources-and-apis.md).

### 5. Take the reins, then iterate

Connor's stated posture from day one was **"build it, then iterate" — everything is negotiable.**
SurfCast was built end-to-end first (a working app, both themes, a green build) and then refined
through punch-lists. Treat this folder the same way: it records what _is_, but nothing here is sacred.

## The headline feature set

| Feature | What it does | Detail doc |
|---|---|---|
| **Scrollable wavy tide line** | The hero. Tides drawn as one continuous, horizontally scrollable SVG curve flowing past → future across a ~15-day window — never a table. | [04-architecture.md](04-architecture.md) |
| **Week date strip** | Day pills on top (weekday + day number + a tiny surf-rating dot), with paging and arrow-key navigation; picking a day syncs the chart and the detail panel. | [04-architecture.md](04-architecture.md) |
| **Day breakdown** | Surf score + rating + reasons, peak wave, period, "Highest at" (clock time of the day's peak wave), water temp, UV, air hi/lo, wind, the day's tide times, and an **hourly** surf breakdown so you can watch the surf evolve. | [04-architecture.md](04-architecture.md) |
| **Surf scoring** | A pure, tuned algorithm scores each daylight hour on wave height, period, and wind, then summarizes the day into a rating (flat / poor / fair / good / epic). Calibrated so good mornings are genuinely rare. | [07-surf-scoring.md](07-surf-scoring.md) |
| **Any-location search** | Default is Stone Harbor, but search any town; it finds the nearest NOAA tide station and re-localizes everything. The choice persists across reloads. | [05-data-sources-and-apis.md](05-data-sources-and-apis.md) |
| **SMS alerts** | The evening before a good day, Twilio texts you a short plain-text verdict — fired by a daily Vercel Cron, gated by your sensitivity threshold, deduped so you're never double-texted. | [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) |
| **Two warm themes** | "Sun-Faded" (light) and "Golden Hour" (dark) auto-switch by local hour, with a manual toggle — the warm/analog aesthetic, expressed end to end. | [06-design-system.md](06-design-system.md) |

US units throughout: **feet / Fahrenheit / mph.**

## How the pieces fit — a short tour

At a glance, SurfCast is a thin client over one smart server route:

```
  Phone (PWA)
     │  scroll / tap / search / set alerts
     ▼
  Dashboard (client)  ──fetch──▶  /api/forecast  (server route)
     │                                  │
     │                                  ├─▶ NOAA CO-OPS        → tides (hi/lo + smooth hourly curve)
     │                                  ├─▶ Open-Meteo Marine  → waves, swell, ocean temp
     │                                  ├─▶ Open-Meteo Forecast → UV, air temp, wind
     │                                  └─▶ nearest-station lookup (for arbitrary towns)
     │                                  │
     │                          buildForecast(): bucket hourly rows by local date,
     │                          score the surf, assemble ONE unified ForecastBundle
     ▼                                  │
  renders the tide line,  ◀──JSON───────┘
  week strip & day detail

  ── separately, once a day ──
  Vercel Cron ──▶ /api/cron/surf-alert ──▶ reads your subscription (Supabase, secret-gated)
                                       ──▶ builds tomorrow's forecast ──▶ if score ≥ your threshold,
                                           Twilio texts you (and marks it sent, so it won't repeat)
```

The key ideas:

- **One unified bundle.** The browser makes a single call to `/api/forecast`. That server route
  fetches NOAA + Open-Meteo **in parallel**, buckets the hourly rows by local date, runs the surf
  scoring, and returns **one** `ForecastBundle` (the location, the day-by-day forecast, and the
  bundle-level tide curve + extremes for the chart). The client stays dumb and fast.
- **Local-naive time is the trick.** The APIs return times already in the **spot's** timezone as
  naive ISO strings, so the first 10 characters _are_ the local date key. That single convention is
  what lets the server bucket everything by day cleanly without timezone math.
- **Server-side caching.** Upstream responses are cached for 30 minutes so repeated checks are cheap
  and the free APIs aren't hammered.
- **Alerts are a separate, scheduled path.** A daily Vercel Cron — not the page — drives SMS. It reads
  subscriptions from a **secret-gated** Supabase schema (the browser never touches Supabase directly),
  builds tomorrow's forecast per subscriber, and texts only when the day clears your threshold.

The full architecture, file tree, and type model are in [04-architecture.md](04-architecture.md);
the data contracts in [05-data-sources-and-apis.md](05-data-sources-and-apis.md); the alert pipeline
in [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md); and the Supabase security model in
[09-supabase.md](09-supabase.md).

## What SurfCast is _not_

- **Not a native iOS app.** It's a PWA you add to your home screen. No Xcode, no App Store.
- **Not a multi-user product.** It's a personal tool tuned to one surfer and one home break.
- **Not a data table.** The whole point is to _interpret_ the data and give a verdict — the tide line
  is a drawn wave, not a grid of numbers.
- **Not sleek/techy.** That look was built first and deliberately thrown away. Warm and analog won.

## Where to go next

- The original ask, parsed into requirements → [02-original-request-and-requirements.md](02-original-request-and-requirements.md)
- The decisions and trade-offs behind it all → [03-decisions-and-tradeoffs.md](03-decisions-and-tradeoffs.md)
- The system design → [04-architecture.md](04-architecture.md)
- The design pivot story → [06-design-system.md](06-design-system.md)
- The chronological build story → [12-timeline-and-changelog.md](12-timeline-and-changelog.md)
