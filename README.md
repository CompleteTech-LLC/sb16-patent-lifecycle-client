<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="sb16-patent-lifecycle-client by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech LLC** · [All repositories](https://github.com/CompleteTech-LLC) · [Docs](docs/) · [Contributing](https://github.com/CompleteTech-LLC/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/CompleteTech-LLC/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# SB16 Patent Matter Intake

<!-- showcase:badges:start -->
![Language TypeScript](https://img.shields.io/badge/language-TypeScript-1E3A8A)
![Type Web app](https://img.shields.io/badge/type-Web%20app-005ADD)
![License MIT](https://img.shields.io/badge/license-MIT-64748B)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=3aece5cefc13fc220d6dcccc82c8319fde00efac19e1ef5c819df960bff91f55 -->
**Browser-only prototype that parses USPTO PTO/SB/16 cover sheet PDFs into a patent lifecycle tracker.**
<!-- showcase:tagline:end -->

</div>

---

## About

<p align="center"><img src="assets/banner.jpg" alt="An isometric PDF form in a browser window with a padlock, scanned and extracted into data blocks that flow along a lifecycle timeline of milestones." width="100%"></p>


Browser-only prototype (React, TypeScript, Vite) for patent matter intake. It reads a USPTO PTO/SB/16 provisional application cover sheet PDF in the browser with `pdf-lib`, extracts the AcroForm fields, normalizes them to JSON, and records the parse as the first event in a patent matter lifecycle. The PDF is not sent to a server.

It is a prototype, not a filing system, docketing system, USPTO integration, or legal advice.

## Quick Start

```bash
npm ci
npm run dev
```

Open the loopback address printed by Vite. Load the [sample SB/16 cover sheet](pdf/sb0016_2.pdf), review the extracted fields and any parser warnings, then inspect the generated matter timeline. The app can export the current state as JSON. Fillable PDFs work with the parser. Scans and flattened copies require a different workflow.

Run `npm run build` to produce the static bundle and `npm run preview` to check it locally. The [documentation index](docs/index.md) covers the data model, identifiers, and known limitations.

## Notes

### Layout

- `src/` - app code (`main.tsx`, `parser.ts`, `types.ts`, `sampleData.ts`).
- `docs/` - architecture, data model, lifecycle, identifier strategy, SB16 parsing, UI guide, and validation notes; start at `docs/README.md`.
- `pdf/` - a sample SB/16 PDF (`sb0016_2.pdf`).

### Documentation

For the system design, see the [architecture notes](docs/architecture.md).

## License

<!-- showcase:license -->
<!-- showcase:license:sha256=46e0a4b44a85ed6a2659a9e27e42615005921a42d4bf8f6b0a5eff1887625321 -->
<!-- showcase:license:body:start -->
Code and documentation are licensed under the MIT License; see `LICENSE`. CompleteTech LLC names and logos are reserved and are not licensed for reuse except to identify this project.
<!-- showcase:license:body:end -->

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
