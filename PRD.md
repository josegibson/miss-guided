# Miss Guided — Product Requirements Document

## Overview

**Miss Guided** is a browser-based puzzle game where the player launches a probe from a fixed origin toward a goal, navigating invisible gravity wells that deflect the trajectory. The core loop is plan → simulate → observe → adjust. The game rewards deduction and fine-tuned iteration over brute force guessing.

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Rendering | Pixi.js (CDN) | 2D WebGL, hardware-accelerated trails and glow effects |
| Physics | Vanilla JS | Euler integration, simple enough to own directly |
| RNG | Mulberry32 (inline) | 4-line seeded PRNG, deterministic level generation |
| Build | None | Single HTML file, no bundler |

---

## Core Mechanics

### Launch Controls
- Player sets **angle** and **initial force** (speed magnitude) before each attempt
- A short dotted **preview line** shows the initial direction vector — fades quickly, does not reveal full path
- Previous attempt's angle and force are pre-filled as defaults for the next attempt
- A **delta indicator** shows how much the player changed from the last attempt (e.g. `+3° / -0.2 force`)

### Simulation
- On launch, the probe is simulated frame-by-frame using fixed-timestep Euler integration
- Each step: compute gravitational force from all active bodies, update velocity, update position
- Simulation runs at accelerated speed visually — not real-time

### Gravity Wells (Hidden Planets)
- Each level contains N invisible planets with randomized position, mass, and gravitational radius
- Planets are **fixed per level** — same seed = same map every time
- Seed is derived from level number (deterministic, not random per session)
- Gravitational force follows inverse-square law: `F = G * mass / distance²`
- Planets are not rendered unless revealed (see Reveal mechanic below)

### Goal
- **Phase 1 (early levels):** Reach the gravitational field of the target planet — a visible circular zone around it counts as success
- **Phase 2 (later levels):** Achieve stable orbit around the target — probe must complete at least one full revolution within an acceptable altitude band without crashing

---

## Attempt System

### Attempt Count
- Each level has a fixed attempt limit (e.g. 8 attempts)
- Attempts remaining displayed prominently in the UI

### Naive Preview Run
- Before the player's first attempt, a **ghost simulation** runs automatically
- Fixed angle (straight toward goal) and fixed moderate force
- Rendered in a distinct dashed ghost style, labeled "Preview Run"
- Not counted as a player attempt
- Gives the player a baseline to deviate from

### Trajectory History
- All past attempt paths are drawn on the canvas and persist across attempts
- Opacity fading: latest attempt = 100%, previous = 40%, older = 15% (same muted color)
- Keeps the canvas readable while preserving recent memory

### Planet Reveal on Crash
- If a probe crashes into a gravity well (comes within collision radius of a hidden planet), that planet is **revealed** for all future attempts in that level
- Rendered as a semi-transparent body with visible gravitational radius ring
- Only revealed on definitive crash — not on a glancing deflection
- The attempt still counts as failed, but the information is retained

---

## Simulation Safety

### Infinite Loop Detection
Two checks run every simulation step:

1. **Hard step limit** — simulation terminates after a max number of steps regardless of state (e.g. 10,000 steps)
2. **Stable orbit trap detector** — if the probe's distance to any non-goal body oscillates within a ±5% band for N consecutive steps, the simulation is flagged as trapped

On trap detection:
- Simulation ends immediately
- Player sees message: `"Probe captured by unknown gravity well"`
- If the trapping body is not yet revealed, it optionally becomes revealed (design call — recommended yes)

### Out of Bounds
- If probe exits the canvas boundary, simulation ends
- Message: `"Probe lost in space"`

---

## Level Progression

| Level Range | Planets | Goal Type | Notes |
|---|---|---|---|
| 1–3 | 1–2 | Reach gravity field | Tutorial feel, wide goal zone |
| 4–6 | 2–3 | Reach gravity field | Smaller goal zone, stronger wells |
| 7–10 | 3–4 | Achieve stable orbit | Orbit band introduced |
| 11+ | 4–5 | Stable orbit | Tighter orbit band, stronger/closer wells |

Planet count, mass range, and goal zone size are all tunable constants per level tier.

---

## UI Layout

```
+-----------------------------------------------+
|  MISS GUIDED          Level 3    Attempts: 5/8 |
+-----------------------------------------------+
|                                                |
|          [Canvas — simulation area]            |
|                                                |
|   [Origin]                    [Target Planet]  |
|                                                |
+-----------------------------------------------+
|  Angle: [slider / input]   Force: [slider]     |
|  Δ from last: +3° / -0.2                       |
|  [LAUNCH]           [DEV MODE toggle]          |
+-----------------------------------------------+
```

- Angle input accepts both slider drag and direct number entry
- Force input same
- Launch button disabled during active simulation
- Status messages appear centered above controls

---

## Dev Mode

Toggle via button in UI (or `D` key shortcut). When active:

- All planet positions and gravitational radii rendered visibly
- Force vectors drawn on the probe in real time during simulation
- Simulation speed slider (0.1x to 10x)
- Level seed displayed and manually overridable
- "Auto-solve" button that computes and launches a valid trajectory (for debugging)
- Attempt limit removed

---

## Win / Fail States

### Win
- **Phase 1:** Probe enters goal planet's gravity field radius → level complete
- **Phase 2:** Probe completes one full orbit revolution within altitude band → level complete
- Show: trajectory highlight, celebration, "Next Level" button

### Fail (attempt consumed)
- Probe crashes into a body, exits bounds, is trapped, or hits step limit
- Show: appropriate message, trajectory fades into history, controls re-enable with previous values pre-filled

### Level Failed
- All attempts exhausted without success
- Show: all hidden planets revealed, "Retry" option, optionally "Skip" for accessibility

---

## Physics Constants (Starting Values — Tunable)

```
G (gravitational constant)   = 100       (scaled for screen space)
Simulation timestep (dt)     = 0.016     (seconds per step)
Max simulation steps         = 10000
Orbit detection window       = 60 steps
Orbit oscillation threshold  = 5%
Probe collision radius        = 8px
Planet collision radius       = varies by mass
Goal gravity field radius     = 80px (Phase 1), 60px (Phase 2 orbit band center)
Orbit band width              = ±20px around target radius
```

---

## Non-Goals (Out of Scope for v1)

- Multiplayer or leaderboards
- Sound design
- Mobile touch controls (desktop-first)
- Level editor
- Procedural difficulty beyond level tiers
- Saving progress across sessions

---

## Open Questions

1. Should the naive preview run be skippable by the player?
2. Should planet reveal on trap detection be automatic or cost an attempt?
3. What is the exact attempt count per level — fixed (8) or does it scale with level?
4. Is there a scoring system (attempts used, time) or pure pass/fail per level?