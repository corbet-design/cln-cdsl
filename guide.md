# How to describe looks

## 1. What looks decide, and the border

A look is the shared visual base that other categories build on: essence, colour roles (optionally mapped from a `brand`), typefaces and scale, surface corners and borders, elevation depth, and spacing rhythm. People recognise a look in milliseconds before reading a word: first by light/dark polarity, figure–ground contrast, and accent pop, then by letterform anatomy (serif vs. grotesque vs. geometric) and surface edge treatment (dead-flat rules vs. soft shadows vs. hard offsets). Two looks with identical pixel sizes and line heights still feel worlds apart when their typeface anatomy, neutral warmth, or elevation idiom differs.

- **Brand (`cdsb`)** owns brand character, marks, and core brand swatches and faces; when `brand` is set, omitted `polarity`, `ground`, `ink`, `accent`, `palette`, `display-face`, `body-face`, and `mono-face` inherit directly from `cdsb` (all three typeface fields are already lists there), while fields set here override or extend them. If `cdsb.polarity` is `substrate`, this look sets its own `light` or `dark` `polarity`, `ground`, and `ink`.
- **Pages (`cdsp`)** owns page size, grids, columns, margins, and line measure; **UI (`cdsu`)** owns components, interactive states, and density; **Graphics (`cdsg`)** owns chart and diagram types; **Images (`cdsi`)** owns scene, lighting, and camera; **Motion (`cdsm`)** owns timing and easing; **Web (`cdsw`)** holds older-shape web design layouts.

## 2. Where to start

Fill in `essence` (`character`, `signature`, `never`) first so any generator or reviewer grasps the look immediately. Next, five fields give a working visual core:

1. `polarity` — `light` or `dark`
2. `ground` — main canvas colour
3. `ink` — primary text colour
4. `accent` — signature highlight colour
5. `body-face` — primary body typeface stack

Add `surface`, `ink-muted`, `accent-ink`, and `border` to finish the palette. Leave `space-steps` unset when spacing uses uniform integer multiples of `space-base`.

## 3. Describing an entry well

**Fields** hold exact, verifiable tokens: hex or OKLCH colours, font family stacks, numeric weights, ratios, pixel sizes, and corner radii. Specific values (exact hex codes tied to roles, named font families, explicit `radius`) beat vague adjectives like "modern" or "clean", which cause generators to fall back to generic defaults; assign every chosen typeface and colour explicitly to its role so generators do not substitute unrequested defaults.

**`words.md`** holds proportion, intent, and usage guidance that tokens cannot state: how generous whitespace should feel, how neutral temperatures balance, or where `accent` may appear (such as links only, never large fills). Hard visual prohibitions (such as no cream grounds or no drop shadows) belong in `never`, not `words.md`. Because image and visual generators often ignore or misread bare negative phrases, always pair a `never` rule with a positive commitment in `character`, `signature`, and concrete field values (for example pairing `never = ["drop shadows"]` with `elevation = "hairline"`).

**`examples/`** shows the look on paper or screen — a swatch sheet, type specimen, or simple card study isolating colour, surface, and type rather than complex layout. Visual references carry surface feel and spacing rhythm more reliably than prose alone. List demonstrated fields in `shows` (or leave empty for the whole impression), and write `note` to state **what to look at and what to ignore** (for example: *"Look at the contrast between ground, surface, and ink-muted, and the 1 px border. Ignore the sample copy."*). Add negative examples (`like = false`) to rule out muddy mid-tones or oversized radii.

## 4. Sublevels and shared entries

**Sublevels** (`entries/<name>/<sublevel>/`) record only what changes for a variant:
- **Opposite polarity**: put the default mode in `entry.toml` and add a `light/` or `dark/` sublevel overriding `polarity`, `ground`, `surface`, `surface-alt`, `ink`, `ink-muted`, `border`, and `shadow`, while adjusting `accent` and `accent-ink` lightness to keep `contrast-min` and inheriting `character`, `signature`, `never`, typefaces, and `radius`. Keep `signature` and `never` polarity-neutral on dual-polarity looks, or override them in the sublevel so resolved entries never contradict themselves.
- **Medium adaptation**: e.g. `print/` changing `type-base` or setting `elevation = "flat"` and listing `"shadow"` in `clear`.

**Shared entries** (`shared/<name>/`) hold cross-cutting modifiers combined with any look: high-contrast (`contrast-min = 7.0`), flat print, or sharp corners (`radius = 0`).

## 5. Mixing

Mixing blends two or three looks into a new entry (`from` records what each parent gave), evaluated through trial candidates rather than automatic lookup:

- **What can lie in between**: colours (`ground`, `surface`, `ink`, `accent`, `border`) interpolated in a perceptual colour space (`oklch`, as in CSS Color 5 `color-mix()`), plus continuous numbers (`type-base`, `type-ratio`, `weight-display`, `weight-body`, `line-height`, `space-base`, `radius`, `border-width`) rounded to clean stops. Always re-check `contrast-min` after mixing.
- **What must be taken whole from one parent**: `polarity` (there is no usable half-light/half-dark grey ground), each font stack (`display-face`, `body-face`, `mono-face`), `elevation`, `border-style`, `pattern`, and `brand` (keep from one shared brand, or clear it for a cross-brand look).
- **What usually goes wrong**: interpolating colours in sRGB/HSL creates muddy grey midpoints; simultaneous contrast makes an inherited `accent` look duller or harsher on a different `ground`; combining one parent's `hard-shadow` + thick borders with another's delicate serif and large `radius` produces a visual clash; merging `palette` lists dilutes focal hierarchy.
- **`character` and `signature` of the mix**: write a fresh `character` list ordered strongest-first for the blend, unite non-contradictory `never` rules, and craft a **new `signature`** naming what makes *this* combination unmistakable.
- **Single-adjective shifts** (e.g. *"like X, but warmer"*): **warmer** shifts neutral `ground`/`surface`/`border` slightly toward amber in `oklch`, softens pure `#000`/`#fff` ink toward charcoal/ivory, nudges `accent` hue toward amber/terracotta, and may swap a geometric `display-face` for a humanist serif or sans; **sharper** pulls `radius` toward `0`, moves `elevation` toward `hairline` or `flat`, and tightens `line-height-display`; **quieter** drops `accent` chroma, brings `surface` closer to `ground`, and trims `palette`.

## 6. Together with others

| Companion | Must agree on | May contrast on purpose |
|---|---|---|
| `cdsb` brand | `accent`, `ground`/`ink` polarity, and core faces when `brand` is linked | Opposite-polarity sublevel (when `cdsb.never` does not forbid the opposite polarity, matching a `cdsb` polarity sublevel if one exists) or medium-specific muted palette |
| `cdsp` pages | `polarity`, `type-base`, and `line-height` (aligned to `cdsp` `baseline-grid` and `measure`) | Editorial column density or wider margins with the same look tokens |
| `cdsu` ui | `polarity`/`appearance`, `contrast-min`, `radius`, and `elevation` | Tight vs. spacious `density` and interactive state treatments |
| `cdsg` graphics, `cdsd` decks | `ground`/`surface`/`ink`/`accent`/`palette` and `display-face`/`body-face` | Inverted canvas on one chart/slide or larger display scale for projection |
| `cdsi` images | Overall `polarity`, colour temperature harmony, and focal `accent` discipline | Warm natural photography framed inside a cool technical slate look |
| `cdsm` motion | Physical weight (`flat`/`hairline` pairs with crisp cuts; `soft-shadow`/`translucent` with smooth easing) | Lively motion offsetting an austere typographic look |
| `cdst` tone | Overall `character` register (clinical look with matter-of-fact prose) | Deadpan Swiss look carrying dry, playful copy |
| `cdsc` cad | `ground`/`surface`/`accent`/`palette` and `radius` align with `colour`, `opacity`, `roughness`, and `edge-size` | Matte physical body (`roughness` high) against crisp accent details |
| `cdsh` humour | Caption legibility, type hierarchy, and `contrast-min` | Crisp serious look framing absurd `mock-document` copy |
| `cdsj` journeys | Visual tokens hold across steps and handoffs so channel jumps stay trusted | Accent emphasis on `goal` arrival |
| `cdsk` keynotes, `cdss` stories | Stage-legible `polarity` and `contrast-min` (passed via `cdsd`/`cdsg`/`cdsi`, never invented on stage); editorial mood supports story reading | One look across varied story `genre`s |

## 7. Invented sample

*Invented and named `sample` for illustration only. Never create `entries/sample/`.*

`entries/sample/entry.toml`:
```toml
contract = 1
about = "Crisp, high-contrast dark slate look with a single cool accent and generous leading."
state = "draft"

[fields]
character = ["crisp", "technical", "restrained", "cool"]
signature = "1 px hairline slate frames with a single sky-blue highlight on a crisp neutral ground"
never = ["drop shadows", "warm cream grounds", "multi-accent gradients"]
polarity = "dark"
ground = "#0b1120"
surface = "#151f30"
surface-alt = "#111827"
ink = "#e2e8f0"
ink-muted = "#8892a6"
accent = "#38bdf8"
accent-ink = "#0b1120"
border = "#1e293b"
contrast-min = 4.5
display-face = ["Inter", "Segoe UI", "sans-serif"]
body-face = ["Inter", "Segoe UI", "sans-serif"]
mono-face = ["JetBrains Mono", "monospace"]
type-base = 16
type-ratio = 1.25
weight-display = 700
line-height = 1.6
line-height-display = 1.15
radius = 8
border-width = 1
border-style = "solid"
pattern = "none"
elevation = "hairline"
space-base = 8
space-steps = [0.5, 1, 1.5, 2, 3, 4, 6]
```

`entries/sample/light/entry.toml` (sublevel recording only what changes):
```toml
contract = 1
about = "Daylight counterpart on pure white ground."
state = "draft"

[fields]
polarity = "light"
ground = "#ffffff"
surface = "#f8fafc"
surface-alt = "#f1f5f9"
ink = "#0f172a"
ink-muted = "#475569"
accent = "#0369a1"
accent-ink = "#ffffff"
border = "#e2e8f0"
```

## 8. This form follows ...

- **Adopted schemes**: **Design Tokens Format Module 2025.10** (`dtcg`, Community Group Report) for token categories (`color`, `px` dimensions, `fontFamily` fallback stacks, numeric `fontWeight` `[1, 1000]`, `strokeStyle`, `border`, `shadow`, `typography`); **Posit `brand.yml`** (`brand-yml-color`, `brand-yml-typography`) for named palettes, `info`/`success`/`warning`/`danger`, and base/headings/monospace font roles and weights; **shadcn/ui** (`shadcn-theming`) for semantic surface/text/primary/accent/destructive/border/chart roles and light/dark switching; **W3C WCAG 2.2** (`wcag`) for `contrast-min` ratios (SC 1.4.3, SC 1.4.6); and **W3C CSS Backgrounds and Borders 3** (`css-backgrounds`) for borders, radii, tiled ground patterns (`none`, `dots`, `grid`, `lines` from `cdsw/rules/looks/shapes.toml`), and `box-shadow` layer syntax.
- **Supporting craft, tools, and perception research**: **Radix Colors** (`radix-colors`), **Carbon Design System** (`carbon-color`), **Fluent 2 Elevation** (`fluent-elevation`), **Butterick's Practical Typography** (`practical-typography`), **Utopia** (`utopia-type`, `utopia-space` for `space-base` and explicit `space-steps` multipliers), **Tailwind CSS** (`tailwind-theme`), **Tokens Studio** (`tokens-studio`), and perception/typographic connoisseurship (`pre-attentive`, `simultaneous-contrast`, `typeface-anatomy`, `vox-atypi`, `swiss-style`, `flat-design`).
- **Where this form departs and why**: (1) uses `ground`, `ink`, `accent`, `polarity`, `display-face`, `body-face`, `mono-face` to match sibling `cdsb` and `cdsd` (naming `brand.yml`/`shadcn/ui` terms like `background`, `foreground`, `primary` in `about`); (2) stores flat `px` numbers rather than nested DTCG `$type`/`$value` JSON or CSS `rem` so print, decks, graphics, and UI share one unit; (3) models dual polarity via sublevels rather than nested light/dark maps; (4) leaves `duration`/`cubicBezier` to `cdsm`, component states to `cdsu`, and line measure/breakpoints to `cdsp`.
