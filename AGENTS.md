# AGENTS.md

## Cursor Cloud specific instructions

This is a single-package JavaScript library (GeoTIFFTileSource plugin for OpenSeadragon). No monorepo, no backend services, no database.

### Key commands

See `package.json` scripts:
- `npm run dev` — Vite dev server (serves demo at `http://localhost:5173/demo/demo.html`)
- `npm run build` — Build library to `dist/` (ESM + UMD)
- `npm test` — Run Vitest (requires `dist/` to exist first; run `npm run build` before `npm test`)
- `npx prettier --check .` — Format check (no dedicated lint script)

### Non-obvious caveats

- **Tests import from built output**: `test/import.test.js` imports from `../dist/geotiff-tilesource.mjs`. You must run `npm run build` before `npm test` or tests will fail with a missing module error.
- **`canvas` native dependency**: The `canvas` npm package (devDependency for jsdom tests) requires system libraries: `libcairo2-dev libjpeg-dev libpango1.0-dev libgif-dev librsvg2-dev`. These are pre-installed in the VM snapshot.
- **Worker not defined warning**: Vitest will show an "Unhandled Rejection: ReferenceError: Worker is not defined" error in jsdom environment. This is expected — the actual test assertions still pass. The Worker API is not available in jsdom.
- **Prettier HTML parse errors**: `demo/demo.html` and `demo/fileinfo.html` have mismatched `<h2>`/`</h4>` tags that cause Prettier parse errors. These are pre-existing in the repo and should not be "fixed" without upstream intent.
