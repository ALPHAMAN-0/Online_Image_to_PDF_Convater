---
status: accepted
date: 2026-05-23
decision-makers: project maintainers
---

# Use Next.js App Router with static export

## Context and Problem Statement

The app is a single page that does all its work in the browser and needs no server. The README says it can be hosted for free on GitHub Pages or Vercel. Which framework and build output should the app use?

## Decision Drivers

* No server to run, patch or monitor
* Free static hosting
* App shell, metadata and build in one tool

## Considered Options

* Next.js 14 with the App Router and a static export
* Next.js with a Node server
* A client-side single-page app with a bundler such as Vite

## Decision Outcome

Chosen option: "Next.js 14 with the App Router and a static export", because the app has no server-side work, and the static export gives plain files that free static hosts can serve, while Next.js provides the app shell, metadata and export in one tool.

### Consequences

* Good, because the app can be hosted for free on GitHub Pages or Vercel.
* Good, because there is no server to run, patch or monitor.
* Good, because the deploy workflow is short: install, build, upload, deploy.
* Bad, because the base path must match the repository name on GitHub Pages. The workflow sets it.
* Bad, because the app uses only a small part of Next.js. Server features are not available.
* Bad, because upgrades of Next.js may change how the export or the base path works. The repository has no test that covers the deployed site.

### Confirmation

`next.config.mjs` sets `output: "export"`, and `package.json` lists `next` version 14. The deploy workflow publishes the `out` folder.

## Pros and Cons of the Options

### Next.js with a Node server

* Good, because server features and image optimisation are available.
* Bad, because a server must run somewhere, and the free static hosts cannot run it.
* Bad, because the app has no server-side work (inferred).

### A client-side single-page app with a bundler such as Vite

* Good, because the tool set is smaller and there is no framework routing.
* Bad, because the project would need its own build, base path and metadata setup.
* Neutral, because the repository does not say why it was not chosen (inferred: Next.js was the team's choice).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `next.config.mjs` (`output: "export"`, `images.unoptimized`, `basePath` from `NEXT_PUBLIC_BASE_PATH`), `.github/workflows/deploy.yml`, both added in commit `96d2a6d` (2026-05-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.
