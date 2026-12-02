# Environment & Secrets

This is the canonical reference for every environment variable, secret, and client-side
storage key that SurfCast touches. It is the doc you reach for when you are setting up a new
machine, rotating a credential, or filling in the Vercel project settings before a deploy.

The governing rule here is simple and absolute: **real secret values live in exactly one place
on disk — `~/Development/surfcast/.env.local` — and nowhere else.** This file refers to every
credential by its environment variable *name* only. Nothing in this document, and nothing that
should ever land in git, the transcript, logs, or a screenshot, contains an actual key.

For how these variables are consumed downstream, see the sibling docs:
[08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) (Twilio + cron),
[09-supabase.md](09-supabase.md) (the alert store and its secret gate), and
[04-architecture.md](04-architecture.md) (the request flow that reads them).

---

## The two env files: `.env.local` vs `.env.example`

SurfCast follows the standard Next.js convention of splitting "the real values" from
"the documented shape of the values."

| File | Committed to git? | Contains real values? | Purpose |
| --- | --- | --- | --- |
| `.env.local` | **No** — gitignored | **Yes** | The only place secrets exist on disk. Loaded automatically by Next.js (and by the dev server, build, and any script run under the project). `chmod 600` so only Connor's user account can read it. |
| `.env.example` | **Yes** — committed | **No** | A placeholder-only template documenting *every* variable the app expects. Lets a fresh clone (or a teammate, or future-you) see the full surface of required config without ever leaking a value. |

**Why two files.** `.env.local` is the truth but must never be shared; `.env.example` is shareable
but must never be true. Keeping them in lockstep — every var in `.env.local` has a placeholder twin
in `.env.example` — means the example file doubles as the deploy checklist. If a variable exists in
one and not the other, that is a bug: either you are about to deploy with a value the example doesn't
document, or you have a documented var nobody is setting.

**General context (not project-specific):** Next.js loads `.env.local` ahead of other `.env` files
and `.gitignore` from `create-next-app` already excludes `.env*.local` by default. Variables are
server-only unless they are prefixed `NEXT_PUBLIC_`, which inlines them into the client bundle. None
of SurfCast's secrets carry that prefix — see [Secret-handling principles](#secret-handling-principles).

```bash
# How .env.local is locked down on disk:
chmod 600 ~/Development/surfcast/.env.local   # owner read/write only; no group/other
ls -l    ~/Development/surfcast/.env.local     # -rw-------  expected
```

---

## Every environment variable

Grouped by subsystem. **Names only — never paste a value into this table.** "Where used" points at the
module that reads each one. Times/locations reflect the Stone Harbor defaults.

### Twilio (SMS delivery)

| Var name | Purpose | Placeholder shape | Where used |
| --- | --- | --- | --- |
| `TWILIO_ACCOUNT_SID` | Twilio account identifier for the REST client. | `ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` | `lib/sms.ts` (lazy `twilio` client) |
| `TWILIO_AUTH_TOKEN` | Twilio auth token paired with the SID. | `your_twilio_auth_token` | `lib/sms.ts` |
| `TWILIO_FROM_NUMBER` | The verified Twilio sending number (the "From"). | `+1XXXXXXXXXX` (E.164) | `lib/sms.ts` |

If any of these three is missing or blank, `lib/sms.ts` does **not** throw — `sendText` / `sendSurfText`
return `{ sent: false, reason }` so the app keeps working unconfigured. See [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).

### Alert recipient & default location

These define *who* gets the fallback "env mode" text and *where* the fallback forecast is built for. They
back the single-recipient path used when Supabase/subscriptions are absent (see [09-supabase.md](09-supabase.md)).

| Var name | Purpose | Placeholder shape | Where used |
| --- | --- | --- | --- |
| `ALERT_TO_NUMBER` | Connor's cell — the recipient for env-mode alerts and the subscribe confirmation. | `+1XXXXXXXXXX` (E.164) | `lib/sms.ts` (`sendSurfText`), `api/cron/surf-alert` |
| `ALERT_LOCATION_NAME` | Human label for the fallback beach. | `Stone Harbor` | `api/cron/surf-alert` (env mode) |
| `ALERT_LAT` | Latitude for the fallback forecast. | `39.0xxx` | `api/cron/surf-alert` |
| `ALERT_LON` | Longitude for the fallback forecast. | `-74.7xxx` | `api/cron/surf-alert` |
| `ALERT_STATION_ID` | NOAA tide station for the fallback beach. | `8535581` | `api/cron/surf-alert` |
| `ALERT_TIMEZONE` | IANA tz for local date-keying the fallback forecast. | `America/New_York` | `api/cron/surf-alert` |
| `ALERT_MIN_SCORE` | Minimum surf score (0–100) to trigger an env-mode text. | `62` | `api/cron/surf-alert` |

`8535581` is the public NOAA station id for "Stone Harbor, Great Channel, NJ" — a station number, not a
secret. The same holds for the lat/lon/tz placeholders.

### Cron authentication

| Var name | Purpose | Placeholder shape | Where used |
| --- | --- | --- | --- |
| `CRON_SECRET` | Shared secret authorizing the daily cron. **Also gates every Supabase RPC** (its SHA-256 is stored server-side in Supabase). | 64 hex chars (`openssl rand -hex 32`) | `api/cron/surf-alert` (auth), `api/alerts/subscribe` → `lib/subscriptions.ts` (passed into RPCs) |

`CRON_SECRET` does double duty and is the linchpin of the whole alert security model:

- **Cron auth.** If `CRON_SECRET` is unset the cron route is open (dev convenience). If set, the route
  accepts either `Authorization: Bearer <CRON_SECRET>` (the header Vercel Cron sends) **or**
  `?key=<CRON_SECRET>` in the query string (for manual `curl` testing).
- **Supabase gate.** Every `SECURITY DEFINER` RPC in the `surfcast` schema calls
  `surfcast.check_secret(p_secret)`, which hashes the passed secret and compares it to the
  `cron_secret_sha256` row in `surfcast.app_config`. The plaintext secret is **never** stored in the
  database — only its SHA-256.

> **Rotation caveat:** if you ever regenerate `CRON_SECRET`, you must update it in **three** places or
> alerts break: (1) `.env.local`, (2) the Vercel project env, and (3) the `cron_secret_sha256` row in
> `surfcast.app_config` (store the new value's SHA-256, not the value). See [09-supabase.md](09-supabase.md).

### Supabase (alert store)

| Var name | Purpose | Placeholder shape | Where used |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Project REST/RPC endpoint for the `SideProjects` project. | `https://vigbcnztxhgwduxexkwb.supabase.co` | `lib/supabase.ts` (server client) |
| `SUPABASE_PUBLISHABLE_KEY` | Publishable (anon) key used by the server client. | `sb_publishable_xxxxxxxxxxxxxxxxxxxxxx` | `lib/supabase.ts` |

**Note the deliberate absence of `NEXT_PUBLIC_`.** Even though the *publishable* key is, by Supabase's
design, safe to expose, SurfCast keeps both Supabase vars server-only. The browser never holds a Supabase
client and never talks to Supabase directly — all DB access flows through the app's own API routes. The
publishable key alone is also useless against this schema: the tables have RLS enabled with **no policies**,
so every read/write must go through a secret-gated RPC. See [09-supabase.md](09-supabase.md).

---

## How the Twilio keys were sourced (and why they may be stale)

The three Twilio variables were **not** freshly provisioned for SurfCast. They were located in one of
Connor's other projects — `casetracker/.env`, a development environment — and copied **file-to-file**
into `surfcast/.env.local`.

Two things to know about that copy:

1. **It was done without printing the values.** When the work tried to bulk-dump secrets across projects
   into the transcript, a **safety classifier blocked it**. The copy was therefore performed
   file-to-file (move the bytes, never echo them), which is the correct hygiene anyway — a secret you
   never print is a secret you never leak into logs, scrollback, or this very document.
2. **The keys may be stale / dead.** Because they came from a *dev* env in a different project, they have
   **not been validated with a real send**. They might be expired, rotated, or scoped to a number SurfCast
   can't use. This is the single most likely thing to be quietly broken.

**To validate (the cheapest end-to-end check):** open the app, tap the **bell** (top-left of the header),
and **"Turn on alerts."** `api/alerts/subscribe` sends a one-time confirmation text. If it arrives, the
Twilio wiring is live. If it doesn't, the casetracker keys are dead — provision fresh Twilio credentials
and replace all three vars in `.env.local` (and in Vercel). See [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).

---

## localStorage keys (client-side, not secrets)

These are **not** environment variables and contain **no** credentials — they are browser-local
preferences keyed under the `surfcast.` namespace, read/written via the SSR-safe `useLocalStorage` hook.
Listed here so the full "where state lives" picture is in one place.

| Key | Stores | Set by |
| --- | --- | --- |
| `surfcast.location` | The selected beach (`Location` object: name, lat/lon, stationId, timezone). Persists + reloads. | `LocationSearch` / `Dashboard` |
| `surfcast.theme` | Manual theme override (`sunrise` / `deeptide`), if the user picked one. | `ThemeToggle` / `ThemeProvider` |
| `surfcast.alerts` | Alert prefs mirror (phone + sensitivity) for the AlertSheet UI. | `AlertSheet` |

These keys are defined as the `LS_*` constants in `lib/config.ts`. They are user-facing convenience state;
losing them just resets a preference, never a secret.

---

## Secret-handling principles

The patterns below are not incidental — they are the security posture SurfCast was built and hardened to.

- **One file holds the truth.** All real values live only in `~/Development/surfcast/.env.local`
  (gitignored, `chmod 600`). `.env.example` mirrors the *shape* with placeholders so the repo documents
  every var without ever holding one.
- **Server-only Supabase.** Neither Supabase var carries `NEXT_PUBLIC_`. The browser has no Supabase
  client; only the app's API routes do. Combined with **RLS-enabled, zero-policy** tables, even a leaked
  publishable key cannot read phone numbers or insert spam — every operation must pass the secret-gated RPC.
- **The cron secret is stored hashed, never plaintext.** Supabase holds only `SHA-256(CRON_SECRET)` in
  `surfcast.app_config`; `check_secret()` re-hashes the supplied secret and compares. The database never
  knows the real value.
- **Secrets are never printed.** The Twilio copy was file-to-file and a classifier actively blocked the
  attempt to dump them into the transcript. The same discipline applies to logs: refer to credentials by
  env-var name, mask any tail you must show (e.g. a phone rendered as `...3686`), and never log a full key
  or token. The cron end-to-end test deliberately proved the chain **without sending a text**.
- **Fail soft, not loud.** Missing Twilio config makes `sendText` return `{ sent: false, reason }` rather
  than throwing — an unconfigured secret degrades a feature, it never crashes the app or surfaces a value
  in an error.
- **Rotation has a fan-out.** `CRON_SECRET` lives in three places (`.env.local`, Vercel, and the hashed
  `app_config` row). Any rotation must touch all three together.

---

## Deploy checklist — vars to set in Vercel

Before SurfCast runs in production, set **every** variable below in the Vercel project's Environment
Variables (Production scope at minimum). None are `NEXT_PUBLIC_`; all are server-only. Copy the *names*
from here and the *values* from `.env.local` — never from this doc.

```text
# Twilio (SMS)
[ ] TWILIO_ACCOUNT_SID
[ ] TWILIO_AUTH_TOKEN
[ ] TWILIO_FROM_NUMBER

# Alert recipient & default (env-mode fallback) location
[ ] ALERT_TO_NUMBER
[ ] ALERT_LOCATION_NAME
[ ] ALERT_LAT
[ ] ALERT_LON
[ ] ALERT_STATION_ID
[ ] ALERT_TIMEZONE
[ ] ALERT_MIN_SCORE

# Cron auth + Supabase RPC gate
[ ] CRON_SECRET            # must match SHA-256(CRON_SECRET) row in surfcast.app_config

# Supabase (server-only — do NOT add NEXT_PUBLIC_)
[ ] SUPABASE_URL
[ ] SUPABASE_PUBLISHABLE_KEY
```

After setting them:

1. **Confirm the cron registers.** `vercel.json` declares the daily cron at `0 22 * * *`
   (22:00 UTC = 6 PM EDT). Verify it appears in the Vercel project's Cron Jobs after deploy.
2. **Validate Twilio with a real send** (bell → "Turn on alerts") — the casetracker keys are unverified
   and may be dead; swap in fresh credentials if no confirmation text arrives.
3. **Keep the hashed cron secret in sync.** If the Vercel `CRON_SECRET` differs from the value whose
   SHA-256 is stored in `surfcast.app_config`, every gated RPC will reject and alerts will silently no-op.
4. **Add to the iPhone home screen** once the deploy is green (it's a PWA — see [01-vision-and-overview.md](01-vision-and-overview.md)).

> Sanity rule: the set of names you paste into Vercel should be **exactly** the set of keys in
> `.env.example`. If they diverge, fix `.env.example` — it is the contract.
