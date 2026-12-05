# 12. Glossary

This section defines the terms used in these docs and in the code.

| Term | Definition |
|---|---|
| ADR | Architecture decision record. A short, dated file in `docs/04-adr/` that records one decision. |
| arc42 | A template for architecture documentation with twelve sections. This folder follows it. |
| bwip-js | The JavaScript barcode writer that draws every format. Its name stands for Barcode Writer in Pure PostScript. |
| C4 model | A way to draw software architecture at four zoom levels (context, container, component, code). See `docs/03-c4-model/`. |
| Check digit | A digit added to some codes, such as EAN-13, to catch read errors. The read-back allows for it. |
| Code 128, Code 39, Code 93 | Common one-dimensional barcode formats. |
| Content Security Policy (CSP) | A browser rule set that limits where a page can load from. The app's policy is in `vite.config.ts`. |
| Decode | Reading a code from an image into text. Done by zxing-wasm. |
| EAN-13, UPC-A | Retail barcode formats. The render test in `src/lib/render.test.ts` checks the EAN-13 length rule. |
| Error correction (ECC) | Extra data in a QR code that lets it be read when damaged. Levels are L, M, Q and H. |
| Format (symbology) | A kind of code, such as QR Code or Data Matrix. The catalog is in `src/lib/symbologies.ts`. |
| History | The list of recent created and scanned codes, kept in local storage. Up to 100 entries. |
| localStorage | The browser's key-value storage for one site. The only storage the app uses. |
| MADR | Markdown Architectural Decision Records, the format of the ADRs in `docs/04-adr/`. |
| PWA | Progressive web app: a website that can be installed and used offline. |
| QR Code, Micro QR, rMQR | Two-dimensional codes. Micro QR is a smaller QR variant. rMQR is a rectangular QR variant. |
| Quiet zone | The blank margin around a code. Scanners need it to find the code. |
| Read-back (self-check) | Drawing a code, reading it with the same reader, and comparing the text. Implemented in `src/lib/readback.ts`. |
| Read-back verdict | The result of the self-check: `match`, `different`, `unreadable` or `unsupported`. |
| RTM | Requirements traceability matrix. The table that links each requirement to its design, code and tests. See `docs/05-rtm/`. |
| Service worker | A background script that caches the app files so the app works offline. |
| Symbology | The same as format. |
| WCAG 2.2 AA | The web accessibility standard that the app's end-to-end tests check with axe. |
| WebAssembly (WASM) | Compiled code that runs in the browser. The reader is shipped as a `.wasm` file. |
| Wi-Fi code | A QR content type that holds a network name, a password and a security type. The password is removed before the code is saved to history. |
| ZIP batch | The result of the Batch screen: one PNG or SVG file per line, in a ZIP. |
| zxing-wasm | The barcode reader library. It is ZXing-C++ compiled to WebAssembly. |
