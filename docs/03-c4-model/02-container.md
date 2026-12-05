# C4 Level 2: Container view, QR Studio

This diagram zooms into QR Studio. It shows the web app, the two browser stores it uses, and the external systems around them. It is for technical readers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    subgraph boundary ["QR Studio [Software System]"]
        web["<b>Web App</b><br/>[Container: React 19, TypeScript, Vite build]<br/>Runs every screen and the barcode logic in the browser"]
        cache[("<b>Offline Cache</b><br/>[Container: Service Worker cache]<br/>App files, the reader's WebAssembly and the fonts")]
        store[("<b>Local Storage</b><br/>[Container: browser localStorage]<br/>Recent codes and the history on or off setting")]
    end
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the static files"]
    dev["<b>Device Browser APIs</b><br/>[External System]<br/>Camera, clipboard, share and vibration"]

    user -->|"Uses<br/>[HTTPS]"| web
    pages -->|"Serves the app files on the first visit and on updates<br/>[HTTPS]"| web
    web -->|"Stores the app files and the reader for offline use<br/>[Service Worker API]"| cache
    web -->|"Reads and writes the history<br/>[localStorage API]"| store
    web -->|"Reads the camera and clipboard, and shares files<br/>[Browser APIs]"| dev

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class web,cache,store c4container
    class pages,dev c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web App | Container | React 19, TypeScript, Vite 8 with `vite-plugin-pwa` | All four screens and the logic in `src/lib`. Runs only in the browser |
| Offline Cache | Data store | Service worker precache (Workbox) | Holds the app files, the reader's `.wasm` file and the fonts, so the app works offline. Updated automatically (`registerType: 'autoUpdate'`) |
| Local Storage | Data store | Browser `localStorage`, one key for the history and one for the on or off setting | Recent codes (up to 100) and the on or off setting |
| GitHub Pages | External system | Static hosting | Serves the built files |
| Device Browser APIs | External system | Browser APIs | Camera (`getUserMedia`), clipboard, Web Share, downloads and vibration |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Web App | Makes, scans, saves and prints codes | HTTPS and the browser |
| GitHub Pages | Web App | Serves the app files on the first visit and on updates | HTTPS |
| Web App | Offline Cache | Stores the precached files, and serves them when offline | Service Worker API |
| Web App | Local Storage | Reads and writes the history through `src/lib/history.ts` only | `localStorage` API |
| Web App | Device Browser APIs | Uses the camera, clipboard, share and vibration on request | Browser APIs |

The app has no database, no server API and no third-party service. The only network traffic is the app's own files, from GitHub Pages.

**Evidence:** `vite.config.ts` (`VitePWA`, `workbox`, `base`), `src/lib/history.ts`, `src/lib/scanner.ts`, `src/features/scan/ScanPanel.tsx`, `src/lib/files.ts`, `e2e/quality.spec.ts`
