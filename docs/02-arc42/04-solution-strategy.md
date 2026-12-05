# 4. Solution strategy

The app is a static, client-side single-page app. The table gives the main choices and the decision behind each one.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| No server to run, and free hosting | Static export of a Next.js App Router app. | [ADR-0002](../04-adr/0002-nextjs-static-export.md) |
| Privacy: files never leave the device (quality goal 1) | All conversion runs in the browser. Files are never uploaded. | [ADR-0003](../04-adr/0003-client-side-only-processing.md) |
| Correct PDF output for phone photos and a reasonable size (quality goal 3) | Every image is drawn on a canvas, corrected for orientation, resized to the quality preset's longest edge and encoded as JPEG. jsPDF then adds each JPEG as one page. | [ADR-0004](../04-adr/0004-jspdf-with-canvas-jpeg-reencoding.md) |
| Simple state for one page, and settings that survive a reload | Three custom React hooks, composed in the page. Settings are saved to `localStorage`. There is no global store. | [ADR-0005](../04-adr/0005-hook-based-state-and-local-storage.md) |
| Accessible controls (usability, quality goal 2) | Tailwind CSS v3 with shadcn/ui components on Radix UI primitives. | [ADR-0006](../04-adr/0006-shadcn-ui-with-tailwind.md) |
| Publish on every push to `main` (portability, quality goal 4) | GitHub Pages, from a GitHub Actions workflow. The base path is the repository name. | [ADR-0007](../04-adr/0007-github-pages-deploy-with-github-actions.md) |

## How the choices fit together

- The static export removes the need for a server. That makes the privacy promise easy to check: there is no endpoint that could receive files.
- Browser-only processing means the heavy work (decode, rotate, resize, encode) happens on the user's machine. This is the reason for the canvas step, which makes every image a JPEG before it reaches jsPDF.
- Hooks keep the page simple. Each hook owns one concern: upload, settings or generation.

## Structure

The code follows a simple layering: `app/` composes the page, `hooks/` hold behaviour, `components/` hold UI, and `lib/` hold pure logic. The details are in [section 5](05-building-block-view.md).

**Evidence:** `next.config.mjs`, `app/page.tsx`, `hooks/`, `lib/`, `components/`, `.github/workflows/deploy.yml`.
