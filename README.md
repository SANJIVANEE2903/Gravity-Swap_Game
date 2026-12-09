# Gravity Swap

**Gravity Swap** is a fast, neon-style browser game built with plain HTML, CSS, and JavaScript. Help a glowing square survive by swapping gravity and avoiding randomly generated ceiling and floor spikes.

## Play

- Open `index.html` directly in a browser, or serve the repository with a local web server.
- The player automatically moves forward as the world scrolls.
- Tap, click, or press **Space** / **Up Arrow** to flip gravity.
- The game gets faster as your score increases.
- Your best score is automatically saved in browser local storage.

## Features

- Responsive portrait and landscape canvas
- Touch, mouse, and keyboard controls
- Random floor and ceiling spike obstacles
- Gradually increasing speed
- Neon visual style and player trail
- Collision particles and screen shake
- Flip and crash sound effects using the Web Audio API
- Persistent high score

## Run locally

From the repository folder:

```bash
python3 -m http.server 8080
```

Visit:

```text
http://localhost:8080
```

## Technology

There are no dependencies or build tools. The game uses:

- HTML5 Canvas
- CSS
- Vanilla JavaScript
- `requestAnimationFrame`
- Web Audio API
- `localStorage`

## Controls

| Action | Controls |
|---|---|
| Start / restart | Tap, click, Space, or Up Arrow |
| Flip gravity | Tap, click, Space, or Up Arrow |
