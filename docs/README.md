# QR Studio: documentation

QR Studio is a static web app that makes and reads QR codes and barcodes in the browser. It works offline and keeps nothing on a server. The main technology is React with TypeScript, built with Vite, and it uses bwip-js and zxing-wasm for the codes. The project overview is in the [README](../README.md). These docs go deeper.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and [C4 deployment view](03-c4-model/05-deployment.md) |

## Other documentation

These files are not part of the five pillars. They describe the project from the planning side. Their content is history. The pillars above are the current description.

- [`README.md`](../README.md): features, privacy promises, setup and development commands.
- [`.claude/prds/qr-studio.prd.md`](../.claude/prds/qr-studio.prd.md): the product requirements document that most requirements come from.
- [`.claude/plans/qr-studio.plan.md`](../.claude/plans/qr-studio.plan.md): the build plan.
- [`.claude/tdd/qr-studio.tdd.md`](../.claude/tdd/qr-studio.tdd.md): the test evidence from the v1.0 build.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `5b9a886` | Whole repository. Migrated to the five pillars: ADRs converted to MADR, ADR-0007 added, C4 model added, arc42 and RTM rewritten |
| 2026-12-05 | `5b9a886` | Whole repository. First arc42, ADR and RTM set, in the earlier layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) |
