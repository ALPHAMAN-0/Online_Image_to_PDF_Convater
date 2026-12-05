# C4 Level 1: System context, Image to PDF Converter

This diagram shows the app as one box, the people who use it or change it, and the external services involved. It is for everyone.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Converts images to a PDF"])
    maint(["<b>Maintainer</b><br/>[Person]<br/>Changes the code and pushes to main"])
    app["<b>Image to PDF Converter</b><br/>[Software System]<br/>Combines images into one PDF in the browser"]
    gha["<b>GitHub Actions</b><br/>[External System]<br/>Builds and deploys the static export"]
    ghp["<b>GitHub Pages</b><br/>[External System]<br/>Hosts the static files"]
    vercel["<b>Vercel</b><br/>[External System]<br/>Optional alternative host"]

    user -->|"Adds images, sets options and downloads the PDF using<br/>[HTTPS, browser]"| app
    maint -->|"Pushes to main, which starts the deploy using<br/>[git]"| gha
    gha -->|"Publishes the out folder using<br/>[GitHub Pages artifact]"| ghp
    ghp -->|"Serves the app to the browser using<br/>[HTTPS]"| app
    vercel -.->|"Can serve the app instead, when imported (optional)<br/>[HTTPS]"| app

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user,maint c4person
    class app c4system
    class gha,ghp,vercel c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Browser | Adds images, orders them, sets options and downloads the PDF |
| Maintainer | Person | Git | Changes the code and the docs, and pushes them to `main` |
| Image to PDF Converter | Software system | Next.js 14, React, TypeScript | Converts images to a PDF with no server-side processing |
| GitHub Actions | External system | `.github/workflows/deploy.yml` | Runs `npm ci`, `npm run build` and the Pages deploy |
| GitHub Pages | External system | GitHub Pages | Serves the built files over HTTPS |
| Vercel | External system (optional) | Vercel Next.js import | Can host the same build; the README describes it as optional |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Image to PDF Converter | Adds images, sets options, downloads the PDF | HTTPS, browser |
| Maintainer | GitHub Actions | Push to `main` starts the workflow | git |
| GitHub Actions | GitHub Pages | Publishes the `out` folder | GitHub Pages artifact |
| GitHub Pages | Image to PDF Converter | Serves the static files to the browser | HTTPS |
| Vercel | Image to PDF Converter | Optional host for the same build (`(inferred)` from the README) | HTTPS |

The app has no database, no accounts and no call to a server of its own. The app makes no request with the user's files. Files never leave the browser.

**Evidence:** `README.md` (Overview, Deploying to GitHub Pages, Deploying to Vercel), `.github/workflows/deploy.yml`, `next.config.mjs`.
