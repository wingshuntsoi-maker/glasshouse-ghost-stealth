# 🌙 Glasshouse Ghost

A tiny top-down stealth heist for the make.fun bounty
**“Make the best stealth game”**
(<https://make.fun/bounty/best-stealth-game-20261216-1200>).

Midnight at the observatory greenhouse. The Star Orchid blooms once a
decade — tonight. Slip past the guards' torch cones and the sweeping
cameras, steal the prize, and reach the exit unseen. Three levels:
The Fern Hall, The Telescope Wing, and The Moon Dome.

## How to play

Open `game/index.html` in desktop Chrome (no build step, no network,
no external assets — everything is drawn and sounded in code).

- **WASD / arrow keys** — move
- **Shift** — run: fast, but your footsteps carry and guards investigate
- **C / Ctrl** — sneak: slow and silent
- **Mouse click** — throw a pebble; guards who hear it go to look
- **P / Esc** — pause · **R** — restart level · **M** — mute

Stay out of the yellow torch cones (red means you are being spotted).
Walls, crates and fern beds block line of sight — cones visibly stop at
cover, so hug it. The 👁 detection meter fills while anyone can see you;
at 100% guards give chase, and a hand on your cloak ends the night.
The exit stays locked until you hold the level's prize. Finish a level
without ever being properly spotted for a 500-point Ghost bonus, plus a
speed bonus on top of the 1,000-point base.

## Files

- `game/index.html` — the whole game (simulation + canvas rendering +
  generated WebAudio sound) in one self-contained file
- `main.ts` — Node 22 entry: copies `game/` and `screenshots/` to
  `MAKEFUN_OUTPUT_DIR` (or `/output`) and writes `dossier.json`
- `vendor/makefun-game.ts` — the official make.fun kit helper, unmodified
- `screenshots/` — four renders of the game's own drawing code
- `tests/test_game.js` — headless tests (`node tests/test_game.js`)
- `LICENSE` — MIT

## Licence

MIT — see `LICENSE`. Copyright (c) 2026 Tsoi.
