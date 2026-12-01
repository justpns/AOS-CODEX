# Universal UI Sprite Kit

- `assets/AOS-Universal-UI-Sprite-Sheet.svg` — production vector atlas and `<symbol>` library.
- `assets/AOS-Universal-UI-Sprite-Sheet.png` — 1600 × 1120 visual index.
- `aos-ui-adapter.css` — AOS, forest and arcane presets plus project-overridable CSS variables.
- `AOS-Codex-UI-Token-and-Sprite-Plan-v2.html` — visual and implementation handoff.

Copy the SVG and CSS into a project, serve the SVG from the same origin, and reference symbols with `<svg><use href="/assets/AOS-Universal-UI-Sprite-Sheet.svg#icon-home" /></svg>`. Set `data-ui-theme` and override the `--ui-*` variables to fit the project brand. Keep labels and interactive control behavior in HTML/CSS; the sprite file supplies decoration and icon artwork.
