# C4 Level 4: Code, data types of the Web App

This level shows the data types that the code passes between the hooks, the components and the PDF builder. It is drawn only for the core data shapes, which are in `types/index.ts`. Other code is not drawn at this level.

```mermaid
classDiagram
    class UploadedImage {
        +string id
        +File file
        +string previewUrl
        +string name
        +number size
        +string type
    }
    class PdfSettings {
        +PageSize pageSize
        +Orientation orientation
        +Margin margin
        +ImageFit imageFit
        +Quality quality
        +string filename
    }
    class GenerationProgress {
        +number current
        +number total
        +number ratio
    }
    class PageGeometry {
        +number width
        +number height
        +orientation orientation
    }
    PdfSettings --> PageGeometry : resolves to
    UploadedImage --> PageGeometry : sized by its pixels
    GenerationProgress ..> PdfSettings : reported during a run
```

## Elements

| Element | Kind | Source | Notes |
|---------|------|--------|-------|
| UploadedImage | Interface | `types/index.ts` | One image in the list. `previewUrl` is a blob URL, released when the image is removed. |
| PdfSettings | Interface | `types/index.ts` | The six options. Saved to Local Storage as JSON. |
| GenerationProgress | Interface | `types/index.ts` | Defined, but not used by the hooks: they keep their own progress fields. |
| PageGeometry | Interface (not exported) | `lib/pdf-generator.ts` | Width, height and orientation of one PDF page. |

The option values are union types: `PageSize` (`a4`, `letter`, `legal`, `a3`, `auto`), `Orientation`, `Margin`, `ImageFit` and `Quality`. Their lists are in `lib/constants.ts`.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| PdfSettings | PageGeometry | Page size and orientation set the page geometry | function `resolvePageGeometry` |
| UploadedImage | PageGeometry | The pixel size of each image sets the page size when the page size is `auto` | function `resolvePageGeometry` |
| GenerationProgress | PdfSettings | Reported while a run uses the settings | callback `onProgress` |

**Evidence:** `types/index.ts`, `lib/pdf-generator.ts`, `lib/constants.ts`.
