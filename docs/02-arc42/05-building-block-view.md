# 5. Building Block View

This section shows the app as a set of building blocks, from the whole system down to the modules inside the web app. The diagrams are in the C4 pages, and the names match them.

## Level 1: the whole system

The whole system is the [C4 Level 2 container view](../03-c4-model/02-container.md) and its web app. In code, the app is these blocks:

| Block | Responsibility | Source path |
|---|---|---|
| App Shell | Starts React, holds the tabs, toasts, install button and history state, and sets up the page | `src/main.tsx`, `src/App.tsx`, `src/styles.css`, `src/fonts.css` |
| Feature screens | The four sections: Create, Scan, Batch and History | `src/features/` |
| Shared components | The error boundary for each section, and the icon set | `src/components/` |
| Logic library | Plain TypeScript with no React: content, rendering, reading, storage and export | `src/lib/` |
| Static assets and PWA | HTML shell, icons, the build config, the Content Security Policy and the service worker | `index.html`, `public/`, `vite.config.ts`, `scripts/make-icons.mjs` |
| Tests | Unit, component and browser tests | Test files next to the source (names end in `.test.ts` or `.test.tsx`), `src/test/`, `e2e/` |

## Level 2: inside the web app

The components are drawn in [C4 Level 3: Component view](../03-c4-model/03-component.md). Each row below is one C4 component, with the same name.

| Component | Responsibility | Source path |
|---|---|---|
| App Shell | Tabs, toasts, install button, section hash | `src/App.tsx`, `src/main.tsx` |
| Create Screen | Form for the content and style, live preview, self-check result, download, copy, share and print | `src/features/create/CreatePanel.tsx`, `src/features/create/ContentFields.tsx`, `src/features/create/StyleFields.tsx` |
| Scan Screen | Camera, file, drop and paste input, and the list of found codes | `src/features/scan/ScanPanel.tsx` |
| Result card | Shows a found code, its safe actions and its link warnings. Part of the Scan Screen | `src/features/scan/ResultCard.tsx` |
| Batch Screen | Lines of text in, ZIP download out, with progress and a list of bad lines | `src/features/batch/BatchPanel.tsx` |
| History Screen | Lists saved codes, with on and off, remove, clear and open-in-Create | `src/features/history/HistoryPanel.tsx` |
| Error Boundary | Catches a crash in one section and shows a message for that section | `src/components/ErrorBoundary.tsx` |
| Payload Builder | Builds Wi-Fi, vCard, email, phone, SMS, location and event text. Checks input and escapes special characters | `src/lib/payloads.ts` |
| Content Parser | Turns scanned text into a typed result. Only safe schemes become links | `src/lib/parse.ts` |
| Symbology Catalog | Catalog of 111 formats, with categories, sample values and the set the reader supports (`DECODER_FORMATS`) | `src/lib/symbologies.ts` |
| Renderer | Draws SVG, canvas and PNG with bwip-js. Applies colours, size, quiet zone, error correction and the logo. Contrast warnings are in `src/lib/contrast.ts` | `src/lib/render.ts`, `src/lib/contrast.ts` |
| Reader | Loads the WebAssembly reader from the bundled file and turns video or image input into pixels. Runs zxing-wasm, tries rotated and inverted codes, and keeps up to 8 codes | `src/lib/scanner.ts`, `src/lib/decode.ts` |
| Read-back Checker | Checks that the read text matches what was drawn, allowing for check digits and format quirks | `src/lib/readback.ts` |
| History Store | The only module that reads or writes local storage. Keeps 100 entries and removes Wi-Fi passwords | `src/lib/history.ts` |
| Batch Builder | Splits lines, names files, draws each value and builds the ZIP | `src/lib/batch.ts` |
| File Exporter | Download, copy, share and print, and re-encoding of uploaded logos as PNG | `src/lib/files.ts` |

## Important interfaces

These functions are the seams between the blocks. The screens call them, and the logic does not call the screens.

| Function | Used by | Purpose |
|---|---|---|
| `buildPayload` (`src/lib/payloads.ts`) | Create Screen | Content in, encoded text out. Throws `PayloadError` |
| `renderSvg`, `renderCanvas` (`src/lib/render.ts`) | Create Screen, Batch Builder | Draw a code as SVG or on a canvas |
| `decodeImage` (`src/lib/decode.ts`) | Scan Screen, Create Screen | Pixels or a file in, found codes out |
| `verifyReadBack` (`src/lib/readback.ts`) | Create Screen | Compares the typed text with the found codes |
| `parseContent` (`src/lib/parse.ts`) | Scan Screen | Scanned text in, typed result with safe actions out |
| `addHistory`, `loadHistory` (`src/lib/history.ts`) | Create Screen, Scan Screen, History Screen | Read and write the history |
| `parseBatchLines`, `generateBatch`, `buildZip` (`src/lib/batch.ts`) | Batch Screen | Lines in, files and a ZIP out |

**Evidence:** `src/App.tsx`, `src/features/`, `src/lib/`, `src/components/`, `vite.config.ts`, `index.html`
