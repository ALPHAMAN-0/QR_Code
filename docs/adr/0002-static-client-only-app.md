# ADR-0002: Ship a static, client-only web app with no backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is unknown.

## Context
The app makes and reads codes, and it keeps history. The PRD puts privacy first: Wi-Fi passwords and contact details must not go to third parties. The PRD also rules out accounts, cloud sync and dynamic QR codes because they need a server. The build output is plain files that GitHub Pages can serve (`vite.config.ts` sets `base` to /QR_Code/).

## Decision
We build QR Studio as a static single-page app. GitHub Pages serves the built files. All encoding, decoding and storage run in the browser, and the app makes no requests except for its own files.

## Alternatives Considered
### Alternative 1: Server-side rendering and decoding API
- **Pros**: Smaller client bundle. Server tools could be used for bulk work.
- **Cons**: User data would leave the device. The app would need hosting, an API and uptime work.
- **Why not**: The PRD says data must stay on the device and calls out servers as out of scope.

### Alternative 2: Native mobile and desktop apps
- **Pros**: Native camera access and app-store distribution.
- **Cons**: Several codebases to maintain.
- **Why not**: The PRD says the installable web app covers all devices from one codebase.

## Consequences
### Positive
- No server to run, secure or pay for.
- Data stays on the device, and the Content Security Policy enforces this.
- Deployment is one static build.

### Negative
- Features that need shared data, such as accounts or sync, cannot be added without a new architecture.

### Risks
- Browser differences affect camera and clipboard features. The PRD lists a manual check across browsers that the automated tests do not cover.
