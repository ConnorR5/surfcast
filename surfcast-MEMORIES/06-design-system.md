# 🎨 Design System — Sun-Faded & Golden Hour

> How SurfCast looks, why it looks that way, and the mechanics that make it tick.
> This is the document where the **design pivot** is the whole story: SurfCast started life as a
> sleek dark OLED app, Connor rejected it outright, and it was rebuilt as a warm, sun-faded,
> 60s/70s surf-culture artifact. The good news — because the design system is CSS-variable–driven
> on top of Tailwind v4's `@theme inline`, the pivot was *mostly a re-paint*, not a re-build.

**Audience:** future-you (or anyone extending the look). If you want the algorithm, see
[07-surf-scoring.md](07-surf-scoring.md); for the component/file map, see [04-architecture.md](04-architecture.md).

---

## 1. The pivot story (read this first)

Connor cares **a lot** about design taste, and the brief from the start was explicit on posture:
*"take the reins, build it, then iterate"* — but with one non-negotiable instinct: the app should
feel **warm and analog, NOT sleek and techy**.

### v1 — "Deep Tide" (rejected)

The first shipped look was a dark, premium, **OLED / glassmorphic** treatment — call it the
"Deep Tide" aesthetic: near-black backgrounds, glassy frosted cards, cool accents, the kind of
high-contrast neon-on-black palette you see in fintech and crypto dashboards.

It was *competent*, and it was **wrong**. Connor's verdict, almost verbatim:

> too techy / fintech / sterile — "techno brainiac."

The lesson baked into this project: technically polished and *tasteful* are different axes, and
for a personal surf app the second one is the only one that matters.

### The reference photos

Instead of adjectives, Connor handed over **reference imagery**, which is what actually set the
direction:

- A **60s Mustang parked next to longboards**, shot on Kodachrome (saturated-but-faded film color).
- **Pastel surfboards** lined up — chalky coral, butter, seafoam.
- A **golden-hour surfer** silhouette, sun low and warm.
- A **rocky shore with gulls** — muted, weathered, natural.

Translated into a design brief, those photos say: **warm, sun-faded, 60s/70s surf culture; analog,
nostalgic, film-grain. NOT cold, neon, or tech.**

### v2 — Sun-Faded + Golden Hour (shipped)

The rebuild kept the *structure* (two themes, auto light/dark) but completely re-painted the
*surface*:

- **LIGHT → "Sun-Faded":** cream paper, peach top glow, faded coral, seafoam teal — daytime film.
- **DARK → "Golden Hour":** warm dusk teal-brown with an **amber horizon glow** and a **gold tide
  line** like sunset reflecting on water — explicitly **not** cold navy.

Crucially, the v1 → v2 change was **mostly CSS-variable work**. Because every color the UI uses is
a token resolved at runtime from CSS custom properties (see §4), swapping the palette re-themed the
entire app **without rewriting components**. That is the single most important architectural payoff
of this design system, and the reason the pivot took hours, not days.

---

## 2. Internal IDs vs. display names (don't get confused)

There is a naming seam worth flagging up front, because it trips people up:

| Internal theme id | Renders as (display) | Mode |
|---|---|---|
| `sunrise` | **Sun-Faded** | Light |
| `deeptide` | **Golden Hour** | Dark |

The internal ids **`"sunrise"` and `"deeptide"` are load-bearing strings** — they are used by
`ThemeProvider`, the anti-flash bootstrap script, and `lib/config.ts`. They are *historical*
(left over from the v1 "Sunrise + Deep Tide" naming) and were deliberately **not renamed** during
the pivot to avoid churning the theming plumbing. So when you read `"deeptide"` in code, picture
the warm **Golden Hour** palette, not the old OLED look. Rename them only if you are willing to
touch every one of those call sites at once.

---

## 3. The two palettes (token tables)

Both themes are defined as CSS custom properties — `:root` carries the **light / Sun-Faded** values,
and `.dark` overrides them with the **dark / Golden Hour** values. The `@theme inline` block (see §4)
maps each variable to a Tailwind utility token, so `bg-bg`, `text-primary`, `text-tide`, etc. resolve
to whichever palette is currently active.

### 3.1 Sun-Faded (light) — daytime film

Cream paper, a peach glow up top and a seafoam edge, with faded-coral as the primary and a seafoam
teal as the accent / tide color. Sepia ink for text. The mental model: a Kodachrome surf photo left
in a glovebox for forty years.

| Token / role | Hex | What it means |
|---|---|---|
| Background (`--bg`) | `#f1e4ca` | Page background — cream paper. |
| Base | `#f4ead4` | The lighter paper base tone the bg sits on. |
| Peach top glow | `#f8dcbb` | Warm glow bleeding in from the top of the screen (sunlight). |
| Seafoam edge | `#d6e6d6` | Cool seafoam tint at the screen edge — sea meets sand. |
| Surface / cards | warm paper | `glass` / `glass-strong` cards (see §5) — warm, papery, low-contrast. |
| Primary (`--primary`) | `#df6a4b` | **Faded coral** — buttons, the wordmark, key actions. |
| Accent / tide line (`--accent`, `--tide`) | `#4f9d85` | **Seafoam teal** — accents *and* the tide curve in light mode. |
| Butter | `#e3ad48` | Warm yellow — used for the "fair" rating and warm highlights. |
| Text / ink (`--text`) | `#43352a` | **Sepia ink** — primary body text, not pure black. |
| Muted (`--muted`) | `#8a6f56` | Warm muted brown for secondary text. |
| Rating · good | seafoam | Surf rating "good" swatch. |
| Rating · fair | butter | Surf rating "fair" swatch. |
| Rating · poor | terracotta | Surf rating "poor" swatch. |

### 3.2 Golden Hour (dark) — sunset on the water

This is the part Connor explicitly steered: the dark theme is **not** cold navy. It is a warm
dusk **teal-brown** with an **amber horizon glow**, a **gold** tide line (sunset glinting off the
water), warm cream text, and a soft warm glow rather than a hard neon one.

| Token / role | Hex | What it means |
|---|---|---|
| Background (`--bg`) | `#182320` | Warm dusk **teal-brown** — the night side of golden hour, never navy. |
| Base | `#151e1c` | The deeper base tone under the bg. |
| Amber horizon glow | `#4b3324` | Warm **amber** glow at the horizon — sunset, not a cold edge light. |
| Surface / cards | warm dark paper | `glass` / `glass-strong` cards (see §5), warm-toned in the dark. |
| Primary (`--primary`) | `#ef8a5d` | **Sunset coral** — primary actions, warmer/brighter than the light coral. |
| Accent (`--accent`) | `#6fb6a0` | **Faded teal** — accents. |
| Tide line (`--tide`) | `#edb069` | **Gold** — the tide curve, like sunset reflected on water (NOT teal here). |
| Text (`--text`) | `#f3e4cc` | **Warm cream** text — never stark white. |
| Glow | soft warm | The ambient glow utilities use a soft warm cast, not a cold halo. |

> **Why the tide line changes color between themes.** In Sun-Faded the tide line is **seafoam teal**
> (`#4f9d85`); in Golden Hour it becomes **gold** (`#edb069`). Both are "the right color for water at
> that time of day" — cool sea by day, sun-gilded by dusk. They are distinct tokens (`--tide`) on
> purpose; don't collapse them.

### 3.3 Semantic rating colors (both themes)

The surf-quality ratings map onto warm, photo-derived swatches in both themes:

| Rating | Light (Sun-Faded) | Dark (Golden Hour) | Tailwind token |
|---|---|---|---|
| good | seafoam | (warm-toned good) | `text-good` |
| fair | butter | (warm-toned fair) | `text-fair` |
| poor | terracotta | (warm-toned poor) | `text-poor` |

These are wired to the `SurfScore.rating` values produced by [07-surf-scoring.md](07-surf-scoring.md)
(`flat` / `poor` / `fair` / `good` / `epic`).

---

## 4. Tailwind v4 mechanics (how runtime theming works)

SurfCast uses **Tailwind CSS v4**, which is **CSS-first** — there is **no `tailwind.config.js`**.
Everything lives in `src/app/globals.css`. This is the engine room of the design system.

### 4.1 The four pieces in `globals.css`

```css
/* 1. Pull in Tailwind v4 */
@import "tailwindcss";

/* 2. Define how the `dark` variant is detected.
      Anything inside an element with class `.dark` (or .dark itself) is "dark". */
@custom-variant dark (&:where(.dark, .dark *));

/* 3. The palette lives as CSS variables.
      :root = Sun-Faded (light).  .dark = Golden Hour (dark). */
:root {
  --bg: #f1e4ca;
  --primary: #df6a4b;
  --accent: #4f9d85;
  --tide: #4f9d85;
  --text: #43352a;
  --muted: #8a6f56;
  /* ...peach glow, seafoam edge, butter, good/fair/poor, hairline, etc. */
  --surface-solid: /* opaque popover bg */;
}
.dark {
  --bg: #182320;
  --primary: #ef8a5d;
  --accent: #6fb6a0;
  --tide: #edb069;   /* gold, not teal */
  --text: #f3e4cc;
  /* ...amber horizon glow, warm dark surfaces, etc. */
}

/* 4. Map the CSS variables -> Tailwind utility tokens.
      `inline` means utilities resolve the var at use-time, so flipping
      `.dark` re-themes the whole app live, with no rebuild. */
@theme inline {
  --color-bg:       var(--bg);
  --color-surface:  var(--surface);
  --color-text:     var(--text);
  --color-muted:    var(--muted);
  --color-faint:    var(--faint);
  --color-primary:  var(--primary);
  --color-accent:   var(--accent);
  --color-tide:     var(--tide);
  --color-good:     var(--good);
  --color-fair:     var(--fair);
  --color-poor:     var(--poor);
  --color-border:   var(--border);
  --color-hairline: var(--hairline);
}
```

### 4.2 The generated utility tokens

Because of the `@theme inline` mapping, the whole UI is written in **semantic** utility classes
instead of raw hex. Components never say `bg-[#f1e4ca]`; they say `bg-bg`. The available tokens:

| Utility | Resolves to | Used for |
|---|---|---|
| `bg-bg` | `--bg` | Page / app background |
| `bg-surface` | `--surface` | Card / panel surfaces |
| `text-text` | `--text` | Primary text (ink / cream) |
| `text-muted` | `--muted` | Secondary text |
| `text-faint` | `--faint` | Tertiary / faint text |
| `text-primary` | `--primary` | Coral primary (also usable as bg/border) |
| `text-accent` | `--accent` | Teal accent |
| `text-tide` | `--tide` | The tide curve (teal in light, gold in dark) |
| `text-good` / `text-fair` / `text-poor` | `--good` / `--fair` / `--poor` | Surf rating colors |
| `border-border` / `border-hairline` | `--border` / `--hairline` | Borders and thin hairlines |

**The payoff, restated:** toggling the `.dark` class on the root element swaps every one of these
values at once, with zero re-render of component markup. That is why the v1→v2 pivot (§1) was a
palette change, not a rewrite — and why adding a new theme (§8) is mostly "write another variable
block."

---

## 5. Custom utilities & effects

Beyond the color tokens, `globals.css` defines a small set of custom utilities that give the app its
analog, papery character. These are part of the design vocabulary — reach for them rather than
re-inventing.

| Utility | What it does |
|---|---|
| `glass` | A **warm paper card** surface — the everyday card treatment. Despite the name (a v1 holdover), in v2 it reads as soft, papery, low-contrast, *not* frosted glass. |
| `glass-strong` | A heavier / more opaque variant of `glass` for cards that need more presence. |
| `tide-glow` | A soft glow applied around the tide line / hero, giving the curve a warm halo. |
| `tabular` | Tabular (monospaced-figure) numerals so data columns line up — times, temps, heights. |
| `no-scrollbar` | Hides the scrollbar on the horizontal scrollers (tide chart, week strip, hourly surf) while keeping them scrollable. |
| `edge-fade-x` | A horizontal fade mask at the left/right edges of a scroller, hinting "there's more, keep scrolling." |
| `--surface-solid` | A CSS variable for an **opaque** popover background — used so the LocationSearch dropdown isn't see-through over the page (it pairs with `z-50` to fix the v1 "dropdown renders behind everything" bug). |

### 5.1 Film grain

The signature analog texture is a **film-grain overlay**, rendered via `body::after`:

- An inline **SVG `fractalNoise`** filter (a turbulence pattern) painted across the viewport.
- **Low opacity** and a **`mix-blend`** mode so it sits *over* the content as a subtle texture, not a
  visible scrim.
- The effect: every screen looks faintly like it was printed on film stock — the single biggest cue
  that sells the "Kodachrome surf photo" feeling and the clearest rejection of the v1 sterile-digital
  look.

### 5.2 Floaty / pulse motion (and a reduced-motion caveat)

Some elements have gentle floaty/pulse motion for an analog, breathing feel. **Known nit on the
roadmap:** this motion is **not yet disabled under `prefers-reduced-motion`**, and it should be — see
[13-deploy-and-next-steps.md](13-deploy-and-next-steps.md).

---

## 6. Fonts

Two typefaces, loaded via **`next/font/google`** (so they self-host, with no layout shift), exposed
as CSS variables and then aliased to semantic roles.

| Family | Role | Character |
|---|---|---|
| **Fraunces** | Wordmark, headings, big numbers — **often italic** | A warm, "wonky" display serif. Gives the analog, vintage-editorial voice. |
| **DM Sans** | Body, data, UI | A clean, friendly humanist sans for everything functional. |

The variable plumbing:

```
--font-fraunces  →  --font-display   (Fraunces: wordmark, headings, hero numbers)
--font-dm-sans   →  --font-sans      (DM Sans: body, data, controls)
```

Pairing a **wonky warm serif** (Fraunces, leaning italic) against a **neutral sans** (DM Sans) is the
typographic half of the "warm analog, not techy" thesis — the serif does the personality, the sans
keeps the data legible.

---

## 7. Theme switching: auto + manual, and the anti-flash bootstrap

### 7.1 Auto by local hour

SurfCast picks a theme automatically based on the **local hour** at the spot:

- **06:00–19:00 → `sunrise`** (Sun-Faded / light) — daytime.
- **Otherwise → `deeptide`** (Golden Hour / dark) — evening/night.

(The 06:00 / 19:00 boundary mirrors the daylight window used elsewhere —
`DAY_START_HOUR=6` / `DAY_END_HOUR=19` in `lib/config.ts`.)

### 7.2 Manual override

There is also a **manual `ThemeToggle`**, so Connor can force light or dark regardless of the hour.
The chosen theme persists to `localStorage` under the key **`surfcast.theme`** (`LS_*` keys are
centralized in `lib/config.ts`). `ThemeProvider` reconciles the stored preference, the auto rule, and
the toggle.

### 7.3 The anti-flash bootstrap (why there's a `<script>` in `layout.tsx`)

A classic SSR/PWA problem: if you set the theme class in React after hydration, the user sees a
**flash of the wrong theme** on first paint. SurfCast avoids this with a **synchronous inline
`<script>` in `app/layout.tsx`** that runs **before the browser paints**:

1. Read the stored preference (`surfcast.theme`) / compute the auto theme from the local hour.
2. Set the `.dark` class on the root element **synchronously**, before first paint.

Because the palette is pure CSS variables keyed off that `.dark` class (§4), getting the class on the
root *before paint* means the very first frame is already in the correct theme. No flash, no flicker —
essential for an add-to-home-screen PWA that cold-starts often.

---

## 8. Future themes (designed, not yet built)

The theming system is deliberately **extensible** — adding a theme is essentially writing another
CSS-variable block plus wiring it into the toggle/auto logic. Two directions Connor liked but that are
**not yet implemented**:

| Theme | Direction |
|---|---|
| **Blueprint** | Minimal, editorial — clean and restrained, type-forward. |
| **Tidewatch** | Instrument / **dive-computer** — a precise, readout-style instrument panel. |

Both are on the roadmap in [13-deploy-and-next-steps.md](13-deploy-and-next-steps.md). When you build
them, the work is mostly: define a new variable set, decide whether it's a light or dark base for the
`.dark` mechanics, and extend `ThemeProvider` + the bootstrap to know about a third (and fourth) id.

---

## 9. Open design nits (carry-overs)

From the design-review pass, a handful of polish items remain (full list in
[13-deploy-and-next-steps.md](13-deploy-and-next-steps.md)):

- The **selected-day band is faint** in the light (Sun-Faded) theme — needs more contrast.
- **`edge-fade-x` clips** slightly at the very ends of the week strip.
- **WeekStrip pill width** is a touch under the **44pt** touch target.
- **Floaty/pulse motion** isn't gated behind `prefers-reduced-motion` (§5.2).
- General **Golden Hour polish** still wanted.

---

## 10. TL;DR for the next person

- The look is **warm, sun-faded, 60s/70s surf** — derived from real reference photos, the deliberate
  opposite of the rejected v1 OLED/fintech look.
- Two themes: **Sun-Faded** (light, cream + coral + seafoam) and **Golden Hour** (dark, teal-brown +
  amber glow + **gold** tide line). Internal ids are `sunrise` / `deeptide` — **don't rename them**.
- Everything is **CSS variables → `@theme inline` → semantic Tailwind tokens**. Re-skinning = editing
  variable blocks, not components. That's why the pivot was cheap and why new themes are cheap.
- **Film grain + Fraunces/DM Sans + warm `glass` cards** carry the analog feeling.
- An **inline anti-flash script** sets the theme before first paint; theme is auto by local hour with a
  manual toggle, persisted to `surfcast.theme`.
