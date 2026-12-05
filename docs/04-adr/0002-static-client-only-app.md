---
status: accepted
date: 2026-11-16
decision-makers: project maintainers
---

# Ship a static, client-only web app with no backend

## Context and Problem Statement

QR Studio makes and reads codes, and it keeps a history of them. The product requirements put privacy first: Wi-Fi passwords and contact details must not go to third parties. The same requirements rule out accounts, cloud sync and dynamic QR codes, because each of them needs a server. How should the app be delivered so that user data stays on the device?

## Decision Drivers

* Data stays on the device.
* The app must be hostable as plain files.
* The app must work offline after the first visit.

## Considered Options

* A static, client-only single-page app, with GitHub Pages as the host
* Server-side rendering and a decoding API
* Native mobile and desktop apps

## Decision Outcome

Chosen option: "A static, client-only single-page app, with GitHub Pages as the host", because it is the only option that keeps all encoding, decoding and storage in the browser while still giving one codebase for phones and laptops. The build output is plain files, and `vite.config.ts` sets the base path to `/QR_Code/` for GitHub Pages.

### Consequences

* Good, because there is no server to run, secure or pay for.
* Good, because data stays on the device, and the Content Security Policy enforces this (see [ADR-0006](0006-bundle-reader-and-fonts-with-strict-csp.md)).
* Good, because deployment is one static build.
* Bad, because features that need shared data, such as accounts or sync, cannot be added without a new architecture.

### Confirmation

The Content Security Policy in `vite.config.ts` sets `connect-src 'self'`, and `e2e/quality.spec.ts` checks that the app makes no request to another origin. The hosting target is in `.github/workflows/deploy.yml`.

## Pros and Cons of the Options

### Server-side rendering and decoding API

* Good, because the client bundle is smaller (inferred).
* Bad, because user data would leave the device. The app would also need hosting, an API and uptime work. The requirements rule this out.

### Native mobile and desktop apps

* Good, because they get native camera access and app-store distribution (inferred).
* Bad, because each platform needs its own codebase. The requirements ask for one installable web app that covers all devices.

## More Information

The earliest git evidence is the first commit in the repository, which adds `package.json` and `vite.config.ts` on 2026-11-16. The original decision date is unknown.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `vite.config.ts`, `package.json`, `.github/workflows/deploy.yml`, `e2e/quality.spec.ts`, `.claude/prds/qr-studio.prd.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
