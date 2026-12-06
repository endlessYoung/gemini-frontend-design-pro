# Grill-me Protocol for Frontend Design

This reference defines Stage 0 (Repo Fact Pre-Read) and Stage 1 (Frontier
Decision Tree) so that ambiguity is resolved **before** writing code.

## 1. Facts vs. Decisions

| Category | Source of Truth | Rule |
|---|---|---|
| **Facts** | Codebase, configs, API schemas, CSS tokens, routes, domain specs | Read silently before asking. Never quiz the user on things you can inspect. |
| **Decisions** | Trade-offs in layout, style direction, interaction budget, exemptions | Present as concise, independent choices with a `(Recommended)` default. |

### What to Pre-Read Automatically

1. Framework & styling stack (`package.json`, `tailwind.config.*`, `globals.css`,
   `:root` variables, `DESIGN.md`).
2. Existing typography pipeline (`next/font`, `@font-face`, Google Fonts).
3. Domain data structures (API response types, telemetry metrics, product
   hardware layers, schema fields) so UI widgets map directly to real system
   mechanics instead of generic placeholder charts.

## 2. Frontier Questioning Rules

- Ask **only the current Frontier**: questions that have no upstream dependency
  blocking them.
- Group independent frontier decisions into **1–2 rounds** (2–3 questions per
  round). Never dump 10 interdependent micro-questions at once.
- Always put the recommended option first, marked `(Recommended)`, grounded in
  your Stage 0 repo facts.
- **Push back once on vague answers**: if the user says *"combine both"* or
  *"make it modern and clean"* without resolving a structural conflict, explain
  the exact visual risk (e.g., mismatched split-screen collage) and ask once to
  lock a concrete rule.

## 3. Multi-Style Composition Rules

When a request combines two distinct visual or functional modes (for example,
immersive 3D product storytelling + dense technical telemetry), lock exactly one
of these four composition rules in Round 1:

| Rule | Meaning | When to Use |
|---|---|---|
| `shared` | One unified grid, palette, border grammar, and type scale across every section. | Cohesive editorial, brand, or single-mode apps. |
| `switched` | Clean route or top-level toggle (Segmented Control) switching between distinct views/modes. | Dual-mode tools where both views need full viewport width. |
| `layered` | Same structural skeleton, surface ramp, and radius family; two complementary roles (e.g., 3D stage + live curve inspector) synchronized on one viewport. | Hardware showcases, interactive configurators, live simulators. |
| `split` | Distinct spatial structure between opening hero (`pinned_scroll_stage` or `full_bleed_hero`) and below-the-fold sections, strictly sharing core color and border tokens. | Product launch pages transitioning into technical spec ledgers. |

## 4. Closing the Interview

Stop grilling as soon as all architectural, visual-primitive, and motion
branches are resolved. Immediately compile the decisions into `FRONTEND-SPEC`
(`references/frontend-spec-template.yaml`) for final sign-off before coding.
