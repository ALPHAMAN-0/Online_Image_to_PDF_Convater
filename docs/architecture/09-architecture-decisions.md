# 9. Architecture decisions

**Last updated:** 2026-12-05

Each significant decision has an Architecture Decision Record in the [ADR folder](../adr/README.md). Dates are `unknown` unless a file in the repository shows one. ADR-0001 is dated with the day this set was written.

| ADR | Title | Status | Date |
| --- | --- | --- | --- |
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-nextjs-static-export.md) | Use Next.js App Router with static export | accepted | unknown |
| [0003](../adr/0003-client-side-only-processing.md) | Process all images in the browser | accepted | unknown |
| [0004](../adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | Build PDFs with jsPDF after canvas JPEG re-encoding | accepted | unknown |
| [0005](../adr/0005-hook-based-state-and-local-storage.md) | Keep state in hooks and save settings to localStorage | accepted | unknown |
| [0006](../adr/0006-shadcn-ui-with-tailwind.md) | Build the UI with shadcn/ui, Radix UI and Tailwind CSS | accepted | unknown |

To add a decision, copy the template in [adr/template.md](../adr/template.md), take the next number, and add a row here and in the ADR index. Do not edit an accepted ADR. Supersede it with a new one.
