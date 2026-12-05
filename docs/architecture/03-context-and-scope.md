# 3. Context and Scope

## Business context

| Partner | Input | Output |
|---|---|---|
| User (phone or laptop browser) | Content to encode, an image or camera frames to read, a list of values for a batch | Downloaded or shared PNG and SVG files, a ZIP file, a result card with actions for a scanned code |
| Repository owner | Source code, pull requests | A published static site at the GitHub Pages address in `README.md` |
| Phone camera apps and other scanners | Codes the app draws | Reads the codes (the app does not control them) |

## Technical context

```mermaid
flowchart LR
    user["User<br/>browser or installed app"]
    qr["QR Studio<br/>static app in the browser"]
    store[("localStorage<br/>history on this device")]
    pages["GitHub Pages<br/>static files only"]
    gh["GitHub Actions<br/>build and deploy"]
    cam["Camera and clipboard<br/>browser APIs"]
    other["Other scanners<br/>phone camera apps"]

    user -- "types, uploads, scans" --> qr
    qr -- "reads and writes" --> store
    qr -- "camera frames, paste, drop" --> cam
    qr -- "downloads, shares, copies" --> user
    gh -- "deploys dist folder" --> pages
    pages -- "serves app files once" --> user
    user -- "shows the drawn code to" --> other
```

The app does not call any API. The only network traffic is the app's own files, from GitHub Pages on the first visit, and later updates to them.

## External interfaces

| Interface | Used for | Source |
|---|---|---|
| Browser camera (`getUserMedia`) | Live scanning, front or back camera | `src/features/scan/ScanPanel.tsx` |
| Clipboard (read and write) | Paste a screenshot, copy a PNG or text | `src/features/scan/ScanPanel.tsx`, `src/lib/files.ts` |
| Web Share and download | Share a file, or save a PNG, SVG or ZIP | `src/lib/files.ts` |
| Vibration | A short buzz when a code is found | `src/features/scan/ScanPanel.tsx` |
| `localStorage` | History and the history on or off setting | `src/lib/history.ts` |
| Service worker and manifest | Offline use and install | `vite.config.ts` |

There are no backend APIs, databases or third-party services at runtime. The OpenStreetMap link opens only when the user chooses it on a scanned map code. (`src/lib/parse.ts`, `README.md`)
