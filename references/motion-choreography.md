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

## 3. Canvas & SVG Craft Checks

- Scale `<canvas>` by `window.devicePixelRatio` on init and resize so lines and
  typography stay razor-sharp on Retina/HiDPI screens.
- Keep callout labels inside safe viewport margins (`cx` shifted when right-side
  leader lines are used) and verify at `1120px`, `1440px`, and `390px` widths so
  no text ever clips at the canvas edge.
- Never use `transition: all`. Animate only `transform`, `opacity`, or
  `clip-path` at `140ms–240ms` with `cubic-bezier(0.22, 1, 0.36, 1)`.
- Honor `@media (prefers-reduced-motion: reduce)` by disabling continuous
  scroll interpolation and exposing direct segmented keyframe buttons.
