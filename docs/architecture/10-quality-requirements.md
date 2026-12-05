# 10. Quality Requirements

## Quality tree

```mermaid
flowchart LR
    q["Quality of QR Studio"]
    q --> priv["Privacy"]
    q --> corr["Correctness"]
    q --> safe["Safety"]
    q --> avail["Availability"]
    q --> acc["Accessibility"]
    q --> maint["Maintainability"]
    priv --> p1["No data leaves the device"]
    corr --> c1["Drawn codes read back as typed"]
    corr --> c2["Read-back warns on mismatch"]
    safe --> s1["Scanned text never runs"]
    avail --> a1["Works offline after first visit"]
    acc --> ac1["WCAG 2.2 AA with keyboard use"]
    maint --> m1["Coverage thresholds kept"]
    maint --> m2["Reproducible installs"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Verified by |
|---|---|---|---|---|
| QS-01 | Privacy | A user makes and scans codes with the network off after the first visit. | No request leaves the origin. Nothing is uploaded. | `e2e/quality.spec.ts` (no third-party requests, offline) |
| QS-02 | Correctness | A user makes a link code and downloads it as PNG. | The PNG reads back as the same link. | `e2e/create.spec.ts` |
| QS-03 | Correctness | Every format the reader supports is drawn, read and compared. | Same data after the round trip. | `src/lib/decode.test.ts`, `src/lib/render.test.ts` |
| QS-04 | Safety | A scanned code holds a `javascript:` link. | It is shown as text, with no action. | `src/lib/parse.test.ts`, `src/features/scan/ResultCard.test.tsx` |
| QS-05 | Safety | A scanned Wi-Fi code is shown. | The password stays hidden until the user reveals it, and it is not saved. | `src/lib/review-fixes.test.ts`, `e2e/scan.spec.ts` |
| QS-06 | Accessibility | A keyboard user moves through the app. | No axe WCAG 2.2 AA violations. No sideways scroll at 320 px. | `e2e/quality.spec.ts` |
| QS-07 | Maintainability | A change is pushed. | Lint, types, tests with coverage, and the build pass before deploy. | `.github/workflows/deploy.yml` (CI), `vite.config.ts` (thresholds) |
| QS-08 | Performance | A user opens the app on a phone. | The reader loads only when the Scan screen or the self-check needs it. | Not measured by any test. Source: `src/features/scan/ScanPanel.tsx` |

Targets from the PRD: round-trip correctness for 100% of supported formats, works on phone and desktop browsers, WCAG 2.2 AA, and no data leaving the device (`.claude/prds/qr-studio.prd.md`).

## Measured coverage

The TDD record reports, for v1.0: statements 88.7%, branches 84.7%, functions 86.8%, lines 90.6%. The gates are 80% for lines, functions and statements, and 75% for branches (`.claude/tdd/qr-studio.tdd.md`, `vite.config.ts`). These figures come from the record, not from a run for this document.
