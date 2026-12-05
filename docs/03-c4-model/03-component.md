# C4 Level 3: Component view, Web App

Only the Web App container has enough internal structure for a component diagram. The offline cache, local storage and GitHub Pages are small and need none. This diagram shows the screens and the logic modules inside the Web App, for developers.

## Web App: components

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    local[("<b>Local Storage</b><br/>[Container: localStorage]")]
    dev["<b>Device Browser APIs</b><br/>[External System]"]
    subgraph webBoundary ["Web App [Container: React, TypeScript]"]
        app["<b>App Shell</b><br/>[Component: React]<br/>Tabs, toasts, install button, section hash"]
        create["<b>Create Screen</b><br/>[Component: React]<br/>Content and style form, preview, self-check, export"]
        scan["<b>Scan Screen</b><br/>[Component: React]<br/>Camera, file, drop and paste input, result cards"]
        batch["<b>Batch Screen</b><br/>[Component: React]<br/>Lines in, ZIP out, progress"]
        hist["<b>History Screen</b><br/>[Component: React]<br/>Lists, removes and reopens saved codes"]
        payloads["<b>Payload Builder</b><br/>[Component: TypeScript]<br/>Text for each QR content type, with checks and escaping"]
        parse["<b>Content Parser</b><br/>[Component: TypeScript]<br/>Typed result for scanned text, with safe actions only"]
        catalog["<b>Symbology Catalog</b><br/>[Component: TypeScript]<br/>111 formats, samples and reader support"]
        render["<b>Renderer</b><br/>[Component: bwip-js]<br/>Draws SVG, canvas and PNG, and warns about contrast"]
        reader["<b>Reader</b><br/>[Component: zxing-wasm]<br/>Loads the WebAssembly reader and finds codes in pixels"]
        readback["<b>Read-back Checker</b><br/>[Component: TypeScript]<br/>Compares the typed text with the read text"]
        histStore["<b>History Store</b><br/>[Component: TypeScript]<br/>Keeps 100 entries and removes Wi-Fi passwords"]
        batchB["<b>Batch Builder</b><br/>[Component: TypeScript]<br/>Splits lines, draws each code, builds the ZIP"]
        files["<b>File Exporter</b><br/>[Component: TypeScript]<br/>Download, copy, share, print and logo re-encoding"]
    end

    user -->|"Uses the tabs and forms<br/>[DOM events]"| app
    app -->|"Shows"| create
    app -->|"Shows"| scan
    app -->|"Shows"| batch
    app -->|"Shows"| hist
    create -->|"Builds the content with"| payloads
    create -->|"Reads the content format from"| catalog
    create -->|"Draws the preview and the export with"| render
    create -->|"Checks the drawn code with"| reader
    create -->|"Compares the result with"| readback
    create -->|"Saves the created code through"| histStore
    create -->|"Downloads, copies and shares through"| files
    scan -->|"Reads camera frames and images with"| reader
    scan -->|"Turns each found code into a result with"| parse
    scan -->|"Saves the scanned code through"| histStore
    batch -->|"Builds the ZIP with"| batchB
    batchB -->|"Draws each code with"| render
    batchB -->|"Packs the files with"| files
    hist -->|"Reads and removes entries through"| histStore
    histStore -->|"Reads and writes<br/>[localStorage API]"| local
    files -->|"Uses clipboard, share and downloads<br/>[Browser APIs]"| dev
    scan -->|"Uses the camera<br/>[getUserMedia]"| dev
    render -->|"Looks up formats in"| catalog
    readback -->|"Looks up reader support in"| catalog

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class user c4person
    class local c4container
    class dev c4external
    class app,create,scan,batch,hist,payloads,parse,catalog,render,reader,readback,histStore,batchB,files c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Web App: elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| App Shell | Component | React | `src/main.tsx`, `src/App.tsx` | Starts React, holds the tabs, toasts and the install button. Create and Batch stay mounted when the user switches sections |
| Create Screen | Component | React | `src/features/create/` | Content and style form, live preview, self-check result, download, copy, share and print |
| Scan Screen | Component | React | `src/features/scan/ScanPanel.tsx`, `src/features/scan/ResultCard.tsx` | Camera, file, drop and paste input. Shows one result card per code |
| Batch Screen | Component | React | `src/features/batch/BatchPanel.tsx` | Up to 500 lines in, a ZIP out, with progress and a list of bad lines |
| History Screen | Component | React | `src/features/history/HistoryPanel.tsx` | Lists saved codes, with on or off, remove, clear and open-in-Create |
| Error Boundary | Component | React | `src/components/ErrorBoundary.tsx` | Catches a crash in one section and shows a message for that section. `src/App.tsx` wraps all four sections |
| Payload Builder | Component | TypeScript | `src/lib/payloads.ts` | Builds the text for links, text, Wi-Fi, contact cards, email, phone, SMS, map locations and events. Throws `PayloadError` on bad input |
| Content Parser | Component | TypeScript | `src/lib/parse.ts` | Turns scanned text into a typed result. Only `http`, `https`, `mailto`, `tel` and `sms` become links. Reports link warnings |
| Symbology Catalog | Component | TypeScript, bwip-js `symbolList` | `src/lib/symbologies.ts` | The 111 formats, with categories, sample values, default options and `DECODER_FORMATS` (54 formats the reader can read) |
| Renderer | Component | bwip-js | `src/lib/render.ts`, `src/lib/contrast.ts` | Draws SVG, canvas and PNG with colours, size, quiet zone, error correction and a logo. `contrast.ts` gives the colour warnings |
| Reader | Component | zxing-wasm | `src/lib/scanner.ts`, `src/lib/decode.ts` | Loads the bundled `.wasm` file on first use, turns video or image input into pixels, and reads up to 8 codes with rotation and inversion |
| Read-back Checker | Component | TypeScript | `src/lib/readback.ts` | Compares the typed text with the read text, allowing for check digits and format quirks |
| History Store | Component | TypeScript | `src/lib/history.ts` | The only module that reads or writes `localStorage`. Keeps 100 entries and removes Wi-Fi passwords before saving |
| Batch Builder | Component | TypeScript, fflate | `src/lib/batch.ts` | Splits lines, names the files, draws each code (yielding every 20 codes) and builds the ZIP |
| File Exporter | Component | TypeScript | `src/lib/files.ts` | Download, copy, share and print. Re-encodes uploaded logos as PNG |

## Web App: relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| App Shell | Create, Scan, Batch and History screens | Shows the section that the tab or the URL hash selects | React state |
| Create Screen | Payload Builder, Symbology Catalog, Renderer | Builds the text, looks up the format, draws the preview | Function calls |
| Create Screen | Reader, Read-back Checker | Reads the drawn canvas back and compares the text (after 300 ms without changes) | Function calls |
| Create Screen | History Store, File Exporter | Saves the created code, and downloads, copies, shares or prints it | Function calls |
| Scan Screen | Reader, Content Parser, History Store | Finds codes in each camera frame (every 150 ms) or in an image, parses them and saves them | Function calls |
| Batch Screen | Batch Builder | Turns the lines into files and a ZIP | Function calls |
| Batch Builder | Renderer, File Exporter | Draws each code and packs the ZIP for download | Function calls |
| History Screen | History Store | Lists, removes and clears entries | Function calls |
| History Store | Local Storage | Reads and writes the list and the setting | `localStorage` API |
| File Exporter, Scan Screen | Device Browser APIs | Clipboard, Web Share, downloads and the camera | Browser APIs |

## Notes

- The Reader and the Renderer are the two third-party libraries in the app. See [ADR-0004](../04-adr/0004-bwip-js-and-zxing-wasm.md).
- Test files sit next to their modules (`*.test.ts`, `*.test.tsx`). The test harness is `src/test/`. See [ADR-0007](../04-adr/0007-test-with-real-codes-and-a-browser-suite.md).

**Evidence:** `src/App.tsx`, `src/features/`, `src/lib/`, `src/components/ErrorBoundary.tsx`, `vite.config.ts`
