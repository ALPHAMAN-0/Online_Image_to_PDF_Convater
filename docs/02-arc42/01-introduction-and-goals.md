# 1. Introduction and goals

The app turns a set of photos, scans or screenshots into one PDF. It runs entirely in the user's browser, and images are not uploaded to any server.

## Requirements overview

- Add images by drag and drop or by clicking. The accepted types are JPG, PNG, WEBP, GIF and BMP, up to 25 MB per file ([FR-01](../05-rtm/README.md)).
- See a thumbnail grid with page number, file name and size, plus the image count and the combined size ([FR-03](../05-rtm/README.md)).
- Reorder images by drag and drop or by keyboard. The order is the page order in the PDF ([FR-04](../05-rtm/README.md)).
- Remove one image or clear the whole list ([FR-05](../05-rtm/README.md)).
- Set the PDF options: page size, orientation, margin, image fit and quality ([FR-06](../05-rtm/README.md) to [FR-10](../05-rtm/README.md)).
- Give the PDF a file name. Unsafe characters are replaced ([FR-13](../05-rtm/README.md)).
- Watch a progress bar during generation, then receive an automatic download ([FR-12](../05-rtm/README.md), [FR-14](../05-rtm/README.md)).
- Keep the settings in the browser's `localStorage` ([FR-15](../05-rtm/README.md)).
- Use a light, dark or system theme ([FR-16](../05-rtm/README.md)).

The full list, with IDs, status and tests, is in the [RTM](../05-rtm/README.md).

Source: [README.md](../../README.md), section Overview and Features.

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Privacy (ISO 25010: security) | The core promise is that files never leave the device. The README and the app say so. | [NFR-01](../05-rtm/README.md) |
| 2 | Usability | The whole flow (add, order, set options, download) fits on one page. Keyboard and screen reader support are part of the design. | [NFR-02](../05-rtm/README.md), [NFR-03](../05-rtm/README.md) |
| 3 | Output quality with reasonable file size (performance efficiency) | Quality presets control the JPEG quality and the longest edge. This is `(inferred)` from the constants file. | [FR-10](../05-rtm/README.md) |
| 4 | Portability | The app is a static site. It can be hosted for free on GitHub Pages or Vercel. | [NFR-05](../05-rtm/README.md) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| End user | Converts images to a PDF quickly and privately, without an account. |
| Maintainer | Keeps the app simple, static and free to host, and keeps the deploy working. |
| Contributor | Changes the PDF options and upload rules through the constants file, as the README describes. |

The repository names no other stakeholders.

**Evidence:** `README.md`, `lib/constants.ts`, `components/footer.tsx`, `components/empty-state.tsx`.
