---
status: accepted
date: 2026-11-16
decision-makers: project maintainers
---

# Test the logic with real codes, and run browser tests on the production build

## Context and Problem Statement

Most of the app's correctness claim is that a drawn code reads back as typed. Unit tests that only compare strings cannot show that. The app also makes privacy, offline and accessibility promises that only a real browser can check. How should the project test the code so that these claims are checked?

## Decision Drivers

* A drawn code must be proven to read back, not only to have the right text.
* Privacy, offline use and accessibility must be checked in a browser.
* Tests must run in CI without network access to third parties.

## Considered Options

* Unit and component tests with Vitest, using the real WebAssembly reader in Node, plus end-to-end tests with Playwright on the production build
* Unit tests that compare strings and mock the reader
* End-to-end tests only

## Decision Outcome

Chosen option: "Unit and component tests with Vitest, using the real WebAssembly reader in Node, plus end-to-end tests with Playwright on the production build", because the unit tests can draw and read real codes, and the browser tests check the Content Security Policy, offline use and accessibility on the same build that is deployed. `src/test/zxing-node.ts` loads the reader's `.wasm` file from `node_modules`, so tests run without a network. `playwright.config.ts` runs the end-to-end tests against `vite preview`, on a desktop and a Pixel 7 viewport. `vite.config.ts` sets coverage thresholds of 80% for lines, functions and statements, and 75% for branches.

### Consequences

* Good, because round-trip tests prove that codes read back as typed.
* Good, because the browser suite checks the policy, offline use and WCAG 2.2 AA on the built app.
* Bad, because the end-to-end suite runs in Chromium only (see [RTM NFR-08](../05-rtm/README.md#non-functional-requirements)).
* Bad, because the reader tests are slower than string comparisons, and the browser tests need Chromium in CI.

### Confirmation

`.github/workflows/deploy.yml` runs `npm run coverage` and `npm run e2e` before any deploy. `src/lib/decode.test.ts` draws and reads codes with the real reader.

## Pros and Cons of the Options

### Unit tests with mocked reader

* Good, because they are fast and simple (inferred).
* Bad, because they cannot show that a drawn code scans as typed.

### End-to-end tests only

* Good, because they test the app as a user sees it.
* Bad, because the logic is slow to test in detail, and failures are harder to locate (inferred).

## More Information

The earliest git evidence is the first commit in the repository, which adds `src/test/zxing-node.ts` and `playwright.config.ts` on 2026-11-16. The original decision date is unknown. This record was not in the earlier set of ADRs.

Backfilled on 2026-12-06 from the code. Evidence: `src/test/zxing-node.ts`, `src/lib/decode.test.ts`, `playwright.config.ts`, `e2e/quality.spec.ts`, `vite.config.ts` (`coverage.thresholds`), `.github/workflows/deploy.yml`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
