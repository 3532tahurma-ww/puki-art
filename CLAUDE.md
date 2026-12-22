# Puki Art

Single-file pixel art editor (`pixel-art.html`): HTML + CSS + vanilla JS, no build, no dependencies.

## Run
Open `pixel-art.html` in a browser. No tests or linter.

## Structure
- `<style>`: pink theme tokens on `:root`.
- `<script>`: one IIFE; global `state` object, undo/redo via layer/project snapshots (`pushUndo`), `render()` redraws the visible canvas from layer canvases.
- Stardew mode (`state.sdv`, `initStardewControls()`): portrait 64×64 / sprite 16×32 templates, reference PNG viewer, ghost overlay, 1x export, character studio modal (`#charStudioModal`, controls built from `STUDIO_SCHEMA`): `sdvGenPortrait(p, emotion)` → 64×64, `sdvGenSprite(p, dir, frame)` → 16×32; both paint a region map via `sdvPaint` (region id = z-order).
- Projects are saved to `localStorage` (`pukiart_projects`, `pukiart_project_<name>`).

- PWA / GitHub Pages: `index.html` redirects to `pixel-art.html`; `manifest.webmanifest`, `icons/`, and `sw.js` (network-first, offline cache; add new files to `ASSETS` and bump `CACHE`). The app must still work alone via `file://`.

## Rules
- UI text is Turkish; code identifiers in English.
- Keep it a single self-contained file.
- Every pixel-changing action must push an undo entry.
- Layout (Aseprite-like): top menubar (`.menu` dropdowns) + context bar for brush options; left sidebar = colors/palettes; right sidebar = tools, shading, layers.
- Keyboard shortcuts live in `initKeyboard()`; keep the help modal (`#helpModal`) and the guide (`#guideModal`) in sync when adding one.
