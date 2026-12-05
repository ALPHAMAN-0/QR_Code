---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The design of QR Studio rests on several decisions: a static app with no server, two bundled barcode libraries, a strict Content Security Policy and browser-only storage. Their reasons were spread across the planning files under `.claude/` and were not recorded in one place. How should decisions be recorded so that they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must live in the repository, next to the code they describe.
* A record must show the options and the reasons, not only the result.
* The format must be plain text that renders on GitHub.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and records the options and trade-offs as well as the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short and widely known (inferred).
* Bad, because it has no standard place for the options and their trade-offs (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser (inferred).
* Bad, because decisions drift away from the code, and changes do not go through review with the code (inferred).

### No written records

* Good, because there is nothing to maintain.
* Bad, because the reasons for the design are lost.

## More Information

The record was first written on 2026-12-05 in Nygard format as `0001-record-architecture-decisions.md`. This record replaces that file. It keeps the number, uses the MADR format and has a new file name.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.claude/prds/qr-studio.prd.md`, `.claude/plans/qr-studio.plan.md`, `docs/04-adr/README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
