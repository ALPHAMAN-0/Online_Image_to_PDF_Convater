# ADR-0002: Use Next.js App Router with static export

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is a single page that works without a server. The README says it can be hosted for free on GitHub Pages or Vercel. The `package.json` lists Next.js 14 and TypeScript. The Next.js config sets `output` to `"export"`, turns off image optimisation and adds a base path from an environment variable. The deploy workflow builds the app and publishes the output folder to GitHub Pages.

## Decision
We use Next.js 14 with the App Router and TypeScript. The build is a static export, so the output is plain files with no Node server.

## Alternatives Considered
### Alternative 1: Next.js with a Node server
- **Pros**: Server features and image optimisation are available.
- **Cons**: A server must run somewhere. Hosting costs more, and the free static hosts cannot run it.
- **Why not**: The app has no server-side work. The README stresses free static hosting. `next start` does not serve a static export, as the README notes.

### Alternative 2: A plain client-side single-page app with a bundler such as Vite
- **Pros**: Smaller tool set. No framework routing.
- **Cons**: The project would need its own build, base path and metadata setup.
- **Why not**: The repository does not say. (inferred) The team chose Next.js, which gives the app shell, metadata and the export in one tool.

## Consequences
### Positive
- Free hosting on GitHub Pages or Vercel.
- No server to run, patch or monitor.
- The deploy workflow is short: install, build, upload, deploy.

### Negative
- The base path must match the repository name on GitHub Pages. The workflow sets it.
- The app uses only a small part of Next.js. Server features are not available.

### Risks
- Upgrades of Next.js may change how the export or the base path works. The repository has no test that covers the deployed site.
