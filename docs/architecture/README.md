# QR Studio architecture (arc42)

This folder holds the architecture of QR Studio in the arc42 format (https://arc42.org). Each section is one file.

QR Studio is a static, offline-capable React app. It makes and reads QR codes and barcodes in the browser, using bwip-js to draw codes and zxing-wasm to read them. The app has no server and stores history only in local storage. The build is served by GitHub Pages.

| Section | File | What it covers |
|---|---|---|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, external interfaces |
| 4 | [Solution strategy](04-solution-strategy.md) | Key choices, each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | Level 1 and level 2 modules and their source paths |
| 6 | [Runtime view](06-runtime-view.md) | Scenarios as sequence diagrams |
| 7 | [Deployment view](07-deployment-view.md) | Build, CI, hosting and configuration |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Security, validation, errors, storage, accessibility |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code, with mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Requirements and their status are in the [traceability matrix](../requirements/traceability-matrix.md). Decisions are in the [ADR folder](../adr/README.md).
