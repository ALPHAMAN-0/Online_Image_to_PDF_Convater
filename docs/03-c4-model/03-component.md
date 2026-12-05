# C4 Level 3: Component, Web App

This diagram zooms into the Web App container. It shows the page, the UI components, the three hooks, the two library modules and the two external libraries. It is for developers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    subgraph webBoundary ["Web App [Container]"]
        home["<b>Home Page</b><br/>[Component: React client page]<br/>Composes the hooks and components"]
        uploader["<b>Image Uploader</b><br/>[Component: react-dropzone]<br/>Drop zone and file dialog"]
        grid["<b>Image Grid</b><br/>[Component: dnd-kit]<br/>Thumbnails, order, totals, clear all"]
        settingsPanel["<b>Settings Panel</b><br/>[Component: shadcn/ui]<br/>Page size, orientation, margin, fit, quality"]
        bar["<b>Generate Bar</b><br/>[Component: shadcn/ui]<br/>File name, Generate button, progress"]
        useUpload["<b>useImageUpload</b><br/>[Component: React hook]<br/>Image list, checks, reorder, previews"]
        useSettings["<b>usePdfSettings</b><br/>[Component: React hook]<br/>Settings state, saved and restored"]
        useGen["<b>usePdfGenerator</b><br/>[Component: React hook]<br/>Runs generation, progress, download"]
        pdfGen["<b>PDF Generator</b><br/>[Component: TypeScript module]<br/>Page geometry, image placement, PDF document"]
        imgUtil["<b>Image Utilities</b><br/>[Component: TypeScript module]<br/>EXIF orientation, canvas drawing, JPEG encoding"]
    end
    store[("<b>Local Storage</b><br/>[Container: browser localStorage]")]
    jspdf["<b>jsPDF</b><br/>[External library]<br/>Builds the PDF"]
    exifr["<b>exifr</b><br/>[External library]<br/>Reads EXIF tags"]

    user -->|"Uses<br/>[DOM events]"| home
    home -->|"Renders<br/>[React props]"| uploader
    home -->|"Renders<br/>[React props]"| grid
    home -->|"Renders<br/>[React props]"| settingsPanel
    home -->|"Renders<br/>[React props]"| bar
    home -->|"Calls<br/>[hook]"| useUpload
    home -->|"Calls<br/>[hook]"| useSettings
    home -->|"Calls<br/>[hook]"| useGen
    uploader -->|"Passes accepted files to<br/>[callback]"| useUpload
    grid -->|"Reorders, removes and clears images through<br/>[callback]"| useUpload
    settingsPanel -->|"Updates settings through<br/>[callback]"| useSettings
    bar -->|"Starts generation through<br/>[callback]"| useGen
    useSettings -->|"Reads and writes JSON<br/>[localStorage API]"| store
    useGen -->|"Calls generatePdf and downloadBlob<br/>[function call]"| pdfGen
    pdfGen -->|"Prepares each image with<br/>[function call]"| imgUtil
    pdfGen -->|"Builds pages and images with<br/>[JavaScript API]"| jspdf
    imgUtil -->|"Reads orientation with<br/>[JavaScript API]"| exifr

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class home,uploader,grid,settingsPanel,bar,useUpload,useSettings,useGen,pdfGen,imgUtil c4component
    class store c4container
    class jspdf,exifr c4external
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Home Page | Component | React client component | Calls the three hooks and passes data to the components | `app/page.tsx` |
| Image Uploader | Component | react-dropzone | Drop zone and file dialog; filters by type and size | `components/image-uploader.tsx` |
| Image Grid | Component | dnd-kit sortable | Sortable thumbnails, totals and clear all | `components/image-grid.tsx`, `components/image-card.tsx` |
| Settings Panel | Component | shadcn/ui select and radio group | PDF options | `components/settings-panel.tsx` |
| Generate Bar | Component | shadcn/ui button, input and progress | File name, Generate button and progress text | `components/generate-bar.tsx` |
| useImageUpload | Component (hook) | React | Image list, checks, reorder, preview URLs | `hooks/use-image-upload.ts` |
| usePdfSettings | Component (hook) | React | Settings state, loaded from and saved to Local Storage | `hooks/use-pdf-settings.ts` |
| usePdfGenerator | Component (hook) | React | Runs generation, progress, toasts and download | `hooks/use-pdf-generator.ts` |
| PDF Generator | Component | TypeScript | Page geometry, image placement, jsPDF document, download helper | `lib/pdf-generator.ts` |
| Image Utilities | Component | TypeScript, canvas | EXIF orientation, drawing, resizing, JPEG encoding | `lib/image-utils.ts` |
| jsPDF | External library | `jspdf` 2.x | Builds the PDF | `package.json` |
| exifr | External library | `exifr` 7.x | Reads the orientation tag | `package.json` |

Two smaller modules are not drawn: `lib/constants.ts` (options, limits and the storage key), `lib/format.ts` (byte sizes and file name cleaning). The shadcn/ui primitives in `components/ui/` are also not drawn.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Home Page | Uses the page | DOM events |
| Home Page | Image Uploader, Image Grid, Settings Panel, Generate Bar | Renders them with props | React props |
| Home Page | useImageUpload, usePdfSettings, usePdfGenerator | Calls the hooks | React hooks |
| Image Uploader | useImageUpload | Passes accepted files | callback `addFiles` |
| Image Grid | useImageUpload | Reorders, removes, clears | callbacks |
| Settings Panel | usePdfSettings | Updates a setting | callback `update` |
| Generate Bar | usePdfGenerator | Starts generation | callback `generate` |
| usePdfSettings | Local Storage | Reads on mount, writes after each change | `localStorage` API |
| usePdfGenerator | PDF Generator | Calls `generatePdf` and `downloadBlob` | function call |
| PDF Generator | Image Utilities | Prepares each image as a JPEG data URL | function call `prepareImageForPdf` |
| PDF Generator | jsPDF | Creates pages and adds images | JavaScript API |
| Image Utilities | exifr | Reads the orientation of JPEG files | JavaScript API |

**Evidence:** `app/page.tsx`, `components/*.tsx`, `hooks/*.ts`, `lib/*.ts`, `package.json`.
