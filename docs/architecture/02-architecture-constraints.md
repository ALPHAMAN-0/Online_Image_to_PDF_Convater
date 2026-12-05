# 2. Architecture constraints

**Last updated:** 2026-12-05

## Technical constraints

| Constraint | Source |
| --- | --- |
| Next.js 14 with the App Router and TypeScript. | [package.json](../../package.json) (`next` ^14.2.5, `typescript` ^5.5.3) |
| Static export: `output` is `"export"`, so the build writes a folder of plain files and no Node server runs. | [next.config.mjs](../../next.config.mjs) |
| `trailingSlash` is true and `images.unoptimized` is true. Next.js image optimisation needs a server, so it is off. | [next.config.mjs](../../next.config.mjs) |
| Base path comes from `NEXT_PUBLIC_BASE_PATH`. GitHub Pages serves the site under a sub-path. | [next.config.mjs](../../next.config.mjs), [deploy.yml](../../.github/workflows/deploy.yml) |
| All image work runs in the browser: decoding, EXIF reading, canvas drawing and PDF building. | [lib/image-utils.ts](../../lib/image-utils.ts), [lib/pdf-generator.ts](../../lib/pdf-generator.ts) |
| Node.js 18.17 or newer for local work. The deploy workflow uses Node 20. | [README.md](../../README.md), [deploy.yml](../../.github/workflows/deploy.yml) |
| Tailwind CSS v3, with shadcn/ui components and Radix UI primitives. | [package.json](../../package.json), [components.json](../../components.json) |
| The app reads no environment variables at run time. Only the build reads `NEXT_PUBLIC_BASE_PATH`. | [README.md](../../README.md) |

## Organisational and process constraints

| Constraint | Source |
| --- | --- |
| The deploy workflow publishes to GitHub Pages on every push to `main` and on manual runs. | [deploy.yml](../../.github/workflows/deploy.yml) |
| The deploy workflow runs `npm ci` and `npm run build`. It does not run lint, type-check or tests. | [deploy.yml](../../.github/workflows/deploy.yml) |
| There is no automated test suite and no test script in `package.json`. | [package.json](../../package.json), [CLAUDE.md](../../CLAUDE.md) |

## Conventions

- The main page is a client component (`"use client"`). State and behaviour live in hooks, and the page composes them. Source: [app/page.tsx](../../app/page.tsx), [ARCHITECTURE.md](../../ARCHITECTURE.md).
- shadcn/ui primitives sit in `components/ui/`. Feature components sit in `components/`.
- Path imports use the `@/` alias, as set up in [components.json](../../components.json).
