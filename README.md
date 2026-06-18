# 🌊 Flow Field Forge

> **Seed a number. Get art. Every time.**
> A browser-native generative art studio powered by seeded Perlin noise — zero dependencies, zero build step, infinitely reproducible.

![Flow Field Forge](https://img.shields.io/badge/version-1.0.0-amber?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-teal?style=flat-square)
![Built with](https://img.shields.io/badge/built%20with-vanilla%20JS-blue?style=flat-square)
![Zero deps](https://img.shields.io/badge/dependencies-zero-green?style=flat-square)

---

## What is this?

Flow Field Forge is a single-file, dependency-free generative art tool that turns a seed number into a unique flow-field specimen. It uses a custom seeded Perlin noise implementation and a mulberry32 PRNG so that **the same seed always produces the exact same artwork** — across browsers, devices, and time.

Every output is print-ready: export as a high-resolution PNG (1800×1800px) or a clean SVG with individual stroke paths — compatible with pen plotters (AxiDraw, Cricut) out of the box.

---

## Live Demo

Open `src/index.html` directly in any modern browser. No server required.

---

## Features

### 🎨 Six Curated Palettes
| Palette | Feel |
|---|---|
| Indigo Dusk | Deep navy + periwinkle, cream paper |
| Riso Sunset | Risograph-style warm reds and orange |
| Botanical | Forest greens and warm moss |
| Monochrome Ink | Pure black ink on white — plotter-ready |
| Neon Circuit | Dark background, electric cyan/magenta |
| Copper Patina | Dark studio, oxidised copper tones |

### 🎲 Seeded Reproducibility
Every piece is fully deterministic. The seed number — combined with your slider settings — is the complete recipe for a piece. Share `seed=4721, density=1400, length=220` with anyone and they forge the identical artwork.

### 🎛️ Six Live Controls
| Control | Range | Effect |
|---|---|---|
| **Density** | 300 – 4000 | Number of particle trails seeded across the field |
| **Trail length** | 40 – 500 | How far each particle travels before stopping |
| **Field scale** | 0.5 – 6.0 | Zoom level of the underlying noise field — low = sweeping curves, high = tight turbulence |
| **Turbulence** | 0.2 – 3.0 | Multiplier on the noise angle — calm streams to chaotic static |
| **Stroke weight** | 0.3 – 4.0 | Line thickness in canvas units |
| **Ink opacity** | 0.05 – 1.0 | Transparency of each stroke — low values build up layered depth |

### 📤 Dual Export
- **PNG** — 1800×1800px (2× canvas resolution), full quality, ready to print A3 at 150dpi or A4 at 300dpi.
- **SVG** — every stroke is an individual `<path>` element. Drop straight into Inkscape, Illustrator, or a pen plotter pipeline. No rasterisation.

### 🏷️ Specimen Label
Every canvas shows a live label: `seed · palette · density · length · scale · turbulence`. It's the metadata signature of the piece — copy it into the file name or commit message to make every piece traceable.

---

## Getting Started

### Run locally
```bash
git clone https://github.com/mr1000lights/flow-field-forge.git
cd flow-field-forge
open src/index.html        # macOS
# or: xdg-open src/index.html   (Linux)
# or: start src/index.html       (Windows)
```

No `npm install`. No build. No server. Just open.

### Serve with a local server (optional)
```bash
npx serve src
# or
python3 -m http.server 8080 --directory src
```

---

## Usage Guide

### Forging a piece
1. Type a seed (or hit 🎲 for a random one)
2. Pick a palette by clicking a swatch
3. Adjust sliders — the field re-renders on change
4. Hit **⚒ Forge it** to force a full re-render
5. Export PNG or SVG

### Recommended starting points

| Mood | Seed | Density | Length | Scale | Turbulence |
|---|---|---|---|---|---|
| Calm ocean | any | 800 | 400 | 1.5 | 0.5 |
| Tight weave | any | 3000 | 80 | 5.0 | 1.2 |
| Storm system | any | 1400 | 300 | 2.5 | 2.8 |
| Sparse lines | any | 400 | 450 | 2.0 | 0.8 |

### Pen plotting
1. Select **Monochrome Ink** palette (white bg, pure black strokes)
2. Set stroke weight to **0.4** (matches a 0.4mm nib)
3. Export SVG
4. Open in Inkscape → File → Plot (or send to AxiDraw via CLI)

---

## Project Structure

```
flow-field-forge/
├── src/
│   └── index.html          # Everything — the complete app, self-contained
├── assets/                 # Drop your exported PNGs / SVGs here
├── .gitignore
└── README.md
```

---

## How It Works

### Perlin Noise
A classic 2D Perlin noise implementation using a permutation table shuffled by the seed's PRNG. At each point `(x, y)` in the canvas the noise value maps to an **angle** — that angle steers the particle's next step. Changing Field Scale zooms the noise lookup coordinates, changing Turbulence stretches the angle range.

### Mulberry32 PRNG
The seed feeds a mulberry32 pseudo-random number generator — a fast, high-quality 32-bit PRNG. This drives both the permutation table shuffle (determining the field shape) and each particle's starting position and colour pick. Same seed = identical PRNG sequence = identical field and particle placement every time.

### Rendering pipeline
```
Seed → PRNG → Permutation table → Noise field
                  └→ Particle start positions
                  └→ Colour assignments
                       ↓
              ctx.lineTo per step (Canvas 2D)
                       ↓
              Optional: SVG path string builder
```

The SVG exporter runs the same path-building logic but writes `<path d="...">` strings instead of Canvas calls — no extra render pass needed.

---

## Roadmap

These are open for contribution or future sessions:

### Short term
- [ ] **Seed gallery** — save favourite seeds locally (localStorage), display a scrollable grid of thumbnails
- [ ] **URL state** — encode seed + all params into the URL hash so pieces are shareable as a link
- [ ] **Animated mode** — step the particle simulation frame by frame, export as GIF or WebM
- [ ] **Colour picker** — allow custom palette creation, save named palettes
- [ ] **Grid export** — render a 3×3 specimen sheet of 9 consecutive seeds as a single PNG

### Medium term
- [ ] **Multi-layer fields** — stack two noise fields at different scales and blend (octave noise)
- [ ] **Curl noise** — divergence-free vector field for smoke/fluid simulations
- [ ] **Attractor modes** — Clifford, De Jong, and Peter De Jong attractor variants
- [ ] **Masked canvas** — load an image, constrain particles to flow only within bright regions
- [ ] **CMYK separation** — split a piece into 4 colour-channel SVGs for Risograph / screen print

### Long term
- [ ] **Batch CLI** — `node forge.js --seed 1000-2000 --output ./gallery` → generates 1000 PNGs headlessly
- [ ] **WASM noise** — port the Perlin core to AssemblyScript for 10× speed on dense fields
- [ ] **AI seed finder** — Claude integration: describe a mood ("stormy, sparse, warm"), Claude suggests seeds
- [ ] **NFT-ready metadata** — auto-generate ERC-721 JSON with trait attributes per piece
- [ ] **Plotter path optimisation** — reorder SVG strokes to minimise pen travel (TSP heuristic)

---

## Contributing

Pull requests welcome. If you're adding a palette, attractor mode, or export format — open an issue first so we can align on the approach.

```bash
git checkout -b feature/my-enhancement
# make changes
git commit -m "feat: describe your change"
git push origin feature/my-enhancement
```

---

## Built With

| Technology | Purpose |
|---|---|
| Canvas 2D API | Real-time rendering |
| Mulberry32 PRNG | Seeded randomness |
| Classic Perlin Noise | Flow field angles |
| Blob + createObjectURL | Client-side SVG/PNG export |
| Space Grotesk + IBM Plex Mono | Typography |

No frameworks. No bundler. No runtime dependencies.

---

## License

MIT — do whatever you want with the output. Sell prints, plot them, mint them. Credit appreciated but not required.

---

## Part of Play Studio

This project is part of **[Play Studio](https://github.com/mr1000lights)** — a series of end-of-cycle experiments built in single sessions with Claude. Each one ships as a complete, standalone tool.

| Session | Project | Category |
|---|---|---|
| Thu Jun 19 | **Flow Field Forge** ← you are here | Art |
| Fri Jun 20 | Commit Poet | Tech / AI |
| Sat Jun 21 | Chaos Lab | Science |
| Sun Jun 22 | Data Symphony | Data × Art |

---

*Forged with Claude Sonnet 4.6 · Play Studio · Jun 2025*
