# Surface & Geometry Consistency Lock

To eliminate cross-section visual drift (where the hero looks refined but
below-the-fold sections devolve into generic cards), lock all four rules in
`:root` before writing any component CSS. Never mix a second rule anywhere on
the page.

## 0. Cohesive Tonal Color Systems (When Palette Is Open)

When the user does not specify exact colors, avoid generic gray-on-white or
uncoordinated accent picks. Commit to **one cohesive tonal family** whose
surfaces, borders, muted text, and accent share the same hue/material lineage
(every pairing meets WCAG AA `>= 4.5:1`):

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

## 3. Style Archetype Overrides

Original baseline rules restrict monospace fonts and decorative numbering to
prevent generic AI bloat. When the user explicitly locks one of these archetypes
in Grill-me, apply the corresponding scoped override:

- **Precision DevTool / CLI / Telemetry Console**:
  - Enable `mono_exemption: true` (e.g., `JetBrains Mono` / `IBM Plex Mono`) for
    latencies, throughput readouts, memory addresses, coordinates, and SQL/token
    streams.
  - Enable `compact_telemetry_exemption: true` (4th `12px` compact scale step
    with `font-variant-numeric: tabular-nums`) when approved in Round 2.
- **Swiss Industrial / Architectural Blueprint**:
  - Allow structured grid coordinates and physical dimension callouts directly
    tied to Canvas/SVG geometry (never fake marketing `"LIVE"` dots).

## 4. Reference Anchor Extraction

If the user supplies a reference screenshot or existing component:

1. Extract its exact 3-step background ramp, border alpha, radius family, and
   font weight pairs into `:root`.
2. Reuse those exact tokens across every newly authored section — never invent
   a new card style below the fold.
