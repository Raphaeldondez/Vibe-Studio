# Vibe Studio — Game Vibes

A collection of self-contained 3D browser games wrapped in a retro 16-bit CRT cracktro launcher.

## The "Fun Approach"

Vibe Studio is built around keeping game-making lightweight, immediate, and playful:

- **One file, one game** — Every game lives in a single `<game>/index.html` (plus an optional `icon.svg`) sharing a local `three.min.js`. No bundlers, no `npm install`, no build step.
- **Vibe-first experimentation** — Instead of over-engineering an engine, each game jumps straight into a fun hook: sculpted 3D chess sets, a trap platformer that cheats, a puzzle platformer that flips who you control, a 3D island treasure hunt, and a glowing arcade Snake.
- **Retro arcade wrapper** — The launcher (`index.html`) turns the collection into a demo-scene CRT menu with copper bars, a sine scroller, pixel icons, and keyboard-first controls.
- **Easy to remix** — Want to tweak physics, add a level, or build a brand-new game? Open a single HTML file, edit it, refresh, and play.

## Games Included

| Game | Path | Description |
| --- | --- | --- |
| **Checkmate** | [`./checkmate/index.html`](./checkmate/index.html) | 3D chess on four sculpted sets (atelier, candy, orbital, woodland) |
| **Death Wish** | [`./death-wish/index.html`](./death-wish/index.html) | A brutally simple ragebait trap platformer that cheats |
| **Doorwalker** | [`./doorwalker/index.html`](./doorwalker/index.html) | A 12-level puzzle platformer where you don't always control the hero |
| **Île au Trésor** | [`./ile-au-tresor/index.html`](./ile-au-tresor/index.html) | 3D treasure hunt: archipelago, sailboat, shipwreck, weather, and lantern |
| **Snake** | [`./snake/index.html`](./snake/index.html) | Eat glowing fruit, build combos, and grow without crashing |

## How to Launch

### Option 1: Open directly in your browser (zero setup)

Open `./index.html` in any modern browser to start the Game Vibes launcher, or open any game's `./<game>/index.html` directly.

```bash
# Linux
xdg-open ./index.html

# macOS
open ./index.html
```

### Option 2: Run a local static server (recommended)

Serving the folder locally ensures all assets (such as WebP scene textures in Checkmate) load cleanly across all browsers:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### Option 3: Omarchy Game Vibes

If you are on Omarchy, keep this repository in `~/Games/vibes` and open **Game Vibes** from the app launcher.

### Launcher Controls

- `←` / `→` (or mouse wheel / click) — Browse games
- `Enter` / `Space` (or click selected game) — Launch game
- `Esc` on a game's title screen, or `Q` while paused — Return to the Game Vibes menu

## Adding a New Game

1. Create a folder `./<my-game>/` with an `index.html` (referencing `../three.min.js` if using Three.js) and an optional `icon.svg`.
2. Add an entry to the `GAMES` array in `./index.html` using a relative URL:
   ```js
   { "name": "my-game", "title": "My Game", "blurb": "Short description", "icon": true, "url": "./my-game" }
   ```
3. Reload `./index.html` and play.

## Repository Layout

```text
.
├── index.html          # Retro CRT Game Vibes launcher
├── three.min.js        # Shared Three.js library
├── checkmate/          # 3D chess + scene textures
├── death-wish/         # Ragebait trap platformer
├── doorwalker/         # 12-level puzzle platformer
├── ile-au-tresor/      # 3D island treasure hunt
└── snake/              # 3D arcade snake
```
