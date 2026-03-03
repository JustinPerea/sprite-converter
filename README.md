# Sprite Converter

Convert AI-generated sprite art into pixel-grid string code for Canvas2D game engines.

**[Live Demo](https://justinperea.github.io/sprite-converter/)**

## What it does

1. **Load** an AI-generated sprite sheet (drag & drop or file picker)
2. **Select** a character region by clicking and dragging
3. **Remove background** — auto-detects background color, strips it before downscaling (the key to clean results)
4. **Downscale** to a configurable pixel grid (auto aspect ratio, presets, or custom resolution)
5. **Map colors** to a game palette using perceptual color distance
6. **Export** string-grid code ready to drop into a pixel art engine

## Features

- Background removal **before** downscaling — no color bleeding from green screens
- Auto background detection (samples corners/edges)
- Manual background color picking from the image
- Tolerance and opacity sliders for fine control
- Auto-detect sprites in a sheet
- Configurable output resolution: Auto (preserves aspect ratio), 16x24, 32x48, or custom
- Grouped color mapping UI with per-entry palette reassignment
- Multi-scale preview: raw, mapped, grid overlay, silhouette, and on-terrain backgrounds
- One-click code copy

## Output format

```js
const CHAR_PAL = {
  'A': 'skinBase',
  'B': 'labCoatHi',
  'C': 'outlineDark',
  // ...
};

const CHAR_DOWN = [
  '......CCCC......',
  '....CCAAAAC.....',
  '...CAAAAAAAAC...',
  // ... one string per pixel row
];
```

Each character maps to a palette color. `.` = transparent. The grid compiles to an offscreen canvas at runtime.

## Customizing the palette

The built-in palette targets a TRAPPIST-1e colony sim aesthetic (earthy tones, alien purples, bio-glow greens). To use your own palette, edit the `P` object near the top of the `<script>` block in `index.html`.

## Tech

Single self-contained HTML file. No build step, no dependencies, no framework. Open it locally or host anywhere that serves static files.

## License

MIT
