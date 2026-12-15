# gemini-frontend-design-pro

[简体中文](./README.md) | **English**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-d97757.svg)](./SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

An engineering-focused extension of Google's `gemini-frontend-design` (v1.0.0, Apache-2.0) Agent Skill. While preserving the upstream typography, WCAG contrast, and anti-clutter rules, this repository adds four practical mechanisms: silent repo fact pre-reading, Grill-me frontier decision trees, a 5-dimension `FRONTEND-SPEC` confirmation gate, and scroll-driven 3D/physics motion guidelines.

[Quick Start](#quick-start) · [Examples](#examples) · [Controlled A/B Comparisons](#controlled-ab-comparisons) · [Workflow](#workflow) · [References](#references)

![Grill-me and FRONTEND-SPEC Loop](./showcase/grill-spec-loop.png)

## What This Adds

1. **Repo Fact Pre-Read**: Inspects `package.json`, existing CSS/Tailwind tokens, and backend data models before asking questions, so objective facts come from the codebase rather than repeated prompts.
2. **Grill-me Frontier Interview**: Resolves open-ended or multi-mode requests in 1 to 2 rounds of concise choices with recommended defaults, locking an explicit composition rule (`shared`, `switched`, `layered`, or `split`) when competing layouts collide.
3. **`FRONTEND-SPEC` Gate**: Freezes color contrast, typography scale, radius family (`0px`, `6/10px` concentric, or pill), border grammar, and motion keyframes into a short YAML contract for approval before writing component code.
4. **Telemetry Exemptions & Motion Choreography**: Defines explicit monospace and `12px` compact telemetry exemptions for dense engineering consoles, alongside `320vh–420vh` pinned scroll choreography and `prefers-reduced-motion` fallbacks.

## Quick Start

```bash
# Install into the shared Agent Skills directory
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.agents/skills/gemini-frontend-design-pro

# Or for Claude Code
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.claude/skills/gemini-frontend-design-pro
```

Preview the 8 standalone, zero-build-dependency HTML demos locally:

```bash
cd gemini-frontend-design-pro
npx serve examples
```

## Examples

### AERO 01 Fanless Desktop Air Monitor (v1.3.0 Showcase Flagship)

Built under the `v1.3.0` editorial/showcase rules to demonstrate how hardware product pages avoid boxed dashboard grids. The hero centers on the product model (`AERO 01`) and category over matched studio photography in a single **Celadon Mist** tonal family. Scrolling down smoothly expands the dark chamber from a centered rounded card into a `100vw × 100dvh` full-bleed stage (and symmetrically retracts on upward or downward exit), driving the whole-to-exploded 4-layer hardware transition, laminar thermal airflow, 650nm laser scatter, and live labeled PM2.5/CO₂ readouts with zero progress bars or slider clutter.

Source: [`examples/aero01-flagship/index.html`](./examples/aero01-flagship/index.html)

| Full-Bleed Daylight Hero (`Celadon Mist` + Glass Island Nav) | Scroll-Driven Full-Bleed Stage (4-Layer Exploded Cutaway) |
| --- | --- |
| ![AERO 01 Hero](./showcase/demo9-aero01-hero.jpg) | ![AERO 01 Exploded Chamber](./showcase/demo9-aero01-chamber.jpg) |

### ABYSS-4000 Deep-Sea Submersible Console

Built end-to-end through repo pre-reading, Grill-me confirmation, `FRONTEND-SPEC` approval, and desktop/mobile (`390×844`) visual verification. A `380vh` pinned scroll track maps `0m → 4000m` descent to a 3D Ti-6Al-4V cutaway hull, `120kHz` active sonar seabed sweep, and live CTD/SOFAR curves, transitioning into a `1px` hairline engineering ledger.

Source: [`examples/abyss4000-submersible.html`](./examples/abyss4000-submersible.html)

![ABYSS-4000](./showcase/demo8-abyss4000.gif)

### Additional Demos

| Optical 3D Scroll Launch | Zero-Hero Swiss Architecture | DevTool DAG to 3D Globe |
| --- | --- | --- |
| ![AETHER](./showcase/demo5-aether.gif) | ![MONOLITH](./showcase/demo2-monolith.gif) | ![RAYLINE](./showcase/demo3-rayline.gif) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`rayline-devtool.html`](./examples/rayline-devtool.html) |

| Swiss Industrial 0px Blueprint | CHRONO-65 Layered Keyboard | INFER-BENCH Telemetry Console |
| --- | --- | --- |
| ![FIELD-04](./showcase/demo4-field04.gif) | ![CHRONO-65](./showcase/demo6-chrono65.gif) | ![INFER-BENCH](./showcase/demo7-inferbench.gif) |
| [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

## Controlled A/B Comparisons

Both Group A and Group B use the same `gemini-frontend-design` baseline rules and color palette. The only variable is adding Repo Pre-Read, Grill-me confirmation, and the `FRONTEND-SPEC` gate:

![CHRONO-65 Controlled A/B](./showcase/compare-chrono65.png)

![INFER-BENCH Controlled A/B](./showcase/compare-inferbench.png)

### Version Evolution & Smoke Regressions (`v1.0.0 → v1.3.0`, `evals` branch)

- **`v1.1.0` (Debiasing & Bounded QA)**: Following a dual-agent adversarial review, removed hardcoded dark/orange defaults from the YAML template, split Implementation and Visual QA, added a 2-round repair cap and 5-line console audit, and eliminated light-mode color drift and mobile overflow.
- **`v1.2.0` (Cohesive Tonal Systems & Studio Renders)**: Added 5 single-lineage tonal palettes in [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) and explicit studio-render routing so physical hardware uses matched photography instead of crude Canvas wireframes.
- **`v1.3.0` (Showcase Craft & Real-World Polish)**: While keeping all 5 core skill files at **394 lines total** (`<= 400`, zero runtime dependencies on `main`), codified key production constraints:
  - Showcase vs. Utility art-direction split (macro whitespace, asymmetric layouts, adaptive floating glass island nav, Double-Bezel frames).
  - Product Hero hierarchy (product model & category as monumental `<h1>`, no redundant hero buttons or divider lines across photography, frosted pills for text over textured backgrounds).
  - Scroll-only bidirectional full-bleed portal (`rounded rect ↔ 100vw × 100dvh` with dynamic `--portal-ix/iy` HUD safe padding, zero progress bars/sliders, `cursor: default`, aspect-locked SVG callouts, self-explanatory labeled dynamic counters).
  - Authentic non-AI copy hygiene (banning EN/CJK poetic filler and orphan CJK wraps) and 3-viewport QA (`1440×860`, `1280×680`, `390×844`).

Full smoke evaluations and the `v1.0.0 → v1.1.0 → v1.3.0` side-by-side comparison live on the isolated [`evals`](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals) branch (see [`evals/results/smoke-report-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.3.0.md)).

## Workflow

For single-line copy edits or isolated bug fixes with no new layout or tokens, apply Stage 3 standards directly. For any new page, section, or visual redesign, follow all five stages:

1. **Stage 0 — Repo Fact Pre-Read**: Silently inspect framework, tokens, fonts, and domain data schemas; preserve existing repo tokens by default.
2. **Stage 1 — Grill-me Frontier Interview**: Lock `opening_format`, `composition_mode`, visual primitives, and motion scope in 1–2 rounds.
3. **Stage 2 — `FRONTEND-SPEC` Hard Stop Gate**: Confirm the concise 5-dimension YAML contract (with only 2 closed-set exemptions) before coding.
4. **Stage 3 — Implementation**: Reuse `:root` / `@theme` tokens consistently with a single radius family, single border grammar, and zero forbidden chrome.
5. **Stage 4 — Visual QA**: When browser tools are available, inspect desktop (`1440×860` opening, keyframes, and portal transitions), compact laptop (`1280×680`), and mobile (`390×844`) renders plus the 5-line overflow/console check, capping automatic `Fix → Recheck` at **2 rounds**; otherwise explicitly state `Visual QA: Skipped`.

## References

- [`SKILL.md`](./SKILL.md) — Progressive-loading entrypoint
- [`references/grill-protocol.md`](./references/grill-protocol.md) — Repo Pre-Read & Frontier Interview rules
- [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) — 5-dimension `FRONTEND-SPEC` template
- [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) — Tonal palettes, showcase haptic primitives, radius/border locks & archetype overrides
- [`references/motion-choreography.md`](./references/motion-choreography.md) — Scroll-driven bidirectional portals, aspect-locked callouts & physics motion guide

## Attribution & License

Derived from Google Gemini's [`gemini-frontend-design`](https://github.com/google-gemini/demolab) (v1.0.0, Apache-2.0). See [`NOTICE`](./NOTICE) and [`LICENSE`](./LICENSE).
