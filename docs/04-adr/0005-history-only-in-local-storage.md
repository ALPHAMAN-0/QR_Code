---
status: accepted
date: 2026-11-16
decision-makers: project maintainers
---

# Keep history only in the browser's local storage, with Wi-Fi passwords removed

## Context and Problem Statement

The app keeps a list of recent codes so that users can open them again. The product requirements say that history must stay on the device. A Wi-Fi code contains the network password, so saving it would expose that password to anyone who can read the browser profile. Where and how should the history be stored?

## Decision Drivers

* History must stay on the device.
* Wi-Fi passwords must never be written to storage.
* The stored data is small: a list of short entries.

## Considered Options

* Browser local storage, with the Wi-Fi password removed before saving
* No history
* IndexedDB

## Decision Outcome

Chosen option: "Browser local storage, with the Wi-Fi password removed before saving", because it keeps the list on the device with a small amount of code. `src/lib/history.ts` is the only module that reads or writes local storage. It keeps up to 100 entries (`HISTORY_LIMIT`) under one key. `redactSecrets` removes the password from any `WIFI:` text before the entry is saved. Turning history off also clears the stored entries.

### Consequences

* Good, because Wi-Fi passwords are never written to storage. `src/lib/review-fixes.test.ts` checks this for both made and scanned entries.
* Good, because every storage call is in one module, and each call is wrapped in try and catch.
* Bad, because other personal data, such as contact cards and calendar events, is stored as plain text in local storage.
* Bad, because local storage is not encrypted. Anyone who can read the browser profile can read the stored history.

### Confirmation

`src/lib/history.test.ts` covers the limit, removal, corrupted data and switching history off. `src/lib/review-fixes.test.ts` covers the password removal.

## Pros and Cons of the Options

### No history

* Good, because nothing is stored, so there are no privacy questions.
* Bad, because users cannot reopen recent codes, and the requirements ask for history.

### IndexedDB

* Good, because it has more room and a more structured store (inferred).
* Bad, because it is more code for a list of 100 short entries (inferred).

## More Information

The earliest git evidence is the first commit in the repository, which adds `src/lib/history.ts` on 2026-11-16. The original decision date is unknown.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/lib/history.ts`, `src/lib/history.test.ts`, `src/lib/review-fixes.test.ts`, `src/features/history/HistoryPanel.tsx`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
