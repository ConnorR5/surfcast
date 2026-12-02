# 🌊 SurfCast — Project Memory

> A deep, durable record of how **SurfCast** was conceived, designed, built, and wired up.
> This folder lives **outside** the deployable repo (`~/Development/surfcast`) on purpose — it is
> documentation and institutional memory, never shipped to Vercel.

**Owner:** Connor Rydel · **Created:** 2026-06-11 · **Status:** Built & working locally; not yet deployed.

---

## What is SurfCast?

A warm, sun-faded **surf + tide + marine-weather tracker** web app for Connor's home break
(**Stone Harbor, NJ**), built to open on a phone and instantly answer "is it worth paddling out?"
It charts high/low tides as **scrollable wavy lines** (not tables), breaks down hourly surf, ocean
temp, UV and wind, scores each day's surf, and **texts you the evening before a good day** via Twilio.
It's a PWA (add-to-home-screen), deployed on Vercel — not a native iOS app.

## Quick facts

| | |
|---|---|
| **Repo** | `/Users/connorrydel/Development/surfcast` |
| **Stack** | Next.js 16.2.9 (App Router) · React 19.2.4 · Tailwind v4 · TypeScript |
| **Hosting** | Vercel (PWA) |
| **Data** | NOAA CO-OPS (tides) + Open-Meteo Marine & Forecast (waves/temp/UV) — all free, no API key |
| **Default spot** | Stone Harbor, NJ — NOAA tide station `8535581` |
| **Alerts** | Twilio SMS, fired by a Vercel Cron at 6 PM the day before |
| **Alert store** | Supabase project **SideProjects** (`vigbcnztxhgwduxexkwb`), `surfcast` schema |
| **Design** | "Sun-Faded" (light) + "Golden Hour" (dark) — warm vintage surf aesthetic |

## How to read this folder

Start at the top and go in order, or jump to what you need:

1. **[01-vision-and-overview.md](01-vision-and-overview.md)** — what SurfCast is and why it exists.
2. **[02-original-request-and-requirements.md](02-original-request-and-requirements.md)** — Connor's original ask, parsed into concrete requirements.
3. **[03-decisions-and-tradeoffs.md](03-decisions-and-tradeoffs.md)** — every meaningful decision, the alternatives, and the reasoning.
4. **[04-architecture.md](04-architecture.md)** — system design, data flow, the full file tree, and the type model.
5. **[05-data-sources-and-apis.md](05-data-sources-and-apis.md)** — NOAA + Open-Meteo: exact endpoints, params, units, and sample data.
6. **[06-design-system.md](06-design-system.md)** — the themes, palettes, fonts, film grain, and the big design pivot story.
7. **[07-surf-scoring.md](07-surf-scoring.md)** — the surf-quality algorithm, thresholds, calibration, and research basis.
8. **[08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md)** — the text-alert pipeline end to end.
9. **[09-supabase.md](09-supabase.md)** — schema, the secret-gated RPC security model, and the migrations.
10. **[10-environment-and-secrets.md](10-environment-and-secrets.md)** — every env var, where it lives, and how secrets were handled.
11. **[11-build-process-and-nextjs16.md](11-build-process-and-nextjs16.md)** — how it was built (multi-agent workflow) and Next.js 16 gotchas.
12. **[12-timeline-and-changelog.md](12-timeline-and-changelog.md)** — the chronological story of the build, iteration by iteration.
13. **[13-deploy-and-next-steps.md](13-deploy-and-next-steps.md)** — how to run/deploy, open TODOs, and the roadmap.

## ⚠️ A note on secrets

These documents reference **environment variable names only** — never real secret values. Actual
credentials live in `~/Development/surfcast/.env.local` (gitignored, `chmod 600`). If you ever sync or
share this MEMORIES folder, nothing sensitive should be in it. See
[10-environment-and-secrets.md](10-environment-and-secrets.md).
