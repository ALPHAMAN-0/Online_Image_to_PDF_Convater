# 6. Runtime view

**Last updated:** 2026-12-05

Three scenarios cover the main runtime behaviour. All of them run in the browser.

## Scenario 1: add images

The user drops files on the uploader or picks them with the file dialog. The uploader filters them. The hook checks each accepted file again, creates a preview URL and adds it to the list.

```mermaid
sequenceDiagram
    actor U as User
    participant Up as ImageUploader
    participant Hook as useImageUpload
    participant Grid as ImageGrid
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

Source: [components/image-uploader.tsx](../../components/image-uploader.tsx), [hooks/use-image-upload.ts](../../hooks/use-image-upload.ts).

## Scenario 2: generate a PDF

This is the main flow. The user clicks Generate PDF. Each image is prepared in turn, one page is added per image, and the PDF is downloaded.

```mermaid
sequenceDiagram
    actor U as User
    participant Bar as GenerateBar
    participant Gen as usePdfGenerator
    participant PDF as generatePdf
    participant Img as prepareImageForPdf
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
        Gen-->>U: Progress bar text Processing page X of Y
    end
    PDF-->>Gen: PDF Blob
    Gen->>Gen: Sanitise file name and download the Blob
    Gen-->>U: Success toast
```

If the user changes the list while a run is in progress, the run is not affected because the list is passed in when the run starts. The UI disables the settings and the uploader while generation runs. If generation fails, the hook shows an error toast and logs the error to the console. If the run is aborted, nothing is shown.

Source: [components/generate-bar.tsx](../../components/generate-bar.tsx), [hooks/use-pdf-generator.ts](../../hooks/use-pdf-generator.ts), [lib/pdf-generator.ts](../../lib/pdf-generator.ts), [lib/image-utils.ts](../../lib/image-utils.ts).

## Scenario 3: settings load and save

Settings are read from `localStorage` after the first render. This avoids a mismatch between server and client output. Every later change is written back.

```mermaid
sequenceDiagram
    participant Page as HomePage
    participant Set as usePdfSettings
    participant LS as localStorage
    Page->>Set: Mount with default settings
    Set->>LS: Read key img2pdf settings v1
    LS-->>Set: Saved JSON or nothing
    Set->>Set: Merge saved values over defaults
    Set->>LS: Write settings after every change
```

If the stored value cannot be parsed, the defaults are used. If storage is not available, writes are ignored.

Source: [hooks/use-pdf-settings.ts](../../hooks/use-pdf-settings.ts), [lib/constants.ts](../../lib/constants.ts).
