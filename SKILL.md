---
name: gemini-frontend-design-pro
description: >-
  Grill-me-driven, spec-gated frontend design and engineering skill built on
  Google Gemini's gemini-frontend-design. Pre-reads repo facts, resolves
  ambiguous UI/style trade-offs via frontier decision trees, locks a 5-dimension
  FRONTEND-SPEC contract (color/WCAG, typography, surface/geometry consistency,
  composition rules, and scroll/3D motion choreography), and verifies rendered
  output. Use whenever creating, redesigning, or elevating websites, dashboards,
  interactive product launches, or web apps.
license: Apache-2.0
metadata:
  author: endlessYoung
  upstream: google-gemini/demolab (gemini-frontend-design v1.0.0)
  version: "1.3.0"
---

# Gemini Frontend Design Pro

Strong frontend engineering does not start with guessing pixels in a single
prompt. It reads the codebase first, resolves ambiguity with the user before
coding, freezes a concise `FRONTEND-SPEC`, and verifies the rendered output.

This skill extends Google Gemini's `gemini-frontend-design` (v1.0.0, Apache-2.0)
with four modular references loaded on demand:

1. `references/grill-protocol.md` — Repo Fact Pre-Read & Frontier Interview
2. `references/frontend-spec-template.yaml` — 5-Dimension `FRONTEND-SPEC` Gate
3. `references/surface-geometry-lock.md` — Radius, Border Grammar & Reference Anchor
4. `references/motion-choreography.md` — Pinned Scroll & 3D/Physics Choreography

**Scope boundary**: For single-line copy edits or isolated bug fixes that
introduce no new layout, sections, or design tokens, apply the standards in
Stage 3 directly without running Stages 1–2. For any new page, section, or
visual redesign, follow all five stages below in strict order.

---

## Five-Stage Workflow

### Stage 0 — Repo Fact Pre-Read (Silent)

Separate **Facts** from **Decisions** before asking the user anything. Silently
inspect `package.json`, build config, CSS `:root` / Tailwind `@theme`, existing
`DESIGN.md`, font pipeline, routes, and real domain data schemas. Never quiz the
user on inspectable codebase facts. In existing codebases, preserve established
design tokens by default unless the user explicitly requests a redesign.

### Stage 1 — Grill-me Frontier Interview (1–2 Rounds)

Read `references/grill-protocol.md` before interviewing on open-ended or
multi-mode tasks.

- Present only the current unblocked **Frontier** (2–3 independent choices per
  round, each with a `(Recommended)` default grounded in Stage 0 facts).
- **Round 1**: Lock `opening_format` (`content_direct` | `full_bleed_hero` |
  `pinned_scroll_stage`) and, when competing modes collide, push back once on
  vague "merge both" answers to lock a single `composition_mode` (`shared` |
  `switched` | `layered` | `split`).
- **Round 2**: Expand only along the locked branch (color mood, radius family,
  border grammar, domain visualization mapping, scroll keyframes, and any
  explicit exemption).

### Stage 2 — `FRONTEND-SPEC` Hard Stop Gate (Only Formal Gate)

Before writing HTML, CSS, or component code, emit a concise 5-dimension
`FRONTEND-SPEC` using `references/frontend-spec-template.yaml` and wait for
explicit user confirmation:

1. **Architecture**: `opening_format`, `composition_mode`, section ownership.
2. **Color & Contrast**: 3-step surface ramp, primary/muted text meeting WCAG AA
   (`>= 4.5:1`), and one deliberate accent.
3. **Typography**: `<= 2` font families, `<= 3` body sizes (`>= 13px` above the
   fold), `tabular-nums`, and `<= 65ch` prose measure.
4. **Geometry & Surface Lock**: single `radius_family` and single
   `border_grammar` across the entire page, plus `forbidden_chrome`.
5. **Motion**: explicit CSS transition properties (`140ms–240ms`,
   `cubic-bezier(0.22, 1, 0.36, 1)`), scroll keyframes if applicable, and
   `prefers-reduced-motion` fallback.

All rules above are **hard constraints**. Only two closed-set exemptions exist
(`mono_exemption` and `compact_12px_exemption`); omit them from `FRONTEND-SPEC`
unless explicitly approved by the user in Stage 1 Round 2.

---

### Stage 3 — Implementation

Execute strictly against the confirmed `FRONTEND-SPEC` with zero cross-section
token drift:

- **Art Direction Split (Showcase vs. Utility)**: Reserve compact `1px` grids
  for dashboards/consoles. For brand, hardware, or editorial pages, ban equal
  3-column card boxes and edge-to-edge navbars; enforce macro whitespace
  (`120–160px`), asymmetric layouts (`62/38`, offset floats, rule-only spec
  sheets), display serif/grotesk contrast (`lining-nums tabular-nums`), and
  haptic surface depth (`references/surface-geometry-lock.md`).
- **Hero Hierarchy & Opening Format**: Dashboards, consoles, docs, and utilities
  open `content_direct` with zero hero banner. On product/hardware showcases,
  **the Product Name & Category own the monumental `<h1>`** — never demote the
  product name to a 12px kicker while enlarging a slogan. Abandon generic
  `50/50` split templates; omit redundant hero buttons when nav + scroll
  suffice, never slice decorative `border-top` lines across product photography,
  and back any text over textured backgrounds with a frosted pill or scrim.
- **Physical Visuals vs. Schematics**: Never draw crude Canvas wireframes for
  physical products. Generate matched studio renders (e.g., Nano Banana 3) with
  negative-space framing and consistent camera/lighting across whole & exploded
  cutaway views; derive `:root` surfaces from materiality and layer real-time
  Canvas physics + SVG callouts seamlessly over the render.
- **Surface, Geometry & Motion**: Read `references/surface-geometry-lock.md`
  (single `radius_family` + single `border_grammar` page-wide) and
  `references/motion-choreography.md` (scroll-driven bidirectional full-bleed
  portals, zero sliders/progress bars, default cursor, aspect-locked callouts,
  `transform`/`opacity`/`clip-path` only, `prefers-reduced-motion`).
- **UI, Metric & Copy Discipline (Strict Ban)**:
  - No `.eyebrow`/`.kicker` labels, decorative non-interactive tags, synthetic
    `"LIVE"` pulsing dots, button walls, nested card cages, or fake `01/02`
    prefixes.
  - **Self-Explanatory Dynamic Metrics**: Every animated or scroll-scrubbed
    counter MUST carry an explicit label, inline unit, and state meaning right
    beside the number (never float an unexplained bare numeral).
  - **Authentic Product Copy (Zero AI Tone)**: Ban poetic/Zen filler and AI
    clichés in English & Chinese (*"seamless"*, *"reimagined"*, *"elevate"*,
    `以器测气`, `静默呼吸`, `不是……而是……`, em-dashes). State real mechanics,
    materials, and usage directly, and prevent CJK single-character orphan wraps.

---

### Stage 4 — Visual QA & Pre-Delivery Audit

Verify both code fidelity and rendered output before finishing:

- [ ] **Spec fidelity**: every token, composition rule, and approved exemption
      matches `FRONTEND-SPEC`.
- [ ] **Typography & opening**: correct `opening_format`, `<= 2` families,
      `<= 3` body sizes (unless exempted), `>= 13px` above fold, `<= 65ch` prose.
- [ ] **Geometry & chrome**: single `radius_family` and `border_grammar` from
      top to footer; zero forbidden chrome.
- [ ] **Motion hygiene**: explicit CSS transitions, zero `transition: all`, and
      working `prefers-reduced-motion` fallback.

**Visual QA Execution Rules**:

1. **Render & inspect**: When browser tools are available, capture desktop
   (`1440×860`, opening + scrolled keyframes + portal entry/exit), compact
   laptop (`1280×680`), and mobile (`390×844`) views; run the console check
   below and fix clipping, HUD/callout overlap, orphan CJK wraps, contrast, or
   console errors via `Fix → Recheck`.
2. **Bounded repair (max 2 rounds)**: Cap automatic visual repair at **2
   rounds**. If defects remain after 2 rounds, stop modifying and report the
   remaining issues to the user. If the root cause is a contradiction in
   `FRONTEND-SPEC`, pause and propose a Spec revision instead of hacking CSS.
3. **No browser tool**: Do not pretend to verify visually. Skip rendering checks
   and state `Visual QA: Skipped (no browser tool available)` in the final reply.

**Host Browser Console Check (5-line DOM/Error Audit)**:

```js
// Run in the host agent's browser console at desktop and 390x844 viewports:
const overflow = document.documentElement.scrollWidth - window.innerWidth;
const clipped = [...document.querySelectorAll('h1,h2,button,a')].filter(el => el.scrollWidth > el.clientWidth + 2).length;
console.log({ viewport: `${window.innerWidth}x${window.innerHeight}`, horizontalOverflowPx: overflow, clippedElements: clipped });
// Also verify zero uncaught pageerror / console.error messages.
```
