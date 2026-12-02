# Timeline & Changelog — The SurfCast Initialization

> Everything in this document happened on a single day: **2026-06-11**. This is the story of how SurfCast went from "let's build a surf tracker" to a working PWA with a warm, sun-faded design and a secret-gated SMS alert pipeline — told twice: once as a **narrative** you can read top to bottom, and once as a **versioned changelog** you can scan.

SurfCast is a personal surf + tide + marine-weather tracker for Connor Rydel (iOS/mobile dev who surfs Stone Harbor, NJ). The guiding posture from the start was **"take the reins, build it, then iterate"** — everything negotiable, with one non-negotiable: Connor cares a *lot* about design taste (warm/analog, not sleek/techy). That tension — speed of building versus depth of taste — is the spine of this whole timeline.

For the surrounding detail on any topic below, cross-link to the sibling docs: the data layer in [05-data-sources-and-apis.md](05-data-sources-and-apis.md), the scoring in [07-surf-scoring.md](07-surf-scoring.md), the look in [06-design-system.md](06-design-system.md), the SMS/cron pipeline in [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md), and the database in [09-supabase.md](09-supabase.md).

---

## The Narrative

### Act 1 — Groundwork

Before a single line of app code, the day opened with reconnaissance and a hard requirement: **every data source had to be free and keyless, and proven live** — not assumed from documentation.

- `~/Development` was confirmed as Connor's dev folder; the deployable repo would live at `/Users/connorrydel/Development/surfcast`, with this MEMORIES folder kept deliberately *outside* the repo at `/Users/connorrydel/Development/surfcast-MEMORIES` so it never deploys.
- All three free APIs were validated **live** for Stone Harbor:
  - **NOAA CO-OPS** for tides — and the nearest station was identified as **`8535581` = "Stone Harbor, Great Channel, NJ"**. A sample tide set was captured for that day (a high of ~3.9 ft at 05:11, a low of ~0.18 ft at 11:24, a high of ~4.9 ft at 17:55).
  - **Open-Meteo Marine** for waves and ocean temperature (with the now-famous gotcha that `sea_surface_temperature` returns in **Celsius** and must be converted to Fahrenheit).
  - **Open-Meteo Forecast** for UV, air temperature, and wind.
- The stack was chosen: **Next.js + Vercel + Twilio + Open-Meteo + NOAA**. A PWA (add-to-home-screen), not a native iOS app.

### Act 2 — Two design questions

Rather than guessing, two decisions were put to Connor up front:

1. **Theme behavior:** auto light/dark switching by local hour. (At this point the two themes were named *Sunrise* and *Deep Tide* — names that matter later.)
2. **Alerts:** *build the SMS pipeline fully now, add real credentials later.*

Both answers shaped the architecture: the theme system had to be a runtime CSS-variable flip (not two hard-coded palettes), and the alert path had to **work without Twilio configured** — returning `{sent:false, reason}` instead of throwing.

### Act 3 — The first build

The foundation was hand-authored for coherence — the parts where consistency matters most: the shared `types.ts` contracts, `config.ts`, `format.ts` helpers, the `globals.css` design system, `layout.tsx`, the PWA `manifest.ts`, `vercel.json`, and the icon pipeline. With those contracts *locked*, a **multi-agent workflow** built the leaf modules in parallel:

> 8 build agents (surf scoring with web research; data layer + API routes; SMS + cron; theme provider + toggle; TideChart; WeekStrip + LocationSearch; DayDetail + HourlySurf; Dashboard + hooks + page) → a **VERIFY** agent that made `next build` pass → a design-**REVIEW** agent that fixed real bugs.

The verify agent fixed a barrel import (`@/lib/data` → `@/lib/data/forecast`). The review agent caught four genuine bugs:

- `compass()` returned `undefined` on negative bearings,
- `clockTime()` produced `"5:NaN"` on minute-less timestamps,
- WeekStrip arrow keys hijacked Cmd/Alt browser shortcuts,
- and a janky first-mount auto-scroll "fly-in" on all three horizontal scrollers.

The result was a working app: both themes rendering, `next build` green, and a live `/api/forecast` returning **15 days, 360 hourly tide points, and 57 extremes** for Stone Harbor. Screenshots of both themes were captured at iPhone size via Playwright.

### Act 4 — The design pivot (the heart of the story)

The first build shipped a dark **"Deep Tide"** OLED/glassmorphic *premium* look. Connor **rejected it** — too techy, too fintech, too sterile. His words: *"techno brainiac."* He handed over vintage-surf reference photos (a 60s Mustang with longboards in Kodachrome, pastel surfboards, a golden-hour surfer, a rocky shore with gulls) and a clear new direction: **warm, sun-faded, 60s/70s surf culture — analog, nostalgic, film-grain. NOT cold/neon/tech.**

The crucial engineering payoff of the earlier decisions showed up here. Because the theme system was built as a CSS-variable flip with Tailwind v4's `@theme inline`, **the components did not need to be rewritten** — the redesign was *mostly CSS-var work*. The two themes were rebuilt:

- **LIGHT → "Sun-Faded":** cream background, peach top glow, seafoam edge, warm paper cards, faded coral primary, seafoam-teal accent and tide line, butter and sepia ink.
- **DARK → "Golden Hour":** a warm dusk teal-brown with an *amber* horizon glow (not cold navy), sunset coral, faded teal, a **gold tide line** like sunset on water, warm cream text.

Fonts moved to **Fraunces** (a warm wonky serif, often italic, for the wordmark/headings/big numbers) and **DM Sans** (body/data/UI), and a **film-grain overlay** was added. Critically, the internal theme ids stayed **`sunrise`** / **`deeptide`** — they're wired into ThemeProvider, the anti-flash bootstrap, and config, so renaming them would break things. They simply *render* as Sun-Faded and Golden Hour now.

### Act 5 — The punch-list

With the vibe right, Connor ran a punch-list of concrete fixes:

- **Tide-chart label overlap** → a taller chart with height-banded labels (NOW tag → day header → high labels → curve → low labels).
- **Centered the "SurfCast" wordmark.**
- **Search dropdown rendering behind everything** → `z-50` plus an opaque `--surface-solid` popover background.
- **Added "Highest at"** (the clock time of the day's peak wave) to the overview.
- **Replaced the dead top-left wave button** with a working **alert bell** that opens the `AlertSheet` (phone input + sensitivity prefs).
- **Twilio keys** were located in `casetracker/.env` and wired in (file-to-file, without printing values — a safety classifier blocked bulk-dumping secrets across the transcript).

### Act 6 — The cell number + Supabase wiring + hardening

Finally, Connor added his cell number and asked to wire the alert store to a real database (Supabase project **"SideProjects"**). Because that project's database is shared with another app (StackMerge), SurfCast was given a **dedicated `surfcast` schema**. The work:

- Built the `surfcast.subscriptions` and `surfcast.app_config` tables, with **RLS enabled and no policies** (locked — clients can't touch tables directly).
- Routed *all* access through **`SECURITY DEFINER` RPCs**, each gated by `check_secret()` comparing a SHA-256 of `CRON_SECRET` to a stored hash.
- Rewired both the cron route and the subscribe route to talk to the DB.
- **Hardened the upsert**: the security advisor flagged a spam-insert vector, so a second migration (`surfcast_gate_upsert`) added the secret gate to the upsert RPC.
- Ran the advisor **clean** (only intentional INFO findings remain on SurfCast objects).
- **Tested the cron end-to-end** — it proved the full chain (auth → gated Supabase read → per-subscriber forecast → threshold) without sending a text, because tomorrow's score (36) was below Connor's threshold (62).

That end-to-end test is the closing image of day one: the entire pipeline working, verified, and *correctly declining to text* because the surf wasn't good enough.

---

## The Changelog

Versions here are a narrative device for this timeline — the whole sequence is one day's work — but they map cleanly onto the five real phases.

### v0.1 — Scaffold *(foundation)*

The keyless data foundation and the hand-authored integration seams.

- Confirmed `~/Development` as the dev root; established the repo at `/Users/connorrydel/Development/surfcast` and the out-of-repo MEMORIES folder.
- Validated **all three free, keyless APIs live** for Stone Harbor (NOAA tides, Open-Meteo Marine, Open-Meteo Forecast). See [05-data-sources-and-apis.md](05-data-sources-and-apis.md).
- Identified NOAA tide station **`8535581`** (Stone Harbor, Great Channel, NJ) and captured a validated sample tide set.
- Chose the stack: **Next.js + Vercel + Twilio + Open-Meteo + NOAA**; PWA, not native.
- Asked the two design questions; Connor chose **auto light/dark** and **"build SMS fully, add creds later."**
- Hand-authored the foundation: `types.ts`, `config.ts`, `format.ts`, `globals.css`, `layout.tsx`, `manifest.ts`, `vercel.json`, and the icon pipeline.

### v0.2 — First working build *(multi-agent build → verify → review)*

The app exists, both themes render, the build is green.

| Step | What happened |
| --- | --- |
| **Build** | 8 parallel agents built the leaf modules against the locked contracts (scoring, data layer + API, SMS + cron, theme provider/toggle, TideChart, WeekStrip + LocationSearch, DayDetail + HourlySurf, Dashboard + hooks + page). |
| **Verify** | A VERIFY agent made `next build` pass; fixed a barrel import `@/lib/data` → `@/lib/data/forecast`. |
| **Review** | A design-REVIEW agent fixed four real bugs (see below). |

Bugs fixed by the review agent:

- `compass()` returned `undefined` on **negative bearings**.
- `clockTime()` produced `"5:NaN"` on **minute-less timestamps**.
- WeekStrip arrow keys **hijacked Cmd/Alt** shortcuts.
- A janky first-mount **auto-scroll "fly-in"** on all three horizontal scrollers.

Live verification: `/api/forecast` returned **15 days, 360 hourly tide points, 57 extremes**; both themes screenshotted at iPhone size via Playwright.

> ⚠️ Aesthetic at this point: a dark **"Deep Tide"** OLED/glassmorphic look — which Connor was about to reject.

### v0.3 — Warm redesign *(the pivot)*

The whole aesthetic changed; almost no component code did.

- Connor **rejected** the "Deep Tide" look as too techy/fintech/sterile (*"techno brainiac"*) and supplied vintage-surf reference photos.
- New direction: **warm, sun-faded, 60s/70s surf culture — analog, nostalgic, film-grain.**
- Rebuilt the two themes as CSS-variable palettes:
  - **LIGHT = "Sun-Faded"** (cream, peach glow, seafoam, faded coral, sepia ink).
  - **DARK = "Golden Hour"** (warm dusk teal-brown, amber horizon glow, sunset coral, **gold tide line**, warm cream text).
- Switched fonts to **Fraunces** (display) + **DM Sans** (body); added the **film-grain overlay**.
- Kept internal theme ids **`sunrise`** / **`deeptide`** (wired into ThemeProvider, bootstrap, config) — they only *render* differently.
- Because of Tailwind v4 `@theme inline` + the CSS-var architecture, this was **mostly CSS work** — components were not rewritten. Details in [06-design-system.md](06-design-system.md).

### v0.4 — Punch-list *(concrete UI fixes)*

Targeted fixes once the vibe was right.

- Fixed **tide-chart label overlap** → taller chart with height-banded labels (NOW → day header → high labels → curve → low labels).
- **Centered** the "SurfCast" wordmark.
- Fixed the **search dropdown rendering behind everything** → `z-50` + opaque `--surface-solid`.
- Added **"Highest at"** (clock time of the day's peak wave) to the overview.
- Replaced the **dead top-left wave button** with the **alert bell + `AlertSheet`** (phone + prefs).
- Located **Twilio keys** in `casetracker/.env` and wired them in (file-to-file, values never printed).

### v0.5 — Supabase alerts *(database + hardening)*

The alert store moved from env-only to a real, secured database.

- Created a **dedicated `surfcast` schema** in the shared "SideProjects" project (StackMerge shares the DB).
- Built `surfcast.subscriptions` and `surfcast.app_config`; **RLS enabled, no policies** (locked).
- Routed all access through **`SECURITY DEFINER` RPCs** gated by `check_secret()` (SHA-256 of `CRON_SECRET`).
- Rewired the **cron** and **subscribe** routes to the DB.
- **Hardened** per the security advisor: migration `surfcast_gate_upsert` closed a spam-insert vector on the upsert RPC.
- Ran the **advisor clean** (only intentional INFO findings remain on SurfCast objects).
- Seeded Connor as a subscriber (Stone Harbor, min score 62, enabled).
- **End-to-end cron test passed** without sending a text:

```json
{
  "mode": "subscriptions",
  "subscribers": 1,
  "sent": 0,
  "results": [
    { "phone": "...3686", "checked": "2026-06-12", "score": 36, "sent": false, "reason": "below-threshold" }
  ]
}
```

Full database design in [09-supabase.md](09-supabase.md); the SMS/cron flow in [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).

---

## At-a-glance summary

| Version | Phase | Headline | Net effect |
| --- | --- | --- | --- |
| **v0.1** | Scaffold | Keyless data foundation + hand-authored seams | Three live APIs, station `8535581`, locked contracts |
| **v0.2** | First build | 8-agent build → verify → review | Working app, both themes, `next build` green |
| **v0.3** | Warm redesign | Pivot to Sun-Faded / Golden Hour | New aesthetic, **components unchanged** |
| **v0.4** | Punch-list | Concrete UI fixes + alert bell | Chart labels, wordmark, dropdown, "Highest at", AlertSheet |
| **v0.5** | Supabase alerts | Dedicated schema + gated RPCs + hardening | Secured alert store, advisor clean, cron tested end-to-end |

## What's still open after day one

These carried forward past initialization (tracked in full in the roadmap doc):

- **Validate Twilio with a real send** — the `casetracker` keys may be stale; Connor can tap the bell → "Turn on alerts" to get a confirmation text.
- **Deploy to Vercel** — push the repo, set all `.env.local` vars in project settings, confirm the cron registers, then add to the iPhone home screen.
- **Iterate** — tune surf thresholds with real-world feel; build the future *Blueprint* and *Tidewatch* themes; add Twilio STOP/opt-out compliance; a per-location alert picker; Golden Hour polish; and the review agent's remaining nits.

---

> **General context (not project specifics):** semantic-versioning conventions (`vMAJOR.MINOR.PATCH`) are a widely used industry norm; the `v0.x` labels above are applied here purely as an organizing device for a single day's work, not as published releases.
