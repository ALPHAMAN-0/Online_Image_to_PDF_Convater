# 1. Introduction and goals

**Last updated:** 2026-12-05

## Purpose

The app turns a set of photos, scans or screenshots into one PDF. It runs entirely in the user's browser. Images are not uploaded to any server. The README describes the target user as someone who needs to bundle receipts, scanned pages or phone photos into a PDF and does not want to send private files to an online converter.

## Key features

- Upload by drag and drop or by clicking. Accepted types are JPG, PNG, WEBP, GIF and BMP, up to 25 MB per file.
- Thumbnail grid with page number, file name and size. The grid shows the image count and the combined size.
- Reorder images by drag and drop or keyboard. The order is the page order in the PDF.
- Remove one image or clear the whole list.
- PDF settings: page size, orientation, margin, image fit and quality.
- A custom file name, with unsafe characters replaced.
- Progress bar during generation, then an automatic download.
- Settings are saved in the browser's `localStorage`.
- Light, dark and system theme.

Source: [README.md](../../README.md), section Features.

## Top quality goals

| Priority | Goal | Why it matters here |
| --- | --- | --- |
| 1 | Privacy | The core promise is that files never leave the device. See [NFR-01](../requirements/traceability-matrix.md). |
| 2 | Usability | The whole flow (add, order, set options, download) fits on one page. |
| 3 | Output quality with reasonable file size | Quality presets control JPEG quality and the longest edge. |
| 4 | Portability | The app is a static site. It can be hosted for free. |

## Stakeholders

| Role | Interest |
| --- | --- |
| End users | Convert images to PDF quickly and privately. |
| Repository maintainers (listed as the author in the README) | Keep the app simple, static and free to host. |
| Contributors | Change PDF options and upload rules through the constants file, as the README describes. |

The repository does not name other stakeholders, so none are listed.
