# ADR-0004: Draw codes with bwip-js and read them with zxing-wasm

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is unknown.

## Context
The PRD requires 111 barcode formats to be made and, where possible, read back. The app must read codes from the camera, images and screenshots, and it must work offline. `src/lib/symbologies.ts` builds the format catalog from the `symbolList` export of the bwip-js browser build. `src/lib/decode.ts` and `src/lib/scanner.ts` use the zxing-wasm reader module.

## Decision
We use bwip-js 4.11.4 to draw every code, in SVG and canvas form. We use zxing-wasm 3.1.6, which is ZXing-C++ compiled to WebAssembly, to read codes. The reader's `.wasm` file ships with the app.

## Alternatives Considered
### Alternative 1: One library for both drawing and reading
- **Pros**: One dependency and one format list.
- **Cons**: (inferred) The repo does not show a library that does both well for all 111 formats.
- **Why not**: (inferred) The repo does not say.

### Alternative 2: Load the reader from a CDN
- **Pros**: No bundled WebAssembly file, and a smaller build.
- **Cons**: Breaks offline use and sends requests to a third party.
- **Why not**: The plan lists the CDN default as a certain risk. The code sets `locateFile` to the bundled file instead.

## Consequences
### Positive
- Drawing covers all 111 formats. Reading covers 54 of them, and the self-check uses the same reader as the Scan screen.
- The reader runs offline.

### Negative
- The reader adds about 1 MB of WebAssembly. The app loads it only when the Scan screen or the self-check first needs it.
- Formats outside `DECODER_FORMATS` in `src/lib/symbologies.ts` cannot be read back.

### Risks
- Both libraries are third-party code. Exact version pins and `npm ci --ignore-scripts` reduce the supply-chain risk.
