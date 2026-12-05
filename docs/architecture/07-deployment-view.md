# 7. Deployment View

**Last reviewed:** 2026-12-05

## Build and run

| Step | Command | Notes |
|---|---|---|
| Install | `npm ci --ignore-scripts` | Uses the lock file. Install scripts do not run. |
| Develop | `npm run dev` | Vite dev server. No Content Security Policy is added in development. |
| Type check | `npm run typecheck` | TypeScript in build mode |
| Lint | `npm run lint` | ESLint, with React hooks and jsx-a11y rules |
| Test | `npm test` | Vitest, unit and component tests |
| Coverage | `npm run coverage` | Enforces the thresholds in `vite.config.ts` |
| Build | `npm run build` | Type check, then production build into the dist folder |
| Preview | `npm run preview` | Serves the production build locally |
| End to end | `npm run e2e` | Playwright on the production build |

Sources: `package.json` (scripts), `README.md` (Development).

## Hosting

The production build is a folder of static files. GitHub Pages serves it at the project path /QR_Code/ (`vite.config.ts`, `base`). The site is public.

## CI and deployment pipeline

Every push and pull request runs `.github/workflows/deploy.yml`:

```mermaid
flowchart LR
    trigger["Push or pull request"] --> install["npm ci with ignore scripts"]
    install --> lint["npm run lint"]
    lint --> types["npm run typecheck"]
    types --> cov["npm run coverage"]
    cov --> build["npm run build"]
    build --> e2e["npm run e2e on Chromium"]
    e2e --> isMain{"Branch is main<br/>and not a pull request?"}
    isMain -- no --> done["Result shown on the pull request"]
    isMain -- yes --> upload["Upload dist as Pages artifact"]
    upload --> deploy["Deploy to GitHub Pages"]
```

| Job | Runs on | Permissions | Timeout |
|---|---|---|---|
| Lint, test, build | `ubuntu-latest`, Node 22 | `contents: read` | 20 minutes |
| Deploy to GitHub Pages | `ubuntu-latest` | `pages: write`, `id-token: write` | 10 minutes |

Concurrency cancels older runs on the same ref. Actions are pinned to commit SHAs.

## Configuration

The app reads no environment variables. The source has no `import.meta.env` or `process.env` use. Build settings are in `vite.config.ts`. The web app manifest and the Content Security Policy are generated there too.

## Containers and infrastructure

Not applicable: there is no Dockerfile, compose file or infrastructure code in the repo.

## Runtime requirements for users

A modern browser with WebAssembly, `localStorage` and Service Worker support. Camera scanning needs HTTPS (or localhost) and permission from the user. (`src/features/scan/ScanPanel.tsx`, `.claude/prds/qr-studio.prd.md`)

## Installing as an app

The manifest sets `display` to `standalone`. The install button appears when the browser fires its install prompt. (`vite.config.ts`, `src/App.tsx`)
