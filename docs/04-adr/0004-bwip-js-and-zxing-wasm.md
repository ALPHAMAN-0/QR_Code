---
status: accepted
date: 2026-11-16
decision-makers: project maintainers
---

# Draw codes with bwip-js and read them with zxing-wasm

## Context and Problem Statement

The product requirements call for 111 barcode formats that can be made and, where possible, read back. The app must read codes from the camera, from image files and from pasted screenshots, and it must work offline. Which libraries should draw codes and which should read them?

## Decision Drivers

* Coverage of 111 formats.
* Reading in the browser, with no network call.
* A reader that runs offline.

## Considered Options

* bwip-js for drawing and zxing-wasm for reading
* One library for both drawing and reading
* A reader loaded from a CDN

## Decision Outcome

Chosen option: "bwip-js for drawing and zxing-wasm for reading", because bwip-js has a catalog of all 111 formats, and zxing-wasm (ZXing-C++ compiled to WebAssembly) reads them in the browser. `package.json` pins bwip-js 4.11.4 and zxing-wasm 3.1.6. `src/lib/symbologies.ts` builds the format catalog from the `symbolList` export of bwip-js. `src/lib/decode.ts` and `src/lib/scanner.ts` use the zxing-wasm reader. The `.wasm` file is bundled with the app.

### Consequences

* Good, because drawing covers all 111 formats, and the reader covers 54 of them (`DECODER_FORMATS` in `src/lib/symbologies.ts`).
* Good, because the self-check in Create uses the same reader as the Scan screen.
* Good, because the reader runs offline.
* Bad, because the reader adds about 1 MB of WebAssembly. The app loads it only when the Scan screen or the self-check first needs it.
* Bad, because the 57 formats outside `DECODER_FORMATS` cannot be read back.

### Confirmation

`package.json` pins both versions. `src/lib/scanner.ts` points `locateFile` at the bundled `.wasm` file, so the reader never loads from a CDN. `src/lib/symbologies.test.ts` and `src/lib/decode.test.ts` cover the catalog and the reader.

## Pros and Cons of the Options

### One library for both drawing and reading

* Good, because there is one dependency and one format list.
* Bad, because the repository does not show a library that does both jobs well for all 111 formats (inferred).

### A reader loaded from a CDN

* Good, because no WebAssembly file is bundled, and the build is smaller.
* Bad, because it breaks offline use and sends requests to a third party. The project plan lists the CDN default as a known risk. The code sets `locateFile` to the bundled file instead.

## More Information

The earliest git evidence is the first commit in the repository, which adds `package.json` on 2026-11-16. The original decision date is unknown.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `src/lib/symbologies.ts`, `src/lib/decode.ts`, `src/lib/scanner.ts`, `src/lib/symbologies.test.ts`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
