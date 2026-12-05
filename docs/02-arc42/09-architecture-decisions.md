# 9. Architecture decisions

Each significant decision has a MADR record in the [ADR folder](../04-adr/README.md). Dates are the earliest git evidence for the decision. ADR-0001 is dated 2026-12-05, the commit that added the first records.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-nextjs-static-export.md) | Use Next.js App Router with static export | accepted | 2026-05-23 |
| [0003](../04-adr/0003-client-side-only-processing.md) | Process all images in the browser | accepted | 2026-05-23 |
| [0004](../04-adr/0004-jspdf-with-canvas-jpeg-reencoding.md) | Build PDFs with jsPDF after canvas JPEG re-encoding | accepted | 2026-05-23 |
| [0005](../04-adr/0005-hook-based-state-and-local-storage.md) | Keep state in hooks and save settings to localStorage | accepted | 2026-05-23 |
| [0006](../04-adr/0006-shadcn-ui-with-tailwind.md) | Build the UI with shadcn/ui, Radix UI and Tailwind CSS | accepted | 2026-05-23 |
| [0007](../04-adr/0007-github-pages-deploy-with-github-actions.md) | Deploy the static export to GitHub Pages with GitHub Actions | accepted | 2026-05-23 |

To add a decision, copy the template in [04-adr/template.md](../04-adr/template.md), take the next number, and add a row here and in the ADR index. Do not edit an accepted ADR. Supersede it with a new one.

**Evidence:** `docs/04-adr/README.md`.
