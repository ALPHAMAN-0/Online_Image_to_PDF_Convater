# C4 Level 2: Container, Image to PDF Converter

This diagram zooms into the app. It has one runnable container, the static web app that runs in the user's browser, and one data store, the browser's local storage. It is for technical readers.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]"])
    subgraph boundary ["Image to PDF Converter [Software System]"]
        web["<b>Web App</b><br/>[Container: Next.js 14 static export, React 18, TypeScript]<br/>Runs in the browser: picks images, builds the PDF, starts the download"]
        store[("<b>Local Storage</b><br/>[Container: browser localStorage]<br/>Saved PDF settings under img2pdf:settings:v1")]
    end
    ghp["<b>GitHub Pages</b><br/>[External System]<br/>Hosts the static files"]

    user -->|"Uses the page, picks images and downloads the PDF<br/>[HTTPS, DOM events]"| web
    ghp -->|"Delivers the HTML, JavaScript and CSS files<br/>[HTTPS]"| web
    web -->|"Reads and writes the settings JSON<br/>[localStorage API]"| store

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class web,store c4container
    class ghp c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Browser | Uses the page to convert images |
| Web App | Container | Next.js 14 with the App Router, static export (`output: "export"`), React 18, TypeScript, Tailwind CSS | Renders the page, validates files, prepares images, builds the PDF and starts the download. No server code runs. |
| Local Storage | Container (data store) | Browser `localStorage` | Keeps the PDF settings across visits. Images are never stored. |
| GitHub Pages | External system | GitHub Pages | Serves the built files |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Web App | Adds images, sets options, downloads the PDF | HTTPS, DOM events |
| GitHub Pages | Web App | Delivers the static files to the browser | HTTPS |
| Web App | Local Storage | Reads the settings on load and writes them after each change | `localStorage` API |

## Notes

- The web app has no server-side part. Image decoding, EXIF reading, resizing, JPEG encoding and PDF building all run in the browser, in the `Web App` container.
- The app reads no environment variables at run time. `NEXT_PUBLIC_BASE_PATH` is read only at build time (`next.config.mjs`).
- The only network address in the source is an external link in the footer (`components/footer.tsx`). The reviewed application files make no request for images or settings.

**Evidence:** `next.config.mjs`, `package.json`, `app/page.tsx`, `hooks/use-pdf-settings.ts` (key `img2pdf:settings:v1` from `lib/constants.ts`), `components/footer.tsx`.
