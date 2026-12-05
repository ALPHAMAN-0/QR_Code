# C4 Level 1: System context, QR Studio

This diagram shows QR Studio as one box, the people who use it or maintain it, and the external systems it depends on at run time or in its delivery. It is for everyone.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Makes, scans, saves and prints codes"])
    maint(["<b>Maintainer</b><br/>[Person]<br/>Changes the code and pushes it to main"])
    qr["<b>QR Studio</b><br/>[Software System]<br/>Makes and reads QR codes and barcodes in the browser"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Serves the built static files"]
    gha["<b>GitHub Actions</b><br/>[External System]<br/>Lints, tests, builds and deploys the site"]
    dev["<b>Device Browser APIs</b><br/>[External System]<br/>Camera, clipboard, file share and vibration"]
    scanners["<b>Other scanners</b><br/>[External System]<br/>Phone camera apps that read the printed codes"]

    user -->|"Makes, scans and downloads codes using<br/>[HTTPS and the browser]"| qr
    user -->|"Loads the app files on the first visit and on updates using<br/>[HTTPS]"| pages
    user -->|"Shows the drawn code to<br/>[printed or on screen]"| scanners
    maint -->|"Pushes commits to main using<br/>[Git]"| gha
    gha -->|"Deploys the dist folder using<br/>[GitHub Pages deploy action]"| pages
    qr -->|"Uses the camera, clipboard, share and vibration through<br/>[Browser APIs]"| dev

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user,maint c4person
    class qr c4system
    class pages,gha,dev,scanners c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Browser on a phone or laptop | Makes codes, scans codes, saves history, downloads, copies, shares and prints |
| Maintainer | Person | Git and GitHub | Changes the code and the docs, and pushes them to `main` |
| QR Studio | Software system | React, Vite, TypeScript | Draws and reads codes in the browser. Keeps history on the device only |
| GitHub Pages | External system | GitHub static hosting | Serves the static files at the project path `/QR_Code/` |
| GitHub Actions | External system | GitHub workflows (`.github/workflows/deploy.yml`) | Runs the checks and deploys `dist` on pushes to `main` |
| Device Browser APIs | External system | `getUserMedia`, Clipboard, Web Share, download, `navigator.vibrate` | Platform features the app uses when the user asks for them |
| Other scanners | External system | Phone camera apps and other readers | Read the codes the app draws. The app does not control them |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | QR Studio | Makes, scans and downloads codes | HTTPS and the browser |
| End user | GitHub Pages | Loads the app files on the first visit and on updates | HTTPS |
| End user | Other scanners | Shows the drawn code to them | Printed or on screen |
| Maintainer | GitHub Actions | Pushes commits to `main`, which starts the workflow | Git |
| GitHub Actions | GitHub Pages | Deploys the `dist` folder, on pushes to `main` only | GitHub Pages deploy action |
| QR Studio | Device Browser APIs | Uses the camera, clipboard, share and vibration on request | Browser APIs |

The app calls no backend API and no third-party service at run time. See [ADR-0002](../04-adr/0002-static-client-only-app.md).

**Evidence:** `README.md`, `vite.config.ts`, `.github/workflows/deploy.yml`, `src/features/scan/ScanPanel.tsx` (camera, vibration), `src/lib/files.ts` (download, copy, share), `src/lib/parse.ts`
