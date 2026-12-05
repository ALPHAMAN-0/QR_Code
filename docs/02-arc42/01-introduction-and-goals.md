# 1. Introduction and Goals

This section says what QR Studio is for, which features it has, which quality goals guide its design, and who cares about it.

## Purpose

QR Studio makes and reads QR codes and barcodes in the browser. It draws 111 formats and reads 54 of them. It works offline after the first visit and can be installed like an app. Nothing the user makes or scans leaves the device.

## Key features

- **Create:** make one code from a link, text, Wi-Fi login, contact card, email, phone number, SMS, map location or calendar event, or pick any of the 111 formats. Style it, check it with a built-in read-back, then download, copy, share or print it.
- **Scan:** read codes from the live camera, an image file, drag and drop or a pasted screenshot. Find up to 8 codes in one image. Show the content with safe actions.
- **Batch:** turn up to 500 lines into a ZIP of PNG or SVG files.
- **History:** keep the newest 100 codes on the device only. Turn it off or clear it at any time.

The full list of requirements, with IDs, status and tests, is in the [traceability matrix](../05-rtm/README.md). It has 19 functional requirements (FR) and 9 non-functional requirements (NFR).

## Quality goals

| Priority | Quality (ISO 25010) | Goal | Motivation | Requirement |
|---|---|---|---|---|
| 1 | Security (confidentiality) | **Privacy:** no user data leaves the device | The PRD and the README put privacy first (Motivation from the source documents) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Functional correctness | **Correctness:** every generated code reads back as typed | The product promise is that a printed code works (inferred from the README self-check feature) | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Security (integrity) | **Safety:** scanned content is untrusted and never runs | A scanned code can hold any text (README, Scanned content is untrusted) | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Reliability | **Offline use:** the app works after the first visit | The PRD success metrics and the README | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Usability (accessibility) | **Accessibility:** WCAG 2.2 AA with keyboard use | The PRD success metrics | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

The quality scenarios that test these goals are in [§10](10-quality-requirements.md).

## Stakeholders

| Role | Expectation |
|---|---|
| Maintainer | Build, test and publish the app. The PRD names the owner as the primary user. |
| End user | Make and scan codes on a phone or a laptop, often by opening a shared link. |
| Reviewer or contributor | Needs the docs, ADRs and tests to change the code safely. |

The PRD lists these as out of scope: accounts, cloud sync, dynamic QR codes, scan analytics, and native app-store builds.

**Evidence:** `README.md`, `package.json` (description), `.claude/prds/qr-studio.prd.md`, `src/lib/symbologies.ts`, `src/lib/decode.ts`
