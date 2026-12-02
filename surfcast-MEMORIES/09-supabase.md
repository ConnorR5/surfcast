# SurfCast — Supabase Reference

This document is the authoritative reference for how SurfCast uses Supabase as its
**alert subscription store**. It covers the project identity, the schema and tables,
the security posture (RLS locked, no policies, SECURITY DEFINER functions gated by a
SHA-256 secret), the full reconstructed migration SQL, how the app calls it from
server-only code, the seeded subscriber, the security-advisor outcome, and the
end-to-end cron test that proved the whole chain works.

If you are extending the alert system, you almost certainly also want
[08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) (Twilio + cron) and [10-environment-and-secrets.md](10-environment-and-secrets.md)
(env vars). For the data the cron reads when deciding whether to text you, see
[05-data-sources-and-apis.md](05-data-sources-and-apis.md) and [07-surf-scoring.md](07-surf-scoring.md).

---

## 1. Why Supabase at all?

SurfCast is otherwise a stateless app: the browser asks `/api/forecast`, the server
fans out to NOAA + Open-Meteo, scores the surf, and returns one bundle. There is no
user account system and no database in the request path. The browser stores your
chosen location and alert preferences in `localStorage`.

The **one** thing that needs durable server-side state is the SMS alert system. A
Vercel Cron runs once a day, builds tomorrow's forecast, and needs to know **who** to
text and **at what sensitivity**. That list of subscribers must persist across cron
invocations and across deploys — `localStorage` lives in your phone's browser and is
invisible to a serverless cron. So we need a tiny, durable store of phone numbers and
thresholds. That is the entire job Supabase does here.

The design constraint that shapes everything below: **the browser must never touch
Supabase directly**, and even someone holding the public publishable key must not be
able to read phone numbers or insert spam subscriptions. We achieve that with a
locked-down schema and secret-gated functions rather than row-level security policies.

---

## 2. Project identity

| Property | Value |
| --- | --- |
| Project name | **SideProjects** |
| Project ref | `vigbcnztxhgwduxexkwb` |
| Project URL | `https://vigbcnztxhgwduxexkwb.supabase.co` (env `SUPABASE_URL`) |
| Region | `us-east-2` |
| Account | The **claude.ai-connected** Supabase account (NOT the other connected Supabase MCP account — these are two different accounts) |
| Dedicated schema | `surfcast` |

### Shared database, dedicated schema

The `SideProjects` project's database is **shared with another app, StackMerge**,
which owns `public.stack_merge_scores` and `public.stack_merge_players`. To avoid any
collision or accidental coupling, **SurfCast lives entirely in its own schema named
`surfcast`** — not in `public`. Every SurfCast object (tables, functions) is
schema-qualified `surfcast.*`. The only objects SurfCast adds to `public` are the
SECURITY DEFINER **wrapper functions** that the app calls by RPC (because PostgREST /
`supabase-js` `.rpc()` resolves functions in `public` by default); those wrappers in
turn reach into the `surfcast` schema.

> **Why a dedicated schema matters:** it keeps SurfCast's RLS/grants reasoning
> self-contained, prevents StackMerge's advisor findings from being confused with
> ours, and means dropping SurfCast someday is a clean `DROP SCHEMA surfcast CASCADE`
> plus removing the public wrapper functions.

---

## 3. Tables

Both tables live in the `surfcast` schema. Both have **RLS enabled with NO policies**
(see [Section 5](#5-security-model-rls-locked--secret-gated-functions)).

### 3.1 `surfcast.subscriptions`

One row per phone number that wants surf alerts.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` | Primary key, default `gen_random_uuid()` |
| `phone` | `text` | **UNIQUE** — the dedupe key (E.164 normalized by the app) |
| `enabled` | `bool` | Whether alerts are currently on |
| `min_score` | `int` | Sensitivity threshold (45 / 62 / 80 — see `ALERT_SENSITIVITY`) |
| `location_name` | `text` | Human-readable beach name |
| `lat` | `float8` | Latitude of the beach |
| `lon` | `float8` | Longitude of the beach |
| `station_id` | `text` | NOAA tide station ID for that beach |
| `timezone` | `text` | IANA tz of the beach (used for date-key math) |
| `last_alerted_date` | `date` | Last date we texted this subscriber (dedupe guard) |
| `created_at` | `timestamptz` | Default `now()` |
| `updated_at` | `timestamptz` | Default `now()`, bumped on upsert |

The location columns (`location_name`, `lat`, `lon`, `station_id`, `timezone`) are a
denormalized snapshot of a `Location` so the cron can build a forecast for each
subscriber's beach **without** any client involvement. `rowToLocation` in
`lib/subscriptions.ts` reconstructs a `Location` object from these columns.

`last_alerted_date` is the per-subscriber dedupe key: the cron will not text you twice
for the same target date even if it runs more than once.

### 3.2 `surfcast.app_config`

A tiny key/value table that holds server-side configuration the database itself needs.

| Column | Type | Notes |
| --- | --- | --- |
| `key` | `text` | Primary key |
| `value` | `text` | The value |

Today it holds exactly one row:

| key | value |
| --- | --- |
| `cron_secret_sha256` | The **SHA-256 hex digest** of `CRON_SECRET` (never the secret itself) |

This is the heart of the security model: the database stores only a *hash* of the
shared secret. To authorize a privileged call, the app passes the raw secret; the DB
hashes it and compares against this stored hash. The plaintext secret never lives in
the database.

> **Rotation rule (do not forget):** if you ever rotate `CRON_SECRET`, you MUST also
> update `surfcast.app_config.cron_secret_sha256` to the SHA-256 hex of the new value,
> or every gated RPC will start failing. See [Section 9](#9-rotating-cron_secret).

---

## 4. The RPC functions (public wrappers, surfcast internals)

All app access flows through three **public** SECURITY DEFINER functions, each gated by
a shared helper `surfcast.check_secret`:

| Function | Purpose |
| --- | --- |
| `surfcast.check_secret(p_secret text) -> bool` | Compares `sha256(p_secret)` to the stored hash. The gate behind everything. |
| `public.surfcast_upsert_subscription(...)` | Insert/update a subscription by phone (gated). Called by `/api/alerts/subscribe`. |
| `public.surfcast_active_subscriptions(p_secret text) -> setof rows` | Return all enabled subscribers (gated). Called by the cron. |
| `public.surfcast_mark_alerted(p_secret, p_phone, p_date)` | Stamp `last_alerted_date` after a successful text (gated). |

`surfcast_upsert_subscription` takes the full subscription payload:
`(p_secret, p_phone, p_enabled, p_min_score, p_location_name, p_lat, p_lon, p_station_id, p_timezone)`.

Each function:

- is `SECURITY DEFINER` (runs as the function owner, which **does** have table
  privileges) so it can read/write the RLS-locked tables that `anon` cannot touch;
- has a **fixed `search_path`** (pinned, e.g. `search_path = surfcast, public,
  extensions`) so it cannot be hijacked by a caller-controlled search path — a
  standard SECURITY DEFINER hardening;
- is `GRANT EXECUTE ... TO anon, authenticated` so the publishable key can call it —
  but only with the correct secret.

`anon` is also granted `USAGE ON SCHEMA surfcast` (required so PostgREST can resolve
the composite return **type** of `surfcast_active_subscriptions`), but is granted **no
table privileges**. The net effect is described in [Section 5](#5-security-model-rls-locked--secret-gated-functions).

---

## 5. Security model: RLS-locked + secret-gated functions

The posture is deliberately strict, and it is worth understanding *why* it is safe to
ship the publishable key in server code (and conceptually even client-side) without
leaking phone numbers.

### 5.1 Tables are locked

Both `surfcast.subscriptions` and `surfcast.app_config` have **RLS enabled with no
policies**. With RLS on and zero policies, the default is **deny-all** for the `anon`
and `authenticated` roles. No client — even one holding the publishable key — can
`SELECT`, `INSERT`, `UPDATE`, or `DELETE` these tables directly. They are sealed.

### 5.2 The only door is a SECURITY DEFINER function gated by a hashed secret

Because the tables are sealed, the only way in is through the public wrapper functions.
Those functions run as their owner (which owns the tables), so they *can* touch the
data — but each one first calls `surfcast.check_secret(p_secret)`:

```sql
-- conceptual gate
if not surfcast.check_secret(p_secret) then
  raise exception 'unauthorized';
end if;
```

`check_secret` computes `encode(extensions.digest(p_secret, 'sha256'), 'hex')` and
compares it to `surfcast.app_config.cron_secret_sha256`. The raw `CRON_SECRET` is held
**only** in the server's environment (`.env.local` / Vercel env). The browser never has
it, so the browser can never successfully call these functions even though it could, in
principle, reach the RPC endpoint with the publishable key.

### 5.3 Why this is secure even with a publishable key

Putting it together:

1. The publishable key lets a caller *reach* PostgREST and *attempt* RPCs.
2. But the tables are RLS-deny-all, so no direct table access exists.
3. The only functions that touch the tables require the **plaintext `CRON_SECRET`**,
   which the database never stores (only its hash) and which only the SurfCast server
   possesses.
4. Therefore: even a leaked publishable key cannot read a single phone number, cannot
   list subscribers, and cannot insert spam subscriptions.

This is why `lib/supabase.ts` is comfortable using `SUPABASE_PUBLISHABLE_KEY` rather
than a service-role key — the security does not depend on the key being secret; it
depends on the **secret gate**. (We still keep the client server-only as defense in
depth — see [Section 7](#7-how-the-app-calls-it-server-only).)

---

## 6. Full migration SQL (reconstructed)

This is the schema reconstructed from the brief, in the order it was applied: first
`surfcast_alerts_schema` (schema + tables + RPCs + grants + the stored hash), then
`surfcast_gate_upsert` (which added the secret gate to the upsert, closing a
spam-insert vector the advisor flagged). Treat this as the canonical description; the
exact text in Supabase's migration history is the source of truth.

> **Note:** values like the SHA-256 hash are written as placeholders here. Never commit
> the real `CRON_SECRET` or its hash to the repo — the hash is generated and inserted
> out-of-band.

### 6.1 Migration `surfcast_alerts_schema`

```sql
-- ============================================================
-- Migration: surfcast_alerts_schema
-- Dedicated schema so SurfCast never collides with StackMerge
-- (which owns public.stack_merge_*) in the shared SideProjects DB.
-- ============================================================

create schema if not exists surfcast;

-- digest()/sha256 live in the extensions schema (pgcrypto)
create extension if not exists pgcrypto with schema extensions;

-- ------------------------------------------------------------
-- Tables
-- ------------------------------------------------------------
create table surfcast.subscriptions (
  id                 uuid primary key default gen_random_uuid(),
  phone              text unique not null,
  enabled            boolean not null default true,
  min_score          int not null default 62,
  location_name      text,
  lat                float8,
  lon                float8,
  station_id         text,
  timezone           text,
  last_alerted_date  date,
  created_at         timestamptz not null default now(),
  updated_at         timestamptz not null default now()
);

create table surfcast.app_config (
  key   text primary key,
  value text not null
);

-- Lock both tables: RLS on, NO policies => deny-all for anon/authenticated.
alter table surfcast.subscriptions enable row level security;
alter table surfcast.app_config    enable row level security;

-- ------------------------------------------------------------
-- Store ONLY the SHA-256 hex of CRON_SECRET (never the plaintext).
-- Replace the placeholder with the real digest out-of-band.
-- ------------------------------------------------------------
insert into surfcast.app_config (key, value)
values ('cron_secret_sha256', '<sha256-hex-of-CRON_SECRET>')
on conflict (key) do update set value = excluded.value;

-- ------------------------------------------------------------
-- The gate: hash the supplied secret and compare to the stored hash.
-- ------------------------------------------------------------
create or replace function surfcast.check_secret(p_secret text)
returns boolean
language sql
stable
security definer
set search_path = surfcast, extensions, public
as $$
  select exists (
    select 1
    from surfcast.app_config
    where key = 'cron_secret_sha256'
      and value = encode(extensions.digest(p_secret, 'sha256'), 'hex')
  );
$$;

-- ------------------------------------------------------------
-- Upsert a subscription by phone (initially ungated; gated in the
-- follow-up migration surfcast_gate_upsert).
-- ------------------------------------------------------------
create or replace function public.surfcast_upsert_subscription(
  p_secret        text,
  p_phone         text,
  p_enabled       boolean,
  p_min_score     int,
  p_location_name text,
  p_lat           float8,
  p_lon           float8,
  p_station_id    text,
  p_timezone      text
)
returns void
language plpgsql
security definer
set search_path = surfcast, extensions, public
as $$
begin
  insert into surfcast.subscriptions
    (phone, enabled, min_score, location_name, lat, lon, station_id, timezone)
  values
    (p_phone, p_enabled, p_min_score, p_location_name, p_lat, p_lon, p_station_id, p_timezone)
  on conflict (phone) do update set
    enabled       = excluded.enabled,
    min_score     = excluded.min_score,
    location_name = excluded.location_name,
    lat           = excluded.lat,
    lon           = excluded.lon,
    station_id    = excluded.station_id,
    timezone      = excluded.timezone,
    updated_at    = now();
end;
$$;

-- ------------------------------------------------------------
-- Return all ENABLED subscriptions (gated). The cron reads these.
-- ------------------------------------------------------------
create or replace function public.surfcast_active_subscriptions(p_secret text)
returns setof surfcast.subscriptions
language plpgsql
security definer
set search_path = surfcast, extensions, public
as $$
begin
  if not surfcast.check_secret(p_secret) then
    raise exception 'unauthorized';
  end if;

  return query
    select * from surfcast.subscriptions
    where enabled = true;
end;
$$;

-- ------------------------------------------------------------
-- Stamp last_alerted_date after a successful send (gated; dedupe).
-- ------------------------------------------------------------
create or replace function public.surfcast_mark_alerted(
  p_secret text,
  p_phone  text,
  p_date   date
)
returns void
language plpgsql
security definer
set search_path = surfcast, extensions, public
as $$
begin
  if not surfcast.check_secret(p_secret) then
    raise exception 'unauthorized';
  end if;

  update surfcast.subscriptions
     set last_alerted_date = p_date,
         updated_at        = now()
   where phone = p_phone;
end;
$$;

-- ------------------------------------------------------------
-- Grants: anon/authenticated may EXECUTE the wrappers and USE the
-- schema (needed to resolve the composite return type) but get NO
-- table privileges. The secret gate is the real lock.
-- ------------------------------------------------------------
grant usage on schema surfcast to anon, authenticated;

grant execute on function public.surfcast_upsert_subscription(
  text, text, boolean, int, text, float8, float8, text, text
) to anon, authenticated;

grant execute on function public.surfcast_active_subscriptions(text)
  to anon, authenticated;

grant execute on function public.surfcast_mark_alerted(text, text, date)
  to anon, authenticated;
```

### 6.2 Migration `surfcast_gate_upsert`

The security advisor flagged that the original upsert was reachable with just the
publishable key — a spam-insert vector. This follow-up adds the same `check_secret`
gate to the upsert so it is consistent with the other two functions.

```sql
-- ============================================================
-- Migration: surfcast_gate_upsert
-- Close the spam-insert vector: require the secret to upsert.
-- ============================================================

create or replace function public.surfcast_upsert_subscription(
  p_secret        text,
  p_phone         text,
  p_enabled       boolean,
  p_min_score     int,
  p_location_name text,
  p_lat           float8,
  p_lon           float8,
  p_station_id    text,
  p_timezone      text
)
returns void
language plpgsql
security definer
set search_path = surfcast, extensions, public
as $$
begin
  if not surfcast.check_secret(p_secret) then
    raise exception 'unauthorized';
  end if;

  insert into surfcast.subscriptions
    (phone, enabled, min_score, location_name, lat, lon, station_id, timezone)
  values
    (p_phone, p_enabled, p_min_score, p_location_name, p_lat, p_lon, p_station_id, p_timezone)
  on conflict (phone) do update set
    enabled       = excluded.enabled,
    min_score     = excluded.min_score,
    location_name = excluded.location_name,
    lat           = excluded.lat,
    lon           = excluded.lon,
    station_id    = excluded.station_id,
    timezone      = excluded.timezone,
    updated_at    = now();
end;
$$;
```

> **General background (not project-specific):** PostgreSQL's `digest(text, 'sha256')`
> comes from the `pgcrypto` extension, which Supabase installs in the `extensions`
> schema; `encode(..., 'hex')` turns the resulting `bytea` into the hex string you
> compare. Pinning `search_path` on a SECURITY DEFINER function is the standard defense
> against search-path injection attacks.

---

## 7. How the app calls it (server-only)

The browser **never** talks to Supabase. Only SurfCast's own server API routes do.
Two library files form the boundary.

### 7.1 `lib/supabase.ts` — the server client

Builds a **server-only** Supabase client from environment variables:

- `SUPABASE_URL` — `https://vigbcnztxhgwduxexkwb.supabase.co`
- `SUPABASE_PUBLISHABLE_KEY` — the publishable key (format `sb_publishable_...`)

Critically, these are **NOT** `NEXT_PUBLIC_*`. Because they lack the `NEXT_PUBLIC_`
prefix, Next.js will not inline them into the client bundle. The client is constructed
inside server route handlers only. The security does not rely on this (the secret gate
does), but keeping the client server-only is defense in depth and keeps the publishable
key out of the shipped JS.

### 7.2 `lib/subscriptions.ts` — typed RPC wrappers

Thin wrappers around the three RPCs, each of which threads the secret through:

| Wrapper | Calls | Used by |
| --- | --- | --- |
| `upsertSubscription({ secret, phone, enabled, minScore, locationName, lat, lon, stationId, timezone })` | `public.surfcast_upsert_subscription` | `/api/alerts/subscribe` |
| `listActiveSubscriptions(secret)` | `public.surfcast_active_subscriptions` | `/api/cron/surf-alert` |
| `markAlerted(secret, phone, date)` | `public.surfcast_mark_alerted` | `/api/cron/surf-alert` |
| `rowToLocation(row)` | (pure) maps a subscription row -> a `Location` | the cron, to build a per-beach forecast |

The `secret` passed in every call is the server's `CRON_SECRET`, read from the
environment. The flow:

```
Browser (AlertSheet)                Server route                Supabase
--------------------                ------------                --------
POST /api/alerts/subscribe  ----->  validate+normalize phone
                                    upsertSubscription({secret: CRON_SECRET, ...})
                                                        ----->  surfcast_upsert_subscription
                                                                check_secret -> insert/update
                                    sendSurfText(confirmation)  (Twilio)
                            <-----  { ok, phone, persisted, confirmation }

Vercel Cron (daily 6 PM EDT) ---->  /api/cron/surf-alert
                                    listActiveSubscriptions(CRON_SECRET)
                                                        ----->  surfcast_active_subscriptions
                                    for each beach: buildForecast(rowToLocation)
                                    for each sub w/ tomorrowScore >= min_score
                                       and last_alerted_date != tomorrow:
                                       sendText(...)  (Twilio)
                                       markAlerted(CRON_SECRET, phone, tomorrow)
                                                        ----->  surfcast_mark_alerted
```

See [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) for the cron and Twilio details, and
[04-architecture.md](04-architecture.md) for the route handlers.

---

## 8. Seeded subscriber

Connor was seeded directly as the first subscription so the chain could be tested
without a UI round-trip:

| Field | Value |
| --- | --- |
| `phone` | `+14848853686` (Connor's cell) |
| `location_name` | Stone Harbor |
| `min_score` | `62` (the "Good & up" sensitivity) |
| `enabled` | `true` |

This is the same number as `ALERT_TO_NUMBER` and the same `min_score` as
`ALERT_MIN_SCORE` in the env fallback path (see [10-environment-and-secrets.md](10-environment-and-secrets.md)).

---

## 9. Rotating `CRON_SECRET`

The shared secret appears in **two** places that must stay in sync:

1. The server environment (`.env.local` locally, Vercel project env in prod) as
   `CRON_SECRET`.
2. The database as `surfcast.app_config.cron_secret_sha256` — the **SHA-256 hex** of
   the same value.

If you rotate the secret in the environment but forget the database, `check_secret`
will return false for every call and **all gated RPCs will fail with `unauthorized`**
(subscribe, cron read, and mark-alerted all break). To rotate safely:

```sql
-- after generating a NEW CRON_SECRET and updating it in the env:
update surfcast.app_config
   set value = '<sha256-hex-of-NEW-CRON_SECRET>'
 where key = 'cron_secret_sha256';
```

`CRON_SECRET` is a 64-hex-character value (generated via `openssl rand -hex 32`). The
same secret also authorizes the Vercel cron HTTP call (`Authorization: Bearer
<CRON_SECRET>`) — see [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md). Rotating it is a
three-place update: env, Supabase hash, and (it just flows through) the cron auth.

---

## 10. Security advisor outcome

After applying `surfcast_gate_upsert`, the Supabase security advisor was run. Results
for **SurfCast objects**:

- The only findings are intentional **INFO** `rls_enabled_no_policy` on
  `surfcast.subscriptions` and `surfcast.app_config` — i.e. the advisor noticing the
  tables are deliberately locked with RLS on and no policies. That is exactly the
  posture we want; there is nothing to fix.
- All **WARN** findings belong to the pre-existing **StackMerge** objects in `public`,
  not to SurfCast. They are out of scope for this app.

In other words: SurfCast's surface is advisor-clean apart from the by-design
"locked table" INFO notes.

---

## 11. End-to-end cron test

The full chain was exercised without sending a real text, by running the cron against
the live database. The result:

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

This single response proves every link in the chain:

1. **Auth** — the cron's `CRON_SECRET` passed the route auth.
2. **Gated Supabase read** — `listActiveSubscriptions(secret)` returned the one
   enabled subscriber (so `check_secret` and the SECURITY DEFINER read both work).
3. **Per-subscriber forecast** — a forecast was built for Stone Harbor and tomorrow
   (`2026-06-12`) was scored at `36`.
4. **Threshold logic** — `36 < 62` (Connor's `min_score`), so `sent: false` with
   `reason: "below-threshold"`. No text was sent, no `mark_alerted` was called.

The chain works end to end; the only thing that has **not** been validated with a real
send is Twilio itself (the credentials may be stale — see
[08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) and the open items in [13-deploy-and-next-steps.md](13-deploy-and-next-steps.md)).

---

## 12. Quick reference

| Thing | Value / location |
| --- | --- |
| Project | SideProjects, ref `vigbcnztxhgwduxexkwb`, region `us-east-2`, claude.ai-connected account |
| Schema | `surfcast` (dedicated; shares DB with StackMerge's `public.stack_merge_*`) |
| Tables | `surfcast.subscriptions`, `surfcast.app_config` (both RLS on, no policies) |
| Gate | `surfcast.check_secret(p_secret)` -> compares `sha256(secret)` to stored hash |
| RPCs | `surfcast_upsert_subscription`, `surfcast_active_subscriptions`, `surfcast_mark_alerted` (all SECURITY DEFINER, gated, fixed `search_path`) |
| Grants | `EXECUTE` on the 3 wrappers + `USAGE` on schema to `anon`, `authenticated`; no table privileges |
| App client | `lib/supabase.ts` (server-only, `SUPABASE_URL` + `SUPABASE_PUBLISHABLE_KEY`) |
| App wrappers | `lib/subscriptions.ts` (`upsertSubscription`, `listActiveSubscriptions`, `markAlerted`, `rowToLocation`) |
| Migrations | `surfcast_alerts_schema`, then `surfcast_gate_upsert` |
| Seeded row | `+14848853686`, Stone Harbor, `min_score 62`, enabled |
| Secret rotation | Update env `CRON_SECRET` **and** `surfcast.app_config.cron_secret_sha256` |

For the consumers of this store, continue to [08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md).
