# Architecture Decision Records

ADRs record the significant decisions behind QR Studio. Each file is short and follows the format in [template.md](template.md). Accepted ADRs are not rewritten. A new decision that replaces one gets a new ADR, and the old one is marked superseded.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-static-client-only-app.md) | Ship a static, client-only web app with no backend | accepted | unknown |
| [0003](0003-react-vite-typescript-stack.md) | Use React, Vite and TypeScript for the UI and build | accepted | unknown |
| [0004](0004-bwip-js-and-zxing-wasm.md) | Draw codes with bwip-js and read them with zxing-wasm | accepted | unknown |
| [0005](0005-history-only-in-local-storage.md) | Keep history only in the browser's local storage, with Wi-Fi passwords removed | accepted | unknown |
| [0006](0006-bundle-reader-and-fonts-with-strict-csp.md) | Bundle the reader, fonts and icons with the app, and enforce a strict Content Security Policy | accepted | unknown |

Dates are `unknown` where the repo does not show when a decision was made. The ADRs were reconstructed from the code on 2026-12-05.
