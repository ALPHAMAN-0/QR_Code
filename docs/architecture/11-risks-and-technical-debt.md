# 11. Risks and Technical Debt

Each item was seen in the code, the config or the PRD. Items marked (inferred) are judgments from reading the code, not observed failures.

| ID | Risk or debt | Evidence | Suggested mitigation |
|---|---|---|---|
| R-01 | Stored history is plain text. Contact cards and calendar events are kept in `localStorage` without encryption. Only Wi-Fi passwords are removed. | `src/lib/history.ts` (`redactSecrets` handles only `WIFI:`) | Consider removing sensitive fields from more types, or offering a clear history option on save. Record the decision in a new ADR. |
| R-02 | Browser support beyond Chromium is not automated. The PRD asks for a manual check on Chrome, Safari, Firefox and Edge, on Android and iOS. | `README.md` (Tests), `e2e/` runs in Chromium, `.claude/prds/qr-studio.prd.md` | Add a second browser engine to Playwright, or write a manual checklist with dates. |
| R-03 | The single bundle is large. bwip-js ships all 111 formats in one module, and the build raises the chunk size limit to 1400 KB. | `vite.config.ts` (`chunkSizeWarningLimit`, comment) | Watch the bundle size on each release. Consider splitting the drawing code if a smaller set of formats is enough. |
| R-04 | Only 54 of 111 formats can be read back. The other 57 are drawn to the spec but not checked. | `README.md` (Supported formats), `DECODER_FORMATS` in `src/lib/symbologies.ts` | Document this limit in the UI, as the app already does. Add a reader when a suitable one exists. |
| R-05 | The PNG and canvas drawing path is tested only in the browser suite, not in unit tests. | `.claude/tdd/qr-studio.tdd.md` (known gaps), `src/lib/render.ts` | Keep the Playwright download tests in CI. Add unit tests for the canvas helpers where possible. |
| R-06 | Third-party code is a supply-chain risk: bwip-js, zxing-wasm, fflate and the tool chain. | `package.json`, `.claude/plans/qr-studio.plan.md` (risks) | Keep exact pins, `npm ci --ignore-scripts`, SHA-pinned Actions and the 14-day Dependabot cooldown. Review lock file changes. |
| R-07 | The Content Security Policy is only in production builds. Development runs without it. | `vite.config.ts` (`apply: 'build'`) | Check the policy in `npm run preview` and the e2e tests, which already run on the production build. |
| R-08 | Batch and scanning work runs in the browser's main thread (inferred). Large batches can slow the page, even with the yields in `generateBatch`. | `src/lib/batch.ts`, `src/features/batch/BatchPanel.tsx` (inferred from the code) | Measure on a phone with 500 lines. Move drawing to a worker if the page stalls. |
| R-09 | The custom domain question is still open. | `.claude/prds/qr-studio.prd.md` (Open Questions) | Owner decision. Record the outcome in an ADR. |
| R-10 | Only the `main` branch is deployed. There are no preview deployments for pull requests. | `.github/workflows/deploy.yml` | Accept as is, or add a preview environment and record it in an ADR. |
| R-11 | Planning files in `.claude/` are part of the repo. They can drift from the code. | `.claude/prds/`, `.claude/plans/`, `.claude/tdd/` | Treat them as history. Use this `docs/` set as the current description. |
