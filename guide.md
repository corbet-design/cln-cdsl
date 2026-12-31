# How to describe looks

## 1. What looks decide, and the border

A look is the shared visual base other categories build on: essence, colour roles (optionally from a `brand`), typefaces and scale, corners and borders, elevation, and spacing. Viewers recognise it before reading: first by polarity, figure–ground contrast, and accent pop, then by letterform anatomy and surface edges.

- **Brand (`cdsb`)** owns character, marks, and core swatches/faces; when `brand` is set, omitted `polarity`, `ground`, `ink`, `accent`, `palette`, `display-face`, `body-face`, and `mono-face` inherit from `cdsb` (fields set here override or extend them). When `cdsb.polarity` is `substrate`, this look sets its own `light` or `dark` `polarity`, `ground`, and `ink`.
- **Pages (`cdsp`)** owns page size, grids, margins, and measure; **UI (`cdsu`)** owns components, states, and density; **Graphics (`cdsg`)** owns charts and diagrams; **Images (`cdsi`)** owns lighting and camera; **Motion (`cdsm`)** owns timing and easing; **Web (`cdsw`)** owns reference web pages.

## 2. Where to start

Fill in `essence` (`character`, `signature`, `never`) first. Next, five fields give a working visual core: `polarity`, `ground`, `ink`, `accent`, and `body-face`. Add `surface`, `ink-muted`, `accent-ink`, and `border` to finish the palette; leave `type-steps` and `space-steps` unset when sizes derive cleanly from `type-ratio` and integer multiples of `space-base`.

## 3. Describing an entry well

**Tokens and type.** Exact hex/OKLCH colours, font stacks, pixel sizes, and radii beat vague words (`"modern"`, `"clean"`). Use `type-steps` (`[12, 14, 16, 20, 28] px` starting point, `fleet`/`wegoplace`) or `type-ratio`; `12 px` is a common UI floor (`fleet`/`wegoplace`; `10–11 px` for dense review metadata in `wip`). Add extended-Latin (`fleet`) and non-Latin fallbacks so glyphs never snap mid-word, freeze variable fonts to static weights in 3D (`one-shot/craft/type.md`), and note in `words.md` if human counters use proportional `tabular-nums` while `mono-face` stays for machine tokens (`fleet`).

**Faces and their files.** Of each of `display-face`, `body-face` and `mono-face` a generator gets the first family that a shelf holds (`fonts/<family>/`, the client's before ours), so name a family exactly as its `font.toml` does, the wanted one first; every name passed over is told to whoever set the work.

**Contrast and washes.** 8-bit alpha compositing can push exact `4.5:1` pairs under AA; `fleet` lifts muted ink to `4.6:1` on selected rows, and `wegoplace` sets `success`/`danger` to `4.8`–`5.0:1` on light washes. Keep non-text rings and outlines at WCAG `3.0:1`. *Break text contrast only* for large display text (WCAG `3.0:1`, `wegoplace`), icons, placeholders, or disabled controls.

**Colour-blind and action separation.** About 1 in 12 viewers sees red and green poorly (`one-shot/craft/light-colour.md`); separate `success`, `danger`, and `palette` by lightness as well as hue (greyscale + full red/green/blue-blind check, Machado et al. 2009), and keep `danger` apart from `accent` in perceived lightness and hue (OKLab). Filled `palette` swatches need polarity-specific light/dark values with contrasting ink (`wegoplace`). *Break status hue separation* when icons or words accompany state (`cdsu`/`cdsg`), and *`danger`-vs-`accent`* only without destructive actions.

**Dark grounds and real light.** `#000000` `ground` with stepped dark neutrals (`#151513`, `#f1efea` ink) suits crisp UIs (`fleet`, `wegoplace`); 2D review surrounds sit just above black (`#090909`, `wip`), while 3D scenes lift `ground` (`#05070D`, `santa-boss-fights` `ART.md`) with floor/falloff to avoid black voids (`one-shot/craft/light-colour.md`, `claude-video-skills` `look-and-light`). Judge lit/3D looks in scene light—warm light shifts albedos (`most-satisfying-animation`, CC BY 4.0) and Khronos PBR Neutral crushes linear reflectance `< 0.08` (`de-kat-windmill/docs/decisions.md`), so choose `AgX` for lit scenes or `Standard` for exact swatches (`one-shot/craft/light-colour.md`).

**Surfaces, ink, borders, and rhythm.** Keep clear value separation between `ground`, `surface`, and `surface-alt`. Never dim readable text with `opacity < 1`; set an explicit ink token. Use opaque mixed `border` colours where strokes cross so intersections do not double, and translucent borders over varied surfaces or photos. `radius` holds the card/container stop (note per-size stops like `8/12/16/24 px` in `words.md`, `fleet`/`wegoplace`), and `space-steps` separates groups by job (`4` bound, `8` icon/label, `12` row, `32` group, `48 px` section in `fleet`).

**`words.md` and `examples/`.** `words.md` holds intent and `accent` limits; hard bans belong in `never` paired with a positive field (`never = ["drop shadows"]` + `elevation = "hairline"`). `examples/` isolates colour, surface, and type: list `shows`, state in `note` what to inspect and ignore, add `like = false` examples, and inspect at **100% scale** and **~360 px width** (`one-shot/craft/composition.md`, `one-shot/tendencies.md`).

| Mistake | How to spot it |
|---|---|
| Muted/semantic ink fails on `surface` or washes | Measure `contrast-min` on every surface and tint, not just `ground` |
| `opacity < 1` text or doubled crossing borders | Check text opacity and stacked alpha strokes |
| `danger`/`accent` or red/green confusion | Check greyscale and Machado CVD simulation |
| Swatches drift or highlights blow out in 3D | Sample scene-lit pixels (`look-and-light`); flag `> 25%` above `215/255` (`one-shot/tools/checks.py` starting point) |
| Approved from contact sheets alone | Inspect at 100% real size and ~360 px phone width |

## 4. Sublevels and shared entries

**Sublevels** (`entries/<name>/<sublevel>/`) record only what changes: **opposite polarity** (`light/` or `dark/`) overrides `polarity`, `ground`, `surface`, `surface-alt`, `ink`, `ink-muted`, `border`, `shadow`, and polarity-specific `palette` / `accent` lightness while keeping `signature` and `never` polarity-neutral; **medium adaptation** (`print/`) adjusts `type-base` or sets `elevation = "flat"` with `"shadow"` in `clear`. **Shared entries** (`shared/<name>/`) hold portable modifiers (`high-contrast`, `monochrome`, `flat-print`, `sharp-corners`).

## 5. Mixing

Mixing blends two or three looks (`from` records each parent's share) via trial candidates:
- **Can lie in between**: colours (`ground`, `surface`, `ink`, `accent`, `border`) interpolated in `oklch`, plus continuous numbers rounded to clean stops; re-check `contrast-min` and CVD separation afterwards.
- **Must be taken whole**: `polarity`, each font stack (`display-face`, `body-face`, `mono-face`), `type-steps`, `elevation`, `border-style`, `pattern`, and `brand` (keep one shared brand or clear it).
- **What goes wrong**: sRGB/HSL interpolation muddies midpoints; simultaneous contrast shifts `accent` on a new `ground`; mixing `hard-shadow` with delicate serifs clashes; merging `palette` lists dilutes focus.
- **Fresh `essence` & shifts**: reorder `character`, unite `never`, write a **new `signature`**. **Warmer** nudges neutrals toward amber in `oklch`, softens `#000`/`#fff` ink, shifts `accent` warm, and favours humanist type; **sharper** pulls `radius` to `0`, favours `hairline`/`flat`, and tightens `line-height-display`; **quieter** lowers `accent` chroma and trims `palette`.

## 6. Together with others

| Companion | Must agree on | May contrast on purpose |
|---|---|---|
| `cdsb` brand | `accent`, `ground`/`ink` polarity, and core faces when `brand` is linked | Opposite-polarity sublevel (unless `cdsb.never` forbids it) or muted palette |
| `cdsp` pages | `polarity`, `type-base`, `line-height`, and `body-face` proportions (proportional glyphs are narrower than `ch`'s zero, so calibrate `cdsp.measure` to `body-face`) | Column density or wider margins with the same look tokens |
| `cdsu` ui | `polarity`/`appearance`, `contrast-min`, `radius`, `elevation`, touch input `>= 16 px` (`wegoplace`), and icon/word pairing on semantic colours | Tight vs. spacious `density` and interactive state treatments |
| `cdsg` graphics, `cdsd` decks | `ground`/`surface`/`ink`/`accent`/`palette` and `display-face`/`body-face` | Inverted canvas on one chart/slide or larger projection scale |
| `cdsi` images | Overall `polarity`, colour temperature harmony, and focal `accent` discipline | Warm photography framed inside a cool technical slate look |
| `cdsm` motion | Physical weight (`flat`/`hairline` with crisp cuts; `soft-shadow`/`translucent` with smooth easing) | Lively motion offsetting an austere typographic look |
| `cdst` tone | Overall `character` register | Deadpan look carrying dry, playful copy |
| `cdsc` cad | `ground`/`surface`/`accent`/`palette` and `radius` align with `colour`, `opacity`, `roughness`, `edge-size` | Matte physical body (`roughness` high) against crisp accent details |
| `cdsh` humour | Caption legibility, type hierarchy, and `contrast-min` | Crisp serious look framing absurd `mock-document` copy |
| `cdsj` journeys | Visual tokens hold across steps and handoffs so channel jumps stay trusted | Accent emphasis on `goal` arrival |
| `cdsk` keynotes, `cdss` stories | Stage-legible `polarity` and `contrast-min` (passed via `cdsd`/`cdsg`/`cdsi`); mood fits reading | One look across varied story `genre`s |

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

- **Adopted schemes**: **Design Tokens Format Module 2025.10** (`dtcg`); **Posit `brand.yml`** (`brand-yml-color`, `brand-yml-typography`); **shadcn/ui** (`shadcn-theming`); **W3C WCAG 2.2** (`wcag`); and **W3C CSS Backgrounds and Borders 3** (`css-backgrounds`, plus pattern names `none`, `dots`, `grid`, `lines` from `cdsw/rules/looks/shapes.toml`).
- **Supporting craft, tools, and perception research**: **Radix Colors**, **Carbon Design System**, **Fluent 2 Elevation**, **Butterick's Practical Typography**, **Utopia**, **Tailwind CSS**, **Tokens Studio**, **Fleet** & **WIP** & **One Shot** & **Claude Video Skills** & **Santa Boss Fights** & **De Kat** (Imaginative Prompting, MIT), **Most Satisfying Animation** (Imaginative Prompting, CC BY 4.0), **WeGoPlace** (NeedWright LLC, MIT), **Machado et al. (2009)** (`machado-cvd`), **OKLab** (`oklab`), and perception/typographic craft (`pre-attentive`, `simultaneous-contrast`, `typeface-anatomy`, `vox-atypi`, `swiss-style`, `flat-design`).
- **Where this form departs and why**: (1) uses `ground`, `ink`, `accent`, `polarity`, `display-face`, `body-face`, `mono-face` to match `cdsb` and `cdsd`; (2) stores flat `px` numbers rather than nested DTCG JSON or CSS `rem` so all categories share one unit; (3) models dual polarity via sublevels rather than nested light/dark maps; (4) leaves `duration`/`cubicBezier` to `cdsm`, component states to `cdsu`, and line measure/breakpoints to `cdsp`.
