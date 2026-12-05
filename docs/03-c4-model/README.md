# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels, from the whole system down to the code. Each level answers a different question for a different reader. The pages in this folder draw the Image to PDF Converter at each level. The arc42 pages in [02-arc42](../02-arc42/README.md) link here instead of copying the diagrams.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The app as one box, its users and the external systems it touches | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable or stored parts: the web app and the browser's local storage | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the web app: pages, components, hooks, libraries | Developers |
| 4 | [04-code.md](04-code.md) | The data types that the code passes around (only where it helps) | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the built files are published and where they run | Developers, operators |

In C4, a "container" is anything that runs or stores data separately, such as a single-page app or a database. It is not a Docker container. For this app, the one container is the static web app, which runs in the user's browser.

## Names

Every page uses these names. They also match the arc42 pages and the ADRs.

| Name | Type | What it is |
|------|------|------------|
| End user | Person | Anyone who converts images to a PDF in the browser |
| Maintainer | Person | The person who changes the code and pushes to `main` |
| Image to PDF Converter | Software system | The whole app |
| Web App | Container | The Next.js static export, running in the browser |
| Local Storage | Container (data store) | The browser's `localStorage`, key `img2pdf:settings:v1` |
| Home Page | Component | The page that composes the hooks and components (`app/page.tsx`) |
| Image Uploader | Component | Drop zone for image files (`components/image-uploader.tsx`) |
| Image Grid | Component | Thumbnails, order, totals and clear all (`components/image-grid.tsx`) |
| Settings Panel | Component | PDF options (`components/settings-panel.tsx`) |
| Generate Bar | Component | File name, Generate button and progress (`components/generate-bar.tsx`) |
| useImageUpload | Component (hook) | Image list state (`hooks/use-image-upload.ts`) |
| usePdfSettings | Component (hook) | Settings state, saved to Local Storage (`hooks/use-pdf-settings.ts`) |
| usePdfGenerator | Component (hook) | Runs generation and the download (`hooks/use-pdf-generator.ts`) |
| PDF Generator | Component | Page geometry, image placement and the jsPDF document (`lib/pdf-generator.ts`) |
| Image Utilities | Component | EXIF orientation, canvas drawing and JPEG encoding (`lib/image-utils.ts`) |
| jsPDF | External library | Builds the PDF in the browser |
| exifr | External library | Reads the EXIF orientation of JPEG files |
| GitHub Actions | External system | Builds the app and deploys it on each push to `main` |
| GitHub Pages | External system | Hosts the static files |
| Vercel | External system (optional) | Alternative host, imported from the repository |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. Each diagram has at most about 15 to 20 elements. Larger areas are split.
5. The names in the table above are used on every level, in arc42 and in the ADRs.
6. Only what exists. Each element and arrow is backed by code or configuration, and the page lists the evidence. Arrows that describe platform behaviour, such as the browser running the bundle, are marked `(inferred)`.
