# Surf Scoring

The surf score is the opinion the whole app is built around. Every other data
source — tides, water temp, UV, wind — is just context. The score is the part
that answers the only question Connor actually cares about at 6 PM the night
before: **is tomorrow morning worth waking up for?**

This document is the authoritative spec for `src/lib/surf.ts`. It is written so
you can re-tune the model **from this page**: every threshold, weight, and curve
shape is documented with the *why*, not just the *what*. If you change a number
in the code, change it here too.

> `src/lib/surf.ts` is **pure** — no I/O, no fetches, no clock reads. It takes
> plain numbers in and returns plain objects out. That is deliberate: scoring is
> the one piece of logic worth unit-testing in isolation, and purity makes the
> calibration table at the bottom of this doc into something you can actually
> assert against.

See also: [05-data-sources-and-apis.md](05-data-sources-and-apis.md) (where the numbers come from),
[04-architecture.md](04-architecture.md) (where scoring is invoked per day), and
[08-alerts-sms-and-cron.md](08-alerts-sms-and-cron.md) (where the score gates a text).

---

## Philosophy: calibrated to a real beach, not a generic ocean

A scoring model is only as good as the place it is tuned for. SurfCast is tuned
for **one** place: a mid-Atlantic New Jersey beach break (Stone Harbor / the
broader LBI–Cape May stretch). That single fact drives almost every design
decision below.

The mid-Atlantic in summer is **not** Hawaii, and the score must not pretend it
is. The realities the model bakes in:

- **It is mostly small and mostly junk.** NJ summer averages roughly **0–2 ft**
  on a **5–9 second** windswell. Flat-to-knee-high days are the *baseline*, not
  the exception.
- **Beach breaks close out as size climbs.** Unlike a reef or point, a sandbar
  break has no mechanism to hold shape when it gets big. Past head-high, a NJ
  beach break mostly produces unrideable closeouts. So "bigger" is **not**
  monotonically "better" — there is a sweet spot, and a hard penalty above it.
- **Wind is the daily make-or-break.** The difference between a fun chest-high
  morning and a ruined one is almost always the wind. Offshore (blowing from
  land out to sea) holds the wave face up and grooms it glassy; onshore (blowing
  from sea to land) crumbles it into mush. In NJ this means the magic combination
  is a **SE swell with a NW (offshore) wind** — which, conveniently, is also the
  morning land-breeze pattern.
- **Period separates groundswell from slop.** Short-period chop (`<10 s`) is
  local wind-driven windswell — weak, gutless, disorganized. Longer period
  (`10–12 s`) is groundswell that traveled from a distant storm — more power,
  cleaner lines, better shape. Period is the quality multiplier.

### The target: ~1–3 good mornings per week

The single most important calibration goal: in a typical Stone Harbor summer,
the model should light up **roughly 1–3 genuinely good mornings per week** —
**not daily** (that would make the alert noise and worthless) and **not monthly**
(that would make it feel broken and pessimistic). If you re-tune and the "good"
band starts firing every day, the gating is too loose. If a clean chest-high
glassy morning scores "fair," the gating is too tight. The calibration table is
the regression test for exactly this.

---

## `scoreHour` — the core function

```ts
scoreHour({
  waveHeight,      // feet
  wavePeriod,      // seconds (dominant/peak period)
  windSpeed,       // mph
  windDirection,   // degrees, meteorological "from" bearing (0 = wind FROM north)
  coastFacingDeg?, // optional override; defaults to COAST_FACING_DEG (110)
}): SurfScore
```

It returns a `SurfScore`:

```ts
type SurfScore = {
  score: number;        // 0–100, the gated total
  rating: SurfRating;   // 'flat' | 'poor' | 'fair' | 'good' | 'epic'
  label: string;        // short human verdict, e.g. "Clean & fun"
  factors: {            // the three raw sub-scores, 0–100, pre-gating
    wave: number;
    period: number;
    wind: number;
  };
  reasons: string[];    // short human strings explaining the verdict
};
```

A few notes on the inputs:

- **`windDirection` is a meteorological "from" bearing.** `0°` means the wind is
  blowing *from* the north (toward the south). This is the convention Open-Meteo
  returns and the convention the offshore math below assumes. Do not flip it.
- **`wavePeriod` is the dominant/peak period**, not the average. We want the
  energy of the cleanest swell train, which is what makes the wave rideable.
- **`coastFacingDeg` is overridable per call** so the model can be reused for
  other beaches later, but it defaults to the Stone Harbor constant.

### The three weighted sub-scores

The raw score is a weighted blend of three independent 0–100 sub-scores:

| Sub-score | Weight | What it measures | Why this weight |
|-----------|:------:|------------------|-----------------|
| **Wave**  | `0.50` | Is there enough size, and is it in the rideable band? | Size is the precondition. No swell, no surf — nothing else can rescue a flat day, so it gets half the vote. |
| **Wind**  | `0.30` | Is the face groomed (offshore/glassy) or blown out (onshore)? | Wind is the daily variable that flips a good swell into garbage. It is the second-biggest lever after raw size. |
| **Period**| `0.20` | Groundswell quality vs. local windslop. | Period is real and matters, but in NJ summer it is usually short anyway — it refines the verdict more than it sets it. |

```
rawTotal = 0.50 * waveScore + 0.30 * windScore + 0.20 * periodScore
```

The `rawTotal` is then passed through the **gating** layer (below), which can
only *cap* it downward, never raise it. The gated result is the final `score`.

---

### Wave sub-score (weight 0.50)

A curve over wave height in feet, shaped to the rideability of a NJ beach break:

| Height (ft) | Behavior | Sub-score shape |
|-------------|----------|-----------------|
| `< 1.5`     | **Flat.** Knee-high and under; not worth it. | Floors low (single digits to ~teens). |
| `~1.5–3`    | Rideable but small windswell. | Rising. |
| `~4–5`      | **Sweet spot — head-high.** The best a beach break offers. | **Peaks near 100** around head-high. |
| `~6–7`      | Getting big; shape starts to suffer; sections close. | **Eases off** the peak. |
| `> 8`       | **Closeouts.** Too big for the sandbar to hold. | **Hard penalty** — drops sharply. |

The shape is intentionally a **hump**, not a ramp. The single most common scoring
mistake is treating "more swell" as "better surf"; for a beach break that is
false past head-high. The peak sits at **head-high (~4–5 ft)** because that is the
largest size this kind of break still produces clean, makeable faces. Above 8 ft
the penalty is deliberately aggressive — an oversized storm day should score
*poorly*, not highly (see the calibration table).

> **Tuning knob.** If you find the model is too generous to big, blown-out storm
> swells, steepen the `> 8 ft` penalty. If it is too stingy on solid overhead
> days that *do* hold (rare here, common on a reef), widen the `6–7 ft` shoulder.

---

### Wind sub-score (weight 0.30)

Wind is scored as **alignment × magnitude**, with a glassy override for calm.

**Step 1 — the offshore bearing.** Offshore wind is wind blowing from the land
out over the water, which holds the wave face up. The offshore *direction* is
simply the reciprocal of the way the coast faces:

```ts
offshoreBearing = (coastFacingDeg + 180) % 360
```

For Stone Harbor, `coastFacingDeg = 110` (the beach faces ~ESE, into the
Atlantic), so:

```
offshoreBearing = (110 + 180) % 360 = 290°   // WNW
```

That matches local knowledge exactly: the offshore, wave-grooming wind at Stone
Harbor comes from the **WNW (~290°)**, the classic morning land breeze. Onshore —
the wind that wrecks it — is the opposite, ~110° (ESE), blowing the swell energy
straight onto the beach.

**Step 2 — alignment.** Compare the actual `windDirection` to `offshoreBearing`
using a **cosine falloff** on the angular difference:

- Wind blowing *exactly offshore* → alignment ≈ **1.0** (grooms the face).
- Cross-shore (90° off) → alignment ≈ **0** (neutral-ish).
- Wind blowing *exactly onshore* → alignment ≈ **−1.0** (blows it out).

Because cosine is smooth, near-offshore directions (say, 270–310°) still score
well; you don't fall off a cliff for being a few degrees off true offshore.

**Step 3 — magnitude.** A wind-strength curve over `windSpeed` scales how *much*
the alignment matters. A light offshore breeze is ideal; a *strong* offshore can
actually start to hold the wave up too much / make it hard to drop in, and a
strong onshore is catastrophic. The magnitude curve is applied on top of the
alignment so that:

- **Strong onshore collapses the wind sub-score to near 0** — this is the "blown
  out" case, and it should tank the whole rating.
- **A light offshore** lands the wind sub-score high.

**Step 4 — the glassy override.** Below **~5 mph**, wind direction barely matters:
the water is glassy and clean regardless of which way the faint breeze blows. So
under the light-wind threshold the wind sub-score is **overridden high in any
direction**. This is what lets a dead-calm dawn session score well even if the
trivial breeze is technically onshore.

> **Tuning knobs.** Two independent levers here: the **glassy threshold** (~5 mph
> — raise it if you want more forgiveness for light onshore mornings) and the
> **magnitude falloff** (how fast a rising onshore destroys the score — steepen
> it if blown-out days are leaking into "fair").

---

### Period sub-score (weight 0.20)

A curve over dominant period in seconds, encoding the windswell-vs-groundswell
distinction:

| Period (s) | Swell type | Sub-score shape |
|------------|-----------|-----------------|
| `< 5`      | Pure local windslop. | Low. |
| `6–8`      | Short-period windswell — the NJ summer default. | **Rising** through the middle. |
| `9–11+`    | Quality groundswell — traveled energy, real power. | **High.** |

The threshold lore baked in: **`< 10 s` is windswell**, **`10–12 s` is quality
groundswell**. Period is a *quality* signal more than a *size* signal — it is
what separates "there are waves" from "there are *good* waves." It carries the
smallest weight (0.20) because in NJ summer the period is usually short anyway,
so it mostly acts as the tiebreaker that pushes a clean, well-sized day from
"good" up into "epic" (and is one half of the explicit epic gate below).

---

## Gating — keeping everyday slop out of the "good" band

Gating is the secret sauce. The weighted blend alone is too generous: a glassy,
light-wind, long-period *tiny* morning can accumulate enough wind + period points
to sneak into "good" despite having no rideable wave. Gating exists to **stop
that**. Critically, **every gate can only cap the score downward — never raise
it.** The blend sets the ceiling; the gates lower it toward reality.

### 1. `sizeCeiling` — small can never be great

```
score = min(rawTotal, sizeCeiling(waveHeight))
```

`sizeCeiling` is a function of wave height that caps the maximum achievable score
when the surf is small. The intent: **a glassy, clean, light-wind SMALL morning
cannot ride its wind and period sub-scores up into "good."** No matter how
perfect the wind and how long the period, if it is knee-high it is knee-high. The
ceiling rises with size, so only when there is *actual rideable size* can the
total climb into the good/epic bands.

This is the gate that most directly protects the "~1–3 good mornings/week" target:
it filters out the most common false positive (clean but tiny).

### 2. Junky-wind cap — blown out tops out at "fair"

```
if (windIsJunky) score = min(score, 56)
```

When the wind is genuinely junky (meaningful onshore strength), the total is
**hard-capped at 56**, which sits in the upper-`fair` band, just below where
`good` begins at 60 (see thresholds). The point: a blown-out day **cannot reach "good"** regardless of
how much swell and period it has. A big, long-period, blown-out storm should read
as "poor/fair, don't bother," not "good." This cap enforces that.

### 3. The epic gate — both size AND period required

`epic` is the rarest, most demanding rating, so it has an explicit two-condition
gate. A day can only be rated **epic** when **both** are true:

- **Head-high size:** the **wave sub-score ≥ 88** (genuine rideable size, the top
  of the wave hump), **AND**
- **Groundswell period:** the **period sub-score ≥ 82** (real long-period
  groundswell, not windslop).

If either condition fails, the score is held below the epic threshold no matter
what the blend produced. This prevents a huge-but-short-period closeout, or a
long-period-but-tiny ripple, from ever being called epic. **Epic = head-high
groundswell, both at once, or it is not epic.**

> **Tuning knobs.** Three dials govern how often each band fires:
> - **`sizeCeiling` curve** — the master rarity control for the *good* band. Raise
>   the ceiling at smaller sizes to make "good" easier; lower it to make good days
>   rarer. This is the first knob to reach for if "good" fires too often.
> - **Junky-wind cap (`56`)** — lower it (e.g. to 50) to punish wind harder; raise
>   it toward 60 to be more forgiving of marginal onshore.
> - **Epic gate thresholds (`88` / `82`)** — raise either to make "epic" nearly
>   never fire; lower them to let more pumping days through.

---

## `ratingOf` — score → rating bands

```ts
ratingOf(score): SurfRating
```

A pure threshold map from the final (gated) 0–100 score to a label:

| Rating | Score range | Meaning |
|--------|-------------|---------|
| `flat` | `< 20`      | Not worth it. Knee-high or under, or no swell at all. |
| `poor` | `20–39`     | Surfable in theory, junk in practice. Onshore slop, oversized closeouts. |
| `fair` | `40–59`     | Marginal fun. Small clean windswell — fine if you're already there. |
| `good` | `60–77`     | **Worth waking up for.** Clean, well-sized, groomed. The alert-worthy band. |
| `epic` | `≥ 78`      | Rare. Head-high groundswell, glassy. Call out of work. (Also requires the epic gate above.) |

The exact boundaries in code (the precise band edges and label strings) are the
source of truth; this table is the intent. The `good` band starting at 60 (with
the junky-wind cap parked just below it at 56) is what makes "blown out can't be
good" a structural guarantee, not a coincidence.

---

## `summarizeDay` — the day's verdict

```ts
summarizeDay(hours: SurfHour[]): SurfScore
```

A day is not one number; it is 24 hourly scores. `summarizeDay` collapses them
into the **single `SurfScore` shown on the date pill and in the day detail.** The
rule:

> Take the **best-scoring hour within daylight**, where daylight is
> `DAY_START_HOUR = 6` to `DAY_END_HOUR = 19` (from `lib/config.ts`; see [04-architecture.md](04-architecture.md)).

The *why*: surf is something you go do at a specific time, and you go when it's
*best*, not when it's average. Averaging the whole day would let a calm,
fireable dawn get dragged down by a blown-out, onshore afternoon — exactly the
thing the day pill should be *celebrating*, not hiding. And it is clamped to
daylight (6 AM–7 PM) because a perfect glassy 3 AM is useless: you can't see, and
you won't paddle out. The dot on each `WeekStrip` pill is `summarizeDay`'s rating;
the `HourlySurf` breakdown in the detail panel is where you see how it evolves
hour by hour around that peak.

---

## Constants

```ts
export const COAST_FACING_DEG = 110; // Stone Harbor beach faces ~ESE
// => offshoreBearing = (110 + 180) % 360 = 290° (WNW), the grooming morning land breeze
// => onshore (blows it out) = 110° (ESE)
```

`COAST_FACING_DEG` is the one geographic constant in the scorer. It is correct
for Stone Harbor and is overridable per `scoreHour` call (`coastFacingDeg?`) so
the same pure function can serve other beaches when a per-location coast bearing
is wired up. Everything offshore-related derives from it; change this one number
and the whole wind model rotates to a new coastline.

---

## Calibration scenarios

These are the regression cases. Each is a known real-world NJ situation with the
rating (and approximate score) the model is *expected* to produce. If a tuning
change breaks any of these, the change is wrong — these encode the
"~1–3 good mornings/week" target in concrete form.

| Scenario | Conditions (rough) | Expected rating | Approx score |
|----------|--------------------|:---------------:|:------------:|
| **Dead flat** | No swell, knee-high or less | `flat` | **12** |
| **Onshore summer slop** | Small, short period, onshore wind | `poor` | **22** |
| **Small clean windswell** | Small but clean, light wind, short period | `fair` | **45** |
| **Clean chest-high AM** | Chest-high, light/offshore wind, decent period | `good` | **77** |
| **Head-high groundswell** | Head-high + long-period groundswell + offshore | `epic` | **96** |
| **Oversized storm** | Well overhead, blown out (onshore), closing out | `poor` | **25** |

Read down that last column and you can see every gate working:

- The **oversized storm scoring `poor` (25), not great**, is the wave-hump
  penalty (`> 8 ft`) + the junky-wind cap doing their jobs. Big ≠ good.
- The **small clean windswell capping at `fair` (45)**, despite perfect wind, is
  `sizeCeiling` refusing to let a tiny day reach "good." Clean ≠ good without size.
- The **head-high groundswell reaching `epic` (96)** is the only row that clears
  the epic gate — head-high size *and* groundswell period, together.
- The **clean chest-high AM landing at `good` (77)** — high in the band but not
  epic — is the system working as designed: a great, alert-worthy morning that is
  honestly *not* a once-a-season event.

---

## Research basis & sources

The thresholds above are not guesses; they were tuned against how mid-Atlantic
surf forecasting actually describes this coast. General surf-forecasting
background used (clearly framed as **general domain knowledge**, applied to the
NJ-specific tuning):

- **NJ summer baseline ≈ 0–2 ft on 5–9 s windswell**, best surf on a **SE swell
  with NW (offshore) wind** — the empirical pattern the wave/wind/period curves
  are shaped to reward.
- **Windswell vs. groundswell by period:** `< 10 s` is local windswell; `10–12 s`
  is quality groundswell — the dividing line the period sub-score and the epic
  gate are built on.
- **Beach breaks close out as size climbs** — the reason the wave sub-score is a
  hump with a hard penalty above ~8 ft rather than a ramp.

Sources consulted during the build (mid-Atlantic regional forecasts + general
surf-science explainers):

- **swellinfo.com** — Seaside Heights, NJ regional forecast.
- **deepswell.com** — Long Beach Island (LBI), NJ.
- **surf-forecast.com** — Ocean City, NJ (8th St).
- **surfline.com** — "wave period explained" and "groundswell vs. windswell"
  explainers (general background, not NJ-specific data).

---

## How to re-tune (quick reference)

If Connor reports the score "feels off" after a real session, this is the
diagnosis order:

| Symptom | Most likely knob |
|---------|------------------|
| "Good" fires too often / alert is noisy | Lower the **`sizeCeiling`** curve at small/medium sizes. |
| Clean chest-high mornings read as "fair" | Raise the **`sizeCeiling`** curve. |
| Blown-out days leak into "good" | Lower the **junky-wind cap** (`56`) and/or steepen the wind magnitude falloff. |
| Light onshore dawns scored too harshly | Raise the **glassy threshold** (~5 mph). |
| Big closeout storms scored too high | Steepen the **`> 8 ft` wave penalty**. |
| "Epic" never / always fires | Adjust the **epic gate** (`wave ≥ 88` / `period ≥ 82`). |
| Whole coast feels rotated wrong | Re-check **`COAST_FACING_DEG` (110)** → `offshoreBearing` (290°). |

After any change, **re-run the calibration table** above. If all six rows still
land in their expected ratings, the change preserved the model's intent. If they
don't, you've moved the goalposts — make sure that's deliberate, and update both
the code *and* this document.
