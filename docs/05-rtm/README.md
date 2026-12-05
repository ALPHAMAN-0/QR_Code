# Requirements traceability matrix

This matrix links each requirement of QR Studio to its design, its code and its tests. It was traced on 2026-12-06 against commit `5b9a886`. The requirements come from the product requirements document (`.claude/prds/qr-studio.prd.md`) and the README. Some come from the code alone, and their Source column says `Inferred from code`. Requirement IDs are never renumbered or reused. A requirement that no longer holds keeps its row, with the status `Removed`.

**Status legend:** `Implemented` (the code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in the code) · `Unverified` (reading the code cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Make a QR code from text, link, Wi-Fi, contact card, email, phone, SMS, map location and calendar event | `.claude/prds/qr-studio.prd.md`, `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/lib/payloads.ts`, `src/features/create/ContentFields.tsx` | `src/lib/payloads.test.ts` | Implemented |
| FR-02 | Make any of the 111 barcode and 2D formats | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-bwip-js-and-zxing-wasm.md) | `src/lib/symbologies.ts`, `src/lib/render.ts` | `src/lib/render.test.ts`, `src/lib/symbologies.test.ts` | Implemented |
| FR-03 | Check input for each format and show a clear message for invalid input | `.claude/prds/qr-studio.prd.md` (Scope) | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/render.ts`, `src/lib/payloads.ts` | `src/lib/render.test.ts`, `src/lib/payloads.test.ts` | Implemented |
| FR-04 | Style a code: colours, transparent background, size, quiet zone, error correction and a centre logo | `.claude/prds/qr-studio.prd.md`, `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/lib/render.ts`, `src/features/create/StyleFields.tsx`, `src/lib/files.ts` | `src/lib/render.test.ts`, `e2e/create.spec.ts` | Implemented |
| FR-05 | Warn about low contrast, light-on-dark codes and light bars on a transparent background | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/contrast.ts` | `src/lib/contrast.test.ts` | Implemented |
| FR-06 | Read every drawn code back with the built-in reader and report whether it scans as typed | `README.md`, `.claude/prds/qr-studio.prd.md` (Hypothesis) | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-bwip-js-and-zxing-wasm.md) | `src/lib/readback.ts`, `src/lib/decode.ts`, `src/features/create/CreatePanel.tsx` | `src/lib/decode.test.ts`, `src/lib/readback-format.test.ts`, `e2e/create.spec.ts` | Implemented |
| FR-07 | Download PNG or SVG, copy the image, share the file and print | `.claude/prds/qr-studio.prd.md`, `README.md` | [§5](../02-arc42/05-building-block-view.md) | `src/lib/files.ts`, `src/features/create/CreatePanel.tsx` | `src/lib/files.test.ts`, `src/features/create/CreatePanel.test.tsx`, `e2e/create.spec.ts` | Implemented |
| FR-08 | Scan codes from a live camera, front or back | `README.md` | [§6](../02-arc42/06-runtime-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/features/scan/ScanPanel.tsx`, `src/lib/scanner.ts` | `src/features/scan/ScanPanel.test.tsx`, `e2e/camera.spec.ts` | Implemented |
| FR-09 | Scan codes from an image file, drag and drop, or a pasted screenshot | `.claude/prds/qr-studio.prd.md` (Scope), `README.md` | [§6](../02-arc42/06-runtime-view.md) | `src/features/scan/ScanPanel.tsx` | `e2e/scan.spec.ts` | Implemented |
| FR-10 | Find up to 8 codes in one image, including rotated and inverted codes | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `src/lib/decode.ts` | `src/lib/decode.test.ts` (round trip only) | Partial |
| FR-11 | Turn scanned text into a typed result: link, Wi-Fi, contact, email, phone, SMS, location or event | `README.md`, `.claude/prds/qr-studio.prd.md` (Scope) | [§5](../02-arc42/05-building-block-view.md) | `src/lib/parse.ts`, `src/features/scan/ResultCard.tsx` | `src/lib/parse.test.ts`, `src/features/scan/ResultCard.test.tsx` | Implemented |
| FR-12 | Offer safe actions only: open a link, call, email, text, open a map, save a contact or add an event. Warn about deceptive links. | `README.md`, `.claude/prds/qr-studio.prd.md` (Scope) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) | `src/lib/parse.ts`, `src/features/scan/ResultCard.tsx` | `src/lib/review-fixes.test.ts`, `src/features/scan/ResultCard.test.tsx` | Implemented |
| FR-13 | Hide Wi-Fi passwords until the user reveals them, and never save them to history | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-history-only-in-local-storage.md) | `src/features/scan/ResultCard.tsx`, `src/lib/history.ts` | `src/lib/review-fixes.test.ts`, `src/features/scan/ResultCard.test.tsx`, `e2e/scan.spec.ts` | Implemented |
| FR-14 | Turn up to 500 lines into a ZIP of PNG or SVG files, and list lines that fail | `README.md`, `.claude/prds/qr-studio.prd.md` (Scope) | [§6](../02-arc42/06-runtime-view.md) | `src/lib/batch.ts`, `src/features/batch/BatchPanel.tsx` | `src/lib/batch.test.ts`, `src/features/batch/BatchPanel.test.tsx`, `e2e/create.spec.ts` | Implemented |
| FR-15 | Keep the newest 100 codes in this browser only. Let the user switch history off, clear it, or remove one entry. | `README.md`, `.claude/prds/qr-studio.prd.md` (Scope) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-history-only-in-local-storage.md) | `src/lib/history.ts`, `src/features/history/HistoryPanel.tsx`, `src/App.tsx` | `src/lib/history.test.ts`, `src/App.test.tsx` | Implemented |
| FR-16 | Open a code from history again in the Create section | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `src/App.tsx`, `src/features/create/CreatePanel.tsx` | `src/App.test.tsx` | Implemented |
| FR-17 | Install as an app and use it offline after the first visit | `.claude/prds/qr-studio.prd.md` (Scope), `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0003](../04-adr/0003-react-vite-typescript-stack.md) | `vite.config.ts`, `index.html`, `public/`, `src/App.tsx` | `e2e/quality.spec.ts` (offline only) | Partial |
| FR-18 | Publish a public site that updates when `main` changes | `.claude/prds/qr-studio.prd.md` (Scope), `README.md` | [§7](../02-arc42/07-deployment-view.md), [C4 deployment](../03-c4-model/05-deployment.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| FR-19 | Accept only image files for scanning (30 MB or less), and re-encode uploaded logos as PNG (10 MB or less) | `README.md` (Privacy and security), `.claude/prds/qr-studio.prd.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [§6](../02-arc42/06-runtime-view.md) | `src/lib/files.ts`, `src/features/scan/ScanPanel.tsx`, `src/lib/render.ts` | `src/lib/files.test.ts` (logo checks only) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | No user data leaves the device. No analytics and no third-party requests. | `README.md`, `.claude/prds/qr-studio.prd.md` (Success Metrics) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0002](../04-adr/0002-static-client-only-app.md) | `vite.config.ts` (Content Security Policy) | `e2e/quality.spec.ts` | Implemented |
| NFR-02 | Work offline after the first visit | `.claude/prds/qr-studio.prd.md` (Success Metrics), `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) | `vite.config.ts` (`VitePWA`, `workbox`) | `e2e/quality.spec.ts` | Implemented |
| NFR-03 | Meet WCAG 2.2 AA, with no axe violations and keyboard use | `.claude/prds/qr-studio.prd.md` (Success Metrics) | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `src/App.tsx`, `eslint.config.js` | `e2e/quality.spec.ts` | Implemented |
| NFR-04 | Keep test coverage at 80% for lines, functions and statements, and 75% for branches | `README.md` (Tests) | [§7](../02-arc42/07-deployment-view.md) | `vite.config.ts` (coverage thresholds) | None (no automated test). The threshold is a CI check, not a test file. | Implemented |
| NFR-05 | Treat scanned text as untrusted. Never run it as code and never make unsafe links. | `README.md` (Scanned content is untrusted), `.claude/plans/qr-studio.plan.md` (risks) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) | `src/lib/parse.ts`, `vite.config.ts` | `src/lib/parse.test.ts`, `src/lib/review-fixes.test.ts`, `e2e/quality.spec.ts` | Implemented |
| NFR-06 | Reduce supply-chain risk: exact dependency pins, installs without scripts, SHA-pinned Actions and a dependency update cooldown | `README.md`, `.claude/plans/qr-studio.plan.md` (risks) | [§2](../02-arc42/02-architecture-constraints.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `package.json`, `.github/workflows/deploy.yml`, `.github/dependabot.yml` | None (no automated test) | Implemented |
| NFR-07 | Work on phone and desktop layouts. Tabs sit at the bottom on phones. | `.claude/prds/qr-studio.prd.md` (Success Metrics), `README.md` | [§10](../02-arc42/10-quality-requirements.md) | `src/App.tsx`, `src/styles.css`, `playwright.config.ts` | `e2e/quality.spec.ts` (Chromium only, desktop and phone viewport) | Partial |
| NFR-08 | Work in Chrome, Safari, Firefox and Edge, on Android and iOS | `.claude/prds/qr-studio.prd.md` (Success Metrics) | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-02) | Not applicable to code. Depends on browser APIs. | None (no automated test). The PRD calls for a manual check. | Unverified |
| NFR-09 | Load the barcode reader only when the Scan screen or the self-check first needs it | `README.md` (Making a code), [§4](../02-arc42/04-solution-strategy.md) | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md) (QS-10) | `src/features/scan/ScanPanel.tsx`, `src/features/create/CreatePanel.tsx` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 28 (19 FR, 9 NFR) |
| With at least one automated test file in Verification | 23 (18 of 19 FR, 5 of 9 NFR) |
| Without an automated test | 5 (FR-18, NFR-04, NFR-06, NFR-08, NFR-09) |
| Implemented / Partial / Not implemented / Unverified / Removed | 24 / 3 / 0 / 1 / 0 |

Partial: FR-10, FR-17, NFR-07. Unverified: NFR-08.

## Gaps

### Requirements without automated tests

- FR-18: deployment is checked only by the CI pipeline. No test checks the published site.
- NFR-04: the coverage gate is a CI check in `vite.config.ts`. It is not a test file.
- NFR-06: supply-chain settings are configuration. No test checks them.
- NFR-08: cross-browser support. The end-to-end suite runs in Chromium only, and the PRD calls for a manual check.
- NFR-09: the lazy loading of the reader is not checked by a test. The arc42 quality scenario QS-10 says so too.

### Partial requirements

- FR-10: the 8-code limit and the rotated and inverted reads are in `src/lib/decode.ts`. The tests in `src/lib/decode.test.ts` are round trips, and no named test covers these cases.
- FR-17: offline use is tested in `e2e/quality.spec.ts`. The install prompt is not.
- NFR-07: the end-to-end suite checks a desktop and a phone viewport in Chromium only.

### Automated test gaps within a requirement

- FR-19: the 30 MB limit for scan images is in `src/features/scan/ScanPanel.tsx` and has no unit test. The logo checks in `src/lib/files.test.ts` cover the 10 MB logo limit and the PNG re-encoding.

### Documented features missing from the code

None found. Every feature in `README.md` has matching code.
