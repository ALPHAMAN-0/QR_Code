# QR Studio documentation

Docs for QR Studio, a static web app that makes and reads QR codes and barcodes in the browser. The project overview is in the [README](../README.md). These docs go deeper.

## What is in this folder

| Folder or file | What it holds |
|---|---|
| [`docs/architecture/`](architecture/README.md) | The architecture in the arc42 format: twelve sections, one file each. Start with the [arc42 index](architecture/README.md). |
| [`docs/adr/`](adr/README.md) | Architecture decision records. Each file records one decision, its context and its consequences. The [ADR index](adr/README.md) lists them all. |
| [`docs/requirements/traceability-matrix.md`](requirements/traceability-matrix.md) | The requirements traceability matrix. It links each requirement to its design, its source files and its tests. |

Other project docs:

- [`README.md`](../README.md): features, privacy promises, setup and development commands.
- [`.claude/prds/qr-studio.prd.md`](../.claude/prds/qr-studio.prd.md): the product requirements document that the requirements come from.
- [`.claude/plans/qr-studio.plan.md`](../.claude/plans/qr-studio.plan.md): the build plan.
- [`.claude/tdd/qr-studio.tdd.md`](../.claude/tdd/qr-studio.tdd.md): the test evidence from the v1.0 build.

## Docs as code

- Docs live in this repo next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to the code and the docs that describe it go in the same pull request.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. A new decision that replaces it supersedes it, and the old ADR is marked superseded.
- Every new requirement gets a row in the traceability matrix.
- Docs use plain English, present tense, and relative links between files.
- Never put secrets, keys, passwords or personal data in the docs. Name environment variables, but do not copy their values. The app reads none today.
