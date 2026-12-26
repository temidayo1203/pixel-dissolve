# Pixel Dissolve Studio

A single-file, dependency-free generator for pixelated web effects — edge dissolves, scroll/load reveals, minesweeper-style hover fields, and dot-swirl fields — with live controls and export to PNG or self-contained HTML.

## Use it

Open `index.html` directly, or serve the folder:

```
python3 serve.py   # http://localhost:8791
```

## Modes

| Mode | Effect |
|------|--------|
| Edge | Pixelated edges dissolving into the page background |
| Reveal | Pixel fill-in on load or scroll-into-view (directions, easings, loops) |
| Hover | Cursor reveals/erases pixels, minesweeper numbers optional |
| Swirl | Dot vortex — ring or grid layout, noise density or image halftone, animated spin |

## Export

- **PNG** — current frame at full resolution
- **Copy embed code / Download HTML** — a standalone page with the same `PixelDissolve` engine and your settings baked in. The image is embedded as a data-URL or referenced as `your-image.jpg`.

The engine lives in `<script id="pd-engine">` inside `index.html` and is extracted verbatim at export time.
