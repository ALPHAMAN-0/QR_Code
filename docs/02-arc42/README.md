# QR Studio architecture (arc42)

This folder holds the architecture of QR Studio in the [arc42](https://arc42.org) format. Each section is one file.

QR Studio is a static, offline-capable React app. It makes and reads QR codes and barcodes in the browser. It uses bwip-js to draw codes and zxing-wasm to read them. The app has no server, and it stores history only in local storage. GitHub Pages serves the build. The diagrams are in the [C4 model](../03-c4-model/README.md), and the decisions are in the [ADR folder](../04-adr/README.md).

| § | Section | What it covers for this project |
|---|---------|---------------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, four features, five quality goals and stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Static hosting, the Content Security Policy, pinned versions, coverage gates |
| 3 | [Context and scope](03-context-and-scope.md) | The end user, the maintainer, the browser APIs and what the app does not call |
| 4 | [Solution strategy](04-solution-strategy.md) | Key choices (bwip-js, zxing-wasm, React, local-only history), each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | The source folders, the 15 components of the web app and the functions between them |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios as sequence diagrams: make and check, scan camera, scan image, batch ZIP |
| 7 | [Deployment view](07-deployment-view.md) | Build commands, the CI steps, GitHub Pages hosting and configuration |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Privacy, scanned-content safety, validation, errors, storage, accessibility and testing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The table of all seven ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and ten quality scenarios linked to requirements |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Eleven risks seen in the code, with impact and mitigation |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Requirements and their status are in the [traceability matrix](../05-rtm/README.md).

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md), then look at the [C4 Level 2 container view](../03-c4-model/02-container.md).
