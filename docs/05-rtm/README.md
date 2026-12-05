# Requirements Traceability Matrix

The requirements come from the features and the privacy statements in [README.md](../../README.md), and from behaviour in the code that the README does not state (marked `Inferred from code`). They were traced against the code on 2026-12-06, at commit `84fa374`. Every requirement has a design link, a code path and a verification entry. The repository has no test suite, so every row says `None (no automated test)`.

**Status legend:** `Implemented` (the code exists and does what the requirement says, from reading it) · `Partial` (some of it exists, or a check exists but does not enforce it) · `Not implemented` (stated but missing in code) · `Unverified` (the code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Accept JPG, PNG, WEBP, GIF and BMP files by drag and drop or by clicking, up to 25 MB each. | README.md | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#validation) | `components/image-uploader.tsx`, `lib/constants.ts` | None (no automated test) | Implemented |
| FR-02 | Reject unsupported or oversize files and tell the user which ones were rejected. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling), [§11 R-05](../02-arc42/11-risks-and-technical-debt.md) | `hooks/use-image-upload.ts`, `components/image-uploader.tsx` | None (no automated test) | Partial |
| FR-03 | Show each image as a thumbnail with its page number, file name and size, and show the image count and total size. | README.md | [§5](../02-arc42/05-building-block-view.md) | `components/image-grid.tsx`, `components/image-card.tsx` | None (no automated test) | Implemented |
| FR-04 | Reorder images by drag and drop or by keyboard. The order is the page order in the PDF. | README.md | [§6](../02-arc42/06-runtime-view.md), [§5](../02-arc42/05-building-block-view.md) | `components/image-grid.tsx`, `components/image-card.tsx`, `hooks/use-image-upload.ts` | None (no automated test) | Implemented |
| FR-05 | Remove one image, or clear all images. | README.md | [§5](../02-arc42/05-building-block-view.md) | `hooks/use-image-upload.ts`, `components/image-card.tsx`, `components/image-grid.tsx` | None (no automated test) | Implemented |
| FR-06 | Choose the page size: A4, Letter, Legal, A3 or Auto. | README.md | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | `lib/constants.ts`, `lib/pdf-generator.ts`, `components/settings-panel.tsx` | None (no automated test) | Implemented |
| FR-07 | Choose the orientation: portrait, landscape or auto per image. | README.md | [§5](../02-arc42/05-building-block-view.md) | `lib/pdf-generator.ts`, `components/settings-panel.tsx` | None (no automated test) | Implemented |
| FR-08 | Choose the margin: none, small, medium or large. | README.md | [§5](../02-arc42/05-building-block-view.md) | `lib/constants.ts`, `lib/pdf-generator.ts` | None (no automated test) | Implemented |
| FR-09 | Choose the image fit: fit to page, stretch or original size. | README.md | [§5](../02-arc42/05-building-block-view.md), [§11 R-07](../02-arc42/11-risks-and-technical-debt.md) | `lib/pdf-generator.ts`, `components/settings-panel.tsx` | None (no automated test) | Implemented |
| FR-10 | Choose the quality: low, medium or high. Quality sets the JPEG compression and the longest edge. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#image-processing), [ADR-0004](../04-adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | `lib/constants.ts`, `lib/image-utils.ts` | None (no automated test) | Implemented |
| FR-11 | Apply the EXIF orientation of JPEG photos, so portrait photos come out upright. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#image-processing), [§11 R-01](../02-arc42/11-risks-and-technical-debt.md) | `lib/image-utils.ts` | None (no automated test) | Unverified |
| FR-12 | Create one PDF page per image, in list order, and show the progress as "Processing page X of Y". | README.md | [§6](../02-arc42/06-runtime-view.md#scenario-2-generate-a-pdf), [ADR-0004](../04-adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | `lib/pdf-generator.ts`, `hooks/use-pdf-generator.ts`, `components/generate-bar.tsx` | None (no automated test) | Implemented |
| FR-13 | Let the user set the PDF file name. Unsafe characters are replaced and the `.pdf` extension is added. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#security-and-privacy) | `lib/format.ts`, `hooks/use-pdf-generator.ts`, `components/generate-bar.tsx` | None (no automated test) | Implemented |
| FR-14 | Download the PDF automatically when generation finishes. | README.md | [§6](../02-arc42/06-runtime-view.md#scenario-2-generate-a-pdf) | `lib/pdf-generator.ts`, `hooks/use-pdf-generator.ts` | None (no automated test) | Implemented |
| FR-15 | Save the PDF settings in the browser and restore them on the next visit. | README.md | [§6](../02-arc42/06-runtime-view.md#scenario-3-settings-load-and-save), [ADR-0005](../04-adr/0005-hook-based-state-and-local-storage.md) | `hooks/use-pdf-settings.ts`, `lib/constants.ts` | None (no automated test) | Implemented |
| FR-16 | Offer light, dark and system themes, with a toggle in the header. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#theming), [ADR-0006](../04-adr/0006-shadcn-ui-with-tailwind.md) | `components/theme-provider.tsx`, `components/theme-toggle.tsx`, `app/layout.tsx` | None (no automated test) | Implemented |
| FR-17 | Show success and error messages as toasts. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `hooks/use-image-upload.ts`, `hooks/use-pdf-generator.ts`, `components/ui/sonner.tsx` | None (no automated test) | Implemented |
| FR-18 | Disable the uploader, the settings and the file name while a PDF is generated. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-2-generate-a-pdf) | `app/page.tsx`, `components/image-uploader.tsx`, `components/settings-panel.tsx`, `components/generate-bar.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Privacy: the user's files never leave the device. All processing is local. | README.md | [§3](../02-arc42/03-context-and-scope.md), [§8](../02-arc42/08-crosscutting-concepts.md#security-and-privacy), [ADR-0003](../04-adr/0003-client-side-only-processing.md) | `lib/pdf-generator.ts`, `lib/image-utils.ts`, `hooks/use-pdf-generator.ts` | None (no automated test) | Unverified |
| NFR-02 | Accessibility: keyboard use for adding and reordering, ARIA labels, and a live progress region. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#accessibility), [§10](../02-arc42/10-quality-requirements.md) | `components/image-uploader.tsx`, `components/image-card.tsx`, `components/generate-bar.tsx` | None (no automated test) | Implemented |
| NFR-03 | Responsive layout for mobile, tablet and desktop. | README.md | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#layout-and-responsiveness) | `components/image-grid.tsx`, `app/page.tsx` | None (no automated test) | Implemented |
| NFR-04 | Memory safety: preview URLs are released when an image is removed, when the list is cleared, and when the page unmounts. | README.md | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#memory-management) | `hooks/use-image-upload.ts`, `lib/image-utils.ts` | None (no automated test) | Implemented |
| NFR-05 | Static hosting: the build produces plain files, with a base path for sub-path hosting. | README.md | [§7](../02-arc42/07-deployment-view.md), [ADR-0002](../04-adr/0002-nextjs-static-export.md) | `next.config.mjs`, `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| NFR-06 | Code checks: lint and type-check scripts exist, and are run before deployment. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [§11 R-04](../02-arc42/11-risks-and-technical-debt.md) | `package.json`, `.eslintrc.json`, `tsconfig.json`, `.github/workflows/deploy.yml` | None (no automated test) | Partial |
| NFR-07 | The deploy workflow stores and reads no secret: the deploy job uses the `id-token` permission. | Inferred from code | [§7](../02-arc42/07-deployment-view.md#deploy-pipeline-github-pages), [ADR-0007](../04-adr/0007-github-pages-deploy-with-github-actions.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 25 (18 FR, 7 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 21 / 2 / 0 / 2 / 0 |

Added in the 2026-12-06 conversion: FR-18 and NFR-07. No ID was renumbered or reused.

## Gaps

**No automated test:** all 25 requirements. The repository has no test files and no test script.

**Partial or unverified:**

- FR-02: files dropped on the zone that the zone rejects are not reported to the user (risk R-05).
- FR-11: JPEG orientation may be applied twice on some devices (risk R-01, `(inferred)`). Needs a check with phone photos in portrait.
- NFR-01: privacy is supported by the design. The reviewed application files make no network call, but no browser network check has been run.
- NFR-06: the checks exist, but the deploy workflow runs only the build. It does not run lint or type-check, and no check runs before the deploy.

**Documented features missing from the code:**

- None found. Every feature in the README has matching code.

**Code behaviour that goes beyond the README:**

- The "Original size" fit uses the resized pixel size, not the source size (risk R-07). This is not stated in the README.
- The cancel function in the generation hook has no button in the UI (risk R-08).

**Repository history:** the injected code removed in 2026 is recorded as risk R-13 in [section 11](../02-arc42/11-risks-and-technical-debt.md). It is not a requirement.
