# 8. Crosscutting Concepts

## Authentication and authorisation

Not applicable: the app has no accounts, users or server. Camera, clipboard and share permissions are granted by the browser when the user uses each feature.

## Security and privacy

- **No data leaves the device.** The Content Security Policy in `vite.config.ts` sets `connect-src 'self'` and `default-src 'self'`. The browser blocks any other request. `e2e/quality.spec.ts` checks for third-party requests and CSP violations.
- **Scanned content is untrusted.** `src/lib/parse.ts` says so in its header. Only `http`, `https`, `mailto`, `tel` and `sms` become links (`isSafeLink`). Other text is shown as text. `linkWarnings` flags a hidden destination (user-info in the URL), look-alike or punycode hosts, and plain `http`.
- **Contact and calendar files are rebuilt.** The `.vcf` and `.ics` files are built from checked fields, not from the raw scanned text (`src/features/scan/ResultCard.tsx`, `src/lib/review-fixes.test.ts`).
- **Wi-Fi passwords** are masked in the result card until the user reveals them. `redactSecrets` in `src/lib/history.ts` removes them before saving.
- **Uploaded logos** are re-encoded as plain PNG (`logoFromFile` in `src/lib/files.ts`). `src/lib/render.ts` rejects a logo whose data is not an image.
- **Secrets.** The app holds no secrets, keys or tokens. The repo has no `.env` file (`.gitignore` excludes `.env` and `.env.*`).

## Input validation

- `buildPayload` in `src/lib/payloads.ts` checks each content type and escapes special characters in Wi-Fi, vCard and calendar text.
- `renderSvg` in `src/lib/render.ts` throws a readable error for invalid barcode input, such as the wrong digit count for EAN-13 (`src/lib/render.test.ts`). `friendlyError` converts library errors to readable text.
- Upload checks in `src/features/scan/ScanPanel.tsx`: the file must be an image, and it must be 30 MB or less.
- Batch input is limited to 500 lines (`BATCH_LIMIT` in `src/lib/batch.ts`).

## Error handling

- Each section is wrapped in an `ErrorBoundary` (`src/components/ErrorBoundary.tsx`, used in `src/App.tsx`). A crash in one section does not stop the others.
- Library functions throw `Error` objects with readable messages. `PayloadError` is a typed error for bad content (`src/lib/payloads.ts`).
- Batch lines that fail are collected with their line number. The other lines still download (`generateBatch` in `src/lib/batch.ts`).
- Storage calls are wrapped in try and catch. If storage is full or blocked, history is not saved, and the app keeps working (`src/lib/history.ts`).

## Logging and monitoring

No logging or telemetry. The app sends nothing and writes nothing to the console in production code. Errors are shown in the UI only. (`.claude/plans/qr-studio.plan.md`)

## Persistence

| Data | Where | Lifetime | Source |
|---|---|---|---|
| Recent codes (up to 100) | `localStorage`, one key | Until the user clears it, switches history off, or the browser clears site data | `src/lib/history.ts` |
| History on or off setting | `localStorage`, one key | Same as above | `src/lib/history.ts` |
| App files, reader and fonts | Service worker cache | Replaced when a new version is published | `vite.config.ts` |

Only `src/lib/history.ts` touches browser storage. The entries are plain JSON.

## Configuration

The app reads no environment variables. Build-time settings are in `vite.config.ts`.

## Internationalisation

Not applicable: the interface text is English only. No translation library is used. The manifest sets `lang` to `en`.

## Accessibility

- A skip link moves focus to the main content (`src/App.tsx`).
- The sections form a tab list. Arrow keys, Home and End move between tabs (`onTabKey` in `src/App.tsx`).
- Toast messages go to an `aria-live` region.
- The ESLint setup includes jsx-a11y rules (`eslint.config.js`).
- The Playwright suite runs axe checks for WCAG 2.2 AA and tests a 320 px layout (`e2e/quality.spec.ts`).

## Performance

- The barcode reader (about 1 MB of WebAssembly) loads on first use through a dynamic `import()` (`src/features/scan/ScanPanel.tsx`).
- Batch generation yields to the browser every 20 codes so progress paints (`src/lib/batch.ts`).
- Camera frames are scaled down to 960 px for fast reads, and images to 2400 px for thorough reads.

## Offline and updates

The service worker is set to `autoUpdate`. It checks for a new version when online and switches to it automatically (`vite.config.ts`, `injectRegister: 'script'`).

## Testing

Covered in detail in the [traceability matrix](../requirements/traceability-matrix.md). Unit tests draw and read real codes in Node with the WebAssembly reader (`src/test/zxing-node.ts`). Component tests use jsdom. End-to-end tests run on the production build in Chromium.
