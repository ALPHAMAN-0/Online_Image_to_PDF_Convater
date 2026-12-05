# 4. Solution strategy

**Last updated:** 2026-12-05

The strategy is a static, client-side single-page app. The main choices are below. Each one links to its decision record.

| Area | Choice | Decision record |
| --- | --- | --- |
| Architecture style | Static export of a Next.js App Router app. No server. | [ADR-0002](../adr/0002-nextjs-static-export.md) |
| Where work runs | All conversion runs in the browser. Files are never uploaded. | [ADR-0003](../adr/0003-client-side-only-processing.md) |
| PDF generation | jsPDF builds the document. Images are re-encoded as JPEG on a canvas first. | [ADR-0004](../adr/0004-jspdf-with-canvas-jpeg-reencoding.md) |
| State management | Three custom React hooks, composed in the page. Settings persisted to `localStorage`. No global store. | [ADR-0005](../adr/0005-hook-based-state-and-local-storage.md) |
| UI | Tailwind CSS v3 with shadcn/ui components on Radix UI primitives. | [ADR-0006](../adr/0006-shadcn-ui-with-tailwind.md) |
| Hosting and deploy | GitHub Pages, from a GitHub Actions workflow on push to `main`. | [ADR-0002](../adr/0002-nextjs-static-export.md) |

## How the choices fit together

- The static export removes the need for a server. That makes the privacy promise easy to check: there is no endpoint that could receive files.
- Browser-only processing means the heavy work (decode, rotate, resize, encode) happens on the user's machine. This is the reason for the canvas step, which makes every image a JPEG before it reaches jsPDF.
- Hooks keep the page simple. Each hook owns one concern: upload, settings or generation.

## Structure

The code follows a simple layering: `app/` composes pages, `hooks/` hold behaviour, `components/` hold UI, and `lib/` hold pure logic. The details are in [section 5](05-building-block-view.md).
