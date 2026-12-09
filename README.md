# Gravity Swap

**Gravity Swap** is a polished, neon synthwave arcade runner built in a single HTML file using plain **HTML**, **CSS**, and **JavaScript** (zero external libraries or build tools). Flip gravity between the floor and ceiling, dodge escalating hazards, collect coins, unlock skins, and complete missions.

---

## Features

- **Responsive Arcade Gameplay**: Smooth delta-time physics (`requestAnimationFrame`) with squash-and-stretch landing, high-DPI canvas scaling, and automatic pause when switching tabs.
- **Gradual Obstacle Progression**:
  - **Static Spikes** (from `0` pts)
  - **Gravity Zones** (`350+` pts) — purple bands that automatically flip your gravity
  - **Moving Spikes** (`500+` pts) — vertically oscillating hazards
  - **Spinning Saw Blades** (`1000+` pts) — rotating mid-lane saws
  - **Laser Gates** (`1500+` pts) — timed beams with warning flashes
- **Power-Ups** (with HUD countdown rings):
  - **Shield**: Survive one hit
  - **Slow Motion** (`5s`): Slows world speed
  - **Magnet** (`8s`): Pulls nearby coins toward the player
  - **Double Score** (`10s`): `2x` distance score
- **Progression & Economy**:
  - **Combo System** (`x2`, `x3`, `x4`) for collecting coins in quick succession
  - **Near-Miss Bonus** (`CLOSE! +25`) for skimming past spikes
  - **Shop (Skins & Upgrades)**: 6 unlockable skins with unique shapes/trails plus Lv. 1–4 upgrades for **Slow-Mo**, **Magnet**, **Double Score**, and **Shield Grace**
  - **Second-Chance Revive**: Spend `50` coins once per run on Game Over to continue with `2.2s` invulnerability
  - **7-Day Daily Rewards & Lifetime Stats**: Escalating daily coin streak (`+25` to `+200`) and full lifetime stat tracking
  - **Biome Stages & Live `BEST` Marker**: World theme evolves every `1000` points (*Neon City* → *Crimson Sunset* → *Quantum Void* → *Hyper Gold*) with a live `BEST` record line on the track
  - **Missions**: 3 active goals at a time with automatic coin rewards
  - **Persistent Save**: High score, coins, skins, upgrades, daily streak, lifetime stats, settings, and mission progress stored in `localStorage`
- **Synthwave Visuals & Web Audio**:
  - 3-layer parallax background (stars, grid mountains, perspective track grid) with score-based color shifting
  - Procedural sound effects (flip, coin, power-up, near-miss, crash, UI click) and a toggleable looping synthwave beat generated via the **Web Audio API**
  - Haptic feedback (`navigator.vibrate`) on supported mobile devices

---

## Controls

| Action | Controls |
| :--- | :--- |
| **Flip Gravity** | Tap, Left Click, `Space`, `W`, `S`, `Up Arrow`, or `Down Arrow` |
| **Pause / Resume** | `P`, `Escape`, or the top-left Pause button |
| **Quick Retry** (on Game Over) | `Space` or **Retry** button |

---

## How to Run

### Option 1: Open Directly
Open `index.html` (or `gravity-swap.html`) directly in any modern desktop or mobile browser.

### Option 2: Run a Local Web Server
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

---

## Project Files

- [`index.html`](index.html) — Complete single-file game (HTML, CSS, and JavaScript)
- [`gravity-swap.html`](gravity-swap.html) — Standalone copy of the single-file game
- [`GAME_GUIDE.md`](GAME_GUIDE.md) — Detailed breakdown of obstacles, power-ups, skins, missions, and code structure

---

## Tech Stack

- HTML5 Canvas (2D Context, high-DPI support)
- Vanilla CSS (glassmorphism UI, smooth screen transitions, Google Fonts `Orbitron` & `Poppins`)
- Vanilla JavaScript (ES6+, `requestAnimationFrame`, Web Audio API, `localStorage`, Vibration API)
