# 6. Runtime view

Three scenarios cover the main runtime behaviour. All of them run in the browser, and the participant names match the [C4 Level 3](../03-c4-model/03-component.md) names.

## Scenario 1: add images

The user drops files on the uploader or picks them with the file dialog. The uploader filters them. The hook checks each accepted file again, creates a preview URL and adds it to the list.

```mermaid
sequenceDiagram
    actor U as End user
    participant Up as Image Uploader
    participant Hook as useImageUpload
    participant Grid as Image Grid
    U->>Up: Drop files or pick files
    Up->>Up: react-dropzone filters by type and size
    Up->>Hook: addFiles with accepted files
    loop Each file
        Hook->>Hook: Check type and 25 MB limit again
        Hook->>Hook: Create preview URL and id
    end
    Hook-->>Grid: Updated image list and total size
    Hook-->>U: Toast with the number of images added
```

Points to note:

- The uploader and the hook both check the type and the size. The hook's own rejection toast is not reached for files dropped on the zone, because react-dropzone passes only accepted files to the handler (see [R-05](11-risks-and-technical-debt.md)).
- Each preview is a blob URL created with `URL.createObjectURL` and released when the image is removed or the list is cleared.

**Evidence:** `components/image-uploader.tsx`, `hooks/use-image-upload.ts`.

## Scenario 2: generate a PDF

This is the main flow. The user clicks Generate PDF. Each image is prepared in turn, one page is added per image, and the PDF is downloaded.

```mermaid
sequenceDiagram
    actor U as End user
    participant Bar as Generate Bar
    participant Gen as usePdfGenerator
    participant PDF as PDF Generator
    participant Img as Image Utilities
    U->>Bar: Click Generate PDF
    Bar->>Gen: generate with images and settings
    Gen->>PDF: generatePdf with images, settings and progress callback
    loop Each image in list order
        PDF->>Img: Prepare image with quality setting
        Img->>Img: Read EXIF orientation with exifr
        Img->>Img: Draw corrected and resized image on canvas
        Img-->>PDF: JPEG data URL with pixel size
        PDF->>PDF: Compute page size and place image
        PDF-->>Gen: Progress ratio, current page and total
        Gen-->>U: Progress text, Processing page X of Y
    end
    PDF-->>Gen: PDF Blob
    Gen->>Gen: Sanitise file name and download the Blob
    Gen-->>U: Success toast
```

Points to note:

- The list is passed in when the run starts. Changes made during a run do not affect it.
- The settings and the uploader are disabled while a run is in progress (`disabled={isGenerating}` in the page).
- If generation fails, the hook shows an error toast and logs the error with `console.error`.
- If the run is aborted, nothing is shown. The abort signal is checked before each image. The Cancel function in the hook is not wired to any control in the page (see [R-08](11-risks-and-technical-debt.md)).

**Evidence:** `components/generate-bar.tsx`, `hooks/use-pdf-generator.ts`, `lib/pdf-generator.ts`, `lib/image-utils.ts`, `app/page.tsx`.

## Scenario 3: settings load and save

Settings are read from `localStorage` after the first render. This avoids a mismatch between server and client output. Every later change is written back.

```mermaid
sequenceDiagram
    participant Page as Home Page
    participant Set as usePdfSettings
    participant LS as Local Storage
    Page->>Set: Mount with default settings
    Set->>LS: Read key img2pdf:settings:v1
    LS-->>Set: Saved JSON or nothing
    Set->>Set: Merge saved values over defaults
    Set->>LS: Write settings after every change
```

If the stored value cannot be parsed, the defaults are used. If storage is not available, writes are ignored. Stored values are merged without a check of each value (see [R-06](11-risks-and-technical-debt.md)).

**Evidence:** `hooks/use-pdf-settings.ts`, `lib/constants.ts`.
