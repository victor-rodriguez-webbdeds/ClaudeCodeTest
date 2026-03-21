# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Two standalone browser games sharing a Neon Brutalism design aesthetic. Both files open directly in a browser — no build step, no server, no package manager.

| File | Game | Dependencies |
|------|------|-------------|
| `index.html` | Tic Tac Toe | None (pure HTML/CSS/JS) |
| `game.html` | Top-Down Shooter | Phaser 3.60 via CDN |

## Running

Open either file directly in a browser (`open index.html` or `open game.html`). No localhost required.

## Git Workflow

After completing any meaningful unit of work, commit and push to GitHub so progress is never lost:

```bash
git add <files>
git commit -m "short, descriptive present-tense message"
git push
```

- Commit after each logical change (feature added, bug fixed, visual tweak completed) — not just at the end of a session
- Keep commit messages concise and specific (e.g. `add win animation to Tic Tac Toe`, not `update files`)
- Push to `origin main` after every commit

## Design Aesthetic: Neon Brutalism

Both games share the same visual language:

- **Background:** `#07070f` (near-black)
- **Cyan (`#00f5ff`):** player / X marks / primary UI
- **Hot-pink (`#ff006e`):** enemy / O marks / danger
- **Amber (`#f0c040`):** accents, bullets, score
- **Fonts:** Orbitron (headers/UI) + Share Tech Mono (body/mono) via Google Fonts CDN
- **Effects:** CRT scanlines overlay (`repeating-linear-gradient`), background grid, glow via `text-shadow`/`drop-shadow`

## index.html — Tic Tac Toe Architecture

Single file with embedded `<style>` and `<script>`. No classes or modules.

**CSS:**
- Colors defined as CSS custom properties on `:root` (`--x`, `--o`, `--x-glow`, etc.)
- Cell size uses `--cell: min(27vw, 150px)` for responsive sizing
- X marks: two SVG `<line>` elements with `stroke-dashoffset` draw animation
- O marks: SVG `<circle>` with `stroke-dashoffset` draw animation
- Win cells: `win-x` / `win-o` classes trigger `pulse-x` / `pulse-o` keyframes
- Hover ghost: CSS `--ghost` and `--ghost-color` custom properties set via JS on each cell

**JS state:**
- `board`: flat `Array(9)` of `null | 'X' | 'O'`
- `cur`: current player (`'X'` or `'O'`)
- `over`: boolean game-over flag
- `score`: `{ X, O, D }` object (persists across rounds, not page reloads)
- Win check iterates `WINS` (8 triplet arrays) against `board`

**Key functions:** `click(i)` → `renderMark()` + `checkWin()` → `endGame()` → `celebrate()` (particle burst)

## game.html — Top-Down Shooter Architecture

Uses Phaser 3.60. All code is in a single `<script>` tag as ES6 classes extending `Phaser.Scene`.

**Scene graph (registered in order):**

| Scene | Role |
|-------|------|
| `BootScene` | Generates all procedural textures via `graphics.generateTexture()`, then starts `MenuScene` |
| `MenuScene` | Title screen; reads `localStorage.highScore`; starts `GameScene` on Enter/click |
| `GameScene` | Main game loop; manages player, bullets, enemies, spawning, collision, level progression |
| `HUDScene` | Overlay HUD; listens to `this.registry` change events for health/score/level/enemy count |
| `LevelClearScene` | Shown on wave clear; auto-advances to next level after 2.5 s |
| `GameOverScene` | Final score + high score display; writes `localStorage.highScore` |

**GameScene internals:**
- All textures are procedurally generated (no image assets)
- Enemy types: `grunt` (slow, 1 HP), `runner` (fast zigzag, 1 HP), `tank` (slow charge burst, 5 HP), `tankBoss` (20 HP)
- Level configs 1–5 in `getLevelData()`; beyond level 5 scales procedurally
- `HUDScene` runs as a parallel scene; data flows through `this.registry.set/get`
- High score persisted via `localStorage`

**Controls:** Arrow keys to move, mouse to aim (player rotates to face cursor), click to shoot.
