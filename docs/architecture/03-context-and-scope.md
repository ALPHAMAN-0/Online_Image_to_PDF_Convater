# 3. Context and scope

**Last updated:** 2026-12-05

## Business context

| Partner | Input to the system | Output from the system |
| --- | --- | --- |
| End user | Image files, PDF settings, a file name | A PDF file downloaded to the user's device |
| GitHub Pages (hosting) | Static files built by the deploy workflow | Serves the app over HTTPS to the browser |

The app has no accounts, no payments and no data sent back to the maintainers. The footer text in the app says "No uploads, no tracking, no cost."

## Technical context

The app has no server-side part. The only external system at run time is the browser. The only external system at build and deploy time is GitHub Actions, which runs the build and publishes to GitHub Pages.

```mermaid
flowchart LR
    user["End user"] -->|"drops images and sets options"| browser["Browser running the app"]
    browser -->|"downloads PDF file"| user
    host["GitHub Pages or Vercel"] -->|"serves static files"| browser
    ci["GitHub Actions deploy workflow"] -->|"publishes static out folder"| host
    repo["Source repository"] -->|"push to main"| ci
```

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

## External interfaces

| Interface | Direction | Detail |
| --- | --- | --- |
| Browser file input and drag and drop | In | Files from the user's device, read through the `File` API. |
| `localStorage` | In and out | Key `img2pdf:settings:v1`, holding JSON settings. |
| Browser download | Out | A `Blob` saved through a temporary link. |
| Build output folder named out | Out | Static files uploaded to GitHub Pages. |
