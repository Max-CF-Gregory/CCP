# CLAUDE.md — Clawdgotchi

This file provides guidance for AI assistants working on the Clawdgotchi codebase.

---

## Project Overview

**Clawdgotchi** is a retro Tamagotchi-style virtual pet simulator built as a single-file web application. It uses pure HTML5, CSS3, and vanilla JavaScript — no frameworks, no build tools, no dependencies. The entire application lives in `Tamagotchi/index.html` (~1,212 lines).

The aesthetic is Game Boy-inspired: pixel art sprites, a green monochrome palette, and a custom bitmap font. Pet state persists via `localStorage`.

---

## Repository Structure

```
CCP/
├── CLAUDE.md                  ← this file
└── Tamagotchi/
    └── index.html             ← the entire application (HTML + CSS + JS)
```

There are no other source files, configuration files, package managers, build systems, or test frameworks. Every change you make will be to `Tamagotchi/index.html`.

---

## Running the App

Open `Tamagotchi/index.html` directly in a browser — no server or build step is needed.

```
# macOS
open Tamagotchi/index.html

# Linux
xdg-open Tamagotchi/index.html
```

---

## File Layout (`index.html`)

The file has three clearly separated sections:

| Lines | Section | Content |
|-------|---------|---------|
| 1–6 | HTML head | `<meta>`, title, font import |
| 7–237 | `<style>` | All CSS: device shell, screen, buttons, night mode, animations |
| 238–268 | HTML body | Stars background, device container, canvas, buttons, overlays |
| 269–1210 | `<script>` | All JavaScript: state, constants, sprites, game logic, rendering, input |

Within the `<script>` block, sections are delimited by ASCII banner comments:

```js
// ============================================================
// SPRITE DATA
// ============================================================
```

Key JavaScript sections (in order):

1. **Color palette** (lines ~276–284) — six Game Boy green hex values
2. **Pet state object** (lines ~287–306) — the single source of truth for the pet
3. **UI state** (lines ~308–318) — view, animation frame, minigame state
4. **Menu definitions** (lines ~320–328) — 7 menu items
5. **Sprite data** (lines ~330–577) — pixel art arrays for all sprites and icons
6. **Custom font** (lines ~591–656) — 3×5 bitmap character set (A–Z, 0–9, punctuation)
7. **Rendering helpers** (lines ~658–687) — `drawSprite()`, `drawText()`, `drawBar()`
8. **Pet actions** (lines ~688–762) — `feedPet()`, `playWithPet()`, `cleanPet()`, etc.
9. **Minigame** (lines ~769–807) — catch-the-hearts game logic
10. **Simulation tick** (lines ~809–871) — stat decay, evolution, poop, death
11. **Rendering** (lines ~873–1047) — `draw()` and per-view draw functions
12. **Stars background** (lines ~1049–1064) — decorative star generation
13. **Persistence** (lines ~1066–1089) — `savePet()`, `loadPet()`, `resetPet()`
14. **Input handling** (lines ~1091–1171) — button click + keyboard events
15. **Main loop** (lines ~1185–1210) — `requestAnimationFrame` loop

---

## Core Data Structures

### Pet State (`pet` object)

```js
{
  name:           string,   // Pet name
  hunger:         0–100,    // 0 = starving
  happiness:      0–100,
  energy:         0–100,
  hygiene:        0–100,
  discipline:     0–100,
  age:            number,   // Elapsed minutes since birth
  weight:         number,   // In pounds
  alive:          boolean,
  sleeping:       boolean,
  sick:           boolean,
  lightOn:        boolean,  // Day/night; false = sleeping
  evolutionStage: 0–3,      // 0=egg, 1=baby, 2=teen, 3=adult
  hatched:        boolean,
  hatchTimer:     number,   // 0–50 (50 = fully hatched)
  poopCount:      number,
  lastTick:       timestamp,
  born:           timestamp,
}
```

### UI State

```js
currentView   // "main" | "menu" | "stats" | "feed" | "game" | "discipline"
menuIndex     // 0–6, index into the 7 menu items
animFrame     // toggles 0/1 every 30 ticks (drive sprite animation)
animTick      // increments every frame
gameState     // active only during the minigame
poops[]       // array of poop object positions on screen
zzz[]         // array of ZZZ indicator positions
floatingText  // string shown as floating feedback (e.g. "+FOOD")
```

---

## Game Mechanics

### Stat Decay (per ~1 second tick, awake)

| Stat | Awake decay | Sleeping |
|------|-------------|----------|
| Hunger | −0.5 | 0 |
| Happiness | −0.3 | 0 |
| Energy | −0.4 | +1.0 (recovery) |
| Hygiene | −0.2 | −0.1 |

### Evolution Stages

| Stage | Name | Trigger |
|-------|------|---------|
| 0 | Egg | Start |
| 1 | Baby | age ≥ 1 minute |
| 2 | Teen | age ≥ 10 minutes |
| 3 | Adult | age ≥ 30 minutes |

### Death Condition

The pet dies when **all three** of hunger, happiness, and energy reach 0 simultaneously.

### Sickness

Triggered randomly when hygiene < 20 or hunger < 10. Must be cured via the HEAL menu item.

### Poop Generation

Random chance per second based on elapsed time. Each poop lowers hygiene over time; accumulated poops can trigger sickness.

### Minigame (Catch-the-Hearts)

- 300-frame timer
- Player moves a catcher left/right (A/C buttons)
- Pressing B catches falling hearts
- Each caught heart: happiness += 5
- Ends with energy loss and slight weight decrease

---

## Rendering System

**Canvas size:** 128×112 pixels, scaled up via CSS.

**Color palette:**

```js
PALETTE = {
  bg:     '#9bbc0f',  // screen background (day)
  bgDark: '#2d3a0f',  // screen background (night)
  light:  '#8bac0f',
  mid:    '#306230',
  dark:   '#0f380f',  // used for text and borders
  clawd:  '#0f380f',  // pet body color
}
```

**Sprite format:** 2D arrays where each cell is an integer:
- `0` = transparent
- `1`, `2`, `3` = map to `light`, `mid`, `dark` colors respectively

**Custom font:** 3×5 pixel bitmap glyphs. All in-game text uses `drawText()` with this font. The font supports uppercase A–Z, digits 0–9, and common punctuation.

**Drawing pipeline (per frame):**
1. Clear canvas with background color (day or night)
2. Dispatch to current view's draw function
3. Overlay floating text if active
4. Draw notification dot if stats are critical

---

## Controls

| Button | Color | Key | Main view | Menu | Minigame |
|--------|-------|-----|-----------|------|----------|
| A | Red | A / ← | Cycle menu forward | Navigate up | Move left |
| B | Orange | S / Enter | Execute action | — | Catch heart |
| C | Green | D / → | Cycle menu backward | Return to main | Move right |

Button B from the death screen restarts the game.

---

## Persistence

```js
savePet()   // JSON.stringify(pet) → localStorage['clawdgotchi']
loadPet()   // JSON.parse ← localStorage['clawdgotchi']
resetPet()  // localStorage.removeItem + reinitialize pet
```

`savePet()` is called after every meaningful pet action. `loadPet()` runs on page load.

---

## Menu Items

Index 0–6, cycled with A/C buttons and executed with B:

| Index | Label | Action |
|-------|-------|--------|
| 0 | FEED | `feedPet()` — increase hunger, weight |
| 1 | LIGHT | `toggleLight()` — day/night; auto-sleeps pet |
| 2 | PLAY | `playWithPet()` — launch minigame |
| 3 | CLEAN | `cleanPet()` — clear poops, restore hygiene |
| 4 | STATS | Switch to stats view |
| 5 | SCOLD | `disciplinePet()` — raise discipline, lower happiness |
| 6 | HEAL | `healPet()` — cure sickness |

---

## Development Conventions

### Single-file constraint

All changes go in `Tamagotchi/index.html`. Do **not** split into separate JS/CSS files unless explicitly asked — the single-file architecture is intentional.

### No build system

There is no transpilation, bundling, or minification. Write plain ES6+ that runs directly in modern browsers. Do not introduce `import`/`export` module syntax, as the file has no module loader.

### Sprite data format

When adding new sprites, follow the existing array format exactly:

```js
const MY_SPRITE = [
  [0,0,1,1,0],
  [0,1,2,2,1],
  [1,2,3,3,2],
  // ...
];
```

Values: `0`=transparent, `1`=light, `2`=mid, `3`=dark. Width × height must be consistent within a sprite.

### Text rendering

All in-game text must use `drawText(ctx, text.toUpperCase(), x, y, color)`. The custom font only supports uppercase. Never use `ctx.fillText()` with a browser font — it breaks the retro aesthetic.

### Adding new views

To add a new view:
1. Add a case to the `draw()` dispatcher
2. Add a `drawMyView()` function in the rendering section
3. Wire the transition in input handlers (button B typically confirms/executes, C returns)
4. Update `currentView` strings to include the new view name

### Stat clamping

Always clamp stats to `[0, 100]` after modifying them:

```js
pet.hunger = Math.min(100, Math.max(0, pet.hunger + delta));
```

### Floating text feedback

Use `showFloating(text)` to display transient action feedback (e.g. `"+FOOD"`, `"ZZZ"`). Text is auto-uppercased and dismissed after 45 frames.

### LocalStorage

Call `savePet()` at the end of every action that modifies `pet`. Do not call it inside `tick()` on every second — only on explicit user actions and evolution events to avoid excessive writes.

---

## Git Workflow

- Feature development happens on `feat/clawdgotchi`
- Documentation and AI-assistant-facing changes go on `claude/add-claude-documentation-B9BKi`
- Commit messages are short, imperative, present-tense ("Add healing animation", not "Added" or "Adds")
- There is no PR template, CI, or linting — commits go directly to branch

---

## What Does Not Exist (intentionally)

- No package manager (`npm`, `yarn`, `pnpm`)
- No build toolchain (`webpack`, `vite`, `esbuild`)
- No test framework
- No TypeScript
- No linting or formatting config
- No server-side code
- No external APIs
- No `.env` files or secrets

Do not introduce any of these unless explicitly requested.
