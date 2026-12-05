# 7. Deployment view

**Last updated:** 2026-12-05

## Build artefact

`npm run build` runs `next build`. Because `output` is `"export"` in the Next.js config, the build writes a static folder named out. It contains HTML, JavaScript and CSS files. No Node server is needed to serve it. The folder is ignored by git (see [.gitignore](../../.gitignore)).

## Environments

| Environment | How it runs | Base path |
| --- | --- | --- |
| Local development | `npm run dev` starts the Next.js dev server. Open the local address on port 3000. | Root, because the variable is unset. |
| Local preview | Serve the static folder with any static file server. `npm run start` is listed in `package.json`, but it does not serve a static export. | Root. |
| GitHub Pages (production) | Built by the deploy workflow and published with the Pages actions. | `/<repository name>`, set from `NEXT_PUBLIC_BASE_PATH`. |
| Vercel (optional) | Imported as a Next.js project. No settings needed. | Root. |

Sources: [README.md](../../README.md), [package.json](../../package.json), [next.config.mjs](../../next.config.mjs).

## Deploy pipeline (GitHub Pages)

```mermaid
flowchart LR
    push["Push to main or manual run"] --> build["Job build on ubuntu-latest"]
    build --> checkout["Checkout code"]
    checkout --> node["Set up Node 20 with npm cache"]
    node --> pages["Configure Pages"]
    pages --> ci["npm ci"]
    ci --> next["npm run build with NEXT_PUBLIC_BASE_PATH"]
    next --> artefact["Upload folder out as Pages artefact"]
    artefact --> deploy["Job deploy with actions deploy-pages"]
    deploy --> site["GitHub Pages site"]
```

Source: [.github/workflows/deploy.yml](../../.github/workflows/deploy.yml). The workflow sets permissions for `contents`, `pages` and `id-token`. Runs are queued, not cancelled, so a deploy in progress is not stopped.

## Configuration

| Name | Where it is set | Used by | Value kind |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_BASE_PATH` | Deploy workflow (build step) | `next.config.mjs` | Path such as a slash followed by the repository name. Optional. |

The app reads no other environment variables. No secrets are needed for the build or the deploy.

## Hosting notes

- The `.nojekyll` file is added by the Pages upload action (see the README). This keeps the `_next` folder.
- Vercel needs no configuration, according to the README.
- No CDN, server or database is configured in the repository.
