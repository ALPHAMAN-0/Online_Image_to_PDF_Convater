# 5. Building block view

**Last updated:** 2026-12-05

## Level 1: the whole system

The repository is one app. Its building blocks are the app shell, the UI, the hooks, the library code and the shared types.

```mermaid
flowchart TD
    app["app: route and layout"] --> ui["components: feature UI"]
    ui --> prims["components ui: shadcn primitives"]
    app --> hooks["hooks: state and behaviour"]
    hooks --> lib["lib: pure logic"]
    ui --> types["types: shared TypeScript types"]
    hooks --> types
    lib --> types
    lib --> ext["External libraries: jsPDF and exifr"]
```

| Block | Responsibility | Source path |
| --- | --- | --- |
| App shell | Root layout with metadata, theme provider, tooltips and toaster. The single page that composes everything. | `app/` |
| Feature UI | Uploader, grid, card, settings panel, generate bar, header, footer, empty state, theme toggle. | `components/` |
| Primitives | shadcn/ui building blocks such as button, card, select and progress. | `components/ui/` |
| Hooks | Image list, PDF settings and PDF generation state. | `hooks/` |
| Library | Constants, image processing, PDF building, formatting and the class-name helper. | `lib/` |
| Types | Shared types: settings, uploaded image, progress. | `types/` |

## Level 2: the main blocks

### App shell and page

| Block | Responsibility | Source path |
| --- | --- | --- |
| Root layout | Metadata, viewport, theme provider, tooltip provider and toaster. | `app/layout.tsx` |
| Page | Calls the three hooks and passes data to the components. | `app/page.tsx` |
| Global styles | Tailwind layers and theme variables. | `app/globals.css` |

### Feature UI

| Block | Responsibility | Source path |
| --- | --- | --- |
| Image uploader | Drop zone built on react-dropzone. Filters by type and size. | `components/image-uploader.tsx` |
| Image grid | Sortable grid with totals and a clear-all button. | `components/image-grid.tsx` |
| Image card | One thumbnail, its page number, name, size, drag handle and remove button. | `components/image-card.tsx` |
| Settings panel | Page size, orientation, margin, image fit and quality controls. | `components/settings-panel.tsx` |
| Generate bar | File name input, Generate button and progress bar. | `components/generate-bar.tsx` |
| Header, footer, empty state | Page header, footer text and the placeholder shown when the list is empty. | `components/header.tsx`, `components/footer.tsx`, `components/empty-state.tsx` |
| Theme | Theme provider wrapper and the light and dark toggle. | `components/theme-provider.tsx`, `components/theme-toggle.tsx` |

### Hooks

| Block | Responsibility | Source path |
| --- | --- | --- |
| useImageUpload | Image list, validation, add, remove, clear, reorder and total size. Revokes blob URLs. | `hooks/use-image-upload.ts` |
| usePdfSettings | PDF settings state, loaded from and saved to `localStorage`. | `hooks/use-pdf-settings.ts` |
| usePdfGenerator | Runs generation, tracks progress, shows toasts and starts the download. | `hooks/use-pdf-generator.ts` |

### Library

| Block | Responsibility | Source path |
| --- | --- | --- |
| Constants | Accepted types, size limit, option lists, page sizes, margins, quality presets, defaults and the storage key. | `lib/constants.ts` |
| Image utilities | Reads EXIF orientation, loads images, draws them corrected and resized on a canvas, and re-encodes as JPEG. | `lib/image-utils.ts` |
| PDF generator | Page geometry, image placement and building the jsPDF document. Also the download helper. | `lib/pdf-generator.ts` |
| Format | Byte formatting and file name sanitising. | `lib/format.ts` |
| Utilities | The `cn` class-name helper. | `lib/utils.ts` |

## Level 2 detail: generation pipeline

```mermaid
flowchart LR
    gen["usePdfGenerator"] --> pdf["generatePdf in pdf-generator"]
    pdf --> prep["prepareImageForPdf in image-utils"]
    prep --> exif["readOrientation with exifr"]
    prep --> canvas["drawCorrectedImage on canvas"]
    pdf --> geom["resolvePageGeometry and placeImage"]
    pdf --> jspdf["jsPDF document"]
```

## Tests

No test files exist in the repository. The checks available are `npm run lint` and `npm run type-check`. See [section 10](10-quality-requirements.md).
