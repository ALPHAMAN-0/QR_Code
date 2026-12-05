# C4 Deployment view: where the containers run

This supplementary diagram shows how a change reaches a user. A push to `main` builds the app on a GitHub Actions runner, deploys it to GitHub Pages, and the user's browser runs it and keeps an offline copy. Pull requests run the checks but do not deploy. It is for developers and maintainers.

```mermaid
flowchart TB
    subgraph runner ["GitHub Actions runner [Deployment node: ubuntu-latest, Node 22]"]
        build["<b>Web App build</b><br/>[Container: dist folder of static files]<br/>npm ci, lint, typecheck, coverage, build and e2e"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
        siteI["<b>Web App</b><br/>[Container: static files at /QR_Code/]"]
    end
    subgraph device ["End user device [Deployment node: phone or laptop browser]"]
        appI["<b>Web App</b><br/>[Container: installed or open in a tab]"]
        cacheI[("<b>Offline Cache</b><br/>[Container: Service Worker cache]")]
        storeI[("<b>Local Storage</b><br/>[Container: localStorage]")]
    end

    build -->|"Uploads dist and deploys, on pushes to main only<br/>[GitHub Actions]"| siteI
    siteI -->|"Serves the files on the first visit and on updates<br/>[HTTPS]"| appI
    appI -->|"Stores the app files for offline use<br/>[Service Worker]"| cacheI
    appI -->|"Reads and writes the history<br/>[localStorage]"| storeI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class build,siteI,appI,cacheI,storeI c4container
    style runner fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style device fill:none,stroke:#444444
```

## Elements

| Element | Type | Where | Notes |
|---------|------|-------|-------|
| Web App build | Container instance | GitHub Actions runner | Built by `npm run build` into `dist`. The job also runs lint, typecheck, coverage and the end-to-end tests |
| Web App | Container instance | GitHub Pages | The static files at the project path `/QR_Code/` (`base` in `vite.config.ts`) |
| Web App | Container instance | End user device | The same files, run in the browser |
| Offline Cache | Data store instance | End user device | Precached by the service worker, updated automatically |
| Local Storage | Data store instance | End user device | Recent codes and the on or off setting |

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Production | GitHub Pages, project path `/QR_Code/` | `.github/workflows/deploy.yml` (deploy job, `main` only) |
| Pull request checks | Results shown on the pull request. Nothing is deployed | `.github/workflows/deploy.yml` (`if` conditions) |
| Local development | `npm run dev` (Vite dev server, no Content Security Policy) | `package.json`, `vite.config.ts` |

**Evidence:** `.github/workflows/deploy.yml`, `vite.config.ts`, `package.json` (scripts)
