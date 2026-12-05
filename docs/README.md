# Image to PDF Converter: documentation

The Image to PDF Converter is a static web app that combines images into one PDF entirely in the browser. It is built with Next.js 14, TypeScript, React and Tailwind CSS, and it is published to GitHub Pages.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside `docs/`, in the repository root. They were not changed by this documentation work.

- [README.md](../README.md): product overview, setup, deployment and customization.
- [ARCHITECTURE.md](../ARCHITECTURE.md): stack, directory map and entry points.
- [CLAUDE.md](../CLAUDE.md): commands and working rules for AI coding agents.
- Module notes: [App_Router.md](../App_Router.md), [UI_Components.md](../UI_Components.md), [UI_Primitives.md](../UI_Primitives.md), [Hooks.md](../Hooks.md), [Lib.md](../Lib.md), [Types.md](../Types.md), [Deploy_Workflow.md](../Deploy_Workflow.md).
- [Instruction.md](../Instruction.md): an existing note at the repository root.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `84fa374` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. The docs were not committed when this was written, so the commit is the code they were checked against. |
