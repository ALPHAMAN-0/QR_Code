# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date this record was written.

## Context
The project has several decisions that shape its code: a static app with no server, two bundled barcode libraries, a strict Content Security Policy and local-only storage. The repo holds the reasons for these only in scattered places, such as the PRD and plan under `.claude/prds/qr-studio.prd.md` and `.claude/plans/qr-studio.plan.md`. Future changes need a clear record of what was decided and why.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`, numbered in order, using the Nygard format. An accepted ADR is never rewritten. A new decision that replaces it gets a new ADR that marks the old one as superseded.

## Alternatives Considered
### Alternative 1: Keep decisions only in the PRD and plan files
- **Pros**: Nothing new to maintain. The `.claude/` files already exist.
- **Cons**: Those files are planning notes for the build, not a stable record. They do not list each decision with its status.
- **Why not**: (inferred) The repo does not say why ADRs were not used. The `.claude/` files describe the v1.0 delivery, so they do not work as a living decision log.

### Alternative 2: Use a wiki or an external tool
- **Pros**: Easy editing with a web interface.
- **Cons**: Decisions drift away from the code. Changes do not go through pull review.
- **Why not**: (inferred) The repo does not say. Docs-as-code keeps records in the same pull request as the code.

## Consequences
### Positive
- New contributors can read why the system looks the way it does.
- Each decision has a status and a date, so changes stay traceable.

### Negative
- Authors must write an ADR for each significant decision.

### Risks
- ADRs can go stale if the team does not add new ones when the code changes. The rules in `docs/README.md` ask for this.
