# gemini-frontend-design-pro

[简体中文](./README.md) | **English**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Upstream: Google Gemini](https://img.shields.io/badge/upstream-gemini--frontend--design%20v1.0.0-4285F4.svg)](https://github.com/google-gemini/demolab)
[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-d97757.svg)](./SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/endlessYoung/gemini-frontend-design-pro.svg?style=social)](https://github.com/endlessYoung/gemini-frontend-design-pro)

**A Grill-me-driven, spec-gated frontend design Agent Skill built on Google's `gemini-frontend-design` — adding repo fact pre-reading, frontier decision trees, a 5-dimension `FRONTEND-SPEC` hard gate, surface/geometry consistency locks, and scroll-driven 3D/physics motion choreography.**

[Quick Start](#quick-start) · [Showcase](#showcase) · [Controlled A/B Comparisons](#controlled-ab-comparisons) · [How It Works](#how-it-works) · [References](#references)

![Grill-me + FRONTEND-SPEC Loop](./showcase/grill-spec-loop.png)

## Why gemini-frontend-design-pro?

Google's `gemini-frontend-design` (v1.0.0, Apache-2.0) provides strong visual guardrails (3-size body discipline, WCAG AA contrast, zero decorative chrome). `gemini-frontend-design-pro` extends it for real-world engineering workflows:

- **Repo Fact Pre-Read (Facts vs. Decisions)** — Silently inspects `package.json`, existing CSS/Tailwind tokens, and real domain data schemas before asking a single question.
- **Grill-me Frontier Interview** — Resolves ambiguous or multi-style briefs in 1–2 concise rounds with `(Recommended)` defaults, forcing an explicit composition rule (`shared / switched / layered / split`) when competing styles collide.
- **5-Dimension `FRONTEND-SPEC` Hard Gate** — Freezes color/contrast, typography, surface geometry, spatial ownership, and motion choreography into a short YAML contract for human sign-off before coding begins.
- **Surface & Geometry Consistency Lock** — Locks one radius family (`0px` / `6·10px` concentric / `16·999px` pill) and one border grammar across the entire page, with explicit archetype overrides for DevTools and dense telemetry consoles.
- **Scroll-Driven 3D & Physics Motion** — Maps pinned scroll stages (`320vh–420vh`) to real optical, architectural, or telemetry physics rather than generic fade-ins.

## Quick Start

```bash
# Install into your global Agent Skills directory
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.agents/skills/gemini-frontend-design-pro

# Or for Claude Code
git clone https://github.com/endlessYoung/gemini-frontend-design-pro.git ~/.claude/skills/gemini-frontend-design-pro
```

Preview the 7 zero-dependency interactive demos locally:

```bash
cd gemini-frontend-design-pro
npx serve examples
```

## Showcase

### Latest Full-Pipeline Demo: ABYSS-4000 Deep-Sea Submersible Console

Built end-to-end via **Stage 0 Pre-Read → Stage 1 Grill-me → Stage 2 `FRONTEND-SPEC` Gate → Stage 3 Desktop & Mobile Visual Audit**: a `380vh` pinned scroll descent (`0m → 4000m`) driving a 3D Ti-6Al-4V cutaway pressure hull, 120kHz active sonar bathymetry sweep, and live CTD/SOFAR profile, handing off to a hairline engineering ledger ([`abyss4000-submersible.html`](./examples/abyss4000-submersible.html)).

![ABYSS-4000](./showcase/demo8-abyss4000.gif)

| Optical 3D Scroll Launch | Zero-Hero Swiss Architecture | Precision DevTool Morph |
| --- | --- | --- |
| ![AETHER](./showcase/demo5-aether.gif) | ![MONOLITH](./showcase/demo2-monolith.gif) | ![RAYLINE](./showcase/demo3-rayline.gif) |
| [`aether-cinema-lens.html`](./examples/aether-cinema-lens.html) | [`monolith-museum.html`](./examples/monolith-museum.html) | [`rayline-devtool.html`](./examples/rayline-devtool.html) |

| Swiss Industrial 0px Blueprint | Grill-me Case 1: CHRONO-65 | Grill-me Case 2: INFER-BENCH |
| --- | --- | --- |
| ![FIELD-04](./showcase/demo4-field04.gif) | ![CHRONO-65](./showcase/demo6-chrono65.gif) | ![INFER-BENCH](./showcase/demo7-inferbench.gif) |
| [`field04-industrial.html`](./examples/field04-industrial.html) | [`chrono65-layered.html`](./examples/chrono65-layered.html) | [`inferbench-telemetry.html`](./examples/inferbench-telemetry.html) |

## Controlled A/B Comparisons

Both Group A and Group B use the **exact same `gemini-frontend-design` baseline rules and color palette**; the only variable is adding Repo Pre-Read + Grill-me + `FRONTEND-SPEC`:

![CHRONO-65 Controlled A/B](./showcase/compare-chrono65.png)

![INFER-BENCH Controlled A/B](./showcase/compare-inferbench.png)

## How It Works

1. **Stage 0 — Repo Fact Pre-Read**: Extract framework, tokens, fonts, and domain data schemas silently.
2. **Stage 1 — Grill-me Frontier Interview**: Lock `opening_format`, `composition_mode`, visual primitives, and motion choreography in 1–2 rounds.
3. **Stage 2 — `FRONTEND-SPEC` Hard Gate**: Confirm the 5-dimension YAML contract before writing code.
4. **Stage 3 — Build & Visual Audit**: Implement with zero token drift and verify desktop (opening + scrolled keyframes) and mobile (`390x844`) renders.

## References

- [`SKILL.md`](./SKILL.md) — Progressive-loading entrypoint
- [`references/grill-protocol.md`](./references/grill-protocol.md) — Repo Pre-Read & Frontier Interview rules
- [`references/frontend-spec-template.yaml`](./references/frontend-spec-template.yaml) — 5-dimension `FRONTEND-SPEC` schema
- [`references/surface-geometry-lock.md`](./references/surface-geometry-lock.md) — Radius family, surface grammar & archetype overrides
- [`references/motion-choreography.md`](./references/motion-choreography.md) — Scroll-driven 3D & physics choreography guide

## Attribution & License

Derived from Google Gemini's [`gemini-frontend-design`](https://github.com/google-gemini/demolab) (v1.0.0, Apache-2.0). See [`NOTICE`](./NOTICE) and [`LICENSE`](./LICENSE).
