# arc42 architecture

The Image to PDF Converter is a static, client-only web app. A user drops image files onto the page, puts them in order, sets the PDF options and downloads one PDF. All the work happens in the browser. The app has no server, no database and no environment variables at run time. The build writes a static `out` folder, which GitHub Pages hosts. Vercel can host the same build.

The C4 diagrams live in [03-c4-model](../03-c4-model/README.md). The decisions are in the [ADR folder](../04-adr/README.md). The requirements, with their links into this documentation, are in the [RTM](../05-rtm/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|-------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The converter's features, its top quality goals (privacy first) and its stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Next.js 14 static export, browser-only work, the deploy workflow and the lack of tests |
| 3 | [Context and scope](03-context-and-scope.md) | The browser and the user, the GitHub Pages host and the build pipeline, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | Static export, browser processing, jsPDF, hooks and shadcn/ui, each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | The app shell, components, hooks and library modules, with their source paths |
| 6 | [Runtime view](06-runtime-view.md) | Adding images, generating a PDF, and loading and saving settings |
| 7 | [Deployment view](07-deployment-view.md) | The GitHub Pages deploy, the optional Vercel host, and the single build variable |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Privacy, validation, error handling, memory, persistence, theming and accessibility |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The index of ADR-0001 to ADR-0007 |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality scenarios, none of them measured or tested |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known risks, from the code and the repository history |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md).

**Evidence:** `README.md`, `package.json`, `next.config.mjs`, `.github/workflows/deploy.yml`, `app/page.tsx`.
