<p align="center"><img src="assets/banner.jpg" alt="An isometric PDF form in a browser window with a padlock, scanned and extracted into data blocks that flow along a lifecycle timeline of milestones." width="100%"></p>

# SB16 Patent Matter Intake

Browser-only prototype (React, TypeScript, Vite) for patent matter intake. It reads a USPTO PTO/SB/16 provisional application cover sheet PDF in the browser with `pdf-lib`, extracts the AcroForm fields, normalizes them to JSON, and records the parse as the first event in a patent matter lifecycle. The PDF is not sent to a server.

It is a prototype, not a filing system, docketing system, USPTO integration, or legal advice.

## Quick Start

```bash
npm ci
npm run dev
```

Open the loopback address printed by Vite. Load the [sample SB/16 cover sheet](pdf/sb0016_2.pdf), review the extracted fields and any parser warnings, then inspect the generated matter timeline. The app can export the current state as JSON. Fillable PDFs work with the parser. Scans and flattened copies require a different workflow.

Run `npm run build` to produce the static bundle and `npm run preview` to check it locally. The [documentation index](docs/index.md) covers the data model, identifiers, and known limitations.

## Layout

- `src/` - app code (`main.tsx`, `parser.ts`, `types.ts`, `sampleData.ts`).
- `docs/` - architecture, data model, lifecycle, identifier strategy, SB16 parsing, UI guide, and validation notes; start at `docs/README.md`.
- `pdf/` - a sample SB/16 PDF (`sb0016_2.pdf`).
