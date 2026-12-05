# 10. Quality Requirements

This section turns the quality goals from [§1](01-introduction-and-goals.md) into scenarios. Each scenario names the requirement it supports, and the [traceability matrix](../05-rtm/README.md) lists the tests that check it.

## Quality tree

```mermaid
flowchart LR
    q["Quality of QR Studio"]
    q --> priv["Security: privacy"]
    q --> corr["Functional correctness"]
    q --> safe["Security: safe scanned content"]
    q --> avail["Reliability: offline use"]
    q --> acc["Usability: accessibility"]
    q --> maint["Maintainability"]
    q --> perf["Performance efficiency"]
    priv --> qs1["QS-01: no data leaves the device"]
    corr --> qs2["QS-02, QS-03: drawn codes read back as typed"]
    corr --> qs3["QS-04: read-back warns on a mismatch"]
    safe --> qs4["QS-05, QS-06: scanned text never runs"]
    avail --> qs7["QS-07: works offline after the first visit"]
    acc --> qs8["QS-08: WCAG 2.2 AA with keyboard use"]
    maint --> qs9["QS-09: lint, types, tests and coverage gate deploys"]
    perf --> qs10["QS-10: the reader loads only when needed"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is one the repository states, or `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement |
|---|---|---|---|---|
| QS-01 | Privacy | A user makes and scans codes with the network off, after the first visit. | No request leaves the origin. Nothing is uploaded. Checked by the end-to-end suite (no request to another origin, and offline mode). | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Correctness | A user makes a link code and downloads it as PNG. | The PNG reads back as the same link. | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Correctness | Every format the reader supports is drawn, read and compared. | Same data after the round trip (`src/lib/decode.test.ts`, `src/lib/render.test.ts`). | FR-02, FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Correctness | A drawn code reads back as a different text. | The self-check reports `different`, and the user sees the warning. | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Safety | A scanned code holds a `javascript:` link. | It is shown as text, with no action (`src/lib/parse.test.ts`). | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Safety | A scanned Wi-Fi code is shown. | The password stays hidden until the user reveals it, and it is not saved (`src/lib/review-fixes.test.ts`, `e2e/scan.spec.ts`). | FR-13 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-07 | Reliability | The user opens the app once, then goes offline. | The app loads and works from the Offline Cache (`e2e/quality.spec.ts`). | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-08 | Accessibility | A keyboard user moves through the app, at 320 px and in the desktop and phone layouts. | No axe WCAG 2.2 AA violations. No sideways scroll at 320 px (`e2e/quality.spec.ts`). | NFR-03, NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-09 | Maintainability | A change is pushed to `main`. | Lint, types, tests with coverage, end-to-end tests and the build pass before the deploy job runs (`.github/workflows/deploy.yml`, `vite.config.ts` thresholds). | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-10 | Performance | A user opens the app on a phone. | The reader loads only when the Scan screen or the self-check first needs it. Not measured by any test (`src/features/scan/ScanPanel.tsx`). | NFR-09 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

The PRD sets these targets: round-trip correctness for 100% of supported formats, use on phone and desktop browsers, WCAG 2.2 AA, and no data leaving the device (`.claude/prds/qr-studio.prd.md`).

## Measured coverage

The TDD record reports, for v1.0, statements 88.7%, branches 84.7%, functions 86.8% and lines 90.6%. The gates are 80% for lines, functions and statements, and 75% for branches (`.claude/tdd/qr-studio.tdd.md`, `vite.config.ts`). These figures come from the record, not from a run for this document.

**Evidence:** `e2e/quality.spec.ts`, `src/lib/parse.test.ts`, `src/lib/review-fixes.test.ts`, `src/lib/decode.test.ts`, `src/lib/render.test.ts`, `.github/workflows/deploy.yml`, `vite.config.ts`, `.claude/tdd/qr-studio.tdd.md`
