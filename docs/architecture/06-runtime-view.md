# 6. Runtime View

Four scenarios are shown. They come from the code paths in `src/features/` and `src/lib/`.

## Scenario 1: Make a code and check it

The user types content. After 300 ms of no change, the app draws the code, reads it back with the same reader used by the Scan screen, and compares the text. Only a code that reads back as typed is marked as good. (`src/features/create/CreatePanel.tsx`, `src/lib/readback.ts`)

```mermaid
sequenceDiagram
    actor User
    participant Form as CreatePanel
    participant Pay as payloads.ts
    participant Draw as render.ts
    participant Read as scanner.ts and decode.ts
    participant Check as readback.ts
    participant Hist as history.ts

    User->>Form: Types content and picks a format
    Form->>Pay: buildPayload with the content
    Pay-->>Form: Text to encode
    Form->>Draw: renderSvg for the preview
    Note over Form: Waits 300 ms after the last change
    Form->>Draw: renderCanvas at the spec size
    Form->>Read: Load reader on first use, then decodeImage
    Read-->>Form: Codes found in the canvas
    Form->>Check: verifyReadBack with input and results
    Check-->>Form: Good, different, or not readable
    User->>Form: Download, copy, share or print
    Form->>Hist: addHistory with the created entry
```

## Scenario 2: Scan a code from the camera

The camera runs a loop. Every 150 ms it draws a frame to a canvas (at most 960 px on the longest side) and reads it in fast mode. The first code found stops the camera and goes to the result card. (`src/features/scan/ScanPanel.tsx`, `src/features/scan/ResultCard.tsx`)

```mermaid
sequenceDiagram
    actor User
    participant Scan as ScanPanel
    participant Cam as Camera stream
    participant Read as scanner.ts and decode.ts
    participant Card as ResultCard
    participant Parse as parse.ts
    participant Hist as history.ts

    User->>Scan: Opens the Scan section
    Scan->>Cam: getUserMedia with facingMode
    loop every 150 ms until a code is found
        Scan->>Read: pixelsFrom video frame, then decodeImage in fast mode
        Read-->>Scan: Codes found, possibly none
    end
    Scan->>Cam: Stop the camera tracks
    Scan->>Hist: onScanned with the code text
    Scan->>Card: Show the first code
    Card->>Parse: parseContent on the text
    Parse-->>Card: Typed result with safe actions
```

## Scenario 3: Scan an image file

An uploaded image can be up to 30 MB. The app decodes it in thorough mode, at up to 2400 px, so it can find up to 8 codes. Each found code is shown as its own card. (`src/features/scan/ScanPanel.tsx`, `src/lib/decode.ts`)

```mermaid
sequenceDiagram
    actor User
    participant Scan as ScanPanel
    participant Read as scanner.ts and decode.ts
    participant Card as ResultCard

    User->>Scan: Drops, picks or pastes an image
    Scan->>Scan: Reject a non-image file or one over 30 MB
    Scan->>Read: pixelsFrom image at up to 2400 px
    Read->>Read: decodeImage in thorough mode, rotated and inverted
    Read-->>Scan: Up to 8 codes
    Scan->>Card: One card per code
    Note over Scan,Card: No code found shows tips to retry
```

## Scenario 4: Make a batch ZIP

The user pastes up to 500 lines. Each line is drawn as one code. Lines that cannot be drawn are listed with their line number, and the rest still go into the ZIP. The browser gets a turn every 20 codes so the progress bar updates. (`src/features/batch/BatchPanel.tsx`, `src/lib/batch.ts`)

```mermaid
sequenceDiagram
    actor User
    participant Panel as BatchPanel
    participant Batch as batch.ts
    participant Draw as render.ts
    participant Files as files.ts

    User->>Panel: Pastes lines and picks a format
    Panel->>Batch: parseBatchLines with a limit of 500
    Batch-->>Panel: Values and a truncated flag
    loop each value
        Panel->>Batch: generateBatch with a render function
        Batch->>Draw: Draw the code as PNG or SVG
        Draw-->>Batch: Bytes, or an error for that line
    end
    Batch-->>Panel: Files and errors by line number
    Panel->>Batch: buildZip with the files
    Panel->>Files: downloadBlob as a ZIP
```
