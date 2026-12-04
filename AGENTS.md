# AGENTS.md

## 1. Scope & Architecture

`ImageSplitterForPrinting` is a 100% offline, single-file browser application for preparing large-format stencils and garment/transfer prints across multiple printable pages.

- **Entry Point:** [index.html](index.html) — self-contained HTML, CSS, Canvas 2D preview/image pipeline, and native PDF 1.4 generator (zero external dependencies or build tools).
- **PWA Shell:** [manifest.webmanifest](manifest.webmanifest), [sw.js](sw.js), and [icons/](icons/) for subpath-safe offline installation on GitHub Pages (`https://zadrian9.github.io/ImageSplitterForPrinting/`).
- **CI / Deployment:** [.github/workflows/deploy.yml](.github/workflows/deploy.yml) verifies inline `<script>` syntax and DOM IDs before deploying to GitHub Pages.

## 2. Current Status & Priorities

- **Implemented:**
  - Local image loading (`PNG`, `JPG`, `WebP`, `SVG`) + sample stencil generator.
  - Stencil prep & ink-saver filters (rotate 90°, trim whitespace, horizontal mirror, grayscale, B&W threshold, Sobel edge outline).
  - Physical sizing (`in` / `cm`, aspect lock) and paper presets (`Letter`, `Legal`, `Tabloid`, `A4`, `A3`, margins, tape overlap).
  - Option-A clamped interactive split lines (drag, arrow-key/touch nudge, auto-even splits, blank-page auto-skip, per-tile checkboxes).
  - 10 garment overlays (`T-Shirt`, `Long Sleeve Tee`, `Hoodie (Front)`, `Hoodie (Back)`, `Crewneck Sweatshirt`, `Tank Top`, `Youth T-Shirt`, `Tote Bag`, `Apron`, `Throw Pillow`) with multi-size selector (`#selectGarmentSize`), interactive drag-to-position design placement with center snapping/guides, and `10%`–`800%` zoom.
  - Offline PDF 1.4 export (300 DPI print / 150 DPI email compression, optional cover key, calibration bar, alignment crosshairs, tape overlap hatch) + `localStorage` preferences.
- **Priorities:** Live-browser interactive QA for garment placement/zoom flows and keeping PWA offline caching clean across updates.

## 3. Key Invariants & Gotchas

- **Zero External Dependencies / 100% Offline:** Never load external CDNs, fonts, or scripts in `index.html`.
- **Internal Units in Inches:** All layout, split clamping, and PDF point (`* 72`) calculations store values in inches internally; convert only at UI boundaries (`toDisplayUnit` / `fromDisplayUnit`).
- **Preview-Only Garment Placement:** `state.designOffsetXIn` and `state.designOffsetYIn` only move the design relative to the garment overlay in `drawPreview()`. Never apply them to `exportToPdf()`.
- **Subpath-Safe PWA & Cache Versioning:** Keep relative `./` paths in `manifest.webmanifest` and `sw.js`, and bump `CACHE_NAME` in `sw.js` whenever editing cached shell assets (`index.html`, `manifest.webmanifest`, `icons/*`).
- **Dual-Licensing:** Licensed under GNU AGPLv3 ([LICENSE](LICENSE)) plus a Commercial License option (`@zadrian9` for proprietary/closed-source use).

## 4. Dev & Verification Commands

- **Run Locally:** Open `index.html` directly in any modern browser, or serve statically (e.g., `python -m http.server 8080` or `npx.cmd serve .`).
- **Verify Syntax & DOM IDs (Windows PowerShell):**
  ```powershell
  node -e "const fs=require('fs'),vm=require('vm');const html=fs.readFileSync('index.html','utf8');const scripts=[...html.matchAll(/<script>([\s\S]*?)<\/script>/g)];scripts.forEach(m=>new vm.Script(m[1]));const ids=[...html.matchAll(/document\.getElementById\(\x22([^\x22]+)\x22\)/g)].map(m=>m[1]);const missing=ids.filter(id=>!html.includes('id=\x22'+id+'\x22'));if(missing.length)throw new Error('Missing: '+missing);console.log('OK',scripts.length,ids.length);"
  ```
- **Windows PowerShell Notes:** Use `;` instead of `&&` in Windows PowerShell 5.1, and write any `LICENSE` updates as UTF-8 without BOM.
