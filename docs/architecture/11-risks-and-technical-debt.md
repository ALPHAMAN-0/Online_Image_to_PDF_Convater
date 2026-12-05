# 11. Risks and technical debt

**Last updated:** 2026-12-05

Each risk below comes from reading the code. Items marked (inferred) depend on browser or library behaviour that the repository does not show. They need checking.

| ID | Risk or debt | Evidence | Suggested mitigation |
| --- | --- | --- | --- |
| R-01 | Possible double rotation of JPEG photos (inferred). The code rotates each JPEG by its EXIF orientation itself. Modern browsers may also apply EXIF orientation when they decode an image, so a photo could be turned twice. | [lib/image-utils.ts](../../lib/image-utils.ts) reads the orientation and draws with a transform. No browser-specific setting is used. | Test with sample phone photos in portrait. If they are wrong, decode with the browser's own orientation option or stop applying the manual transform. Add a test with fixed sample images. |
| R-02 | Memory use grows with the number of images (inferred). Every image is decoded, encoded as a data URL and kept until the PDF is built. There is a 25 MB limit per file but no total limit. | [lib/pdf-generator.ts](../../lib/pdf-generator.ts), [lib/constants.ts](../../lib/constants.ts) | Add a total size limit, or write each page to the PDF and release its data before the next one. |
| R-03 | All image work runs on the main thread. Large batches can make the page unresponsive. | [hooks/use-pdf-generator.ts](../../hooks/use-pdf-generator.ts) calls `generatePdf` directly. | Move decoding and encoding to a Web Worker, or use `OffscreenCanvas` where it is supported. |
| R-04 | No automated tests. The deploy workflow only builds. It does not run lint or type-check, and there is no check on pull requests. | [package.json](../../package.json), [.github/workflows/deploy.yml](../../.github/workflows/deploy.yml) | Add tests for the pure functions in `lib/`, such as the page geometry and file name cleaning. Run lint and type-check in a workflow before the deploy. |
| R-05 | Rejected drops are not reported. The drop zone passes only accepted files to its handler (inferred from the react-dropzone API), so the rejection toast in the upload hook is not reached for dropped files. | [components/image-uploader.tsx](../../components/image-uploader.tsx), [hooks/use-image-upload.ts](../../hooks/use-image-upload.ts) | Use the rejected-files list that react-dropzone provides and show the same toast. |
| R-06 | Saved settings are not checked. A corrupt or old value in `localStorage` is merged in as it is. An unknown page size would fail in the PDF geometry code. | [hooks/use-pdf-settings.ts](../../hooks/use-pdf-settings.ts) | Check each stored value against the allowed list, and fall back to the default for any value that is not allowed. |
| R-07 | "Original size" fit uses the pixel size after resizing, not the source size (inferred from the code). Large photos are placed smaller than their natural size. | [lib/pdf-generator.ts](../../lib/pdf-generator.ts), [lib/image-utils.ts](../../lib/image-utils.ts) | Keep the source pixel size for placement, or document the behaviour in the README. |
| R-08 | Unused code paths. `cancel` in the generation hook and `reset` in the settings hook are not used by the page, and no control starts a cancel. | [hooks/use-pdf-generator.ts](../../hooks/use-pdf-generator.ts), [hooks/use-pdf-settings.ts](../../hooks/use-pdf-settings.ts), [app/page.tsx](../../app/page.tsx) | Add a cancel control or remove the unused functions. |
| R-09 | The footer's source link points to a generic GitHub address, not to this repository. | [components/footer.tsx](../../components/footer.tsx) | Point the link at the repository address. |
| R-10 | Only JPEG files get EXIF correction. PNG and WEBP orientation metadata is ignored by the app code. | [lib/image-utils.ts](../../lib/image-utils.ts) | Check the behaviour with sample files. Extend the orientation read if needed. |
| R-12 | Transparent parts of PNG or GIF inputs may come out dark (inferred). Images are encoded as JPEG, which has no alpha channel. | [lib/image-utils.ts](../../lib/image-utils.ts), [ADR-0004](../adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | Test with transparent PNG and GIF files. If the result is dark, fill the canvas with white before drawing. |
| R-11 | Caret version ranges in `package.json`. Minor and patch updates can arrive when the lock file is regenerated, and the repository does not show a review of upgrades. | [package.json](../../package.json) | Review dependency updates in pull requests, and keep the lock file in version control. |

## Summary

The largest risks are R-01 (photo orientation, which may be wrong on some devices), R-02 (memory with many photos) and R-04 (no tests). R-01 should be checked first because it affects the core output.
