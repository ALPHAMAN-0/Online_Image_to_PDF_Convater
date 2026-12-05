# Documentation index

**Last updated:** 2026-12-05

This folder holds the design documentation for the Image to PDF Converter. It follows the docs-as-code approach: the docs live in the repository, next to the code they describe.

## What is in each folder

| Folder or file | What it holds |
| --- | --- |
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/](adr/README.md) | Architecture Decision Records. Each file records one significant decision. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix. Links each requirement to its design, code and tests. |

## Existing notes outside this folder

The repository root already has these notes. They are kept as they are and are not copied here:

- [README.md](../README.md): product overview, setup, deployment and customization.
- [ARCHITECTURE.md](../ARCHITECTURE.md): stack, directory map and entry points.
- [CLAUDE.md](../CLAUDE.md): commands and working rules for AI coding agents.
- Module notes: [App_Router.md](../App_Router.md), [UI_Components.md](../UI_Components.md), [UI_Primitives.md](../UI_Primitives.md), [Hooks.md](../Hooks.md), [Lib.md](../Lib.md), [Types.md](../Types.md), [Deploy_Workflow.md](../Deploy_Workflow.md).
- [Instruction.md](../Instruction.md): an existing note at the repository root.

## Docs as code

- The docs live in this repository next to the code. They are Markdown files, and diagrams use Mermaid.
- A change to the code that changes its structure, behaviour or requirements updates the matching doc in the same pull request.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes the old one and update the old one's status.
- Every new requirement gets a row in the requirements traceability matrix.
- ADR numbers only go up. Use the template in [adr/template.md](adr/template.md).
