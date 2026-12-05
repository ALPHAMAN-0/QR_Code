---
status: accepted
date: 2026-11-16
decision-makers: project maintainers
---

# Bundle the reader, fonts and icons with the app, and enforce a strict Content Security Policy

## Context and Problem Statement

Scanned content is untrusted. A code can hold a `javascript:` link or other hostile text. The app must also work offline, and it must not make third-party requests. How should the app load its reader, fonts and icons, and how should the browser limit what the page can do?

## Decision Drivers

* Scanned text must never run or become an unsafe link.
* No third-party requests.
* Offline use after the first visit.

## Considered Options

* Bundle everything with the app and set a strict Content Security Policy (CSP)
* Load fonts and the reader from CDNs
* No Content Security Policy

## Decision Outcome

Chosen option: "Bundle everything with the app and set a strict Content Security Policy", because the browser then blocks inline scripts and external requests even if a scanned payload were rendered badly. `vite.config.ts` adds the policy to `index.html` through a Vite plugin for production builds. The policy allows only the app's own origin, plus `'wasm-unsafe-eval'`, so the reader can compile its WebAssembly. Fonts, icons and the reader's `.wasm` file are bundled, and the service worker precaches them.

### Consequences

* Good, because the browser enforces the no-third-party rule, and the app works offline after the first visit.
* Good, because scanned text is shown as text unless it is a safe link (see [arc42 §8](../02-arc42/08-crosscutting-concepts.md)).
* Bad, because the policy applies only to production builds. `vite.config.ts` does not add it in development, because the dev server needs inline scripts for hot reload.
* Bad, because `'wasm-unsafe-eval'` is a weaker setting than no WebAssembly permission at all.
* Bad, because a new feature that loads a remote resource fails until the policy changes. That change needs a new ADR or a review.

### Confirmation

`e2e/quality.spec.ts` checks the policy in the built page, looks for requests to other origins, and checks for policy violations in the console. It also checks that the app works offline.

## Pros and Cons of the Options

### Load fonts and the reader from CDNs

* Good, because the build is smaller, and browsers can share the cached files across sites (inferred).
* Bad, because it adds third-party requests, which breaks the privacy goal. The README and the requirements rule this out.

### No Content Security Policy

* Good, because the setup is simpler and no resource is blocked by mistake (inferred).
* Bad, because the page has less protection against injected scripts. The project plan lists untrusted decoded text as a high risk (inferred).

## More Information

The earliest git evidence is the first commit in the repository, which adds `vite.config.ts` on 2026-11-16. The original decision date is unknown.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `vite.config.ts` (`CONTENT_SECURITY_POLICY`, `VitePWA`), `src/lib/scanner.ts`, `src/lib/parse.ts`, `e2e/quality.spec.ts`, `README.md` (Privacy and security). The original reasoning was not recorded; points marked (inferred) are reconstructed.
