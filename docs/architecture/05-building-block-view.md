# 5. Building Block View

## Level 1: the whole system

```mermaid
flowchart TB
    shell["App shell<br/>src/main.tsx and src/App.tsx"]
    features["Feature screens<br/>src/features"]
    components["Shared components<br/>src/components"]
    lib["Logic library<br/>src/lib"]
    assets["Static assets and PWA<br/>index.html, public, vite.config.ts"]
    tests["Tests<br/>src test files, src/test, e2e"]

    shell --> features
    shell --> components
    features --> lib
    features --> components
    assets -.-> shell
    tests -.-> features
    tests -.-> lib
```

| Block | Responsibility | Source path |
|---|---|---|
| App shell | Starts React, holds the tabs, toasts, install button and history state, and sets up the page | `src/main.tsx`, `src/App.tsx`, `src/styles.css`, `src/fonts.css` |
| Feature screens | The four sections: Create, Scan, Batch and History | `src/features/` |
| Shared components | Error boundary for each section, and the icon set | `src/components/` |
| Logic library | Plain TypeScript with no React: content, rendering, reading, storage and export | `src/lib/` |
| Static assets and PWA | HTML shell, icons, the build config, the Content Security Policy and the service worker | `index.html`, `public/`, `vite.config.ts`, `scripts/make-icons.mjs` |
| Tests | Unit, component and browser tests | Test files next to the source (names end in .test.ts or .test.tsx), `src/test/`, `e2e/` |

## Level 2: feature screens

```mermaid
flowchart LR
    app["App.tsx"]
    create["Create<br/>CreatePanel, ContentFields, StyleFields"]
    scan["Scan<br/>ScanPanel, ResultCard"]
    batch["Batch<br/>BatchPanel"]
    hist["History<br/>HistoryPanel"]

    app --> create
    app --> scan
    app --> batch
    app --> hist
```

| Block | Responsibility | Source path |
|---|---|---|
| Create | Form for the content and style, live preview, self-check result, download, copy, share and print | `src/features/create/CreatePanel.tsx` |
| Create fields | Content form for each type, and style controls for colour, size, quiet zone, error correction and logo | `src/features/create/ContentFields.tsx`, `src/features/create/StyleFields.tsx` |
| Scan | Camera, file, drop and paste input, and the list of found codes | `src/features/scan/ScanPanel.tsx` |
| Result card | Shows a found code, its safe actions and its link warnings | `src/features/scan/ResultCard.tsx` |
| Batch | Lines of text in, ZIP download out, with progress and a list of bad lines | `src/features/batch/BatchPanel.tsx` |
| History | Lists saved codes, with on and off, remove, clear and open-in-Create | `src/features/history/HistoryPanel.tsx` |

## Level 2: logic library

```mermaid
flowchart TB
    subgraph content["Content"]
        payloads["payloads.ts<br/>build QR content"]
        parse["parse.ts<br/>understand scanned text"]
    end
    subgraph render["Drawing"]
        symb["symbologies.ts<br/>111-format catalog"]
        draw["render.ts<br/>SVG, canvas and PNG"]
        contrast["contrast.ts<br/>colour warnings"]
    end
    subgraph read["Reading"]
        scanner["scanner.ts<br/>loads the reader"]
        decode["decode.ts<br/>runs zxing-wasm"]
        readback["readback.ts<br/>compares read-back"]
    end
    subgraph store["Storage and export"]
        history["history.ts<br/>local storage"]
        batch["batch.ts<br/>many codes, ZIP"]
        files["files.ts<br/>download, copy, share, print"]
    end

    payloads --> draw
    symb --> draw
    scanner --> decode
    decode --> readback
    draw --> batch
    batch --> files
```

| Block | Responsibility | Source path |
|---|---|---|
| Payloads | Builds Wi-Fi, vCard, email, phone, SMS, location and event text. Checks input and escapes special characters. | `src/lib/payloads.ts` |
| Parse | Turns scanned text into a typed result. Only safe schemes become links. | `src/lib/parse.ts` |
| Symbologies | Catalog of 111 formats, with categories, sample values and the set the reader supports (`DECODER_FORMATS`) | `src/lib/symbologies.ts` |
| Render | Draws SVG, canvas and PNG with bwip-js. Applies colours, size, quiet zone, error correction and the logo. | `src/lib/render.ts` |
| Contrast | Contrast ratio and warnings for low contrast, light-on-dark and transparent backgrounds | `src/lib/contrast.ts` |
| Scanner | Loads the WebAssembly reader from the bundled file and turns video or image input into pixels | `src/lib/scanner.ts` |
| Decode | Runs zxing-wasm on pixels. Tries rotated and inverted codes. Keeps up to 8 codes. | `src/lib/decode.ts` |
| Read-back | Checks that the read text matches what was drawn, allowing for check digits and format quirks | `src/lib/readback.ts` |
| History | The only module that reads or writes local storage. Keeps 100 entries and removes Wi-Fi passwords. | `src/lib/history.ts` |
| Batch | Splits lines, names files, draws each value and builds the ZIP | `src/lib/batch.ts` |
| Files | Download, copy, share and print, and re-encoding of uploaded logos as PNG | `src/lib/files.ts` |

## Level 2: shared components

| Block | Responsibility | Source path |
|---|---|---|
| Error boundary | Catches a crash in one section and shows a message for that section | `src/components/ErrorBoundary.tsx` |
| Icon | Renders the SVG icon set by name | `src/components/Icon.tsx` |
