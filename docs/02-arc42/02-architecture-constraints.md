# 2. Architecture Constraints

This section lists the limits that the technology, the organisation and the team's conventions place on the design.

## Technical constraints

| Constraint | Background / evidence |
|---|---|
| Runs as a static site with no server. Only the browser runs the logic. | `README.md`, [ADR-0002](../04-adr/0002-static-client-only-app.md) |
| Served from GitHub Pages under the path `/QR_Code/`. | `vite.config.ts` (`base`), `.github/workflows/deploy.yml` |
| Works offline after the first visit. The service worker precaches the app, the reader's WebAssembly file and the fonts. | `vite.config.ts` (`VitePWA`, `workbox`) |
| Strict Content Security Policy in production builds: `default-src 'self'`, no inline scripts, `object-src 'none'`, `form-action 'none'`, `connect-src 'self'`. | `vite.config.ts` (`CONTENT_SECURITY_POLICY`), [ADR-0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) |
| Barcode reading uses WebAssembly, so the policy adds `'wasm-unsafe-eval'`. | `vite.config.ts`, [ADR-0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) |
| No CDN requests. All fonts, icons and the reader are bundled. | `README.md` (Privacy), `src/lib/scanner.ts` |
| Browser storage is limited to `localStorage`, and it is only accessed through `src/lib/history.ts`. | `.claude/plans/qr-studio.plan.md` (conventions), `src/lib/history.ts` |
| Runtime: Node.js 20.19 or later is needed for development. CI uses Node 22. | `package.json` (`engines`), `.github/workflows/deploy.yml` |
| Toolchain versions are exact pins in `package.json`. Installs use `npm ci --ignore-scripts`. | `package.json`, `.github/workflows/deploy.yml` |
| GitHub Actions are pinned to full commit SHAs. | `.github/workflows/deploy.yml` |

## Organisational constraints

| Constraint | Background / evidence |
|---|---|
| Only the `main` branch is deployed to GitHub Pages. Pull requests run the checks but do not deploy. | `.github/workflows/deploy.yml` |
| Dependency updates are proposed weekly for npm and monthly for GitHub Actions, with a 14-day cooldown. | `.github/dependabot.yml` |
| Test coverage must stay at 80% or more for lines, functions and statements, and 75% for branches. | `vite.config.ts` (`coverage.thresholds`) |
| Docs and code live in the same repository. | `docs/README.md` |

## Conventions

- Pure logic lives in the TypeScript files of `src/lib`, with test files next to them whose names end in `.test.ts`. Screens live in the feature folders under `src/features`, with PascalCase component names. (`.claude/plans/qr-studio.plan.md`)
- Library functions throw an `Error` with a message a user can read. The UI shows the message in an alert region.
- The app writes no logs and sends no telemetry. Errors appear only in the UI.
- Interface text is English. The manifest sets `lang` to `en`.

**Evidence:** `package.json`, `vite.config.ts`, `.github/workflows/deploy.yml`, `.github/dependabot.yml`, `src/lib/history.ts`, `.claude/plans/qr-studio.plan.md`
