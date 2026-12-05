# Requirements traceability matrix

**Last updated:** 2026-12-05

## Where the requirements come from

- Most requirements come from the **features** and **Privacy first** statements in [README.md](../../README.md).
- Requirements marked `Inferred from code` come from behaviour in the code that the README does not state.
- Design links point to the arc42 sections in [architecture](../architecture/README.md) and to the decision records in [adr](../adr/README.md).
- Implementation paths are repository-relative. Verification is `None (no automated test)` because the repository has no test suite.

## Status legend

| Status | Meaning |
| --- | --- |
| `Implemented` | The code for the requirement is present and matches the description, from static reading. |
| `Partial` | The code covers part of the requirement, or a check exists but does not enforce it. |
| `Not implemented` | The requirement is described but missing from the code. |
| `Unverified` | The code exists, but static reading cannot show that it works. A run or a device test is needed. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Accept JPG, PNG, WEBP, GIF and BMP files by drag and drop or by clicking, up to 25 MB each. | README.md | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `components/image-uploader.tsx`, `lib/constants.ts` | None (no automated test) | Implemented |
| FR-02 | Reject unsupported or oversize files and tell the user which ones were rejected. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§11 R-05](../architecture/11-risks-and-technical-debt.md) | `hooks/use-image-upload.ts`, `components/image-uploader.tsx` | None (no automated test) | Partial |
| FR-03 | Show each image as a thumbnail with its page number, file name and size, and show the image count and total size. | README.md | [§5](../architecture/05-building-block-view.md) | `components/image-grid.tsx`, `components/image-card.tsx` | None (no automated test) | Implemented |
| FR-04 | Reorder images by drag and drop or by keyboard. The order is the page order in the PDF. | README.md | [§6](../architecture/06-runtime-view.md), [§5](../architecture/05-building-block-view.md) | `components/image-grid.tsx`, `components/image-card.tsx`, `hooks/use-image-upload.ts` | None (no automated test) | Implemented |
| FR-05 | Remove one image, or clear all images. | README.md | [§5](../architecture/05-building-block-view.md) | `hooks/use-image-upload.ts`, `components/image-card.tsx`, `components/image-grid.tsx` | None (no automated test) | Implemented |
| FR-06 | Choose the page size: A4, Letter, Legal, A3 or Auto. | README.md | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | `lib/constants.ts`, `lib/pdf-generator.ts`, `components/settings-panel.tsx` | None (no automated test) | Implemented |
| FR-07 | Choose the orientation: portrait, landscape or auto per image. | README.md | [§5](../architecture/05-building-block-view.md) | `lib/pdf-generator.ts`, `components/settings-panel.tsx` | None (no automated test) | Implemented |
| FR-08 | Choose the margin: none, small, medium or large. | README.md | [§5](../architecture/05-building-block-view.md) | `lib/constants.ts`, `lib/pdf-generator.ts` | None (no automated test) | Implemented |
| FR-09 | Choose the image fit: fit to page, stretch or original size. | README.md | [§5](../architecture/05-building-block-view.md), [§11 R-07](../architecture/11-risks-and-technical-debt.md) | `lib/pdf-generator.ts`, `components/settings-panel.tsx` | None (no automated test) | Implemented |
| FR-10 | Choose the quality: low, medium or high. Quality sets the JPEG compression and the longest edge. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | `lib/constants.ts`, `lib/image-utils.ts` | None (no automated test) | Implemented |
| FR-11 | Apply the EXIF orientation of JPEG photos, so portrait photos come out upright. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§11 R-01](../architecture/11-risks-and-technical-debt.md) | `lib/image-utils.ts` | None (no automated test) | Unverified |
| FR-12 | Create one PDF page per image, in list order, and show the progress as "Processing page X of Y". | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | `lib/pdf-generator.ts`, `hooks/use-pdf-generator.ts`, `components/generate-bar.tsx` | None (no automated test) | Implemented |
| FR-13 | Let the user set the PDF file name. Unsafe characters are replaced and the `.pdf` extension is added. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `lib/format.ts`, `hooks/use-pdf-generator.ts`, `components/generate-bar.tsx` | None (no automated test) | Implemented |
| FR-14 | Download the PDF automatically when generation finishes. | README.md | [§6](../architecture/06-runtime-view.md) | `lib/pdf-generator.ts`, `hooks/use-pdf-generator.ts` | None (no automated test) | Implemented |
| FR-15 | Save the PDF settings in the browser and restore them on the next visit. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-hook-based-state-and-local-storage.md) | `hooks/use-pdf-settings.ts`, `lib/constants.ts` | None (no automated test) | Implemented |
| FR-16 | Offer light, dark and system themes, with a toggle in the header. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0006](../adr/0006-shadcn-ui-with-tailwind.md) | `components/theme-provider.tsx`, `components/theme-toggle.tsx`, `app/layout.tsx` | None (no automated test) | Implemented |
| FR-17 | Show success and error messages as toasts. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `hooks/use-image-upload.ts`, `hooks/use-pdf-generator.ts`, `components/ui/sonner.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Privacy: the user's files never leave the device. All processing is local. | README.md | [§3](../architecture/03-context-and-scope.md), [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-client-side-only-processing.md) | `lib/pdf-generator.ts`, `lib/image-utils.ts`, `hooks/use-pdf-generator.ts` | None (no automated test) | Unverified |
| NFR-02 | Accessibility: keyboard use for adding and reordering, ARIA labels, and a live progress region. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `components/image-uploader.tsx`, `components/image-card.tsx`, `components/generate-bar.tsx` | None (no automated test) | Implemented |
| NFR-03 | Responsive layout for mobile, tablet and desktop. | README.md | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `components/image-grid.tsx`, `app/page.tsx` | None (no automated test) | Implemented |
| NFR-04 | Memory safety: preview URLs are released when an image is removed, when the list is cleared, and when the page unmounts. | README.md | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `hooks/use-image-upload.ts`, `lib/image-utils.ts` | None (no automated test) | Implemented |
| NFR-05 | Static hosting: the build produces plain files, with a base path for sub-path hosting. | README.md | [§7](../architecture/07-deployment-view.md), [ADR-0002](../adr/0002-nextjs-static-export.md) | `next.config.mjs`, `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| NFR-06 | Code checks: lint and type-check scripts exist, and are run before deployment. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§11 R-04](../architecture/11-risks-and-technical-debt.md) | `package.json`, `.eslintrc.json`, `tsconfig.json`, `.github/workflows/deploy.yml` | None (no automated test) | Partial |

## Coverage summary

- Requirements: 23 in total, 17 functional (FR) and 6 non-functional (NFR).
- Requirements with automated tests: 0 of 23. The repository has no test suite.
- Status: 19 `Implemented`, 2 `Partial` (FR-02, NFR-06), 2 `Unverified` (FR-11, NFR-01), 0 `Not implemented`.

## Gaps

**Requirements without automated tests**

- All 23 requirements. The repository has no test files and no test script.

**Requirements that are partial or unverified**

- FR-02: dropped files that the drop zone rejects are not reported to the user (risk R-05).
- FR-11: JPEG orientation may be applied twice on some devices (risk R-01, inferred).
- NFR-01: privacy is supported by the design, but no network check has been made in this review.
- NFR-06: the checks exist, but the deploy workflow runs only the build. It does not run lint or type-check, and no pull request check exists.

**Documented features missing from the code**

- None found. Every feature in the README has matching code.

**Code behaviour that goes beyond the README**

- The "Original size" fit uses the resized pixel size, not the source size (risk R-07). This is not stated in the README.
- The cancel function in the generation hook has no button in the UI (risk R-08).
