# 7. Deployment view

The app is built into a static folder and published to GitHub Pages. The C4 deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build artefact

`npm run build` runs `next build`. Because `output` is `"export"` in the Next.js config, the build writes a static folder named `out`. It contains HTML, JavaScript and CSS files. No Node server is needed to serve it. The folder is ignored by git (see [.gitignore](../../.gitignore)).

## Environments

| Environment | How it runs | Base path |
|-------------|-------------|-----------|
| Local development | `npm run dev` starts the Next.js dev server. Open the local address on port 3000. | Root, because the variable is unset. |
| Local preview | Serve the `out` folder with any static file server. The README notes that `npm run start` (`next start`) does not serve a static export. | Root. |
| GitHub Pages (production) | Built by the deploy workflow and published with the Pages actions. | `/<repository name>`, set from `NEXT_PUBLIC_BASE_PATH`. |
| Vercel (optional) | Imported as a Next.js project, according to the README. No settings needed. | Root. |

Sources: [README.md](../../README.md), [package.json](../../package.json), [next.config.mjs](../../next.config.mjs).

## Deploy pipeline (GitHub Pages)

The workflow runs on a push to `main` and on a manual run. It has two jobs:

1. **Build** on `ubuntu-latest`: checkout, set up Node 20 with the npm cache, enable GitHub Pages, run `npm ci`, run `npm run build` with `NEXT_PUBLIC_BASE_PATH=/<repository name>`, and upload the `out` folder as the Pages artefact.
2. **Deploy**, which needs the build job: run `actions/deploy-pages`, which publishes the site and writes its URL to the environment `github-pages`.

Source: [.github/workflows/deploy.yml](../../.github/workflows/deploy.yml). The workflow requests `contents: read`, `pages: write` and `id-token: write`. Runs are queued, not cancelled, so a deploy in progress is not stopped. No secret is read by the workflow.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `NEXT_PUBLIC_BASE_PATH` | Base path for the whole site, read by `next.config.mjs` at build time. | No. Set by the deploy workflow. Leave it unset for local runs and Vercel. |

The app reads no other environment variables. No secrets are needed for the build or the deploy.

## Hosting notes

- The `.nojekyll` file is added by the Pages upload action (see the README). This keeps the `_next` folder.
- Vercel needs no configuration, according to the README.
- No CDN, server or database is configured in the repository.

**Evidence:** `.github/workflows/deploy.yml`, `next.config.mjs`, `package.json`, `README.md`, `.gitignore`.
