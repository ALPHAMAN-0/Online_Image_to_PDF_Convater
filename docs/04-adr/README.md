# Architecture Decision Records

This folder records the significant technical decisions of the Image to PDF Converter in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-nextjs-static-export.md) | Use Next.js App Router with static export | accepted | 2026-05-23 |
| [0003](0003-client-side-only-processing.md) | Process all images in the browser | accepted | 2026-05-23 |
| [0004](0004-jspdf-with-canvas-jpeg-reencoding.md) | Build PDFs with jsPDF after canvas JPEG re-encoding | accepted | 2026-05-23 |
| [0005](0005-hook-based-state-and-local-storage.md) | Keep state in hooks and save settings to localStorage | accepted | 2026-05-23 |
| [0006](0006-shadcn-ui-with-tailwind.md) | Build the UI with shadcn/ui, Radix UI and Tailwind CSS | accepted | 2026-05-23 |
| [0007](0007-github-pages-deploy-with-github-actions.md) | Deploy the static export to GitHub Pages with GitHub Actions | accepted | 2026-05-23 |

The dates are the earliest git evidence for each decision. Records 0002 to 0007 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. Their original reasoning was not recorded, so points marked (inferred) are reconstructed.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or in the same pull request).
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
