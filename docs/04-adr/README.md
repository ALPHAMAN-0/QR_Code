# Architecture Decision Records

This folder records the significant technical decisions of QR Studio in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-static-client-only-app.md) | Ship a static, client-only web app with no backend | accepted | 2026-11-16 |
| [0003](0003-react-vite-typescript-stack.md) | Use React, Vite and TypeScript for the UI and build | accepted | 2026-11-16 |
| [0004](0004-bwip-js-and-zxing-wasm.md) | Draw codes with bwip-js and read them with zxing-wasm | accepted | 2026-11-16 |
| [0005](0005-history-only-in-local-storage.md) | Keep history only in the browser's local storage, with Wi-Fi passwords removed | accepted | 2026-11-16 |
| [0006](0006-bundle-reader-and-fonts-with-strict-csp.md) | Bundle the reader, fonts and icons with the app, and enforce a strict Content Security Policy | accepted | 2026-11-16 |
| [0007](0007-test-with-real-codes-and-a-browser-suite.md) | Test the logic with real codes, and run browser tests on the production build | accepted | 2026-11-16 |

The dates are the earliest git evidence for each decision. The first commit in this repository is dated 2026-11-16. ADR-0001 was first written on 2026-12-05. The records were backfilled from the code. Their reasoning is marked `(inferred)` where the repository does not state it.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and put it in the same commit (or pull request) as the code change.
3. Set `status: accepted` once the change is in `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the content of the old ADR.
