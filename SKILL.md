---
name: gemini-frontend-design-pro
description: >-
  Grill-me-driven, spec-gated frontend design and engineering skill built on
  Google Gemini's gemini-frontend-design. Pre-reads repo facts, resolves
  ambiguous UI/style trade-offs via frontier decision trees, locks a 5-dimension
  FRONTEND-SPEC contract (color/WCAG, typography, surface/geometry consistency,
  composition rules, and scroll/3D motion choreography), and visually verifies
  rendered output. Use whenever creating, redesigning, or elevating websites,
  dashboards, interactive product launches, or web apps.
license: Apache-2.0
metadata:
  author: endlessYoung
  upstream: google-gemini/demolab (gemini-frontend-design v1.0.0)
  version: "1.0.0"
---

# Gemini Frontend Design Pro

Strong frontend engineering does not start with guessing pixels in a single
prompt. It starts by **reading the codebase**, **resolving design ambiguities
with the user via Grill-me**, **freezing a 5-dimension `FRONTEND-SPEC` hard
gate**, and then executing with **quantified typography, unified surface
geometry, bespoke scroll/3D motion choreography, and rendered visual
verification**.

This skill extends Google Gemini's `gemini-frontend-design` (v1.0.0, Apache-2.0)
with four production upgrades:

1. **Repo Fact Pre-Read & Grill-me Frontier Interview** (`references/grill-protocol.md`)
2. **5-Dimension `FRONTEND-SPEC` Hard Stop Gate** (`references/frontend-spec-template.yaml`)
3. **Surface & Geometry Consistency Lock + Archetype Overrides** (`references/surface-geometry-lock.md`)
4. **Scroll-Driven 3D / Physics Motion Choreography** (`references/motion-choreography.md`)

---

## Progressive Loading Workflow

Follow these stages in strict order. Do **not** skip ahead to writing HTML/CSS/JSX
until Stage 2 (`FRONTEND-SPEC`) is explicitly confirmed.

### Stage 0 — Repo Fact Pre-Read (Silent, Before Asking Anything)

Separate **Facts** from **Decisions**:

- **Facts** come from the codebase — never quiz the user about them.
  Automatically inspect `package.json`, build config, CSS variables / Tailwind
  `@theme`, existing `DESIGN.md`, font setup, routes, and real domain data
  schemas (e.g., API fields, telemetry metrics, product specs).
- **Decisions** are genuine trade-offs only the user can make (layout priority,
  multi-style composition rule, visual mood, scroll choreography budget,
  telemetry font exemptions).

### Stage 1 — Grill-me Frontier Interview (1–2 Concise Rounds)

Read `references/grill-protocol.md` when facing open-ended or multi-style
requests.

- Ask only the current **Frontier** (independent, unblocked high-impact
  questions — 2 to 3 items per round, each with a clear `(Recommended)` default
  derived from Stage 0 repo facts).
- **Round 1 (Top-Level Architecture & Composition Rule)**:
  - Lock `opening_format`: `content_direct` (dashboards, docs, news, tools),
    `full_bleed_hero` (brands, storefronts, editorial), or `pinned_scroll_stage`
    (interactive hardware/product storytelling).
  - If the user asks to blend competing styles or dual intents (e.g. "3D scroll
    teardown + live technical configurator"), push back once on vague "merge
    both" answers and force an explicit **Composition Rule**:
    - `shared`: one grid, palette, and type scale across all sections.
    - `switched`: clean route or toggle boundary switching full themes.
    - `layered`: shared structural skeleton & tokens, distinct interactive roles
      on the same stage.
    - `split`: hero vs. below-the-fold layout handoff sharing core color and
      border tokens.
- **Round 2 (Design Primitives & Motion Details)**:
  - Expand **only** along the branch locked in Round 1: color mood, radius
    family, surface grammar, domain-specific data visualization mapping, scroll
    distance (`320vh`–`420vh`) & physical keyframes, and any justified exemptions
    (e.g., 4th `12px` monospace telemetry step for dense consoles).

### Stage 2 — `FRONTEND-SPEC` Hard Stop Gate

Before writing any UI component or stylesheet, emit a concise 5-dimension
`FRONTEND-SPEC` (schema in `references/frontend-spec-template.yaml`) and wait
for user confirmation:

1. **Architecture & Ownership**: `opening_format`, `composition_mode`, section
   ownership.
2. **Color & Contrast Primitives**: 3-step surface hierarchy (`surface_0/1/2`),
   primary/muted text meeting WCAG AA (`>= 4.5:1`), and one deliberate accent.
3. **Typography Primitives**: `<= 2` font families (explicit `mono_exemption`
   only for CLI / telemetry / docs), strict 3-size body discipline (`>= 13px`
   above the fold; optional 4th `12px` compact step only if approved in Round 2),
   `tabular-nums`, and `<= 65ch` body measure.
4. **Geometry & Surface Lock**: exactly one `radius_family` (`zero_0px` |
   `concentric_6_12` | `pill_16_999`) and one `border_grammar` (`exposed_1px_grid`
   | `hairline_top_specular` | `tonal_paper`), plus `forbidden_chrome`.
5. **Motion & Scroll Choreography**: explicit CSS transition properties
   (`140ms–240ms`, `cubic-bezier(0.22, 1, 0.36, 1)`, never `transition: all`),
   scroll percentage keyframes (when pinned stage is used), and
   `prefers-reduced-motion` fallback.

---

## Core Visual & Engineering Standards (Inherited + Upgraded)

### 1. Visual Direction & Color Discipline

- Honor explicit style requests; otherwise derive palette, contrast, and
  materiality from the subject's real domain (avoid reflexive warm-beige or dark
  slate + neon purple defaults).
- Keep desktop navigation on a single compact line with stronger visual presence
  on the brand mark than menu links; let hero surfaces bleed to `y = 0` behind a
  borderless header.
- Define all tokens in `:root` / `@theme` and enforce **100% cross-section token
  reuse** from hero to footer (see `references/surface-geometry-lock.md`).

### 2. Opening Format Fit

- **Skip a hero banner when immediacy is the point**: dashboards, telemetry
  consoles, news front pages, blogs, docs, utilities, and CVs open directly into
  live content (`content_direct`). Never hide data behind a `100vh` marketing
  banner.
- **When a hero is earned**: abandon the generic `50/50` split template (`left H1
  + paragraph + 2 buttons + bottom KPI strip | right media box`). Use full-width
  monumental type, full-bleed living canvas, layered depth occlusion, or a
  scroll-pinned interactive stage. Keep hero supporting copy `<= 25` words with
  at most one primary CTA and zero bottom KPI strips.

### 3. Surface & Geometry Consistency Lock

Read `references/surface-geometry-lock.md` before styling. Never mix two radius
families or two border grammars on the same page. If the user provides a
reference screenshot or existing component, extract its 3-step background ramp,
border alpha, radius values, and font weights into `:root` first and reuse them
across every section.

### 4. Scroll-Driven & Interactive Motion Choreography

Read `references/motion-choreography.md` when building interactive product
stages, architectural/hardware demos, or live telemetry visualizations.

- Use content-driven pinned scroll stages (`320vh`–`420vh`) where scroll
  progress drives real geometric/physical transformations (camera zoom, 3D yaw
  rotation, axial layer explosion, iris/aperture convergence, sun-path shadow
  casting, or load-pressure curves).
- Keep UI micro-transitions brisk (`140ms–240ms`, smooth ease-out), animate
  `transform` / `opacity` / `clip-path`, avoid idle bobbing loops, and honor
  `@media (prefers-reduced-motion: reduce)`.
- On utility tools, news feeds, docs, and dense data views, keep scrolling
  native and immediate unless scroll explicitly maps to a domain control.

### 5. UI & Copy Anti-Patterns (Strict Ban)

- **No decorative chrome**: no `.eyebrow` / `.kicker` micro-labels above
  headings; no decorative non-interactive pills, badges, or category tags; no
  synthetic `"LIVE"` pulsing dots, `"SCROLL"` cues, or decorative `01/02`
  prefixes unless genuinely sequential.
- **No button walls or nested card cages**: at most one primary CTA per content
  section; use connected segmented controls, tabs, radios, switches, or direct
  canvas interaction for mode/filter choices; group via whitespace, `1px`
  dividers, or surface tint rather than card-inside-card boxes.
- **Direct, domain-grounded copy**: cut filler (*"seamless"*, *"reimagined"*,
  *"elevate"*), avoid `<br><em>` italic headline splits, and avoid em-dashes in
  generated UI copy.

---

## Stage 3 — Pre-Delivery Audit & Visual Verification

Before finishing, audit both code and rendered output:

- [ ] **Spec fidelity**: every token, composition rule, and exemption matches
      the user-confirmed `FRONTEND-SPEC`.
- [ ] **Opening & hierarchy**: correct `opening_format`, `<= 2` font families
      (or approved `mono_exemption`), `<= 3` body sizes (or approved 4th `12px`
      telemetry step), zero `< 13px` text above the fold unless exempted, and
      `<= 65ch` prose measure.
- [ ] **Geometry lock**: single `radius_family` and single `border_grammar`
      sustained from top to footer; zero forbidden chrome.
- [ ] **Motion hygiene**: explicit CSS transition properties, zero `transition:
      all`, smooth `requestAnimationFrame` scroll interpolation, and working
      `prefers-reduced-motion` fallback.
- [ ] **Visual inspection**: run a local server and capture desktop (opening +
      scrolled below-the-fold states) and mobile (`390x844`) screenshots; fix
      any text clipping, label overflow, or contrast defects in one focused
      pass.
