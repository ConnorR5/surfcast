# Alerts, SMS, and the Cron Pipeline

This document traces the SurfCast alert system end to end: how a forecast turns into a
short SMS, how the app talks to Twilio (and survives when Twilio is unconfigured), the
bell-and-bottom-sheet UI Connor uses to subscribe, the `/api/alerts/subscribe` route that
persists his preferences, and the nightly `/api/cron/surf-alert` job that actually decides
who gets texted. It also pins down the Vercel cron schedule and the slightly tricky
UTC/Eastern/DST timing.

For the storage layer that backs subscriptions, see [09-supabase.md](09-supabase.md).
For where every credential lives and what each env var means, see
[10-environment-and-secrets.md](10-environment-and-secrets.md).

---

## The pipeline at a glance

The whole thing is a one-way flow that runs once a day:

```
Vercel Cron (22:00 UTC / 6 PM EDT)
   │
   ▼
GET /api/cron/surf-alert  ──(auth: CRON_SECRET)──►  authorized?
   │
   ▼
read enabled subscriptions  ──►  group by unique beach
   │
   ▼
build ONE ForecastBundle per beach  ──►  find TOMORROW's DayForecast
   │
   ▼
for each subscriber on that beach:
   tomorrow.surf.score >= sub.min_score  AND  last_alerted_date != tomorrow ?
   │ yes
   ▼
composeAlert(day, location)  ──►  sendText(phone, body)  ──►  mark_alerted(phone, tomorrow)
```

Two design rules run through everything below:

1. **The app must work without Twilio or Supabase.** Every external call degrades to a
   graceful no-op that returns a `{sent:false, reason}`-shaped result instead of throwing.
   A missing credential never takes down a page render or a route handler.
2. **The browser never holds the keys.** Twilio and Supabase are only ever touched from
   server routes. The client's only job is to POST preferences to our own API.

---

## `composeAlert` — message anatomy

`composeAlert(day, location)` lives in `lib/sms.ts`. It takes a single `DayForecast` plus
the `Location` and returns a short **plain-text** string — deliberately no Markdown, no
asterisks, no links, because this is going out as an SMS, and carriers/clients render raw
text. It pulls only from data already computed upstream in the `ForecastBundle`, so it does
no I/O of its own.

The message is assembled from these parts, in order:

| Segment | Source | Notes |
| --- | --- | --- |
| Wave emoji + verdict + location | `day.surf.label` / `rating`, `location.name` | The human-readable verdict ("good", "epic", etc.) and the beach name |
| Long date + label + score | `day.date`, `day.surf.label`, `day.surf.score` | e.g. the long date, the rating label, and `score/100` |
| Peak wave @ period from direction | `day.surf` factors / peak wave + period + `compass(dir)` | Peak wave height at its period, with a compass direction like "ESE" |
| Best window | a run of consecutive well-scoring **daylight** hours | The contiguous block of good hours (06–19), not just the single peak hour |
| Water temp + UV | `day.seaSurfaceTemp`, `day.uvMax` | Water in °F (already converted from the API's Celsius), UV as a 0–11 figure |
| Tide times | `day.tideExtremes` | The high/low clock times for the day |

The "Best window" deserves a callout: rather than only reporting the single best hour, the
composer scans the daylight hours (the `DAY_START_HOUR=6` / `DAY_END_HOUR=19` band from
`config.ts`) and finds the **longest run of consecutive hours that score well**, so the
text tells Connor *when to actually paddle out*, e.g. "Best window 6–9 AM".

### Example shape

A representative alert (values illustrative) reads roughly like:

```
🌊 Good surf — Stone Harbor
Friday, June 12 · good · 71/100
Peak ~4.2 ft @ 8 s from ESE
Best window 6–9 AM
Water 72°F · UV 7
Tides: L 5:42 AM · H 11:18 AM · L 5:55 PM
```

Everything in that message is a field that already exists on the `DayForecast` /
`SurfScore` (see the KEY TYPES section of the brief) — `composeAlert` only formats and
concatenates, it never recomputes the surf.

---

## `sendText` / `sendSurfText` — and the graceful no-op

Two senders live in `lib/sms.ts`:

- **`sendText(to, body)`** — sends an arbitrary body to an explicit E.164 number.
- **`sendSurfText(body)`** — convenience wrapper that sends to the env-configured
  `ALERT_TO_NUMBER` (Connor's cell). Used by the "env" fallback mode of the cron.

Both share the same defensive contract:

- They **lazy-import** the `twilio` package, so the dependency is only loaded when a send
  actually happens — nothing about importing `lib/sms.ts` requires Twilio to be present at
  module-load time.
- If Twilio is **not configured** (any of `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`,
  `TWILIO_FROM_NUMBER` missing), they **return `{sent:false, reason}` instead of throwing.**
  The cron and the subscribe route both treat this as a normal, expected outcome — the
  pipeline keeps running, just without a delivered text.

This is what lets SurfCast run end-to-end in dev (and survive a deploy where the creds
aren't set yet) without any code paths blowing up. It also means a stale Twilio credential
(the brief notes the keys were copied from `casetracker/.env` and *may be dead*) degrades to
"no text sent" rather than a 500. See [10-environment-and-secrets.md](10-environment-and-secrets.md)
for the credential provenance and the open item to validate Twilio with a real send.

```ts
// shape (not literal source): both senders return a result, never throw on missing creds
type SendResult = { sent: true; sid: string } | { sent: false; reason: string };
```

---

## The AlertSheet UX — bell → sheet → save

The subscriber-facing UI is `components/AlertSheet.tsx`, opened by a **bell button** in the
top-left of the centered header (it replaced an earlier dead "wave" button). The bell shows
a small **green dot when alerts are enabled**, so Connor can tell at a glance whether he's
subscribed.

Tapping the bell opens a **bottom sheet** containing:

1. **Phone input** — validated and normalized to **E.164** (`+1XXXXXXXXXX`) before anything
   is saved or sent.
2. **Sensitivity segmented control** — three presets pulled from `config.ALERT_SENSITIVITY`:

   | Label | `min_score` |
   | --- | --- |
   | Fair & up | 45 |
   | Good & up | 62 |
   | Only epic | 80 |

3. **A note** clarifying the cadence: the alert is "sent ~6 PM the day before" (it tells you
   about *tomorrow's* surf).
4. **Action buttons** — **Turn on / Update / Turn off**, depending on current state.

Preferences persist two ways, so the UI stays correct and the server learns about the
change:

- Locally to **`localStorage` under `LS_ALERTS`** (`surfcast.alerts`), so the sheet
  reflects the current state across reloads and the bell's green dot is accurate.
- Remotely via a **POST to `/api/alerts/subscribe`**, which is what actually writes the
  subscription to Supabase.

The browser never talks to Supabase directly — it only ever POSTs to our own route.

---

## `/api/alerts/subscribe` — validate → upsert → confirm

This route handler turns a sheet save into a durable subscription. Its job is three steps:

1. **Validate + normalize the phone** to E.164. A bad number is rejected here, before it
   ever reaches the database.
2. **Upsert to Supabase** through the gated RPC `surfcast_upsert_subscription`, passing the
   server-side **`CRON_SECRET`** as the gate argument (`p_secret`). The secret is what
   authorizes a write at all — without it the database function refuses, which is the
   anti-spam-insert protection described in [09-supabase.md](09-supabase.md). The wrapper
   `upsertSubscription({secret, ...})` from `lib/subscriptions.ts` does the actual RPC call.
3. **Send a one-time confirmation text** so the wiring is verifiable end-to-end — turning on
   alerts immediately tells you whether Twilio is actually working. Because of the
   graceful-no-op senders, an unconfigured Twilio just makes this step a no-op.

The route returns a small JSON receipt:

```json
{
  "ok": true,
  "phone": "+1XXXXXXXXXX",
  "persisted": true,
  "confirmation": "sent",
  "reason": null
}
```

`confirmation` is `"sent"` or `"skipped"` (with a `reason`) — so the response distinguishes
"saved and texted" from "saved but Twilio is off". This is the single most useful manual
test: tapping **Turn on alerts** in the AlertSheet should produce a confirmation text, and
if it doesn't, the `confirmation`/`reason` fields tell you why.

---

## `/api/cron/surf-alert` — the nightly decision engine

This is the route Vercel Cron hits once a day. It's declared
`export const dynamic = "force-dynamic"` (it must run fresh every time, never be cached or
statically rendered) and it is built to **never throw to the client** — every failure is
caught and reported in the JSON body.

### Authentication

The route's auth is intentionally simple and is keyed off **`CRON_SECRET`**:

- If **`CRON_SECRET` is unset**, the endpoint is **open** (convenient for local dev).
- If **`CRON_SECRET` is set**, a request is authorized if **either**:
  - it carries `Authorization: Bearer <CRON_SECRET>` — this is what **Vercel Cron sends**
    automatically, or
  - it carries `?key=<CRON_SECRET>` as a query param — handy for **manual testing** from a
    browser or `curl`.

```bash
# manual trigger during testing
curl "https://<deployment>/api/cron/surf-alert?key=$CRON_SECRET"
```

### Two modes: "subscriptions" vs "env"

The cron picks a mode based on whether the Supabase-backed subscription store is reachable
and has rows:

| Mode | When | Who gets checked | Threshold | Dedupe |
| --- | --- | --- | --- | --- |
| **`subscriptions`** | Supabase configured + enabled subs exist | every enabled subscriber, grouped by beach | each sub's own `min_score` | per-sub `last_alerted_date` |
| **`env`** | no Supabase / no subs | the single `ALERT_TO_NUMBER` | `ALERT_MIN_SCORE` (env) | (single-recipient fallback) |

The **`env`** mode is the no-database safety net: a single recipient at the `ALERT_*` env
location (Stone Harbor defaults), so SurfCast can alert one phone even before Supabase is
wired. The **`subscriptions`** mode is the real, multi-subscriber path.

### Per-beach forecast reuse

Building a `ForecastBundle` is the expensive part (it fans out to NOAA + Open-Meteo). So the
cron **groups subscribers by unique beach** and builds **one forecast per beach**, not one
per subscriber. Two people watching Stone Harbor cost a single upstream forecast. Each
subscriber row carries its own location fields (`location_name`, `lat`, `lon`, `station_id`,
`timezone`), and `rowToLocation` from `lib/subscriptions.ts` rebuilds a `Location` from those
columns to drive the forecast.

### Tomorrow + threshold + dedupe

For each beach's forecast, the cron looks at **tomorrow**, computed as
`addDays(todayKey, 1)`. Because every API timestamp is a **local-naive ISO string already in
the spot's timezone**, the first 10 characters are the local date key — so "tomorrow" is a
pure string lookup into `bundle.days`, no timezone math required.

Then, for each subscriber on that beach, it texts them **only if both** are true:

- `tomorrow.surf.score >= sub.min_score`, **and**
- `sub.last_alerted_date != tomorrow` (the **dedupe** guard — you never get two texts about
  the same day).

On a successful send it calls **`mark_alerted(secret, phone, tomorrow)`** (RPC
`surfcast_mark_alerted`), which stamps `last_alerted_date = tomorrow` so a re-run that same
evening won't double-send.

### The result envelope

The route returns a structured summary instead of throwing, which is exactly what makes it
testable. The brief's end-to-end test produced:

```json
{
  "mode": "subscriptions",
  "subscribers": 1,
  "sent": 0,
  "results": [
    {
      "phone": "...3686",
      "checked": "2026-06-12",
      "score": 36,
      "sent": false,
      "reason": "below-threshold"
    }
  ]
}
```

That single run exercised the **entire chain** — Bearer/key auth → gated Supabase read →
per-sub forecast build → tomorrow lookup → threshold compare — and correctly *declined* to
send because tomorrow's score (36) was under Connor's `min_score` of 62. Proving the wiring
without spending an SMS is the whole point of returning a verbose result envelope.

---

## The Vercel cron schedule (and the 6 PM / UTC / DST nuance)

The schedule is declared in `vercel.json`:

```json
{
  "crons": [
    { "path": "/api/cron/surf-alert", "schedule": "0 22 * * *" }
  ]
}
```

`"0 22 * * *"` means **22:00 UTC, every day**. The timing logic:

- **Vercel cron schedules are always in UTC.** There is no per-cron timezone setting.
- **22:00 UTC = 6 PM EDT** (Eastern Daylight Time, UTC−4), which is the intended send time:
  evening-before, so the message is about *tomorrow's* surf and lands while Connor can still
  plan a dawn session.
- **DST caveat:** because the schedule is fixed in UTC, in **EST** (winter, UTC−5) the same
  `0 22` fires at **5 PM** local, not 6. That's fine for SurfCast — **surf season runs in
  EDT**, so the 6 PM intent holds during the months that matter. If you ever wanted a
  rock-solid 6 PM year-round you'd need two seasonal cron entries (or a self-check inside the
  handler), but it isn't worth it here.
- **Vercel Hobby allows once-daily cron**, which is exactly this one daily entry — staying on
  the free tier was a constraint, and one alert/day fits it.

---

## Operational notes & gotchas

- **Twilio creds may be stale.** They were copied file-to-file from `casetracker/.env` and
  have **not** been validated with a real send. The fastest validation is the AlertSheet
  confirmation text (tap **Turn on alerts**); if no text arrives, check the
  `confirmation`/`reason` in the `/api/alerts/subscribe` response and swap in fresh keys. See
  [10-environment-and-secrets.md](10-environment-and-secrets.md).
- **Rotating `CRON_SECRET` is a two-place change.** The cron auth and the Supabase RPC gate
  both rely on it; the database stores its **SHA-256 hash** in `surfcast.app_config`. If you
  rotate the secret you must update that row too, or every gated RPC will start rejecting the
  app. Details in [09-supabase.md](09-supabase.md).
- **Everything no-ops gracefully.** Missing Twilio → texts skipped; missing Supabase → cron
  falls back to `env` mode; unset `CRON_SECRET` → open endpoint. None of these are errors;
  they're documented degradations.
- **Roadmap items touching this pipeline:** Twilio STOP/opt-out compliance, and a
  per-location alert picker in the UI (today a subscriber's beach is whatever was saved at
  subscribe time).
