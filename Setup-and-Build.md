# Setup and Build

> **Branch note:** The full extension codebase lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Prerequisites

- **Node.js** & **npm**
- **Google Chrome** (Manifest V3)

## Install, Check & Build

```bash
git checkout main
npm install
npm run typecheck # tsc --noEmit
npm test          # vitest run (configCodec, decoders, detectors, matcher, pipeline)
npm run build     # node scripts/build.mjs -> dist/
```

### Additional Scripts

- `npm run test:watch` — Run Vitest in watch mode

## Load Unpacked in Chrome

1. Run `npm run build` to generate `dist/`.
2. Open `chrome://extensions` in Chrome and enable **Developer mode** (top right).
3. Click **Load unpacked** and select the `dist/` directory.
4. Highlight text on any `http://` or `https://` page (for example a JWT, `72 °F`, `1700000000`, or `PROJ-123`) to open the selection bar, or click the **SelPop** toolbar icon to mute sites and open Options.