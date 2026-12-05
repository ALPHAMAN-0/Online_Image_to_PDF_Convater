# 8. Crosscutting concepts

These concepts apply across the app. Each one names the code it is based on.

## Authentication and authorisation

Not applicable: the app has no accounts, no login and no server-side access rules. Anyone who opens the page can use it.

## Security and privacy

- Files are read with the browser `File` API and processed in memory. The reviewed application files make no network call. A search of `app/`, `components/`, `hooks/` and `lib/` found no `fetch`, XMLHttpRequest, WebSocket, `eval` or dynamically created script. The one outbound link is the footer's external link to GitHub (`components/footer.tsx`), which is a plain link that the user clicks. The shadcn/ui primitives were not reviewed line by line.
- The repository history contains injected code that was removed in two commits in late 2026. See [R-13](11-risks-and-technical-debt.md). The current tree was checked for the same patterns, and none was found in the application files.
- Object URLs are created for previews and for the canvas work. They are released after use. See the memory section below.
- The footer and the empty state both state that files stay on the device. This is a product promise backed by the architecture (see [ADR-0003](../04-adr/0003-client-side-only-processing.md)).
- The file name is cleaned before it is used for download. Characters `\ / : * ? " < > |` are replaced with an underscore, and a trailing `.pdf` is removed before the extension is added again. An empty name becomes `images` (`lib/format.ts`).
- The type check uses the MIME type that the browser reports. The app does not check the file content. This is a usability check, not a security boundary, because the work stays in the user's own browser.

## Validation

| Rule | Value | Where |
|------|-------|-------|
| Accepted types | JPEG, PNG, WEBP, GIF, BMP (by MIME type) | `ACCEPTED_MIME_TYPES` in `lib/constants.ts` |
| Maximum size per file | 25 MB (`MAX_FILE_SIZE_BYTES`) | `lib/constants.ts`, checked in `hooks/use-image-upload.ts` and by the uploader |
| Maximum total size | None is set | Not applicable: no total limit in the code. |
| Settings values | Typed as unions in `types/index.ts`. Stored values are merged over defaults when loaded, without a check of each value. | `hooks/use-pdf-settings.ts` |

## Error handling

- Upload errors: a toast lists up to three rejected files with the reason, then "and N more". This covers files that reach the hook (see [R-05](11-risks-and-technical-debt.md)).
- Generation errors: a toast shows "PDF generation failed" with the error message. The full error is written to the console.
- Image decoding errors: the image loader rejects with "Failed to decode image" and the file name.
- Storage errors on load or save: caught and ignored. The defaults are used.
- Cancellation: a generation run that is aborted returns without a message.

## Logging and monitoring

- The only logging is `console.error` in the generation hook. There is no analytics, no error reporting service and no logging library.

## Persistence

- PDF settings are stored in `localStorage` under the key `img2pdf:settings:v1` (`lib/constants.ts`). The key includes a version suffix, so a future change of shape can use a new key.
- Images are not persisted. A page reload clears the list.

## Memory management

- Each uploaded image gets an object URL for its thumbnail. The URL is released when the image is removed, when the list is cleared and when the page unmounts.
- Each image is decoded, drawn on a canvas and encoded as a JPEG data URL. The data URL is passed to jsPDF, which keeps the image data in the document while it is built (inferred from the `addImage` call).
- The download URL of the PDF is released after one second.

## Image processing

- EXIF orientation is read for JPEG files only. Other formats are treated as orientation 1.
- Images are resized so the longest edge is at most the value of the quality preset (1400, 2000 or 3000 pixels). Images smaller than the cap are not enlarged.
- Output is always JPEG, at a quality factor of 0.55, 0.78 or 0.92.

## Theming

- Light, dark and system themes come from `next-themes`. The theme provider is set up in `app/layout.tsx`, with the system theme as the default.
- Colours are CSS variables defined in `app/globals.css`.

## Accessibility

- The uploader has an ARIA label and a keyboard handler: Enter or Space opens the file dialog. The reorder handle and the remove button are labelled with the file name.
- Keyboard users can reorder with the keyboard sensor of dnd-kit.
- The progress area uses a live region with the polite setting.

## Internationalisation

Not applicable: the interface text is English only and is written in the components. No translation library is used.

## Layout and responsiveness

- The grid shows 2, 3, 4 or 5 columns depending on the screen width. The settings panel sits beside the list on large screens and below it on small screens.

**Evidence:** `lib/format.ts`, `lib/constants.ts`, `lib/image-utils.ts`, `hooks/use-image-upload.ts`, `hooks/use-pdf-generator.ts`, `hooks/use-pdf-settings.ts`, `components/image-uploader.tsx`, `components/image-grid.tsx`, `components/footer.tsx`, `app/layout.tsx`.
