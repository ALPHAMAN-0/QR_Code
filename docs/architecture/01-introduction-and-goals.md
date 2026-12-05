# 1. Introduction and Goals

**Last reviewed:** 2026-12-05

## Purpose

QR Studio makes and reads QR codes and barcodes in the browser. It draws 111 formats and reads 54 of them. It works offline after the first visit and can be installed like an app. Nothing the user makes or scans leaves the device. Sources: `README.md`, `package.json` (description), `.claude/prds/qr-studio.prd.md`.

## Key features

- **Create:** make one code from a link, text, Wi-Fi login, contact card, email, phone number, SMS, map location or calendar event, or pick any of the 111 formats. Style it, check it with a built-in read-back, then download, copy, share or print it.
- **Scan:** read codes from the live camera, an image file, drag and drop or a pasted screenshot. Find up to 8 codes in one image. Show the content with safe actions.
- **Batch:** turn up to 500 lines into a ZIP of PNG or SVG files.
- **History:** keep the newest 100 codes on the device only. Turn it off or clear it at any time.

## Top quality goals

| Priority | Goal | Where it shows |
|---|---|---|
| 1 | **Privacy:** no user data leaves the device | [§8](08-crosscutting-concepts.md), [§10](10-quality-requirements.md) |
| 2 | **Correctness:** every generated code reads back as typed | [§6](06-runtime-view.md), [§10](10-quality-requirements.md) |
| 3 | **Safety:** scanned content is untrusted and never runs | [§8](08-crosscutting-concepts.md), [ADR-0006](../adr/0006-bundle-reader-and-fonts-with-strict-csp.md) |
| 4 | **Offline use:** the app works after the first visit | [§7](07-deployment-view.md), [§10](10-quality-requirements.md) |
| 5 | **Accessibility:** WCAG 2.2 AA with keyboard use | [§10](10-quality-requirements.md) |

## Stakeholders

| Role | Interest |
|---|---|
| Repository owner and maintainers | Build, test and publish the app. The PRD names the owner as the primary user. |
| End users | Make and scan codes on a phone or a laptop, often by opening a shared link. |
| Reviewers and contributors | Need the docs, ADRs and tests to change the code safely. |

The PRD lists these as out of scope: accounts, cloud sync, dynamic QR codes, scan analytics, and native app-store builds.
