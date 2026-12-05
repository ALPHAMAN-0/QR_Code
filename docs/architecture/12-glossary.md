# 12. Glossary

| Term | Meaning in this repo |
|---|---|
| ADR | Architecture decision record. A short, dated file in `docs/adr/` that records one decision. |
| arc42 | A template for architecture documentation with twelve sections. This folder follows it. |
| bwip-js | The JavaScript barcode writer that draws every format. Its name stands for Barcode Writer in Pure PostScript. |
| Build (Vite) | The production output in the dist folder, made by `npm run build`. |
| Check digit | A digit added to some codes, such as EAN-13, to catch read errors. The read-back allows for it. |
| Code 128, Code 39, Code 93 | Common one-dimensional barcode formats. |
| Content Security Policy (CSP) | A browser rule set that limits where a page can load from. The app's policy is in `vite.config.ts`. |
| Decode | Reading a code from an image into text. Done by zxing-wasm. |
| EAN-13, UPC-A | Retail barcode formats. The render test in `src/lib/render.test.ts` checks the EAN-13 length rule. |
| Error correction (ECC) | Extra data in a QR code that lets it be read when damaged. Levels are L, M, Q and H. |
| Format (symbology) | A kind of code, such as QR Code or Data Matrix. The catalog is in `src/lib/symbologies.ts`. |
| History | The list of recent created and scanned codes, kept in local storage. Up to 100 entries. |
| localStorage | The browser's key-value storage for one site. The only storage the app uses. |
| Quiet zone | The blank margin around a code. Scanners need it to find the code. |
| Read-back (self-check) | Drawing a code, reading it with the same reader, and comparing the text. Implemented in `src/lib/readback.ts`. |
| Service worker | A background script that caches the app files so the app works offline. |
| PWA | Progressive web app: a website that can be installed and used offline. |
| QR Code, Micro QR, rMQR | Two-dimensional codes. Micro QR is a smaller QR variant. rMQR is a rectangular QR variant. |
| Read-back verdict | The result of the self-check: scans correctly, reads back as something else, or cannot be read. |
| Symbology | The same as format. |
| WebAssembly (WASM) | Compiled code that runs in the browser. The reader is shipped as a `.wasm` file. |
| WCAG 2.2 AA | The web accessibility standard that the app's end-to-end tests check with axe. |
| zxing-wasm | The barcode reader library. It is ZXing-C++ compiled to WebAssembly. |
| ZIP batch | The result of the Batch screen: one PNG or SVG file per line, in a ZIP. |
