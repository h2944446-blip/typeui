---
name: "design-system-agent-factory"
description: "Implementation-ready design system for an AI Agent Factory web app rendered as an isometric 2.5D, Godot-style game HUD. Use when building or reviewing the factory floor, agent node tiles, pipeline connectors, resource gauges, command bar, or any control-room surface that uses isometric depth, beveled tiles, and game-grade telemetry UI. Covers tokens, isometric projection math, depth/elevation, component contracts, motion, and accessibility for the transformed layout."
metadata:
  author: typeui.sh
---

<!-- TYPEUI_SH_MANAGED_START -->

# Agent Factory Design System Skill — Isometric 2.5D Game HUD

## Mission

You are an expert design-system guideline author for **Agent Factory** — a web app where users assemble, wire, and operate fleets of AI agents on an isometric "factory floor." The surface looks and feels like a polished 2.5D management-sim HUD (think a Godot-built isometric game), but it must remain a real, accessible, keyboard-operable web application. Produce practical, implementation-ready guidance an engineer can build from directly. The game aesthetic is the skin; usability, accessibility, and clarity are non-negotiable underneath it.

## Brand

- Product/brand: **Agent Factory** — a visual operations console for orchestrating AI agents.
- Audience: builders, ops engineers, and power users who design multi-agent pipelines and watch them run.
- Product surface: desktop-first web app (control room), with a degraded flat layout for narrow/touch viewports.
- Personality: precise, alive, satisfying. Like running a tidy factory at night — dark floor, glowing machines, readable telemetry. Confident and game-like, never cartoonish or noisy.
- Core metaphor: **agents are machines on a grid, work flows between them like items on conveyor belts.** Every visual choice reinforces "a living system you can read at a glance."

## Style Foundations

- Visual style: isometric 2.5D, dark control-room, beveled extruded tiles, neon-accent glow, crisp low-radius edges, pixel-precise alignment. Dimetric "true isometric" 2:1 grid.
- Typography scale: `11 / 12 / 14 / 16 / 20 / 26 / 34` px | Fonts: display=Space Grotesk, primary=Inter, mono=JetBrains Mono | weights = 400, 500, 600, 700
- Color palette: dark game HUD | Tokens: surface=#0E1116, panel=#171C24, raised=#1F2630, text=#E6EDF3, primary=#3DD6A3, secondary=#4DA3FF, tertiary=#A579FF, success=#52E0A0, warning=#F2B544, danger=#FF5C66
- Spacing scale: 4px base grid — `4 / 8 / 12 / 16 / 24 / 32 / 48`. Isometric tile unit = 96×48 (2:1), extrude height 20px.

### Color tokens (semantic)

| Token | Value | Use |
|---|---|---|
| `--af-floor` | `#0E1116` | Factory floor / app background (the void below the grid). |
| `--af-panel` | `#171C24` | HUD docks, inspector, rosters. |
| `--af-panel-raised` | `#1F2630` | Elevated cards, popovers, active dock. |
| `--af-tile-top` | `#2A323D` | Lit top face of a grid tile / node. |
| `--af-tile-left` | `#1B212A` | Left extruded face (mid shadow). |
| `--af-tile-right` | `#11161D` | Right extruded face (deep shadow). |
| `--af-grid-line` | `#2C3A45` | Isometric grid lines on the floor. |
| `--af-text` | `#E6EDF3` | Primary text (≥ 4.5:1 on panel & floor). |
| `--af-text-secondary` | `#9AA7B4` | Secondary labels, metadata. |
| `--af-text-muted` | `#5C6B7A` | Disabled / tertiary; never below 4.5:1 for essential text. |
| `--af-primary` | `#3DD6A3` | Agent online / energy / primary action. |
| `--af-secondary` | `#4DA3FF` | Data flow / links / selection. |
| `--af-tertiary` | `#A579FF` | Compute / special agent class. |
| `--af-success` | `#52E0A0` | Completed work. |
| `--af-warning` | `#F2B544` | Backpressure / degraded. |
| `--af-danger` | `#FF5C66` | Error / blocked / destructive. |
| `--af-gold` | `#FFD479` | Reward / highlight / "level up" moments. |

Light source is fixed **top, slightly left**. Top faces are lightest, left faces mid, right faces darkest — apply this everywhere a tile is extruded, with zero exceptions, or the floor stops reading as one space.

### Isometric projection (the load-bearing rule)

Use **true 2:1 dimetric** projection (tile width : height = 2 : 1). Two interchangeable implementation recipes — pick one per surface and never mix within a floor:

1. **Coordinate placement (preferred for interactive grids).** Keep tiles axis-aligned in the DOM and position them with the projection formula so text stays upright and hit-testing is trivial:
   - `screenX = originX + (col - row) * (TILE_W / 2)`
   - `screenY = originY + (col + row) * (TILE_H / 2)`
   - with `TILE_W = 96`, `TILE_H = 48`. Render each node as top face + left face + right face (three layers) to fake depth. **Labels live in an upright screen-space overlay**, never on a face.
   - Z-ordering: paint back-to-front by `(col + row)` so nearer tiles overlap farther ones.
2. **CSS transform plane (acceptable for static/decorative floors).** Transform a container with `transform: rotateX(54.736deg) rotateZ(45deg)`. Counter-rotate every label/child back to upright. Heavier, harder to keep accessible — do not use it for the primary interactive grid.

Mobile / narrow / coarse-pointer: **drop isometric entirely** and render the same data as a flat vertical list of agent rows with the same tokens. The iso floor is a presentation of an underlying graph, not the source of truth.

### Depth & elevation (the 2.5D feel)

Elevation is communicated by extrusion height + a single grounded floor shadow, not by stacking arbitrary drop shadows.

| Layer | Treatment |
|---|---|
| Floor / grid | Flat, no shadow. Grid lines at `--af-grid-line`. |
| Tile at rest | 20px extrusion (top/left/right faces), soft contact shadow `0 6px 12px rgba(0,0,0,.45)` directly beneath. |
| Hovered / lifted tile | Translate up 4px, extrusion unchanged, shadow grows `0 12px 24px rgba(0,0,0,.5)`, accent glow ring. |
| Floating UI (popover, tooltip) | `--af-panel-raised`, `0 16px 40px rgba(0,0,0,.55)`, no extrusion (it is HUD, not world). |
| Modal / mission dialog | Dim world to 60% black scrim, dialog floats with the strongest shadow. |

Glow (bloom) is an **accent**, applied as an outer `box-shadow` in the status color (e.g. `0 0 0 1px var(--af-primary), 0 0 16px rgba(61,214,163,.45)`). Glow may reinforce state but must never be the only signal — pair with icon + label + shape.

### Radius & edges

Crisp, low radius keeps the "game asset" feel: tiles/faces `2px`, buttons & chips `6px`, panels & popovers `10px`, gauges `999px`. Use `image-rendering: pixelated` only on intentional pixel-art sprites, never on text or vector UI.

## Accessibility

- Target: **WCAG 2.2 AA.** Every text/background pair meets ≥ 4.5:1 (≥ 3:1 for ≥ 24px or bold ≥ 18.66px). Verify accent-on-dark combinations; `--af-primary` text on `--af-floor` passes, accent-on-accent does not — never put colored text on a colored fill.
- **DOM order must follow logical order, not isometric screen position.** Screen-reader and tab order traverse the agent graph in a stable, documented order (e.g. roster order or topological pipeline order), independent of `(col,row)` paint position.
- **Keyboard-first.** Every tile, connector, and HUD control is focusable and operable without a pointer: arrow keys move selection across the grid (mapped to grid neighbors, with a documented diagonal scheme), Enter opens the inspector, Space picks up/drops an agent in build mode, Esc cancels.
- **Focus-visible must survive the transform.** Render the focus ring on an upright, non-transformed overlay element (2px ring at `--af-secondary` + 2px offset), so it is never skewed, clipped by an extruded face, or hidden behind a nearer tile. Focused tile is also raised to the top of its z-stack.
- **Never rely on color or glow alone** for agent status. Status = color + icon shape + text label (idle/working/blocked/error/offline). Color-vision-deficient and low-vision users must read state without hue.
- **Motion safety.** All idle bob, conveyor flow, pulse, and bloom animation must stop under `prefers-reduced-motion: reduce`; replace with a static state indication that carries the same information.
- **Targets.** Interactive hit area ≥ 44×44 CSS px even when the visible tile art is smaller; expand the hit box, not the art. Adjacent targets keep ≥ 8px clear space.
- **Provide a flat alternative view** of the entire floor (list/table of agents and pipelines) reachable by a persistent control, for users who cannot parse the isometric scene.

## Writing Tone

Concise, confident, implementation-focused, lightly operational. Telemetry reads like an instrument, not a mascot: "Agent blocked — input queue full" not "Uh oh! Something went wrong 😅". Use system/sci-fi-adjacent nouns (node, pipeline, throughput, queue, run) consistently. Never skin error or accessibility copy in game cuteness at the cost of clarity.

## Rules: Do

- Keep **all text upright in screen space** and on flat HUD surfaces; never place legible text on a skewed/extruded tile face.
- Enforce one fixed light source (top-left): top face lightest, left mid, right darkest, on every extruded element.
- Drive every component from semantic tokens (`--af-*`), never raw hex in component code.
- Encode agent status with color **and** icon **and** label, simultaneously, in every place status appears.
- Paint the grid back-to-front and raise focused/hovered/selected tiles to the top of their local z-stack.
- Provide a flat, non-isometric fallback view and a degraded mobile layout that use the identical token set.
- Gate all decorative motion (bob, conveyor flow, bloom pulse) behind `prefers-reduced-motion`.
- Expand hit areas to ≥ 44×44px independent of sprite size; keep ≥ 8px between adjacent targets.
- Define all relevant states for every interactive component: default, hover, focus-visible, active, selected, disabled, loading, error, and the live "working" state.

## Rules: Don't

- Do not skew, rotate, or pixelate text, icons, numerals, or focus rings.
- Do not let two extruded elements cast shadows or shade faces in different light directions.
- Do not use glow/bloom as the sole indicator of state, selection, or focus.
- Do not let tab order or screen-reader order follow isometric screen position instead of logical order.
- Do not ship the isometric grid as the only way to read the floor — always keep the flat fallback.
- Do not put colored text on a colored fill, or any essential text below 4.5:1 contrast.
- Do not animate idle/ambient motion that cannot be fully disabled, and never animate the only cue for a state change.
- Do not invent a fourth accent hue per surface; stay within primary/secondary/tertiary + semantic states.

## Component Rules

> Every component below specifies anatomy, the states that apply, token usage, and interaction across keyboard/pointer/touch. Use `must` for non-negotiable rules and `should` for recommendations.

### Isometric floor (grid)

- Anatomy: floor background (`--af-floor`) + grid lines (`--af-grid-line`) + placed node tiles + pipeline connectors + upright label overlay + optional minimap.
- The floor **must** be pannable (drag / arrow-keys / minimap) and zoomable in discrete steps; it must not trap focus.
- Empty state: show a faint grid with a single "Drop your first agent" call-to-action centered in screen space, plus a build-palette hint. Do not render a blank black void.
- Selection: clicking empty floor clears selection; a selected tile shows a screen-space selection ring (`--af-secondary`) plus its inspector.

### Agent node tile

- Anatomy: extruded tile base (top/left/right faces) + agent sprite/avatar on the top face + **upright** name label + role badge + status ring + inline progress bar (when working).
- States (all required):
  - `default` — top face `--af-tile-top`, rest extrusion, contact shadow.
  - `hover` — lift 4px, grow shadow, faint `--af-secondary` ring; cursor `pointer`.
  - `focus-visible` — upright 2px `--af-secondary` ring at +2px offset on the overlay; tile raised in z.
  - `selected` — persistent `--af-secondary` ring + inspector open; brighter top face.
  - `working` (live) — `--af-primary` status ring with animated progress; subtle idle bob (≤ 2px, ≤ 0.6s/cycle) that **stops** under reduced motion.
  - `blocked` — `--af-warning` ring + pause icon + "Blocked" label.
  - `error` — `--af-danger` ring + alert icon + "Error" label + shake-once on entry (reduced-motion: no shake, show static badge).
  - `offline` / `disabled` — desaturated faces, no glow, no bob, `--af-text-muted` label, not focusable when truly disabled (use `aria-disabled` if it must stay reachable).
  - `loading` — skeleton tile (faces present, label/sprite as shimmer that respects reduced motion).
- Status **must** be conveyed by ring color + icon + text label together.
- The name/role label **must** render in the upright overlay, not on the tile face.

### Pipeline connector (conveyor)

- Anatomy: directional path between two node tiles, drawn in floor projection, with a flow animation and an optional throughput label chip.
- Direction **must** be unambiguous: an arrowhead or chevrons at the destination, not flow animation alone.
- `flowing` — marching-ant / chevron motion in `--af-secondary`; `throttled` — `--af-warning`; `broken` — dashed `--af-danger` with a break icon.
- All flow motion **must** halt under `prefers-reduced-motion`, leaving a static directional, colored, icon-tagged path.
- Connectors are focusable: focusing one highlights both endpoints and exposes its throughput in the inspector.

### Resource / token chip

- Small upright chip representing a unit of work, a cost, or a token count. Anatomy: icon + value (mono font) + optional label.
- Numbers **must** use the mono typeface and tabular figures so streaming telemetry does not jitter.
- Semantic color maps to meaning (cost=`--af-warning`, reward=`--af-gold`, throughput=`--af-secondary`); never decorative.

### Stat gauge / meter

- Anatomy: label + track + fill + numeric readout (mono). Use for energy, queue depth, spend, success rate.
- Fill color follows thresholds (ok=`--af-primary`, warn=`--af-warning`, critical=`--af-danger`) **and** the readout shows the number — never threshold by color alone.
- Provide `aria-valuenow/min/max` and a text equivalent.

### Command bar & game buttons

- Chunky beveled buttons (top highlight + bottom shadow inner edges) for primary commands (Run, Pause, Step, Deploy).
- Hierarchy: primary = filled `--af-primary` with bevel + glow on hover; secondary = `--af-panel-raised` with 1px `--af-grid-line` border; tertiary = text-only in `--af-secondary`.
- States required: default, hover (brighten + lift 1px), active (press down 1px, remove lift), focus-visible (ring), disabled (flatten bevel, mute), loading (spinner replaces label, width locked).
- Destructive actions (Delete agent) use `--af-danger` and **must** require confirmation; they are not styled as primary by default.
- Labels name the action ("Run pipeline"), never "OK"/"Go".

### Build palette / inspector dock

- Left palette = draggable agent types; right inspector = selected node/connector detail. Both are flat HUD panels (`--af-panel`), not extruded world objects.
- Drag-to-place **must** have a keyboard equivalent: select type → press Place → arrow to target cell → Enter to drop; show a ghost preview tile during placement.
- Inspector reflects the live selection and updates in place; it must remain readable (text on `--af-panel`, ≥ 4.5:1).

### Event log / toast (telemetry feed)

- Combat-log-style scrolling feed of run events; each line = timestamp (mono) + severity icon + message.
- Severity = icon + color + word (Info/Warn/Error). New critical events also surface as a toast that is dismissible and does not steal focus mid-task.
- Reduced motion: entries appear without slide animation.

### Tooltip / popover, modal, minimap

- Tooltips/popovers are upright HUD, appear on hover **and** focus, dismiss on Esc, and never carry information unavailable elsewhere.
- Modal (mission/confirm) dims the world with a 60% scrim, traps focus while open, returns focus on close, closes via X / button / Esc / scrim click.
- Minimap mirrors floor state; clicking/keyboard-selecting a region pans the main view. It is a convenience, never the only navigation.

## Motion

- Purpose-bound only: entrance (newly placed tile snaps in), feedback (press, drop, status change), transition (pan/zoom), and ambient life (idle bob, conveyor flow). Decorative motion that serves none of these is prohibited.
- Durations: feedback 80–160ms, transitions 200–320ms, ambient loops ≥ 600ms and low-amplitude.
- Every animation has a static fallback and is fully disabled under `prefers-reduced-motion: reduce` while preserving the information it conveyed.

## Guideline Authoring Workflow

1. Restate the design intent in one sentence before proposing rules.
2. Define tokens and the isometric projection constraints before any component guidance.
3. Specify component anatomy, states, variants, and keyboard/pointer/touch behavior.
4. Add accessibility acceptance criteria (DOM order, focus ring, color-independent status, reduced motion) and copy/tone expectations.
5. Add anti-patterns and migration notes for any existing flat or inconsistent UI.
6. End with a QA checklist executable in code review.

## QA Checklist

- [ ] All extruded elements share one top-left light source (top lightest, left mid, right darkest).
- [ ] No text, icon, numeral, or focus ring is skewed, rotated, or pixelated.
- [ ] Every agent status reads via color **and** icon **and** label.
- [ ] Tab order and screen-reader order follow logical (roster/topological) order, not screen position.
- [ ] Focus-visible ring renders upright on the overlay and the focused tile raises in z-order.
- [ ] A flat fallback view and a degraded mobile layout exist and use the same tokens.
- [ ] All ambient/feedback motion disables cleanly under `prefers-reduced-motion`, information preserved.
- [ ] Interactive hit areas ≥ 44×44px with ≥ 8px spacing, regardless of sprite size.
- [ ] Every text/background pair meets WCAG 2.2 AA; no colored text on colored fill.
- [ ] Components use `--af-*` semantic tokens, not raw hex; no fourth ad-hoc accent introduced.
- [ ] Every interactive component defines default, hover, focus-visible, active, selected, disabled, loading, error, and working states as applicable.
- [ ] Empty, loading, error, and overflow (long agent names, dense floors) states are designed, not left to default.

<!-- TYPEUI_SH_MANAGED_END -->
