---
status: accepted
date: 2026-05-23
decision-makers: project maintainers
---

# Deploy the static export to GitHub Pages with GitHub Actions

## Context and Problem Statement

The app builds to a static `out` folder (see [ADR-0002](0002-nextjs-static-export.md)). The source is on GitHub. How should the built site be published, and how should it be served under the repository's sub-path?

## Decision Drivers

* Free hosting for a static site
* Publishing on every push to `main` without manual steps
* A sub-path base URL that matches the repository name

## Considered Options

* GitHub Pages, deployed by a GitHub Actions workflow
* Vercel, imported from the GitHub repository
* Manual upload of the `out` folder

## Decision Outcome

Chosen option: "GitHub Pages, deployed by a GitHub Actions workflow", because the workflow builds and publishes on each push to `main` with no stored secrets (it uses the `id-token` permission), and the base path is set from the repository name at build time.

### Consequences

* Good, because every push to `main` (and each manual run) publishes the site.
* Good, because the build sets `NEXT_PUBLIC_BASE_PATH` from the repository name, so the assets load under the sub-path.
* Good, because the deploy queues rather than cancels, so a deploy in progress is not stopped.
* Bad, because the workflow runs only the build. It does not run lint, type-check or tests before the deploy (risk R-04 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because the base path is wrong for any other host, so Vercel and local runs must leave `NEXT_PUBLIC_BASE_PATH` unset.

### Confirmation

`.github/workflows/deploy.yml` runs `npm ci` and `npm run build` with `NEXT_PUBLIC_BASE_PATH=/<repository name>`, uploads `./out` and runs `actions/deploy-pages`. The README gives the one-time Pages setup steps.

## Pros and Cons of the Options

### Vercel, imported from the GitHub repository

* Good, because it needs no configuration, according to the README, and it auto-detects Next.js.
* Bad, because it is a second hosting account to manage, and the team chose the Pages path as the main one (inferred). The README lists it as an option, and it is documented there.

### Manual upload of the `out` folder

* Good, because nothing runs on the platform.
* Bad, because each release is a manual step, which is easy to forget (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.github/workflows/deploy.yml` and `next.config.mjs` (`basePath`), added in commit `96d2a6d` (2026-05-23) and adjusted in `9404b0e` (2026-05-23); the Pages and Vercel steps in `README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. This record is new in the 2026-12-06 conversion: the deploy decision was visible in the code but had no record of its own.
