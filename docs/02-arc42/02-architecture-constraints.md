# 2. Architecture constraints

The constraints below come from the manifests, the configuration files and the README. The versions are the ranges in `package.json`.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Next.js 14 (`next` ^14.2.5) with the App Router and TypeScript (`typescript` ^5.5.3). | [package.json](../../package.json) |
| Static export: `output` is `"export"`, so the build writes a folder of plain files and no Node server runs. | [next.config.mjs](../../next.config.mjs), [ADR-0002](../04-adr/0002-nextjs-static-export.md) |
| `trailingSlash` is true and `images.unoptimized` is true. Next.js image optimisation needs a server, so it is off. | [next.config.mjs](../../next.config.mjs) |
| The base path comes from `NEXT_PUBLIC_BASE_PATH`. GitHub Pages serves the site under a sub-path. | [next.config.mjs](../../next.config.mjs), [deploy.yml](../../.github/workflows/deploy.yml) |
| All image work runs in the browser: decoding, EXIF reading, canvas drawing and PDF building. | [lib/image-utils.ts](../../lib/image-utils.ts), [lib/pdf-generator.ts](../../lib/pdf-generator.ts), [ADR-0003](../04-adr/0003-client-side-only-processing.md) |
| Node.js 18.17 or newer for local work. The deploy workflow uses Node 20. | [README.md](../../README.md), [deploy.yml](../../.github/workflows/deploy.yml) |
| Tailwind CSS v3 (`tailwindcss` ^3.4.7), with shadcn/ui components and Radix UI primitives. | [package.json](../../package.json), [components.json](../../components.json), [ADR-0006](../04-adr/0006-shadcn-ui-with-tailwind.md) |
| The app reads no environment variables at run time. Only the build reads `NEXT_PUBLIC_BASE_PATH`. | [README.md](../../README.md), [next.config.mjs](../../next.config.mjs) |

## Organisational and process constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The deploy workflow publishes to GitHub Pages on every push to `main` and on manual runs. | [deploy.yml](../../.github/workflows/deploy.yml), [ADR-0007](../04-adr/0007-github-pages-deploy-with-github-actions.md) |
| The deploy workflow runs `npm ci` and `npm run build`. It does not run lint, type-check or tests. | [deploy.yml](../../.github/workflows/deploy.yml) |
| There is no automated test suite and no test script in `package.json`. | [package.json](../../package.json), [CLAUDE.md](../../CLAUDE.md) |
| The owner commits straight to `main`. Changes to the architecture come with their ADR in the same commit (or pull request) as the code change. | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## Conventions

- The main page is a client component (`"use client"`). State and behaviour live in hooks, and the page composes them. Source: [app/page.tsx](../../app/page.tsx), [ARCHITECTURE.md](../../ARCHITECTURE.md).
- shadcn/ui primitives sit in `components/ui/`. Feature components sit in `components/`.
- Path imports use the `@/` alias, as set in [tsconfig.json](../../tsconfig.json).
- Lint uses `next/core-web-vitals` through [.eslintrc.json](../../.eslintrc.json). Formatting settings are in [.prettierrc](../../.prettierrc).

**Evidence:** `package.json`, `next.config.mjs`, `tsconfig.json`, `.eslintrc.json`, `.github/workflows/deploy.yml`, `CLAUDE.md`.
