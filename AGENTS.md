# AGENTS.md

## Architecture
A static, single-file site. `index.html` contains all markup, styles (in a `<style>` block using CSS variables in `:root`), and the countdown/redirect script. There is no framework, bundler, or build command; `netlify.toml` publishes the repository root.

## Conventions
- Keep everything in `index.html` unless the page grows meaningfully.
- The Telegram URL appears twice (button `href` and `targetLink` in the script) — keep them in sync.
- The countdown ring uses an SVG circle with r=40; its perimeter (2πr ≈ 251.2) drives `stroke-dasharray`/`stroke-dashoffset`.
