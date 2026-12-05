# ADR-0005: Keep history only in the browser's local storage, with Wi-Fi passwords removed

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date of the earliest evidence is unknown.

## Context
The app keeps a list of recent codes so users can open them again. The PRD says history must be stored only on the device. A Wi-Fi code contains the network password, so saving it would expose that password to anyone with access to the browser profile. `src/lib/history.ts` is the only module that touches local storage.

## Decision
We store up to 100 recent entries in `localStorage` under one key. `redactSecrets` removes the password from any `WIFI:` text before it is saved. Users can turn history off, and turning it off also clears the stored entries.

## Alternatives Considered
### Alternative 1: Keep no history
- **Pros**: Nothing stored and no privacy questions.
- **Cons**: Users cannot reopen recent codes, which the PRD lists as scope.
- **Why not**: The PRD asks for history.

### Alternative 2: Store history in IndexedDB
- **Pros**: More room for data and a more structured store.
- **Cons**: More code for a list of 100 short entries.
- **Why not**: (inferred) The repo does not say. The stored data is small.

## Consequences
### Positive
- Wi-Fi passwords are never written to storage. The tests in `src/lib/review-fixes.test.ts` check this.
- All storage calls sit in one module, and each one is wrapped in try and catch.

### Negative
- Other personal data, such as contact cards and calendar events, is stored as plain text in local storage.

### Risks
- Anyone with access to the browser profile can read the stored history, because local storage is not encrypted. The footer text says only that nothing is uploaded.
