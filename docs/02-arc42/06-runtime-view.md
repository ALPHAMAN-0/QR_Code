# 6. Runtime View

This section shows four scenarios from the code paths in `src/features/` and `src/lib/`. The participants use the C4 names from [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: Make a code and check it

The user types content. After 300 ms of no change, the app draws the code, reads it back with the same reader used by the Scan screen, and compares the text. Only a code that reads back as typed is marked as good. (`src/features/create/CreatePanel.tsx`, `src/lib/readback.ts`)

```mermaid
sequenceDiagram
    actor User as End user
    participant CS as Create Screen
    participant PB as Payload Builder
    participant R as Renderer
    participant RD as Reader
    participant RB as Read-back Checker
    participant HS as History Store

    User->>CS: Types content and picks a format
    CS->>PB: buildPayload with the content
    PB-->>CS: Text to encode
    CS->>R: renderSvg for the preview
    Note over CS: Waits 300 ms after the last change
    CS->>R: renderCanvas at the chosen size
    CS->>RD: Load reader on first use, then decodeImage
    RD-->>CS: Codes found in the canvas
    CS->>RB: verifyReadBack with input and results
    RB-->>CS: Match, different, unreadable or unsupported
    User->>CS: Download, copy, share or print
    CS->>HS: addHistory with the created entry
```

## Scenario 2: Scan a code from the camera

The camera runs a loop. Every 150 ms it draws a frame to a canvas (at most 960 px on the longest side) and reads it in fast mode. The first code found stops the camera and goes to the result card. (`src/features/scan/ScanPanel.tsx`, `src/features/scan/ResultCard.tsx`)

```mermaid
sequenceDiagram
    actor User as End user
    participant SS as Scan Screen
    participant Cam as Device Browser APIs
    participant RD as Reader
    participant CP as Content Parser
    participant HS as History Store

    User->>SS: Opens the Scan section
    SS->>Cam: getUserMedia with the chosen facing mode
    loop every 150 ms until a code is found
        SS->>RD: Video frame as pixels, then decodeImage in fast mode
        RD-->>SS: Codes found, possibly none
    end
    SS->>Cam: Stop the camera tracks
    SS->>HS: Save the first code as a scanned entry
    SS->>CP: parseContent on the text
    CP-->>SS: Typed result with safe actions
    SS-->>User: Result card with the actions and warnings
```

## Scenario 3: Scan an image file

An uploaded image can be up to 30 MB. The app decodes it in thorough mode, at up to 2400 px, so it can find up to 8 codes. Each found code is shown as its own card. (`src/features/scan/ScanPanel.tsx`, `src/lib/decode.ts`)

```mermaid
sequenceDiagram
    actor User as End user
    participant SS as Scan Screen
    participant RD as Reader
    participant CP as Content Parser

    User->>SS: Drops, picks or pastes an image
    SS->>SS: Reject a non-image file or one over 30 MB
    SS->>RD: Image as pixels, at up to 2400 px
    RD->>RD: decodeImage in thorough mode, rotated and inverted
    RD-->>SS: Up to 8 codes
    SS->>CP: parseContent for each code
    CP-->>SS: One typed result per code
    SS-->>User: One card per code, or tips to retry if none is found
```

## Scenario 4: Make a batch ZIP

The user pastes up to 500 lines. Each line is drawn as one code. Lines that cannot be drawn are listed with their line number, and the rest still go into the ZIP. The browser gets a turn every 20 codes, so the progress bar updates. (`src/features/batch/BatchPanel.tsx`, `src/lib/batch.ts`)

```mermaid
sequenceDiagram
    actor User as End user
    participant BS as Batch Screen
    participant BB as Batch Builder
    participant R as Renderer
    participant FE as File Exporter

    User->>BS: Pastes lines and picks a format
    BS->>BB: parseBatchLines with a limit of 500
    BB-->>BS: Values and a truncated flag
    loop each value
        BS->>BB: generateBatch with a render function
        BB->>R: Draw the code as PNG or SVG
        R-->>BB: Bytes, or an error for that line
    end
    BB-->>BS: Files and errors by line number
    BS->>BB: buildZip with the files
    BS->>FE: downloadBlob as a ZIP
    FE-->>User: ZIP file
```

**Evidence:** `src/features/create/CreatePanel.tsx`, `src/features/scan/ScanPanel.tsx`, `src/features/scan/ResultCard.tsx`, `src/features/batch/BatchPanel.tsx`, `src/lib/batch.ts`, `src/lib/decode.ts`, `src/lib/readback.ts`
