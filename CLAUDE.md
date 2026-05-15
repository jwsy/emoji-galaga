# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

There is no build system. The game is pure static HTML/CSS/JS with no dependencies or package manager.

**To develop locally:**
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```
A local server (not `file://`) is required for the Service Worker to register. Opening `index.html` directly works for gameplay but SW registration will silently fail.

**Deployed at:** https://jwsy.github.io/emoji-galaga/

## Architecture

The entire game lives in a single IIFE at the bottom of `index.html`. There are no modules, imports, or external scripts. Supporting files are `manifest.json` (PWA metadata) and `sw.js` (Service Worker for offline caching).

### Game Loop & State Machine

The main loop runs via `requestAnimationFrame(gameLoop)`. All game logic is driven by a state machine:
```
STATE = { MENU: 0, PLAYING: 1, PAUSED: 2, GAME_OVER: 3, WAVE_INTRO: 4 }
```
`gameLoop()` branches on `gameState` each frame — update and draw logic is tightly coupled inside each branch rather than separated into distinct update/render passes.

### Canvas & Scaling

The canvas is a fixed logical size of **480×640 px**. `resizeCanvas()` calculates a CSS `scale` factor to fit the viewport, accounting for a 180px touch-controls zone on mobile. The canvas pixel dimensions never change; only `canvas.style.width/height` are adjusted.

### Entity System

All game objects are plain objects stored in module-level arrays:
- `bullets` — player projectiles
- `enemyBullets` — enemy projectiles  
- `enemies` — active enemy objects (flagged with `alive: true/false`)
- `particles` — explosion/emoji debris particles
- `powerups` — falling power-up items
- `stars` — parallax star field (purely cosmetic)

There are no classes. Entities are created as object literals and removed via `splice` in reverse-iteration loops.

### Audio

All sound effects are synthesized at runtime using the **Web Audio API** — there are no audio files. `playSound(type)` creates a fresh `OscillatorNode` + `GainNode` for each sound event (`shoot`, `explosion`, `hit`, `powerup`, `wave`, `death`). `initAudio()` must be called from a user gesture to unlock the audio context (it's called on game start).

### Touch Controls

Mobile controls use a virtual joystick (`#joystickZone`) and a fire button (`#fireBtn`). The joystick normalizes touch offset into `joystickDX`/`joystickDY` (range −1 to 1), which `updatePlayer()` reads each frame to override keyboard input. Touch controls are hidden via CSS media query at ≥768px.

### Enemy Waves

`spawnWave()` fills the `enemies` array based on the current `wave` number — more rows and columns each wave, capped at 6×8. Enemies enter from above with a drop-in animation (`e.entering = true`), then switch to sinusoidal horizontal movement + bobbing. Each enemy independently fires aimed bullets at a per-type rate that scales with wave number.

### Service Worker & PWA

`sw.js` caches `./`, `./index.html`, and `./manifest.json` under cache key `emoji-galaga-tron-v1`. To bust the cache after updating these files, increment the version string in `sw.js`. PWA icons are SVG data URIs embedded directly in `manifest.json`.
