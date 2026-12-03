# Image to PDF Converter

Turn a set of photos, scans or screenshots into one PDF without uploading them anywhere: the whole conversion runs in your browser.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_14-000000?logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

**Live demo:** [alphaman-0.github.io/Online_Image_to_PDF_Convater](https://alphaman-0.github.io/Online_Image_to_PDF_Convater/)

## Overview

A 100% client-side **Image to PDF Converter** built with **Next.js 14**, **TypeScript**, **Tailwind CSS**, and **shadcn/ui**. Convert JPG, PNG, WEBP, GIF, and BMP images into a single PDF — entirely in your browser. No uploads. No accounts. No cost.

It exists for anyone who needs to bundle images into a PDF (receipts, scanned pages, phone photos) but doesn't want to hand private files to an online converter. The app is a static site, so it can be hosted for free on GitHub Pages or Vercel.

> **Privacy first** — your images never leave your device. All decoding, EXIF correction, compression, and PDF generation happens locally in JavaScript.

---

## Features

- Drag-and-drop or click-to-browse uploads (JPG · PNG · WEBP · GIF · BMP, up to 25 MB each)
- Grid of thumbnails with page number, filename, and size
- Drag-and-drop reordering (mouse + keyboard, powered by `@dnd-kit`)
- Remove individual images or clear the entire list
- Full PDF settings panel:
  - **Page size** — A4, Letter, Legal, A3, or Auto (match each image's aspect)
  - **Orientation** — Portrait, Landscape, or Auto (per-image)
  - **Margin** — None, Small, Medium, Large
  - **Image fit** — Fit to page, Stretch, Original size
  - **Quality** — Low, Medium, High (controls JPEG compression + downsizing)
- Custom PDF filename (unsafe characters are replaced automatically)
- Generate with a live progress bar ("Processing page X of Y") and automatic download
- EXIF orientation handling — phone photos taken in portrait render upright
- Total image count + combined size shown before generation
- Toast notifications (success and error) via `sonner`
- Light / dark theme toggle that starts from the system theme (`next-themes`)
- Fully responsive (mobile · tablet · desktop), keyboard-navigable, ARIA-labeled
- Settings persisted to `localStorage`
- Memory-safe: blob URLs revoked on remove / clear / unmount

---

## Tech stack

| Concern | Library |
| --- | --- |
| Framework | [Next.js 14 (App Router)](https://nextjs.org/), static export (`output: "export"`) |
| Language | TypeScript |
| Styling | [Tailwind CSS v3](https://tailwindcss.com/) + [tailwindcss-animate](https://github.com/jamiebuilds/tailwindcss-animate) |
| UI primitives | [shadcn/ui](https://ui.shadcn.com/) + [Radix UI](https://www.radix-ui.com/) |
| Icons | [lucide-react](https://lucide.dev/) |
| Uploads | [react-dropzone](https://react-dropzone.js.org/) |
| Reordering | [@dnd-kit](https://dndkit.com/) (`core` + `sortable` + `utilities`) |
| PDF generation | [jsPDF](https://github.com/parallax/jsPDF) |
| EXIF | [exifr](https://github.com/MikeKovarik/exifr) |
| Toasts | [sonner](https://sonner.emilkowal.ski/) |
| Theme | [next-themes](https://github.com/pacocoursey/next-themes) |
| Hosting | GitHub Pages via GitHub Actions (Vercel also works) |

---

## Architecture

There is no server. `app/page.tsx` is a client component that wires three hooks to the UI: `useImageUpload` owns the ordered image list, `usePdfSettings` owns the PDF options (saved in `localStorage`), and `usePdfGenerator` hands both to `lib/pdf-generator.ts`, which builds the document with jsPDF and triggers a download.

```mermaid
flowchart TD
    user["User"] -->|"drop or browse"| uploader["ImageUploader<br/>react-dropzone"]
    uploader --> upHook["useImageUpload<br/>type + 25 MB checks, blob URLs"]
    upHook --> grid["ImageGrid and ImageCard<br/>@dnd-kit reordering"]
    user -->|"PDF options"| panel["SettingsPanel"]
    panel --> setHook["usePdfSettings"]
    setHook -->|"save and restore"| store[("localStorage")]
    user -->|"Generate PDF"| bar["GenerateBar"]
    bar --> genHook["usePdfGenerator"]
    upHook -->|"ordered images"| genHook
    setHook -->|"settings"| genHook
    genHook --> pdfGen["lib/pdf-generator.ts<br/>jsPDF, one page per image"]
    pdfGen --> imgUtils["lib/image-utils.ts<br/>exifr orientation, canvas, JPEG"]
    pdfGen -->|"PDF Blob"| dl["Browser download"]
```

### How it works

1. **Upload** — `react-dropzone` accepts files, validates MIME type + size, and creates `blob:` URLs for instant thumbnails.
2. **Reorder** — `@dnd-kit/sortable` powers the grid; the array order is the page order in the final PDF.
3. **Read EXIF** — `exifr.orientation()` reads the orientation tag (1–8) from each JPEG.
4. **Decode + correct** — each file is decoded into an `<img>`, then drawn to an offscreen `<canvas>` with the appropriate rotation/flip applied so phone photos come out upright.
5. **Compress** — the canvas is exported as JPEG via `canvas.toDataURL("image/jpeg", quality)`; the longest edge is capped per quality preset to keep PDFs reasonable.
6. **Build the PDF** — `jsPDF` adds one page per image. Page size, orientation, margin, and fit are computed in millimeters using a 96 DPI pixel-to-mm conversion.
7. **Download** — the resulting `Blob` is offered as a download via a temporary `<a download>` link; the object URL is revoked shortly after.

```mermaid
sequenceDiagram
    actor U as User
    participant Bar as GenerateBar
    participant Gen as usePdfGenerator
    participant PDF as lib/pdf-generator.ts
    participant Img as lib/image-utils.ts
    U->>Bar: Click Generate PDF
    Bar->>Gen: generate(images, settings)
    Gen->>PDF: generatePdf(images, settings, onProgress)
    loop Every image, in grid order
        PDF->>Img: prepareImageForPdf(file, quality)
        Img->>Img: Read EXIF orientation, redraw on canvas, cap longest edge
        Img-->>PDF: JPEG data URL + pixel size
        PDF->>PDF: Resolve page size and orientation, place image in mm
        PDF-->>Gen: onProgress(ratio, current, total)
    end
    PDF-->>Gen: PDF Blob
    Gen-->>U: downloadBlob(filename.pdf) + success toast
```

---

## Project structure

```text
Online_Image_to_PDF_Convater/
├── .github/workflows/deploy.yml   # static export -> GitHub Pages on push to main
├── app/
│   ├── layout.tsx                 # metadata, theme provider, tooltips, toaster
│   ├── page.tsx                   # the single page: composes hooks and components
│   └── globals.css                # Tailwind layers + HSL theme variables
├── components/
│   ├── image-uploader.tsx         # drop zone (react-dropzone)
│   ├── image-grid.tsx             # sortable grid, totals, clear all
│   ├── image-card.tsx             # thumbnail, page number, name, size, remove
│   ├── settings-panel.tsx         # page size, orientation, margin, fit, quality
│   ├── generate-bar.tsx           # filename input, Generate button, progress bar
│   ├── header.tsx / footer.tsx / empty-state.tsx
│   ├── theme-provider.tsx / theme-toggle.tsx
│   └── ui/                        # shadcn/ui primitives (button, card, select, progress, ...)
├── hooks/
│   ├── use-image-upload.ts        # image list, validation, reorder, blob URL cleanup
│   ├── use-pdf-settings.ts        # settings state persisted to localStorage
│   └── use-pdf-generator.ts       # runs generation, tracks progress, toasts, download
├── lib/
│   ├── constants.ts               # accepted types, size limit, presets, defaults
│   ├── image-utils.ts             # EXIF orientation, canvas redraw, JPEG re-encode
│   ├── pdf-generator.ts           # page geometry + jsPDF document building
│   ├── format.ts                  # byte formatting, filename sanitizing
│   └── utils.ts                   # cn() class-name helper
├── types/index.ts                 # PdfSettings, UploadedImage, GenerationProgress
├── ARCHITECTURE.md                # architecture notes (plus per-module *.md notes)
├── next.config.mjs                # output: "export", basePath from NEXT_PUBLIC_BASE_PATH
├── tailwind.config.ts
└── package.json
```

---

## Getting started

### Prerequisites

- **Node.js 18.17+** (the Next.js 14 minimum; the deploy workflow uses Node 20)
- npm, pnpm, or yarn

### Install

```bash
npm install
```

### Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Other scripts

```bash
npm run build       # production build: static export written to out/
npm run lint        # ESLint (next lint)
npm run type-check  # tsc --noEmit
```

Because `next.config.mjs` sets `output: "export"`, `npm run build` produces a plain static site in `out/`. To preview it, serve that folder with any static file server. `npm run start` (`next start`) is still listed in `package.json`, but Next.js doesn't serve static exports with it.

There is no automated test suite; `lint` and `type-check` are the checks.

### Configuration

The app needs no environment variables to run. One optional variable is used for sub-path hosting:

| Name | Required | Description | Example |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_BASE_PATH` | No | Base path prefixed to every route and asset. The GitHub Pages workflow sets it to `/<repo-name>`; leave it unset for local dev and Vercel. | `/Online_Image_to_PDF_Convater` |

---

## Usage

1. Drop images onto the upload area (or click it to browse).
2. Drag the cards (or use the keyboard) to set the page order. Remove any image with its **×** button, or **Clear all**.
3. Pick page size, orientation, margin, image fit and quality in the settings panel. Your choices are remembered next time.
4. Enter a filename and click **Generate PDF**. The PDF downloads automatically when the progress bar finishes.

---

## Deploying to GitHub Pages

A workflow at [.github/workflows/deploy.yml](.github/workflows/deploy.yml) builds the app as a static export and publishes it to GitHub Pages on every push to `main`.

### One-time setup

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. (Optional) Trigger the first run by pushing a commit to `main` or running the **Deploy to GitHub Pages** workflow manually from the **Actions** tab.

Your site goes live at `https://<your-username>.github.io/<repo-name>/`.

### How the workflow works

- The build job runs `npm ci && npm run build` with `NEXT_PUBLIC_BASE_PATH=/<repo-name>` set.
- [next.config.mjs](next.config.mjs) reads that env var and configures `basePath` so every asset URL is prefixed correctly.
- `output: "export"` in the config emits a static `out/` folder (no Node server needed).
- `actions/upload-pages-artifact` packs `out/` (adding `.nojekyll` automatically so Jekyll doesn't strip `_next/`).
- `actions/deploy-pages` publishes the artifact.

Locally and on Vercel, `NEXT_PUBLIC_BASE_PATH` is unset, so the app builds at `/` — no conflict.

## Deploying to Vercel

This project has **no backend** and needs **no environment variables**, so deployment is essentially one click.

### Option A — GitHub + Vercel dashboard

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Accept the defaults — Vercel auto-detects Next.js.
4. Click **Deploy**. Your app is live on a free `.vercel.app` URL within a minute.

### Option B — Vercel CLI

```bash
npm i -g vercel
vercel             # first time: link the project
vercel --prod      # production deployment
```

### Custom domain

In the Vercel dashboard, open the project → **Settings** → **Domains** → add your domain and follow the DNS instructions. SSL is automatic.

---

## Customizing

- **Max file size**: `MAX_FILE_SIZE_BYTES` in [lib/constants.ts](lib/constants.ts).
- **Accepted file types**: `ACCEPTED_MIME_TYPES` in [lib/constants.ts](lib/constants.ts).
- **JPEG quality / max edge** per quality preset: `QUALITY_VALUES` and `MAX_IMAGE_DIMENSION` in [lib/constants.ts](lib/constants.ts).
- **Default settings**: `DEFAULT_SETTINGS` in [lib/constants.ts](lib/constants.ts).
- **Theme colors**: HSL CSS variables in [app/globals.css](app/globals.css).

---

## Author

[ALPHAMAN-0](https://github.com/ALPHAMAN-0)
