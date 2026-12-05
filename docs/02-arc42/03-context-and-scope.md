# 3. Context and Scope

This section says who and what the app talks to, and where the system's boundary lies.

## Business context

| Actor or partner | Sends to the system | Gets back |
|---|---|---|
| End user (phone or laptop browser) | Content to encode, an image or camera frames to read, a list of values for a batch | Downloaded or shared PNG and SVG files, a ZIP file, a result card with actions for a scanned code |
| Maintainer | Source code and docs, through commits to `main` | A published static site at the GitHub Pages address in `README.md` |
| Phone camera apps and other scanners | Nothing. They read the codes that the app draws | Readable codes (the app does not control them) |

## Technical context

The technical context is drawn in [C4 Level 1: System Context](../03-c4-model/01-system-context.md). Level 2 shows the containers in [C4 Level 2: Container view](../03-c4-model/02-container.md).

| Interface | Used for | Source |
|---|---|---|
| Browser camera (`getUserMedia`) | Live scanning, front or back camera | `src/features/scan/ScanPanel.tsx` |
| Clipboard (read and write) | Paste a screenshot, copy a PNG or text | `src/features/scan/ScanPanel.tsx`, `src/lib/files.ts` |
| Web Share and download | Share a file, or save a PNG, SVG or ZIP | `src/lib/files.ts` |
| Vibration | A short buzz when a code is found | `src/features/scan/ScanPanel.tsx` |
| `localStorage` | History and the history on or off setting | `src/lib/history.ts` |
| Service worker and manifest | Offline use and install | `vite.config.ts` |

There are no backend APIs, databases or third-party services at run time. The OpenStreetMap link opens only when the user chooses it on a scanned map code (`src/lib/parse.ts`, `README.md`).

## Scope

- **Inside the system:** the four screens (Create, Scan, Batch, History), the logic in `src/lib`, the build, the service worker, and the tests.
- **Outside the system:** the camera and the clipboard (browser features), the GitHub Pages host, the GitHub Actions runner, and any scanner that reads a printed code.
- **Not done:** accounts, cloud sync, dynamic QR codes, scan analytics and native app-store builds (the PRD lists them as out of scope).

**Evidence:** `README.md`, `src/features/scan/ScanPanel.tsx`, `src/lib/files.ts`, `src/lib/history.ts`, `src/lib/parse.ts`, `vite.config.ts`
