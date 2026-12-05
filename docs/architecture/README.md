# Architecture (arc42)

**Last updated:** 2026-12-05

This folder holds the architecture documentation in the arc42 template, one file per section.

The Image to PDF Converter is a static, client-only web app. A user drops image files onto the page, orders them, and generates a PDF. All work happens in the browser. The app has no server, no database and no environment variables at run time. The build produces a static folder named out that is hosted on GitHub Pages. Vercel works too.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The decisions behind the architecture are in the [ADR folder](../adr/README.md). The requirements and their links into this documentation are in the [traceability matrix](../requirements/traceability-matrix.md).
