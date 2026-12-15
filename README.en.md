# gemini-frontend-design-pro

[简体中文](./README.md) | **English**

[![Version: v1.3.0](https://img.shields.io/badge/version-v1.3.0-1E6B61.svg)](./SKILL.md)
[![Core Budget: 394 lines](https://img.shields.io/badge/core%20skill-394%20lines%20%7C%20zero%20deps-2B6257.svg)](./SKILL.md)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Evals Branch](https://img.shields.io/badge/evals-smoke%20%26%20tiktoken-D4A359.svg)](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

A lightweight, spec-gated extension of Google's `gemini-frontend-design` (v1.0.0, Apache-2.0) Agent Skill built around **Lightweight Skill + Strong Decision Gates + Verifiable Outputs**. All 5 core skill files stay strictly within **394 lines** (zero runtime dependencies on `main`), adding silent repo pre-reading, Grill-me frontier decision trees, a single `FRONTEND-SPEC` hard gate, Showcase vs. Utility art-direction splitting, matched studio photography with bidirectional full-bleed scroll portals, and 3-viewport bounded Visual QA.

[Quick Start](#quick-start) · [Examples](#examples) · [Evolution & Upgrades](#evolution--upgrades) · [Controlled A/B](#controlled-ab-comparisons) · [Token Benchmark](#token-benchmark) · [Workflow](#workflow) · [Modules & Layout](#modules--layout)

![gemini-frontend-design-pro v1.3.0 Five-Stage Workflow](./showcase/grill-spec-loop-en.png)

## What Problems It Solves

1. **Context-blind generation**: Reads `package.json`, existing CSS/Tailwind tokens, font pipelines, and real domain data schemas silently in Stage 0, preserving established repo tokens by default instead of overwriting them.
2. **Unresolved multi-mode ambiguity**: Uses 1–2 concise Grill-me frontier rounds in Stage 1 to lock an explicit composition rule (`shared`, `switched`, `layered`, or `split`) whenever competing visual modes collide.
3. **Cross-section token drift**: Freezes colors, WCAG AA contrast, typography scale, a single radius family, and a single border grammar into a 50-line debiased `FRONTEND-SPEC` contract (with only 2 closed-set exemptions) before coding.
4. **Generic boxed layouts on showcase pages (`v1.3.0`)**: Splits **Showcase / Brand / Hardware** pages from **Utility / Console** tools — introducing 5 cohesive tonal palettes, matched studio photography + exploded cutaways (banning crude Canvas wireframes), monumental product-name hero hierarchy, floating adaptive glass island navigation, Double-Bezel enclosures, and authentic non-AI product copy.
5. **Cluttered scroll stages & edge clipping (`v1.3.0`)**: Removes progress bars, slider docks, and crosshair cursors from scroll stages; pairs GPU `clip-path` bidirectional rounded-rect ↔ `100vw × 100dvh` portals with dynamic safe inset padding (`--portal-ix / --portal-iy`), aspect-locked hardware/SVG callouts, and self-explanatory labeled dynamic counters.
6. **Unbounded rework & prompt bloat**: Verifies rendered output across `1440×860`, `1280×680`, and `390×844` with a 5-line console audit and a **2-round repair cap** (`Visual QA: Skipped` when no browser is available), while progressive on-demand loading keeps small edits at **`2,187` tokens (`-41.1%` vs. Google upstream)**.

## Quick Start

```bash
# Install into the shared Agent Skills directory
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.agents/skills/gemini-frontend-design-pro

# Or for Claude Code
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.claude/skills/gemini-frontend-design-pro
```

Preview all 8 zero-build-dependency HTML demos locally:

```bash
cd gemini-frontend-design-pro
npx serve examples
```

> [!NOTE]
> This repository is a pure Agent Skill specification (zero runtime packages or test harnesses on `main`). File inspection, Grill-me rounds, studio render generation, coding, and 3-viewport visual checks are executed by the host coding agent.

## Examples

All 8 examples have been audited in headless Chrome at **`1440×860`, `1280×680`, and `390×844`** with **`0px` horizontal overflow, `0` clipped elements, and `0` console errors**.

### 1. AERO 01 Fanless Desktop Air Monitor (`v1.3.0` Showcase Flagship)

Built in the **Celadon Mist** tonal system with 5 matched studio photographs (daylight architectural hero, dark-studio whole unit, 4-layer vertical exploded cutaway, zirconia ceramic macro, and ash-desk lifestyle). The hero elevates the product model (`AERO 01`) and category as the primary `<h1>` without redundant buttons or divider lines; scrolling drives a `340vh` bidirectional rounded-rect ↔ full-bleed obsidian stage with zero progress bars, laminar thermal convection, 650nm laser scatter, and live labeled `PM2.5` / `CO₂` readouts.

Source: [`examples/aero01-flagship/index.html`](./examples/aero01-flagship/index.html)

| Full-Bleed Daylight Hero (`Celadon Mist` + Glass Island) | Bidirectional Full-Bleed Stage (4-Layer Cutaway) |
| --- | --- |
| ![AERO 01 Hero](./showcase/demo9-aero01-hero.jpg) | ![AERO 01 Chamber](./showcase/demo9-aero01-chamber.jpg) |

### 2. ABYSS-4000 Deep-Sea Manned Submersible (`v1.3.0` Rebuilt)

Rebuilt from scratch in **Obsidian Brass** with 3 matched studio renders (wet-slate drydock hero, dark-studio whole submersible, and 4-layer vertical exploded cutaway). Scrolling enters a `360vh` bidirectional rounded-rect ↔ full-bleed dive portal (`0 m → 4,000 m`), pairing aspect-locked titanium hull callouts and `120 kHz` multibeam sonar sweeps with a Double-Bezel interactive CTD / SOFAR sound-speed profile and a horizontal-rule engineering spec sheet.

Source: [`examples/abyss4000-submersible.html`](./examples/abyss4000-submersible.html)

| Drydock Full-Bleed Hero (`Obsidian Brass` + Glass Island) | Bidirectional Full-Bleed Dive Stage (4-Layer Cutaway) |
| --- | --- |
| ![ABYSS-4000 Hero](./showcase/demo8-abyss4000-hero.jpg) | ![ABYSS-4000 Dive](./showcase/demo8-abyss4000-dive.jpg) |

### 3. Additional Demos (Audited & Upgraded under `v1.3.0`)

| AETHER 50 Cinema Prime (`v1.3.0` Rebuilt) | MONOLITH Architecture (`v1.3.0` Fixed) | INFER-BENCH Telemetry (`v1.3.0` Polished) |
| --- | --- | --- |
| Matched titanium studio hero + horizontal 9-element optical cutaway & live `f/1.2 → f/11` ray convergence (`-17.8%` output tokens) | Bundled concrete & Kyoto hinoki photography; eliminated 2 broken-image errors and `+102px` mobile overflow | Fixed header collision at 1440px, added semantic `<h1>`, direct 256-block PagedAttention VRAM grid |
| ![AETHER 50 Optics](./showcase/demo5-aether-v130.jpg) | ![MONOLITH](./showcase/demo2-monolith-v130.jpg) | ![INFER-BENCH](./showcase/demo7-inferbench-v130.jpg) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

| RAYLINE DevTool DAG & 3D Globe | FIELD-04 Industrial 0px Blueprint | CHRONO-65 Layered Keyboard |
| --- | --- | --- |
| Concentric `6/12px` dark precision workbench with scroll-driven DAG-to-globe transition; removed scroll-progress chrome | Strict `0px` Swiss exposed `1px` grid with tape reels, 24-detent dial & 3D FFT waterfall; replaced scroll cue with real metering | `layered` shared skeleton coupling 5-layer scroll disassembly with live switch force curves (A/B baseline) |
| ![RAYLINE](./showcase/demo3-rayline.gif) | ![FIELD-04](./showcase/demo4-field04.gif) | ![CHRONO-65](./showcase/demo6-chrono65.gif) |
| [`rayline-devtool.html`](./examples/rayline-devtool.html) | [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) |

## Evolution & Upgrades

### 1. Four-Generation Evolution on Task `T2` (`v1.0.0 → v1.3.0`)

- **`v1.0.0`**: Hardcoded dark/orange defaults in the YAML template biased a white ceramic hardware brief dark and caused `+89px` mobile overflow.
- **`v1.1.0`**: Dual-agent adversarial review trimmed core files to 348 lines, debiased the template, separated Stage 3/4, and added the 2-round repair cap (`0px` overflow, zero color bias, but flat Canvas wireframe).
- **`v1.2.0`**: Added 5 single-lineage tonal palettes and Nano Banana 3 studio-render routing, eliminating crude wireframes while still boxed inside 50/50 cards.
- **`v1.3.0`**: Codified Showcase vs. Utility art direction, product-name hero hierarchy, scroll-only bidirectional full-bleed portals with dynamic safe insets, aspect-locked callouts, authentic copy, and 3-viewport QA (**394 lines total**, `<= 400` budget).

![T2 Four-Generation Evolution](./showcase/compare-t2-evolution-v130.jpg)

Full regression logs live on the isolated [`evals`](https://github.com/endlessYoung/gemini-frontend-design-pro/tree/evals) branch: [`smoke-report-v1.1.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.1.0.md) · [`smoke-report-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/smoke-report-v1.3.0.md).

### 2. Legacy Examples Upgraded under `v1.3.0` (Before vs. After)

![Examples Before vs After v1.3.0](./showcase/compare-examples-v130.jpg)

| Example | Pre-Upgrade Issues | `v1.3.0` Upgrade | 3-Viewport Audit (1440 / 1280 / 390) |
| --- | --- | --- | --- |
| `ABYSS-4000` | Flat Canvas sphere, boxed panels, progress bar, tiny 15px title | Matched studio hero + 4-layer cutaway + full-bleed portal + interactive CTD/SOFAR | `0` overflow/errors; `43px` HUD clearance at `1280×680` |
| `AETHER 50` | Flat Canvas camera icon, redundant auto-demo button, progress bar | Studio hero + 9-element optical cutaway + ray convergence (`-17.8%` output tokens) | `0` overflow/errors; `87px` HUD clearance at `1280×680` |
| `MONOLITH` | 2 broken image links (`2 console errors`), `+102px` mobile overflow | Bundled local photography + responsive masthead wrap + removed scroll cue | Overflow `+102px → 0px`; errors `2 → 0` |
| `INFER-BENCH` | Header title collided with `ACTIVE SEQ` badge at 1440px; no `<h1>` | Added `<h1>`, tightened panel title with flex wrap, responsive mobile topbar | `0` overflow/collision/errors |
| `FIELD-04` / `RAYLINE` | `SCROLL WHEEL` / `SCROLL PROGRESS` chrome labels & CJK orphan wrap | Replaced with real hardware/telemetry readouts and balanced line wraps | `0` overflow/errors |

## Controlled A/B Comparisons

Both Group A and Group B use the exact same `gemini-frontend-design` baseline rules and palette. The sole variable is adding Repo Pre-Read, Grill-me confirmation, and the `FRONTEND-SPEC` gate:

![CHRONO-65 Controlled A/B](./showcase/compare-chrono65.png)

![INFER-BENCH Controlled A/B](./showcase/compare-inferbench.png)

## Token Benchmark

All static prompt and HTML output counts below are measured directly against real Git commits using Python `tiktoken` (`o200k_base` & `cl100k_base`; full breakdown in [`evals/results/token-benchmark-v1.3.0.md`](https://github.com/endlessYoung/gemini-frontend-design-pro/blob/evals/results/token-benchmark-v1.3.0.md)).

### 1. Static Skill Context Overhead (`tiktoken` Measured)

Progressive on-demand loading (`SKILL.md` + 4 modular `references/`) scales context cost to task scope:

| Skill Version & Load Scope | Lines | `o200k_base` Tokens | `cl100k_base` Tokens | vs. Google Upstream |
| --- | ---: | ---: | ---: | ---: |
| **Google Upstream `gemini-frontend-design` v1.0.0** (monolithic) | 245 | `3,710` | `3,693` | Baseline |
| **Pro `v1.3.0` · Small Fix / Copy Edit** (`SKILL.md` only) | 164 | **`2,187`** | **`2,172`** | **`-41.1%`** |
| **Pro `v1.3.0` · Utility / Console Page** (`SKILL.md` + 3 refs) | 339 | `4,821` | `4,798` | `+29.9%` (`+1,111`) |
| **Pro `v1.3.0` · Full Showcase + Scroll Stage** (all 5 files) | 394 | `5,767` | `5,739` | `+55.4%` (`+2,057`) |
| *Historical: Pro `v1.0.0` (all 5 files)* | 400 | `5,280` | `5,269` | `+42.3%` |
| *Historical: Pro `v1.1.0` (trimmed 5 files)* | 348 | `4,748` | `4,727` | `+28.0%` |

### 2. Output Tokens & Rework ROI

- **Studio renders beat fake Canvas geometry on output tokens**: Rebuilding `AETHER 50` with matched studio renders + focused optical ray Canvas reduced single-file output from `12,035` to **`9,890` tokens (`-17.8%`)**.
- **Multi-section flagship output**: Rebuilding `ABYSS-4000` into a 5-section showcase + 4-layer cutaway + interactive CTD/SOFAR profile moved output from `11,710` to `16,232` tokens (`AERO 01` flagship: `17,314` tokens).
- **Session ROI (modeled from measured baselines)**: Full 5-file loading adds `+2,057` input tokens over Google upstream plus `~800–1,200` tokens for Grill-me + `FRONTEND-SPEC` confirmation (`~3,000` tokens upfront). Avoiding even 1–2 blind full-page rewrites (`15,000–35,000` tokens per rework turn) yields substantial net token savings.

## Workflow

For single-line copy edits or isolated bug fixes with no new layout or tokens, apply Stage 3 standards directly (`SKILL.md` only: `2,187` tokens). For any new page, section, or visual redesign, follow all five stages:

1. **Stage 0 — Repo Fact Pre-Read**: Silently inspect framework, tokens, fonts, and domain data schemas; preserve existing repo tokens by default.
2. **Stage 1 — Grill-me Frontier Interview**: Lock `opening_format`, `composition_mode`, visual primitives, and motion scope in 1–2 rounds.
3. **Stage 2 — `FRONTEND-SPEC` Hard Stop Gate**: Confirm the concise 50-line YAML contract (only 2 closed-set exemptions) before coding.
4. **Stage 3 — Implementation**: Reuse `:root` / `@theme` tokens consistently under the Showcase or Utility track with zero forbidden chrome.
5. **Stage 4 — Three-Viewport Bounded Visual QA**: Inspect `1440×860` (opening, keyframes, portal entry/exit), `1280×680`, and `390×844` plus the 5-line console audit, capping automatic `Fix → Recheck` at **2 rounds** (or explicitly state `Visual QA: Skipped` when no browser is available).

## Modules & Layout

### Core Skill Modules (394 lines total)

| File | Lines | `o200k` Tokens | Purpose |
| --- | ---: | ---: | --- |
| [`SKILL.md`](./SKILL.md) | 164 | `2,187` | Entrypoint, 5-stage workflow, Showcase/Utility split, copy/metric rules & Stage 4 QA |
| [`references/grill-protocol.md`](./references/grill-protocol.md) | 52 | `681` | Facts vs. Decisions, frontier questioning & `shared / switched / layered / split` |
| [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) | 50 | `685` | Debiased 5-dimension `FRONTEND-SPEC` YAML contract & 2 closed-set exemptions |
| [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) | 73 | `1,268` | 5 cohesive tonal palettes, showcase haptic primitives, radius/border locks & compositing |
| [`references/motion-choreography.md`](./references/motion-choreography.md) | 55 | `946` | `320vh–420vh` scroll tracks, bidirectional full-bleed portals & aspect-locked callouts |

### Repository & Branch Layout

```text
gemini-frontend-design-pro/               # main branch (zero runtime dependencies)
├── SKILL.md                              # Entrypoint & 5-stage workflow
├── README.md                             # Simplified Chinese README
├── README.en.md                          # English README
├── LICENSE                               # Apache-2.0 License
├── NOTICE                                # Upstream attribution & change log
├── references/                           # 4 progressive-load reference modules
├── examples/                             # 8 zero-build-dependency HTML demos
│   ├── aero01-flagship/                  # AERO 01 flagship showcase + 5 studio renders
│   ├── assets/                           # Local studio & architectural photos (ABYSS/AETHER/MONOLITH)
│   └── *.html                            # 7 standalone interactive HTML demos
└── showcase/                             # Workflow diagram, stills/GIFs, A/B & upgrade boards

evals branch (isolated orphan branch)
├── tasks.json & rubric.md                # Smoke regression task suite & rubric
├── fixtures/                             # Legacy refactor fixture (T4)
└── results/                              # v1.0.0 → v1.3.0 smoke reports, visual boards & tiktoken benchmark
```

## Attribution & License

Derived from Google Gemini's [`gemini-frontend-design`](https://github.com/google-gemini/demolab) (v1.0.0, Apache-2.0). See [`NOTICE`](./NOTICE) and [`LICENSE`](./LICENSE).
