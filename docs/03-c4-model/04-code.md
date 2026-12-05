# C4 Level 4: Code view, core data types

This diagram shows the core data types in `src/lib` and how they relate. The app has no ORM and no database schema, so only the types that carry data between the logic modules are shown. It is for developers.

```mermaid
classDiagram
    class HistoryEntry {
        +string id
        +string kind
        +string format
        +string symbology
        +string text
        +number createdAt
    }
    class Symbology {
        +string id
        +string name
        +CategoryId category
        +string sample
        +string decoderFormat
        +boolean showsText
    }
    class DecodedCode {
        +string format
        +string label
        +string text
    }
    class ReadBack {
        <<union>>
        match
        different
        unreadable
        unsupported
    }
    class Content {
        <<union>>
        text, url, wifi, contact, email
        phone, sms, location, event
    }
    Content ..> HistoryEntry : text saved as
    Symbology ..> ReadBack : no decoder means unsupported
    DecodedCode ..> ReadBack : compared by verifyReadBack
    HistoryEntry --> Symbology : symbology id, optional
```

## Elements

| Element | Type | Source | Meaning |
|---------|------|--------|---------|
| `HistoryEntry` | Interface | `src/lib/history.ts` | One saved code. `kind` is `created` or `scanned`. `symbology` is set for created codes, so they can be reopened in Create. `text` has Wi-Fi passwords removed |
| `Symbology` | Interface | `src/lib/symbologies.ts` | One of the 111 formats. `decoderFormat` is set only for the 54 formats the reader supports |
| `DecodedCode` | Interface | `src/lib/readback.ts` | One code found in an image, with its format, label and text |
| `ReadBack` | Union type | `src/lib/readback.ts` | The self-check verdict: `match`, `different`, `unreadable` or `unsupported` |
| `Content` | Union type | `src/lib/payloads.ts` | The typed input for each QR content type. `buildPayload` turns it into the text that is encoded |

## Relationships

| From | To | Description | Notes |
|------|----|-------------|-------|
| Content | HistoryEntry | The encoded text is saved as the entry's `text` | `redactSecrets` runs before the save |
| Symbology | ReadBack | Formats without a `decoderFormat` return `unsupported` | `verifyReadBack` in `src/lib/readback.ts` |
| DecodedCode | ReadBack | The read codes are compared with the typed text | `verifyReadBack` |
| HistoryEntry | Symbology | The `symbology` id reopens the format in Create | Created entries only |

**Evidence:** `src/lib/history.ts`, `src/lib/symbologies.ts`, `src/lib/readback.ts`, `src/lib/payloads.ts`
