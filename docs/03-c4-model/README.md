# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows a software architecture as a set of maps at different zoom levels. Each level answers a different question. These pages are the single source of the diagrams. The [arc42 pages](../02-arc42/README.md) link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | QR Studio as one box, its users and the external systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The parts that run or store data (web app, browser storage, offline cache) | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the web app: screens and logic modules | Developers |
| 4 | [04-code.md](04-code.md) | The core data types and how they relate | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run: the CI runner, GitHub Pages and the user's browser | Developers, maintainers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol or technology in brackets.
3. Every diagram has a heading with its level and scope.
4. Each diagram has about 20 elements or fewer. Larger areas are split.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM. The names list is below.
6. Only what exists is drawn. Every element and arrow is backed by code or configuration. Platform behaviour that the code relies on, such as the browser loading the page, is marked `(inferred)` in its label.

## Names used on every page

| Name | Kind | What it is |
|------|------|------------|
| End user | Person | Someone who makes, scans, saves or prints codes in a browser |
| Maintainer | Person | The person who changes the code and pushes it to `main` |
| QR Studio | Software system | The whole app |
| Web App | Container | The React single-page app, built with Vite and served as static files |
| Offline Cache | Data store (container) | The service worker cache with the app files, the reader's WebAssembly and the fonts |
| Local Storage | Data store (container) | The browser's `localStorage`, with the history and the history on or off setting |
| GitHub Pages | External system | Hosts the built files at the project path `/QR_Code/` |
| GitHub Actions | External system | Lints, tests, builds and deploys the site |
| Device Browser APIs | External system | Camera, clipboard, file share, download and vibration in the browser |
| Other scanners | External system | Phone camera apps and other scanners that read the codes the app draws |
| App Shell | Component | Starts React, holds the tabs, toasts and the install button |
| Create Screen | Component | Content and style form, live preview, self-check, download, copy, share and print |
| Scan Screen | Component | Camera, file, drop and paste input, and the result cards |
| Batch Screen | Component | Lines in, ZIP out, with progress |
| History Screen | Component | Lists saved codes, with remove, clear, on or off and open-in-Create |
| Error Boundary | Component | Catches a crash in one section, so the other sections keep working |
| Payload Builder | Component | Builds the text for each QR content type, with checks and escaping |
| Content Parser | Component | Turns scanned text into a typed result and decides which actions are safe |
| Symbology Catalog | Component | The 111 formats, their sample values and which ones the reader supports |
| Renderer | Component | Draws codes as SVG, canvas or PNG, and warns about low contrast |
| Reader | Component | Loads the WebAssembly reader and finds codes in pixels |
| Read-back Checker | Component | Compares the text that was typed with the text that was read |
| History Store | Component | The only module that touches Local Storage. Keeps 100 entries and removes Wi-Fi passwords |
| Batch Builder | Component | Splits the lines, draws each code and builds the ZIP |
| File Exporter | Component | Download, copy, share and print, and logo re-encoding |
