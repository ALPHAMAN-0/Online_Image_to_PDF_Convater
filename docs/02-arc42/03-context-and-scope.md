# 3. Context and scope

This section lists the partners and interfaces of the converter. The diagram is in [C4 Level 1: System context](../03-c4-model/01-system-context.md).

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| End user | Image files, PDF settings and a file name | A PDF file downloaded to the user's device |
| GitHub Pages (hosting) | Static files built by the deploy workflow | Serves the app over HTTPS to the browser |

The app has no accounts, no payments and no data sent back to the maintainers. The footer text in the app says "No uploads, no tracking, no cost."

## Technical context

The app has no server-side part. The only system at run time is the browser. The systems at build and deploy time are GitHub Actions, which runs the build and publishes to GitHub Pages, and optionally Vercel.

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser file input and drag and drop | `File` API | In: files from the user's device |
| `localStorage` | JSON under the key `img2pdf:settings:v1` | In and out, in the browser |
| Browser download | `Blob` saved through a temporary link | Out: the PDF file |
| Static build output `out` | HTML, JavaScript and CSS files | Out: uploaded to GitHub Pages by the deploy workflow |

## Scope

**In scope**

- Upload, validation, ordering and removal of image files in the browser.
- Image decoding, EXIF orientation, resizing and JPEG re-encoding in the browser.
- PDF building with jsPDF and download of the result.
- Saving PDF settings in `localStorage`.
- Static build and publish to GitHub Pages.

**Out of scope (not present in the code)**

- Server-side conversion, storage or accounts.
- Editing PDFs, OCR, merging existing PDFs, or other file types as input.
- Any analytics or telemetry code. None is present in the source files.

**Evidence:** `README.md`, `components/footer.tsx`, `hooks/use-pdf-settings.ts`, `lib/constants.ts`, `.github/workflows/deploy.yml`.
