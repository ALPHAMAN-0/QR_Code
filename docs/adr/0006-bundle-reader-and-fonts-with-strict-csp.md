# ADR-0006: Bundle the reader, fonts and icons with the app, and enforce a strict Content Security Policy

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is unknown.

## Context
Scanned content is untrusted. A code can hold a `javascript:` link or other hostile text. The app must also work offline. The README says no third-party requests are made, and `e2e/quality.spec.ts` checks this in a browser.

## Decision
The build puts the Content Security Policy into `index.html` through a Vite plugin in `vite.config.ts`. The policy allows only the app's own origin, plus `'wasm-unsafe-eval'` so the reader can compile its WebAssembly. Fonts and the reader's `.wasm` file are bundled. The service worker precaches them.

## Alternatives Considered
### Alternative 1: Load fonts and the reader from CDNs
- **Pros**: Smaller build and browser caching across sites.
- **Cons**: Needs network access and adds third-party requests, which breaks the privacy goal.
- **Why not**: The README and the PRD rule out third-party requests.

### Alternative 2: No Content Security Policy
- **Pros**: Simpler setup and no risk of blocked resources.
- **Cons**: Weaker protection against injected scripts.
- **Why not**: (inferred) The repo does not say. The plan lists untrusted decoded text as a high risk, and the policy is the browser-level control for it.

## Consequences
### Positive
- Even if a scanned payload were rendered badly, the browser blocks inline scripts and external requests.
- The app works offline after the first visit.

### Negative
- The policy applies only to production builds. `vite.config.ts` notes that the dev server needs inline scripts for hot reload.
- The app needs `'wasm-unsafe-eval'`, which is a weaker setting than none.

### Risks
- A new feature that loads a remote resource will fail until the policy is changed. The change should go through a new ADR or a pull request review.
