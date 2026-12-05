# 9. Architecture Decisions

This section lists every architecture decision record. Each decision is an ADR in [`docs/04-adr/`](../04-adr/README.md), in the format of [`template.md`](../04-adr/template.md). The index in that folder is the full list.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-static-client-only-app.md) | Ship a static, client-only web app with no backend | accepted | 2026-11-16 |
| [0003](../04-adr/0003-react-vite-typescript-stack.md) | Use React, Vite and TypeScript for the UI and build | accepted | 2026-11-16 |
| [0004](../04-adr/0004-bwip-js-and-zxing-wasm.md) | Draw codes with bwip-js and read them with zxing-wasm | accepted | 2026-11-16 |
| [0005](../04-adr/0005-history-only-in-local-storage.md) | Keep history only in the browser's local storage, with Wi-Fi passwords removed | accepted | 2026-11-16 |
| [0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) | Bundle the reader, fonts and icons with the app, and enforce a strict Content Security Policy | accepted | 2026-11-16 |
| [0007](../04-adr/0007-test-with-real-codes-and-a-browser-suite.md) | Test the logic with real codes, and run browser tests on the production build | accepted | 2026-11-16 |

**Evidence:** `docs/04-adr/README.md`, `docs/04-adr/`
