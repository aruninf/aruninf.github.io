# AGENTS.md

## What this repo is

Static GitHub Pages portfolio site for Arun Kumar / Infinity Soft Systems. No build step, no dependencies, no package manager.

## Files

- `index.html` — single-page site, all sections inline
- `style.css` — all styles, ~950 lines
- `script.js` — vanilla JS only: IntersectionObserver fade-ups, scroll nav highlight, parallax glows
- `github-commited.png` — contribution graph screenshot

## Development

No dev server or build needed. Open `index.html` directly in a browser, or use any static file server.

## Conventions

- Pure vanilla HTML/CSS/JS. No frameworks, no bundler, no transpiler.
- Google Fonts loaded via CDN: Outfit, Plus Jakarta Sans, JetBrains Mono.
- All CSS variables defined in `:root` at top of `style.css`.
- Responsive breakpoints at 900px, 768px, and 600px.
- `.fade-up` class + IntersectionObserver pattern for scroll animations.
- Sections use `#id` anchors for nav links.
- This is a GitHub Pages repo — push to `main` to deploy. No CI pipeline.
