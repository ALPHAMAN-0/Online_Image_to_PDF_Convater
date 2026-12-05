# 5. Building block view

The app is one repository with one container. Its building blocks are the app shell, the UI, the hooks, the library code and the shared types. The C4 diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md), and the names below match them.

## Level 1: the whole system

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| App shell | Root layout with metadata, theme provider, tooltips and toaster. The single page that composes everything. | `app/` |
| Feature UI | Uploader, grid, card, settings panel, generate bar, header, footer, empty state, theme toggle. | `components/` |
| Primitives | shadcn/ui building blocks such as button, card, select and progress. | `components/ui/` |
| Hooks | Image list, PDF settings and PDF generation state. | `hooks/` |
| Library | Constants, image processing, PDF building, formatting and the class-name helper. | `lib/` |
| Types | Shared types: settings, uploaded image, progress. | `types/` |

Dependencies point one way: the app shell uses the UI and the hooks, the hooks use the library, and all of them use the types.

## Level 2: the main blocks

### App shell and page

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Root layout | Metadata, viewport, theme provider, tooltip provider and toaster. | `app/layout.tsx` |
| Page (Home Page) | Calls the three hooks and passes data to the components. | `app/page.tsx` |
| Global styles | Tailwind layers and theme variables. | `app/globals.css` |

### Feature UI

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Image Uploader | Drop zone built on react-dropzone. Filters by type and size. | `components/image-uploader.tsx` |
| Image Grid | Sortable grid with totals and a clear-all button. Uses the Image Card for each item. | `components/image-grid.tsx`, `components/image-card.tsx` |
| Settings Panel | Page size, orientation, margin, image fit and quality controls. | `components/settings-panel.tsx` |
| Generate Bar | File name input, Generate button and progress bar. | `components/generate-bar.tsx` |
| Header, footer, empty state | Page header, footer text and the placeholder shown when the list is empty. | `components/header.tsx`, `components/footer.tsx`, `components/empty-state.tsx` |
| Theme | Theme provider wrapper and the light and dark toggle. | `components/theme-provider.tsx`, `components/theme-toggle.tsx` |

### Hooks

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| useImageUpload | Image list, validation, add, remove, clear, reorder and total size. Revokes blob URLs. | `hooks/use-image-upload.ts` |
| usePdfSettings | PDF settings state, loaded from and saved to `localStorage`. | `hooks/use-pdf-settings.ts` |
| usePdfGenerator | Runs generation, tracks progress, shows toasts and starts the download. | `hooks/use-pdf-generator.ts` |

### Library

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Constants | Accepted types, size limit, option lists, page sizes, margins, quality presets, defaults and the storage key. | `lib/constants.ts` |
| Image Utilities | Reads EXIF orientation, loads images, draws them corrected and resized on a canvas, and re-encodes as JPEG. | `lib/image-utils.ts` |
| PDF Generator | Page geometry, image placement and building the jsPDF document. Also the download helper. | `lib/pdf-generator.ts` |
| Format | Byte formatting and file name sanitising. | `lib/format.ts` |
| Utilities | The `cn` class-name helper. | `lib/utils.ts` |

## Level 2 detail: generation pipeline

`usePdfGenerator` calls `generatePdf` in `lib/pdf-generator.ts`. For each image, `generatePdf` calls `prepareImageForPdf` in `lib/image-utils.ts`. That function reads the EXIF orientation with `exifr`, draws the image on a canvas and returns a JPEG data URL. `generatePdf` then computes the page geometry, places the image and adds the page to the jsPDF document. The C4 view of the same parts is in [C4 Level 3](../03-c4-model/03-component.md).

## Important interfaces

| Interface | Between | Form |
|-----------|---------|------|
| `addFiles`, `removeImage`, `clearAll`, `reorder` | Image Uploader, Image Grid and useImageUpload | Hook return values and callbacks |
| `update` | Settings Panel and usePdfSettings | Hook return value and callback |
| `generate` | Generate Bar and usePdfGenerator | Hook return value and callback |
| `generatePdf(images, settings, options)` | usePdfGenerator and PDF Generator | Function with an optional progress callback and abort signal |

## Tests

No test files exist in the repository. The checks available are `npm run lint` and `npm run type-check`. See [section 10](10-quality-requirements.md).

**Evidence:** `app/`, `components/`, `hooks/`, `lib/`, `types/` (file list from `git ls-files`).
