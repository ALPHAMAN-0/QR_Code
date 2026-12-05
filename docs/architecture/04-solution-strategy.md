# 4. Solution Strategy

| Goal | Strategy | Decision record |
|---|---|---|
| Privacy: data stays on the device | Build a static app with no server. Store history only in the browser. Remove Wi-Fi passwords before saving. | [ADR-0002](../adr/0002-static-client-only-app.md), [ADR-0005](../adr/0005-history-only-in-local-storage.md) |
| Draw 111 formats | Use the bwip-js library, which has a catalog of all formats. | [ADR-0004](../adr/0004-bwip-js-and-zxing-wasm.md) |
| Read codes in the browser | Use zxing-wasm, which is ZXing-C++ compiled to WebAssembly, and bundle its `.wasm` file. | [ADR-0004](../adr/0004-bwip-js-and-zxing-wasm.md) |
| Self-check every code | Draw the code, then scan the canvas with the same reader and compare the text. | [§6](06-runtime-view.md), [ADR-0004](../adr/0004-bwip-js-and-zxing-wasm.md) |
| Safe handling of scanned content | Only `http`, `https`, `mailto`, `tel` and `sms` become links. Other text is shown as text. Show warnings for deceptive links. | [§8](08-crosscutting-concepts.md), [ADR-0006](../adr/0006-bundle-reader-and-fonts-with-strict-csp.md) |
| Offline and installable | Precache all files with the PWA plugin, and update automatically. | [§7](07-deployment-view.md), [ADR-0003](../adr/0003-react-vite-typescript-stack.md) |
| Fast tests with real codes | Unit-test the logic in `src/lib/`. The tests draw and read codes for real with the WebAssembly reader in Node. | [§5](05-building-block-view.md), `src/test/zxing-node.ts` |
| Four sections, one app | React screens with one state holder in `src/App.tsx`. Create and Batch stay mounted so work in progress is kept. | [ADR-0003](../adr/0003-react-vite-typescript-stack.md) |

## Structure choices

- **Layers:** screens in `src/App.tsx` and `src/features/`, plain logic in `src/lib/`, and shared components in `src/components/`. The screens call the logic. The logic does not call the screens.
- **Lazy loading:** the scanner module loads on the first use of the Scan screen (`src/features/scan/ScanPanel.tsx`, dynamic `import()`). The README says the self-check also loads it on first use.
- **Routing:** there is no router. The URL hash (`#create`, `#scan`, `#batch`, `#history`) selects the section.
- **No state library:** state uses React hooks. History is read and written through functions in `src/lib/history.ts`.
