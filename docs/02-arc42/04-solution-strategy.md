# 4. Solution Strategy

This section names the main technical choices and how each one serves a quality goal from [§1](01-introduction-and-goals.md).

| Goal or problem | Approach | Decision record |
|---|---|---|
| Privacy: data stays on the device | Build a static app with no server. Store history only in the browser. Remove Wi-Fi passwords before saving. | [ADR-0002](../04-adr/0002-static-client-only-app.md), [ADR-0005](../04-adr/0005-history-only-in-local-storage.md) |
| Draw 111 formats | Use the bwip-js library, which has a catalog of all formats. | [ADR-0004](../04-adr/0004-bwip-js-and-zxing-wasm.md) |
| Read codes in the browser | Use zxing-wasm, which is ZXing-C++ compiled to WebAssembly, and bundle its `.wasm` file. | [ADR-0004](../04-adr/0004-bwip-js-and-zxing-wasm.md) |
| Correctness: self-check every code | Draw the code, then scan the canvas with the same reader and compare the text. | [§6](06-runtime-view.md), [ADR-0004](../04-adr/0004-bwip-js-and-zxing-wasm.md) |
| Safety: handle scanned content safely | Only `http`, `https`, `mailto`, `tel` and `sms` become links. Other text is shown as text. Show warnings for deceptive links. | [§8](08-crosscutting-concepts.md), [ADR-0006](../04-adr/0006-bundle-reader-and-fonts-with-strict-csp.md) |
| Offline and installable | Precache all files with the PWA plugin, and update automatically. | [§7](07-deployment-view.md), [ADR-0003](../04-adr/0003-react-vite-typescript-stack.md) |
| Fast tests with real codes | Unit-test the logic in `src/lib/`. The tests draw and read codes for real with the WebAssembly reader in Node. End-to-end tests run on the production build. | [§5](05-building-block-view.md), [ADR-0007](../04-adr/0007-test-with-real-codes-and-a-browser-suite.md) |
| Four sections, one app | React screens with one state holder in `src/App.tsx`. Create and Batch stay mounted so work in progress is kept. | [ADR-0003](../04-adr/0003-react-vite-typescript-stack.md) |

## Structure choices

- **Layers:** screens in `src/App.tsx` and `src/features/`, plain logic in `src/lib/`, and shared components in `src/components/`. The screens call the logic. The logic does not call the screens.
- **Lazy loading:** the reader module loads on the first use of the Scan screen or the self-check (dynamic `import()` in `src/features/scan/ScanPanel.tsx` and `src/features/create/CreatePanel.tsx`). The README says the self-check loads it on first use as well.
- **Routing:** there is no router. The URL hash (`#create`, `#scan`, `#batch`, `#history`) selects the section.
- **No state library:** state uses React hooks. History is read and written through functions in `src/lib/history.ts`.

**Evidence:** `README.md`, `src/App.tsx`, `src/lib/history.ts`, `src/features/scan/ScanPanel.tsx`, `src/features/create/CreatePanel.tsx`, `src/lib/scanner.ts`
