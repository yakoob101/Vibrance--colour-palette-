# Vibrance

A browser-native color palette studio. Generate, lock, tune, preview, and export color systems without a backend — everything runs client-side and saves to `localStorage`.

**Live app:** https://yakoob101.github.io/Vibrance--colour-palette-/

## Features

### Palette studio

- **Generation** — creates an 8-color palette from a mood or design element. The Colors slider changes how many colors are *shown*; the palette always holds 8.
- **Locks** — locked colors survive regeneration and anchor the harmony, so the new colors relate to them.
- **History** — step back and forward through generated palettes.
- **Fine-tuning** — contrast, hue spread, saturation, lightness, warmth, and variation sliders. Locked colors stay fixed; neutral tuning changes nothing.
- **Presentation views** — Columns, Strips, Grid, Cards, and Random. Grid and Cards tile the available space evenly; scroll over the view tabs to cycle.
- **Per-color tools** — editable hex, native color picker, copy in HEX / RGB / HSL / HSV, save swatch, and a 50–900 shade scale drawer.
- **Reset** — starts over with a fresh palette, cleared filters, neutral tuning, Columns view, and HEX format.

### Library and inputs

- **Library drawer** — save, reopen, remove, copy, and share palettes.
- **Swatches drawer** — keep colors from any palette and drop them back into the current one.
- **Import** — paste JSON or a list of hex colors.
- **Build from scratch** — pick up to 8 seed colors plus a harmony (Analogous, Complementary, Monochromatic, Triadic, Split Complementary, Tetradic).
- **Image extractor** — pull a 5-color palette from an uploaded image.

### Export

- JSON, CSS custom properties, Tailwind config, a PNG palette strip (1600×2000), and a shareable URL that restores the palette.
- **Gradient Studio** — blend the palette colors in order, reorder them physically, choose up to all 8 stops, one of 7 patterns (linear, radial, conic, stripes, checker, dots, mesh), and combinable blur, grain, glow, and vignette effects with per-effect intensity. Export PNG at landscape, square, or portrait size, or copy the CSS.
- Press **Space** outside a text field to generate a new palette.

## Tech stack

- React 19 (function components and hooks)
- Vite 8
- Tailwind CSS 4
- Lucide React icons
- Browser APIs: Canvas, Clipboard, History, File API, `localStorage`

No servers, accounts, or external APIs.

## Getting started

```bash
npm install
npm run dev      # start the dev server (http://localhost:5173)
npm run build    # production build into dist/
npm run preview  # serve the production build locally
```

Requires Node 22+.

## Project structure

```
src/
  components/   UI: PaletteHeader, PaletteToolbar, PaletteStage, ColorSwatch,
                PaletteInsights, GradientStudio, ImageExtractor, ExportModal,
                ImportModal, BuildPaletteModal, drawers, Header, ui
  hooks/        usePaletteHistory, useToast
  lib/          palette generation and tuning, color math, image extraction,
                canvas image export, storage helpers, font pairs
  App.jsx       app state, generation, reset, URL sync
  index.css     theme, animations, range slider styling
public/         static assets
```

## Data and privacy

Everything stays in the browser. Saved palettes and swatches are stored under:

- `vibrance_saved_palettes`
- `vibrance_swatches`

The active palette is also mirrored into the page URL (`?palette=hex-hex-…`) so a link can be shared.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the app with Node 22 and deploys `dist/` to GitHub Pages. `vite.config.js` uses `base: './'` so assets resolve under the project page path.
