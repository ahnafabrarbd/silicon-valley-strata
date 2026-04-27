# CLAUDE.md

## Project Overview

SF/Silicon Valley Tech Infrastructure Map — a single-page HTML/JS web app using Leaflet.js to display an interactive map of tech company headquarters across the Bay Area.

## Build Commands

- **No build step required** — this is a vanilla HTML/CSS/JS project.
- Open `index.html` directly in a browser, or serve locally:
  ```
  python3 -m http.server 8000
  ```
  Then visit `http://localhost:8000`.

## Test Commands

- No test framework is currently configured.
- Manual testing: open `index.html` in browser and verify:
  - All 10 markers render with logos
  - Network lines (orange glow + yellow) connect all locations
  - Clicking a marker opens the detail panel
  - Directions feature draws a route between two selected locations
  - Panel toggle and reset view work correctly

## Code Style Guidelines

- **Language**: Vanilla HTML, CSS, JavaScript (ES6+). No frameworks or transpilers.
- **Formatting**: 2-space indentation for HTML/CSS/JS.
- **CSS**: All styles inline in `<style>` block within `index.html`. Use kebab-case for class names.
- **JS**: All scripts inline in `<script>` block. Use `const`/`let` (no `var`). camelCase for variables and functions.
- **Data**: Location data lives in the `locations` array at the top of the script block. Each location object must include: `id`, `name`, `area`, `lat`, `lng`, `color`, `logo`, `biography`, `description`, `history`, `ideology`, `personnel`.
- **External dependencies**: Leaflet.js loaded via CDN. Logos loaded via Clearbit. No npm packages.
- **Dark theme**: All UI uses dark backgrounds (#0a0a0a, #111, #1a1a1a) with light text. Accent color is yellow/gold (#FFD700).
