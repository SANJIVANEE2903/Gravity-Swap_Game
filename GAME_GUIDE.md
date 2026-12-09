# Gravity Swap — Game Guide & Architecture

This document provides a detailed reference for **Gravity Swap**'s mechanics, progression systems, and code organization.

---

## 1. Obstacles & Unlock Thresholds

Obstacles are introduced gradually as your score rises, with horizontal spacing scaled to your current speed so every pattern remains fair:

| Obstacle | Unlocks At | Behavior |
| :--- | :--- | :--- |
| **Static Spikes** | `0` pts | Single or double spikes on the floor or ceiling. |
| **Gravity Zones** | `350` pts | Purple vertical fields that automatically flip your gravity on entry. |
| **Moving Spikes** | `500` pts | Diamond hazards that oscillate smoothly up and down. |
| **Spinning Saw Blades** | `1000` pts | Rotating saws in the center lane; pass safely above or below. |
| **Laser Gates** | `1500` pts | Emitters that cycle through **Off → Warning Flash → Active Beam**. |

---

## 2. Power-Ups & Upgrades

Power-ups spawn between obstacles and appear below your score with a live countdown ring. Each can be upgraded from **Lv. 1 → Lv. 4** in the Shop's **Upgrades** tab:

- **Shield (`S`)**: Absorbs one fatal hit and grants post-hit invulnerability (`1.1s` → `1.6s` → `2.2s` → `3.0s`).
- **Slow Motion (`T`)**: Cuts world and obstacle speed (`5s` → `6.5s` → `8s` → `10s`).
- **Magnet (`M`)**: Pulls nearby coins toward the player (`8s` → `10s` → `12s` → `15s`).
- **Double Score (`2X`)**: Doubles distance points earned (`10s` → `12.5s` → `15s` → `18s`).

---

## 3. Biome Stages, Revive & Daily Rewards

- **Biome Stages**: Every `1000` points, the world transitions to a new visual stage (**Neon City** → **Crimson Sunset** → **Quantum Void** → **Hyper Gold**).
- **Live `BEST` Marker**: A glowing dashed `BEST` line appears on the track at your previous high score.
- **Second-Chance Revive**: Once per run on Game Over, spend `50` coins to clear nearby hazards and continue with `2.2s` of invulnerability.
- **7-Day Daily Rewards**: Claim escalating daily coin bonuses (`25`, `40`, `60`, `80`, `110`, `150`, `200`).
- **Lifetime Stats**: Tracks Total Runs, Best Score, Total Flips, Coins Earned, Best Combo, and Total Score.

---

## 3. Scoring, Combos & Near-Misses

- **Distance Score**: Increases continuously as you survive; game speed ramps from `350` up to `740` px/s.
- **Coin Combo**: Collecting coins within `1.85s` of each other builds a multiplier (`x2`, `x3`, `x4`) that multiplies coins earned.
- **Near-Miss Bonus**: Passing within `24px` of a spike without colliding awards `+25` points and displays a `CLOSE!` pop-up.

---

## 4. Unlockable Skins

| Skin | Cost | Shape | Trail Effect |
| :--- | :--- | :--- | :--- |
| **Neon Cube** | Free | Glowing Square | Cyan Glow |
| **Solar Flare** | `50` Coins | Diamond | Fire Embers |
| **Prism Core** | `120` Coins | Hexagon | Rainbow Stream |
| **Starlight** | `180` Coins | 4-Point Star | Star Sparkles |
| **Cyber Phantom** | `250` Coins | Hollow Core | Violet Pulse |
| **Hyper Emerald** | `350` Coins | Orb | Plasma Rings |

---

## 5. Code Structure (`index.html`)

The JavaScript inside `index.html` is organized into 15 beginner-friendly sections:

1. `CONFIG` — Tuning constants (speeds, durations, unlock thresholds)
2. `SKINS` — Skin definitions, shapes, and trail types
3. `MISSION_POOL` — Rotating mission templates
4. `STORAGE` — `localStorage` load/save helpers
5. `AUDIO` — Web Audio API synthesizer for SFX and synthwave music
6. `CANVAS & GAME STATE` — Core runtime state
7. `RESIZE & PARALLAX` — Responsive high-DPI canvas & background layers
8. `HELPERS & MISSION TRACKING` — Particle/text spawners and mission progress
9. `PLAYER ACTIONS` — Gravity flip physics and squash-and-stretch
10. `OBSTACLE & COLLECTIBLE SPAWNER` — Fair procedural chunk generation
11. `COLLISION & GAMEPLAY UPDATE` — Hitboxes, combos, power-ups, near-misses
12. `RENDERER` — Neon synthwave drawing routines
13. `UI MANAGEMENT & SCREENS` — Menus, Shop, Missions, Settings, HUD
14. `GAME FLOW & INPUT BINDINGS` — Touch, mouse, keyboard, and visibility auto-pause
15. `MAIN LOOP` — Clamped delta-time `requestAnimationFrame` loop
