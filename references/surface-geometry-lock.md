# Surface & Geometry Consistency Lock

To eliminate cross-section visual drift, lock all four rules in `:root` before
writing component CSS. Never mix a second rule anywhere on the page.

## 0. Cohesive Tonal Color Systems (When Palette Is Open)

When colors are unspecified, commit to **one cohesive tonal family** whose
surfaces, borders, muted text, and accent share one hue lineage (WCAG AA `>= 4.5:1`):

| Tonal Family | `surface_0 / 1 / 2` | `text_primary / muted` | `accent_sole` | Best Fit |
|---|---|---|---|---|
| **Celadon Mist** | `#EDF1F0 / #F7F9F8 / #E1E8E6` | `#12201E / #4A605C` | `#1E6B61` | Ceramic/medical hardware, calm light consoles |
| **Glacier Slate** | `#F1F5F9 / #FFFFFF / #E2E8F0` | `#0F172A / #475569` | `#1D4ED8` | Telemetry dashboards, technical docs, SaaS |
| **Obsidian Brass** | `#090B0E / #11151B / #181E27` | `#F0ECE2 / #959CA8` | `#D4A359` | Precision hardware, audio/optical instruments |
| **Graphite Cyan** | `#0B0E14 / #121722 / #1A2232` | `#F1F5F9 / #8B96A8` | `#2DD4BF` | DevTools, edge networks, CLI workspaces |
| **Archival Pine** | `#F5F4EF / #FCFBF8 / #EAE7DC` | `#171C18 / #525B53` | `#2F5D46` | Editorial publications, architecture, essays |

## 1. Radius Family (Choose Exactly One)

| Family | Tokens | Best Fit |
|---|---|---|
| `zero_0px` | `--radius-sm: 0px; --radius-lg: 0px;` | Swiss industrial blueprints, architectural publications, brutalist editorial grids. Zero pills or rounded badges anywhere. |
| `concentric_6_12` | `--radius-sm: 6px; --radius-lg: 10px–12px;` | Precision DevTools, hardware configurators, engineering consoles. Outer radius visually wraps inner radius + padding. |
| `pill_16_999` | `--radius-card: 16px; --radius-cta: 999px;` | Tactile consumer products, friendly editorial storefronts. |

## 2. Surface & Border Grammar (Choose Exactly One)

- **`exposed_1px_grid`**: Parent container uses the border color as its
  background with `display: grid; gap: 1px;`; child cells fill solid surface
  colors. Every section aligns cleanly on the same structural hairline grid.
- **`hairline_top_specular`**: Dark precision interfaces pair
  `border: 1px solid rgba(255, 255, 255, 0.08)` with
  `box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.09)` and differentiate depth
  through 3 subtle surface luminance steps (`surface_0 < surface_1 < surface_2`)
  instead of muddy drop shadows.
- **`tonal_paper`**: Light editorial and laboratory consoles separate regions
  purely via crisp tonal background shifts (`#f3f5f8` vs `#ffffff`) and `1px`
  hairline dividers, with zero heavy box shadows.

## 2b. Showcase & Editorial Haptic Primitives (Non-Console Pages)

For product launches, brands, and editorial sites, prevent "spreadsheet UI":
- **Floating Glass Island Nav**: Detached top pill (`backdrop-filter: blur(20px)`)
  that auto-adapts light ↔ dark glass when crossing dark stages.
- **Double-Bezel Enclosures**: Outer translucent tray (`padding: 8–10px`, radius
  `28–32px`) + inner concentric core + `inset 0 1px 0` top rim + hue-matched
  ambient shadow (never harsh pure black).
- **Photo Contrast & Seamless Cutout Compositing**: Back any text over textured
  photography with a frosted glass pill or tonal scrim (`>= 4.5:1`). Composite
  dark-studio renders onto a static obsidian backdrop via `mix-blend-mode:
  lighten` + radial feather mask so volumetric glow color shifts never expose
  rectangular edge seams.
- **Material Polish**: Fixed `opacity: 0.03` SVG film grain (`pointer-events:
  none`) and `lining-nums tabular-nums` on serif display numerals.

## 3. Style Archetype Overrides

When the user explicitly locks one of these archetypes in Grill-me, apply its
scoped override:

- **Precision DevTool / CLI / Telemetry Console**: Enable `mono_exemption: true`
  (`JetBrains Mono` / `IBM Plex Mono`) for latencies, memory addresses,
  coordinates, and token streams, plus `compact_12px_exemption: true` when
  approved in Round 2.
- **Swiss Industrial / Architectural Blueprint**: Allow structured grid
  coordinates and dimension callouts tied directly to Canvas/SVG geometry.

## 4. Reference Anchor Extraction

When given a reference screenshot or component, extract its 3-step background
ramp, border alpha, radius family, and font weight pairs into `:root`, and reuse
those exact tokens across every section.
