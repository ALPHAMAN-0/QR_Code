---
status: accepted
date: 2026-11-16
decision-makers: project maintainers
---

# Use React, Vite and TypeScript for the UI and build

## Context and Problem Statement

The app has four screens that share state, toasts and a history list. It needs a progressive web app (PWA) build with a precaching service worker, a test runner and strict type checking. Which UI framework and build tool should it use?

## Decision Drivers

* Screens with shared state and tab focus rules.
* A production build with a service worker and a web app manifest.
* Type checks and tests that run in CI.

## Considered Options

* React with Vite and TypeScript
* Plain TypeScript with no UI framework
* Another framework, such as Vue or Svelte

## Decision Outcome

Chosen option: "React with Vite and TypeScript", because the screens use many controlled inputs and tab focus rules, which a framework handles well, and Vite supplies the PWA plugin, a fast dev server and the production build. `package.json` pins React 19.3.1, Vite 8.3.5, TypeScript 6.0.3 and `vite-plugin-pwa` 2.0.0. `vite.config.ts` sets `registerType` to `autoUpdate`.

### Consequences

* Good, because `npm run typecheck` runs in CI, and Vitest runs the unit and component tests.
* Good, because the PWA plugin generates the precache service worker and the manifest.
* Bad, because the bundle includes React. The build also raises the chunk size warning limit to 1400 KB, because the barcode library is large.
* Bad, because major upgrades of React, Vite or TypeScript may need code changes. Dependabot proposes updates weekly, with a 14-day cooldown.

### Confirmation

`package.json` lists the pinned versions. The CI job in `.github/workflows/deploy.yml` runs `npm run typecheck` and `npm run coverage`.

## Pros and Cons of the Options

### Plain TypeScript with no UI framework

* Good, because the bundle is smaller and there is no framework to update.
* Bad, because the screens would need more custom code for shared state and focus handling (inferred).

### Another framework, such as Vue or Svelte

* Good, because the runtime can be smaller in some cases (inferred).
* Bad, because the team has less shared knowledge, and the existing test setup is built on React Testing Library (inferred).

## More Information

The earliest git evidence is the first commit in the repository, which adds `package.json` on 2026-11-16. The original decision date is unknown.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `vite.config.ts`, `src/main.tsx`, `src/App.tsx`, `tsconfig.json`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
