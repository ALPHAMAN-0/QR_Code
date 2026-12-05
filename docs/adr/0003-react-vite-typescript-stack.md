# ADR-0003: Use React, Vite and TypeScript for the UI and build

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is unknown.

## Context
The app has four screens with shared state, toasts and a history list. It needs a PWA build with a precache service worker, a test runner and strict type checking. `package.json` lists React 19.3.1, Vite 8.3.5, TypeScript 6.0.3 and `vite-plugin-pwa` 2.0.0, and the Vite config sets `registerType` to `autoUpdate`.

## Decision
We write the UI in React 19 with TypeScript. We build with Vite and use `vite-plugin-pwa` for the service worker and manifest. Vitest runs the unit and component tests.

## Alternatives Considered
### Alternative 1: Plain TypeScript with no UI framework
- **Pros**: Smaller bundle and no framework to update.
- **Cons**: Screens with shared state and focus handling would need more custom code.
- **Why not**: (inferred) The repo does not say. The screens use many controlled inputs and tab focus rules, which a framework handles well.

### Alternative 2: Another framework such as Vue or Svelte
- **Pros**: Smaller runtime in some cases.
- **Cons**: Less shared knowledge across the team and the existing testing setup.
- **Why not**: (inferred) The repo does not say.

## Consequences
### Positive
- Type checks run in CI with `npm run typecheck`.
- Vite gives a fast dev server and a production build with the PWA plugin.

### Negative
- The bundle includes React. The build also raises the chunk size warning limit to 1400 KB because the barcode library is large.

### Risks
- Major version upgrades of React, Vite or TypeScript may need code changes. Dependabot opens update pull requests weekly, with a 14-day cooldown.
