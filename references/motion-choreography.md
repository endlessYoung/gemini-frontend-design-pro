# Scroll-Driven & Physics Motion Choreography

Use this reference when `FRONTEND-SPEC` selects `pinned_scroll_stage` or
interactive Canvas/SVG visualization.

## 1. Pinned Scroll Stage Architecture

- Wrap the interactive stage in a scroll track (`height: 320vh` to `420vh`) with
  a `position: sticky; top: 0; height: 100vh;` inner viewport.
- Compute normalized scroll progress `p ∈ [0, 1]` from the track's bounding rect
  and smooth it inside `requestAnimationFrame` with damped interpolation
  (`current += (target - current) * 0.12`) so wheel ticks feel physically weighted.
- Expose a deterministic hook (`window.setScrollProgress(p)`) when helpful for
  automated visual verification and recording across exact keyframes.

## 2. Multi-Phase Keyframe Mapping

Avoid generic fade-in-on-scroll. Map scroll intervals to **real domain physics**:

| Domain | Example Scroll Phases (`0% → 100%`) |
|---|---|
| **Optical / Hardware Launch** | `0–26%` coaxial camera zoom + focus ring rotation → `26–56%` 3D yaw rotation (`12° → 68°`) → `56–82%` axial optical/PCB layer explosion with leader callouts → `82–100%` 11-blade iris contraction & ray convergence. |
| **Architectural Editorial** | `0–100%` sun azimuth & altitude sweep across an isometric concrete atrium, dynamically recomputing shadow polygons, skylight caustics, and lux readouts. |
| **Engineering / Edge Network** | `0–50%` DAG build pipeline packet propagation → `50–100%` morphing into a 3D rotating global edge globe with live latency arcs. |
| **Telemetry & Load Simulation** | Map scroll or segmented batch controls (`Batch 4 → 32 → 64`) to real system stress: KV-Cache block pressure, throughput vs. TTFT dual-track waveforms, and live token Logprobs confidence shading. |

## 3. Canvas, SVG & Aspect-Lock Craft Checks

- Scale `<canvas>` by `devicePixelRatio` on init and resize for Retina sharpness.
- **Aspect-Lock Renders & Callouts**: Drive physical hardware layers and SVG
  callout overlays from the same responsive height formula (`min(maxPx, 64dvh,
  40vw)`), anchor Canvas emitters to live `getBoundingClientRect()`, keep
  `overflow: visible` on callout SVGs, and verify at `1440×860`, `1280×680`, and
  `390×844` so zero labels clip or collide with top HUD readouts.
- Keep `cursor: default` on passive/scroll-driven stages (never `crosshair`
  unless building a precision CAD or measurement tool).
- Never use `transition: all`; animate only `transform`, `opacity`, `clip-path`,
  or `stroke-dashoffset` (`140ms–240ms`, `cubic-bezier(0.22, 1, 0.36, 1)`), and
  honor `@media (prefers-reduced-motion: reduce)`.

## 4. Full-Page Immersion & Bidirectional Portal Choreography

- **Scroll-Only Control (Zero Chrome Clutter)**: Vertical scroll alone drives
  whole → exploded cutaway → live physics/stress states. Remove sliders, button
  toolbars, and progress bars from showcase stages.
- **Bidirectional Full-Bleed Portal**: Expand dark interactive stages via GPU
  `clip-path: inset(iy ix iy ix round r)` from a centered rounded rectangle into
  `100vw × 100dvh` full-bleed while pinned, and symmetrically retract to the
  rounded rectangle on BOTH upward and downward exit. Bind inner HUD padding to
  `calc(base + var(--portal-ix/iy))` so text never clips at the rounded border.
- **Cinematic GPU Transitions**: Pair hero masked curtain reveals, continuous
  cross-section background tone morphing, `clip-path` photo dolly-in, SVG
  `stroke-dashoffset` callout drawing, and slow (`12–16s`) ambient daylight
  drift. Never hijack native scroll or attach `backdrop-filter`/`blur()` to
  scrolling containers.
