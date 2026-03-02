# ClaudeCodeTest

A browser-based Tic Tac Toe game built as a single HTML file.

## Stack
- Pure HTML/CSS/JS — no build step, no dependencies
- Single file: `index.html`
- Google Fonts loaded via CDN (Orbitron, Share Tech Mono)

## Design Aesthetic
Neon Brutalism — dark background, cyan X / hot-pink O, SVG stroke-dash animations, CRT scanlines, particle burst on win.

## Conventions
- Keep everything in `index.html` (embedded `<style>` and `<script>`)
- Use CSS custom properties (`--x`, `--o`, etc.) for colors
- SVG marks are animated via `stroke-dashoffset` keyframes
- No frameworks, no bundlers — open directly in a browser
